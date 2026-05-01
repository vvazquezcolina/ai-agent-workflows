# How I Work

> AI agents are my primary code-execution layer.
> Humans are the judgment, risk and accountability layer.
> The boundary between them is the engineering decision.

---

## The thesis in one paragraph

A solo engineer using AI agents well can sustain the production output of a small team — *as long as* the workflow is designed for it. That doesn't happen by accident. Pasting prompts into a chat window gets you autocomplete-with-extra-steps. What gets you the output multiple is a disciplined separation between **what the agents own end-to-end** and **what stays a human decision**, with explicit standards on both sides.

This document describes how I draw that line.

---

## What agents own (mostly autonomously)

These tasks I trust agents to execute end-to-end, with code review at the merge gate:

- **Implementation of well-specified features** — Once a task has a contract (input, output, behaviour, tests), agents write it.
- **Refactoring under invariants** — Renames, extractions, dependency updates, lint/style sweeps. The agent reads, plans, executes, runs tests.
- **Test generation for existing code** — Especially the boring coverage: edge cases, null paths, error states.
- **Documentation** — READMEs, inline docs, architecture diagrams from code, runbooks.
- **Bug fixes with reproduction** — Given a failing test or clear repro, agents investigate and patch.
- **Migration work** — Schema changes, framework upgrades, codemods. Highly mechanical, well-suited.
- **Boilerplate scaffolding** — New routes, new components, new packages following an existing pattern.

For these, the human role is **review the diff, not author it**.

---

## What stays a human decision

These I do not delegate. Either the cost of a wrong call is too high, or the call requires context the agent doesn't have:

- **Architecture choices** — Database boundaries, service decomposition, build-vs-buy, framework selection. Wrong calls here compound for years.
- **Security trade-offs** — Auth flows, secret handling, what gets logged, what gets exposed. Agents propose, humans decide.
- **Production data operations** — Migrations on live data, deletions, schema drops. Agent generates the SQL; human runs it after reading it.
- **Release timing for high-risk surfaces** — Payment flows, customer-facing breaking changes. Agents prep; humans pull the trigger.
- **Incident response triage** — When something is on fire, the loop is too tight for agent latency. Humans drive; agents support.
- **Hiring and team-shape decisions** — Obviously.
- **Anything where the cost of being wrong is irreversible.**

For these, the agent's role is **research and propose, not decide**.

---

## The decision rule

Before I delegate a task, I ask three questions:

1. **Is the contract clear enough to verify?** If I can describe what "done" looks like — code shape, test outcome, behaviour — agents own it. If "done" is fuzzy or contested, I author it.
2. **What's the blast radius of a wrong call?** Local, reversible, caught by tests → delegate. Cross-system, hard to rollback, customer-visible → I drive.
3. **Does the agent have enough context to be calibrated?** If the answer requires our team's history, business strategy, or unwritten constraints — the agent will hallucinate confidence. I drive those.

If two of three answers are yes, the agent goes autonomous. If two of three are no, I drive.

---

## How quality stays high while output goes up

The naive failure mode is "agents write more code, more bugs ship". The way I've seen this not happen, in practice:

1. **Standards as written contracts.** Code quality, testing expectations, observability, release safety — all written down ([`standards/`](./standards/)). Agents are graded against the standards, not against vibes.
2. **Skills as reusable specs.** Common tasks (`simplify`, `claude-api` migration, `prd` generation) are encoded as skills with worked examples. Agents don't re-derive the right shape every time.
3. **Multi-agent loops for high-stakes work.** Planner → generator → evaluator. The planner specs, the generator implements, the evaluator audits. See [`workflows/multi-agent-pattern.md`](./workflows/multi-agent-pattern.md).
4. **Atomic-commit discipline.** One commit, one logical change. Reverts are cheap when commits are small. This is enforced regardless of who wrote the code.
5. **Tests are mandatory for delegated work.** If an agent wrote it and there's no test, it doesn't merge. The agent generates the test — that's part of the task.
6. **Retroactive review every Friday.** Skim the week's diffs in CodeQL / `git log -p`. Catch drift early — agents accumulate small mistakes that compound if unreviewed.

---

## The output math

Solo engineer · no agents · normal pace = baseline 1×.

What I see in practice with this workflow:

- **3–5× delivered features per week** vs. the same engineer hand-coding everything.
- **Fewer regressions, not more** — because tests are mandatory and atomic commits make rollbacks easy.
- **Lower cognitive load** — I spend my attention on the calls that matter (the human-decision list above), not on writing CRUD endpoints.

This is not a claim that everything works first try. Agents make mistakes constantly. The point is the *cost of catching and fixing them* is small enough that the net throughput goes up.

---

## What this isn't

- It is **not** vibe-coding. I don't ship what an agent wrote without reading it.
- It is **not** prompt-driven development. Most of the leverage is in the *contract* (skills, standards, workflows), not the *prompt*.
- It is **not** a model-specific play. The same workflow works on Claude, on smaller open models for cheap tasks, on whatever's the best tool for that step.
- It is **not** finished. The standards in this repo will be wrong about something within six months and need rewriting. That's expected.

---

## Why I think this matters for production SaaS specifically

A SaaS platform has the right shape for this workflow:
- **Recurring patterns** — Once you have the shape of a feature (route + handler + tests + observability + docs), every new feature inherits it.
- **Strong test infrastructure** — Tests are the verification surface that lets agents own implementation.
- **Clear release process** — CI, staging, production. Agents can drive the first two; humans gate the third.
- **Observability built in** — When something breaks, the agent can read the logs and propose a fix.

In other words: the more mature your engineering substrate, the more you can delegate. This workflow rewards investment in standards.

---

## Read next

- [`workflows/multi-agent-pattern.md`](./workflows/multi-agent-pattern.md) — The planner → generator → evaluator loop.
- [`workflows/guardrails.md`](./workflows/guardrails.md) — Concrete guardrails I put on agents in production.
- [`case-studies/40-repos-one-engineer.md`](./case-studies/40-repos-one-engineer.md) — How this workflow translates to a 40+ repo portfolio.
