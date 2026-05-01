# Standards

Output multiplies under an agent workflow. Quality has to multiply with it, or the agents are just throughput-of-bugs.

These are the four standards I run against every project I lead. They're not aspirational — they're the rules the agents are graded against, and the rules the human reviewer enforces at PR time.

---

## The four standards

| Standard | One-line summary |
|---|---|
| [Code quality](./code-quality.md) | One logical change per commit, no dead code, no premature abstraction, comments only for *why* (never *what*) |
| [Testing](./testing.md) | New behaviour requires a test. Boundary tests > unit-test coverage targets. |
| [Observability](./observability.md) | Every error path emits a log; every endpoint has a latency metric; every cron has a heartbeat. |
| [Release safety](./release-safety.md) | Atomic commits, reversible migrations, feature flags for risk, staged rollouts for high-blast surfaces. |

---

## Why these four

These four were not chosen abstractly. They are the four standards that, when violated, have caused real incidents I've cleaned up:

- **Code quality** — because the agent's instinct is to add abstraction, not delete it. Without a written standard, every diff grows the surface.
- **Testing** — because the agent's instinct is to skip tests if not asked. Without a written standard, coverage rots.
- **Observability** — because the agent's instinct is to make happy paths beautiful and ignore failure paths. Without a written standard, you debug blind.
- **Release safety** — because the agent will ship when told to ship. Humans need a written framework for "is this ready?"

These four cover the ground where agents predictably fall short if uncoached, and where the cost of failure is highest.

---

## How standards get enforced

1. **Skills load these standards** as part of their context. The agent reads them before working.
2. **PR review** uses these standards as the checklist. PRs that violate them get fix-first feedback, not "ship it."
3. **CI** automates what it can — lint, types, tests, smoke checks.
4. **Retroactive audits** catch what slipped through. Weekly diff review, monthly standards review.

## What's NOT in this folder

These are the technical standards. They're paired with the [`workflows/`](../workflows/) folder, which describes the *process* standards (multi-agent patterns, guardrails, agent-vs-human decisions). Both are needed; neither alone is sufficient.

---

## Read in order

If you're a new team member adopting this:

1. [Code quality](./code-quality.md) — the daily-driver rules
2. [Testing](./testing.md) — what makes the rules enforceable
3. [Release safety](./release-safety.md) — what protects production
4. [Observability](./observability.md) — what tells you when something breaks

If you're a recruiter or engineering leader: [Release safety](./release-safety.md) is probably the one that signals seniority most clearly.
