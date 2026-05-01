# Skills

Skills are written contracts an agent reads before executing a task. They tell the agent **what good looks like** and **how to verify it** — so the agent isn't re-deriving the right shape from scratch every time.

I use them inside Claude Code, but the pattern is portable to any agent runtime that supports system-prompt injection.

---

## What's in this folder

Each skill is a folder with a `SKILL.md` describing:
- **When to trigger** — what user request or codebase signal invokes the skill
- **What the skill does** — concrete steps the agent takes
- **What good looks like** — verification criteria
- **What to skip** — out-of-scope cases

These are sanitized stubs of skills I actually run; they're meant as patterns, not drop-in installs. The proprietary versions live in private configs at Mandala Group and ACID MKT.

---

## Skills documented here

| Skill | Trigger | Why it exists |
|---|---|---|
| [`simplify/`](./simplify/SKILL.md) | After a multi-file change | Audits agent-generated code for reuse, dead code, premature abstraction. |
| [`prd/`](./prd/SKILL.md) | New feature with vague spec | Forces a deployable PRD before any code is written. |
| [`claude-api/`](./claude-api/SKILL.md) | Project imports `anthropic` SDK | Migrates / debugs / optimizes Claude API code; ensures prompt caching is on. |
| [`fewer-permission-prompts/`](./fewer-permission-prompts/SKILL.md) | At project init | Auto-allowlist common read-only commands so the agent isn't asking permission constantly. |
| [`brand-guidelines/`](./brand-guidelines/SKILL.md) *(template)* | Any visual artifact | Enforces brand contract on social, web, deck output. (Sanitized template — fill with your brand.) |

---

## Why skills (and not prompts)

A prompt is ephemeral. A skill is a contract.

- Prompts get re-typed every session, drift, get lost.
- Skills are version-controlled, reviewable, testable.
- A team can adopt a skill and get the same behaviour from any agent.
- A skill makes the agent's behaviour **legible** — you know what it'll do without running it.

This is the difference between "AI-assisted coding" (vibes) and "AI as execution layer" (engineering).
