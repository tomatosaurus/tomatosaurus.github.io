---
title: 'OpenAI Prompt Cache Breakpoints: Implicit vs. Explicit'
description: 'What a cache breakpoint is in OpenAI prompt caching, how implicit and explicit modes place them, and the TTL, pricing, and limits to know before you use them.'
pubDate: 2026-12-26
category: engineering
tags: ['openai', 'gpt', 'llm', 'prompt-caching']
---

OpenAI prompt caching reuses work when requests share the same prompt prefix. On GPT-5.6 and later models (Responses API), you control what gets cached with **cache breakpoints**.

## What a cache breakpoint is

A cache breakpoint marks the end of a prompt prefix that OpenAI can save and reuse in later requests.

- Anything **after** the breakpoint can change freely without invalidating the cached prefix.
- Anything changed **before** the breakpoint invalidates that cache entry and every one after it. The whole rendered prefix has to match.
- On lookup, OpenAI walks back through the eligible breakpoints and uses the longest matching cached prefix.

## Implicit vs. explicit mode

You choose the mode with `prompt_cache_options.mode`.

| | Implicit | Explicit |
| --- | --- | --- |
| Where breakpoints go | OpenAI places one at the end of the latest eligible message | Only on the blocks you mark |
| How to mark one | Automatic; you can still add explicit breakpoints | Add `prompt_cache_breakpoint: { "mode": "explicit" }` to a content block |
| With no marked blocks | Still caches at the automatic breakpoint | No caching and no cache-write charge |

In implicit mode, the eligible messages are:

- user messages
- the last tool response in a run of consecutive tool responses
- the last developer message in the opening run of developer messages

## A minimal explicit example

Put the long, stable part (instructions, tool docs, reference material) first, and mark the end of it:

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

The developer block is written to the cache once and read on later requests. The user turn after it is billed at the normal uncached rate, with no write charge.

## Rules worth remembering

- **At most four cache writes per request.** If implicit mode is on, its automatic breakpoint takes one of the four.
- **TTL** is `"30m"` (default) or `"12h"`. The request-level `ttl` applies to every breakpoint that has no TTL of its own, and `prompt_cache_breakpoint.ttl` overrides it per breakpoint.
- **Minimum prefix:** 1,024 visible input tokens. Hidden system tokens don't count.
- **Pricing:**
  - Cache write: 1.25× the uncached input rate for `30m`, 2.5× for `12h`
  - Cache read: 0.1× the uncached input rate (0.05× on some GPT-6.x models)
- **Where breakpoints aren't allowed:** top-level `instructions` and `additional_tools` items. Put reusable instructions in the first developer message instead.
- **Usage fields:** `usage.input_tokens_details.cached_tokens` counts tokens read from the cache, and `usage.input_tokens_details.cache_write_tokens` counts tokens written to it.
- **Per-tenant isolation:** set a stable `prompt_cache_key` per customer or workspace to keep cache accounting separate and to prevent cache-hit probing across users.
- **Older models (GPT-5.5 and earlier)** support only implicit caching, with no write charge. GPT-5.5 places implicit breakpoints every 2,048 tokens.

## Takeaway

Keep the stable content at the front, mark its end with a breakpoint, and keep everything that changes per request after it. Breakpoints only pay off if the prefix before them stays byte-for-byte identical.

Reference: [OpenAI prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)
