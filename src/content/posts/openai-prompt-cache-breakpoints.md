---
title: 'OpenAI Prompt Cache Breakpoints: Implicit vs. Explicit'
description: 'What a cache breakpoint is in OpenAI prompt caching, why the prefix has to match exactly, when explicit breakpoints and the 12h TTL pay off, and why each rule exists.'
pubDate: 2026-12-26T12:40:00Z
category: engineering
tags: ['openai', 'gpt', 'llm', 'prompt-caching']
---

OpenAI prompt caching reuses work when requests share the same prompt prefix. On GPT-5.6 and later models (Responses API), you control what gets cached with **cache breakpoints**. This post starts with why breakpoints exist at all, then covers what is actually being cached and why each rule follows from it.

## Why use breakpoints at all?

The simplest cache would store the entire prompt as one entry. That is inefficient, because real prompts are layered, and each layer changes at a different rate. Take a support agent:

| Layer | Size | How often it changes |
| --- | --- | --- |
| A. System prompt and tool definitions | 8,000 tokens | Almost never |
| B. This customer's documents | 20,000 tokens | Per customer |
| C. Conversation so far | Grows each turn | Every turn |
| D. The new question | 50 tokens | Every request |

**With one cache entry for the whole prompt**, the entry ends after D. The next request has a different question, so the entry no longer matches, and the model recomputes all 28,000+ tokens from scratch. Worse, you pay to write a new 28,000-token entry on every request, and it is never read again. A 50-token change throws away the whole cache.

**With breakpoints at the end of A, B, and C**, the cache is saved in layers. The next turn matches through C and computes only the new question. A different customer matches through A, so only B onward is recomputed. Each change costs only the layers after it.

That is what a breakpoint is for. It marks the points where the prompt goes from "stays the same" to "changes," so the stable part can still be reused when the part after it changes.

## Why caching only works on a prefix

Before a model generates its first output token, it runs the whole prompt through the network once (the *prefill*) and keeps a key/value (KV) tensor for every token. That prefill is the expensive part of a long prompt, and it is what a cache hit skips.

Attention is causal: each token's KV is computed from that token and **every token before it**. Two consequences follow:

- The KV for the first N tokens is the same no matter what comes after them, so a stored prefix can be reused under any continuation.
- If a single token changes, the KV for every token after it is different, so nothing past the change can be reused.

That is why OpenAI matches the **whole rendered prefix** byte for byte, and why a change anywhere before a breakpoint invalidates that cache entry and every one after it. It is also why request settings such as `tools`, `text.format`, and `reasoning.effort` can break reuse: they change the prompt the prefix is matched against, even when your messages are identical.

## How lookup works

A cache breakpoint marks the end of a prefix that OpenAI saves and reuses in later requests. On lookup, OpenAI walks back through the eligible breakpoints and uses the longest matching cached prefix. That is how the layered example above falls back from C to B to A.

Why not save a cache entry after every token instead? Because storing KV costs memory, and OpenAI bills it: a **cache write** costs more than sending the same tokens uncached. A breakpoint is how you say "this exact prefix is worth paying to store, because I'll send it again."

## Why the pricing shapes the design

Every input token is billed at exactly one of three rates:

| Rate | Multiplier of the uncached input price |
| --- | --- |
| Uncached | 1× |
| Cache write | 1.25× (`30m` TTL) or 2.5× (`12h` TTL) |
| Cache read | 0.1× (0.05× on some GPT-6.x models) |

Each read saves 0.9× compared with sending the tokens uncached. So the break-even point is:

- **`30m` write:** the 0.25× premium is repaid by a **single** read. If the prefix is never read, you paid 25% extra for nothing.
- **`12h` write:** the 1.5× premium needs **two** reads to pay off (1.5 ÷ 0.9 ≈ 1.7). If it is never read, you paid 150% extra.

That math explains the rest of the design: write only what will be read again, and choose the TTL by how many reads you expect before it expires.

## Implicit vs. explicit mode, and why you'd pick each

You choose the mode with `prompt_cache_options.mode`.

| | Implicit | Explicit |
| --- | --- | --- |
| Where breakpoints go | OpenAI places one at the end of the latest eligible message | Only on the blocks you mark |
| How to mark one | Automatic; you can still add explicit breakpoints | Add `prompt_cache_breakpoint: { "mode": "explicit" }` to a content block |
| With no marked blocks | Still caches at the automatic breakpoint | No caching and no cache-write charge |

