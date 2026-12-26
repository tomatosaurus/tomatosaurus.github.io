---
title: 'Gemini Context Caching: How It Works and How to Design for ZDR'
description: 'How Implicit and Explicit Context Caching work on Vertex AI, the EPHEMERAL and DURABLE cache tiers, and which cacheConfig to pick for strict Zero Data Retention or no data at rest.'
pubDate: 2026-12-26T12:30:00Z
category: engineering
tags: ['gemini', 'vertex-ai', 'google-cloud', 'llm', 'context-caching', 'security', 'zdr']
---

In an LLM application, recomputing a long system prompt, internal documents, and multi-turn conversation history on every request quickly drives up both latency and token cost. Google Cloud's Gemini platform (Vertex AI) offers **Context Caching**, which reuses a repeated input prefix, and it lets you control the cache's storage tiers per project to meet security requirements such as Zero Data Retention (ZDR) or a ban on data at rest.

## 1. What Context Caching is for, and what it costs

Context Caching reuses the repeated part at the front of a prompt instead of prefilling it again on every request, which lowers time to first token (TTFT) and input token cost. When a request hits the cache, the `cachedContentTokenCount` field in the response's usage metadata records how many tokens were served from the cache.

Even with Implicit Caching, which has no separate storage charge, cached tokens get a large discount that depends on the model generation:

- **Gemini 4 Argon and later:** 95% off the standard input token price
- **Gemini 3 and Gemini 2.5 families:** 90% off the standard input token price
- **Gemini 2 and earlier:** 75% off the standard input token price

The cache is also shared between Provisioned Throughput and pay-as-you-go (PayGo) traffic. When requests overflow your reserved capacity and are served as PayGo, they can keep using the same cache.

## 2. Implicit Caching vs. Explicit Caching

Gemini Context Caching comes in two forms: **Implicit Caching**, which the infrastructure handles automatically, and **Explicit Caching**, where the developer manages the cache and its lifetime through the API.

| | Implicit Caching | Explicit Caching |
| --- | --- | --- |
| How it's enabled | On by default in every project | Create and reference a `CachedContent` through the API |
| Cost guarantee | Best-effort cache hits | Discount guaranteed when you reference a created cache |
| Storage charge | None | Charged by storage size and TTL |
| Lifetime | Expires within 24 hours of creation | 60 minutes by default (minimum 1 minute, no upper limit, TTL can be updated) |
| Supported models | Major Gemini 2.5, 3, and 4 models | Gemini 2.5 and 3 families |

Support also differs by model generation, so check it during design. Gemini 3.8 Flash supports both Implicit and Explicit Caching, but the Gemini 4 family (Argon, Carbon, Hydrogen, Neon) currently supports **only Implicit Caching**.

According to [Google's context caching docs](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/context-cache/context-cache-overview), starting **January 12, 2027**, Gemini 4 Hydrogen and later models will support **cache control** with TTL configuration, letting you choose what to cache and how long it stays valid. Cache writes on these models are billed at **1.25×** the standard input token price by default, and longer retention costs more.

The minimum prefix length that can be cached also varies by model:

- **4,096 tokens or more:** Gemini 3 family and Gemini 4 Argon and later
- **6,144 tokens or more:** Gemini 3.0 Flash Preview, 3.1 Pro Preview, 3.7 Flash, 3.8 Flash
- **2,048 tokens or more:** Gemini 2 family

With Explicit Caching, content larger than 10 MB must be passed as a Cloud Storage URI instead of inline, and you must not modify the source bucket object until the cache has expired or been deleted.

## 3. The two tiers of Implicit Caching: in-memory (EPHEMERAL) and durable (DURABLE)

By default, Implicit Caching is not just a single in-memory cache. It uses two storage tiers together.

The first tier, **in-memory caching (`EPHEMERAL`)**, keeps cached prefix data only in memory (RAM). Memory is finite, so when other traffic grows, existing entries are evicted quickly.

The second tier, **durable caching (`DURABLE`)**, was introduced to fill that gap. On models that support `DURABLE` (Gemini 3.8 Flash and the Gemini 4 family), entries evicted from memory are not thrown away. Instead, they are handed off to a persistent storage tier as derived cache data: the KV representation computed from the input.

As a result, later requests are more likely to get a cache hit even when the gap between requests grows or memory is under contention. Both tiers follow the same security principles:

- **Project isolation:** Caches are isolated by GCP project number and are never served to another project.
- **Lifetime cap:** Both tiers delete data within 24 hours of creation or write.
- **No training use:** Cached data is used only to speed up responses, never for model training or fine-tuning.

## 4. Design criteria for Zero Data Retention and data at rest

The point that causes the most confusion in security reviews is the difference between **strict ZDR** and **no data written to disk**. Google Cloud's Gemini ZDR documentation separates these two requirements clearly and explains how to configure each.

| Security policy | Recommended `cacheConfig` | Explicit Caching / Session Resumption | Where data is kept, and encryption |
| --- | --- | --- | --- |
| Strict ZDR | `disableCache: true` | Don't create explicit caches; disable Live API session resumption | Not kept in either the memory or the disk cache |
| No data at rest (RAM only) | `retentionType: "EPHEMERAL"` | Don't create explicit caches | RAM only (nothing stored at rest) |
| General production (maximum hit rate) | `retentionType: "DURABLE"` | Use Explicit Caching alongside if needed | Stored at rest with Google default encryption |

Turning off `DURABLE` is **not enough** for strict ZDR. `EPHEMERAL` still keeps inputs, outputs, and derived data in RAM for up to 24 hours. If full Zero Data Retention is the goal, set `disableCache: true` to turn off both the in-memory and the durable cache, and don't use Explicit Caching or Live API Session Resumption either.

If, on the other hand, your internal policy bans storage on persistent disk (at rest) but allows temporary processing in memory, set `retentionType` to `EPHEMERAL`. That turns off only the durable tier and keeps the benefit of the in-memory cache.

`DURABLE` cache data is protected by Google's default encryption, but **CMEK (customer-managed encryption keys) is not supported** for it. Explicit Caching, unlike `DURABLE`, can use CMEK, but CMEK is not supported on the global endpoint, so you need to use a regional endpoint.

Data residency also depends on which endpoint you call. If you call a regional or multi-region endpoint (`us`, `eu`), the `DURABLE` cache also stays inside that location boundary. The **global endpoint** may process and cache data in any region worldwide.

The project-level setting can be changed immediately by calling the `cacheConfig` API with `aiplatform.admin` permission, and the change applies to all regions at once.

One caveat: Explicit Caching interacts with Implicit Caching internally, so additional caching beyond the content you specified can occur. If your environment allows no form of cache retention at all, you must also apply `disableCache: true`.

## 5. Checklist for applying caching and security in practice

To meet security requirements and cache efficiency at the same time in a production environment, check these four points:

- **Separate GCP projects by ZDR requirement:** `cacheConfig` applies per project, not per request, so route ZDR traffic through its own project.
- **Pin static context to the front of the prompt:** Place long system instructions, tool definitions, and shared documents identically ahead of the user's ever-changing question, and make sure that prefix exceeds the minimum token count.
- **Isolate caches per agent session:** In background agents or multi-tenant proxies, separate session boundaries so that a cache holding one user's permissions or credentials is never reused for another user's request.
- **Include everything in the VPC Service Controls perimeter:** If you need to control data exfiltration, put the Cloud Storage buckets you use as cache sources inside the same VPC Service Controls service perimeter as Vertex AI.
