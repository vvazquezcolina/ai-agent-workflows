---
name: claude-api
description: Build, debug, optimize Claude API / Anthropic SDK apps. Ensure prompt caching is on. Migrate between model versions.
---

# Claude API

Triggered when an agent is working in a project that imports the `anthropic` SDK or modifies Claude API integration.

## When to trigger

- File imports `@anthropic-ai/sdk` or `anthropic` (Python)
- User asks about Claude API, prompt caching, tool use, batch API
- User adds/modifies a Claude-related feature: caching, thinking, tool use, citations, files API, batch
- Migrating between model versions (e.g., Sonnet 4.5 → 4.6, retired-model replacements)

## When to skip

- File imports `openai` or other-provider SDK
- Filename like `*-openai.py` or `*-generic.py`
- Provider-neutral code (hits multiple LLM APIs through an abstraction)

## What good looks like

Any non-trivial Claude API integration should:

1. **Use prompt caching.** The system prompt + tool definitions should be wrapped in `cache_control: {type: 'ephemeral'}` for any prompt that's reused. 5-minute TTL is the cheap default.
2. **Use the latest stable model** for the task. Opus for hard reasoning, Sonnet for most production work, Haiku for cheap fan-out.
3. **Set max_tokens conservatively.** Not the model's max — the actual expected output size + 20% headroom.
4. **Handle the streaming case.** Production user-facing inference should stream, not block.
5. **Handle the rate-limit case.** Retry with exponential backoff. Don't crash on 429.
6. **Log usage.** Every call records tokens-in, tokens-out, model, cache-hit-ratio. Without this, optimization is guesswork.

## Migration pattern (model version → next)

When a model is deprecated or a newer one is available:

1. **Identify all model-id references.** Grep for the literal string (`claude-sonnet-4-5`, etc.).
2. **Check the changelog** for behavioural differences. New models aren't drop-in — context windows, default behaviour, tool-use shape can shift.
3. **Re-test the prompts.** Output shape changes between versions. Don't assume prompts transfer cleanly.
4. **Update one file at a time, with a commit per file.** Atomic rollback if a regression appears.
5. **Update the model version in any cached prompts** — caches keyed on the old model ID will be invalidated.

## Anti-patterns

- Hardcoded model IDs scattered across the codebase. Centralize them.
- No prompt caching on a system prompt that's used 1000 times an hour.
- Calling `messages.create` synchronously in a request handler with no streaming.
- Catching all exceptions and continuing silently. Rate limits and overloads are signal, not noise.
- Treating Claude as a black box. Read the response, log the reasoning, audit the tool calls.