In implicit mode, the eligible messages are user messages, the last tool response in a run of consecutive tool responses, and the last developer message in the opening run of developer messages.

**Why implicit fits multi-turn chat and agents.** In a conversation, this turn's full history is the prefix of the next turn. A breakpoint at the latest message stores exactly what the next request will start with, so each write is very likely to be read once, which is enough to pay off at `30m`.

**Why explicit fits single-shot requests.** If every request is a shared system prompt plus a one-off question, the question is never sent again. Explicit mode lets you put the breakpoint at the end of the shared part, so you pay the write premium only on content that will be reused. Everything after your last breakpoint is billed at the plain uncached rate, with no write charge.

## A minimal explicit example

```json
{
  "model": "gpt-6.2-sol",
  "prompt_cache_options": { "mode": "explicit", "ttl": "30m" },
  "input": [
    {
      "role": "developer",
      "content": [
        {
          "type": "input_text",
          "text": "<long, stable system instructions and reference docs>",
          "prompt_cache_breakpoint": { "mode": "explicit" }
        }
      ]
    },
    {
      "role": "user",
      "content": [{ "type": "input_text", "text": "<this turn's question>" }]
    }
  ]
}
```

The developer block is written once and read on later requests. The question after it is billed as normal uncached input.

## The rules, and why each one matters

- **Up to four cache writes per request.** Use them to layer content that changes at different rates, for example: an org-wide system prompt, then per-tenant documents, then conversation history. When the history changes, the layers before it still hit. If implicit mode is on, its automatic breakpoint takes one of the four.
- **TTL: `"30m"` (default) or `"12h"`.** A `30m` read extends coverage to at least 30 minutes after that read, so steady traffic keeps a `30m` entry alive on its own. Pay for `12h` only when gaps between requests exceed 30 minutes **and** you expect at least two reads within 12 hours. The request-level `ttl` applies to breakpoints without their own, and `prompt_cache_breakpoint.ttl` overrides it per breakpoint.
- **Minimum prefix of 1,024 visible input tokens.** Hidden system tokens don't count. Below that, a cache entry would save too little to be worth storing.
- **No breakpoints on top-level `instructions`** (or on `additional_tools` items). On GPT-6.2 and later, top-level `instructions` are appended **after** `input`, so they are never part of a stable prefix and are billed uncached every time. Put reusable instructions in the first developer message instead.
- **Set a stable `prompt_cache_key` per customer or workspace.** A cache hit is faster and cheaper, so if users share a cache, one user could learn whether someone else sent a given prefix by measuring their own responses. A separate key per tenant prevents that probing and keeps cache accounting separate. Don't rotate keys, or you throw away your own hits.
- **Check that it works.** `usage.input_tokens_details.cached_tokens` counts tokens read from the cache, and `usage.input_tokens_details.cache_write_tokens` counts tokens written to it. Lots of writes with few reads means you are paying the premium without getting the discount.
- **Older models (GPT-5.5 and earlier)** support only implicit caching and have no write charge. GPT-5.5 places implicit breakpoints every 2,048 tokens.

## Does Gemini have cache breakpoints?

Not in the same way. Gemini on Vertex AI caches prefixes too, but today you can't mark several boundaries inside one request the way OpenAI breakpoints allow.

| | How the cache boundary is set |
| --- | --- |
| **Implicit Caching** | You set no boundary. Requests that share a prefix hit the cache automatically, on a best-effort basis. Google's advice is to put large, common content at the beginning of the prompt. |
| **Explicit Caching** | You create a `CachedContent` object up front (system instruction, documents, tools) and reference it by resource name. The request's contents are appended after it. That works like **one fixed breakpoint** at the end of the cache. A request references one cache, so layering A / B / C means creating a separate cache for each combination. |
| **Cache control (from January 12, 2027)** | Google's docs say Gemini Hydrogen and later models get cache control with TTL configuration, so you choose what to cache and how long it stays valid. Cache writes cost 1.25× the standard input price by default, and longer retention costs more. |

Cache control is the closest Gemini feature to breakpoints. As of this writing, Google's docs don't name the API field, and they don't say whether you can set more than one boundary per request.

## Takeaway

A cached prefix is only reusable if every token before the breakpoint is identical, and a write only pays off if it is read again. So keep stable content at the front, put breakpoints where reuse actually happens, and keep anything that changes per request after the last one.

References:

- [OpenAI prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Vertex AI context caching overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/context-cache/context-cache-overview)
