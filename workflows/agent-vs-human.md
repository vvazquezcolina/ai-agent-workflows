# Agent vs Human: The Decision Tree

When a task arrives, where does it go — to an agent (autonomous), to an agent-with-review (semi-autonomous), or to a human (no agent)?

This is the single most important workflow decision. Most "AI failed at X" stories are actually "the task was assigned to the wrong layer."

---

## The tree

```
                    ┌─────────────────┐
                    │   New task      │
                    └────────┬────────┘
                             │
                             ▼
              ┌──────────────────────────────┐
              │ Is the contract verifiable?  │
              │ (Can I describe "done"?)     │
              └──────┬───────────────┬───────┘
                     │ no            │ yes
                     ▼               ▼
            ┌─────────────────┐    ┌──────────────────────┐
            │ HUMAN drives    │    │ Is the blast radius  │
            │ (write the      │    │ small & reversible?  │
            │ contract first) │    └──┬─────────────────┬─┘
            └─────────────────┘       │ no              │ yes
                                      ▼                 ▼
                          ┌────────────────────┐  ┌──────────────────┐
                          │ Does agent have    │  │ Agent AUTONOMOUS │
                          │ enough context?    │  │ (review at PR)   │
                          └─┬──────────────┬───┘  └──────────────────┘
                            │ no           │ yes
                            ▼              ▼
                  ┌─────────────────┐  ┌────────────────────────┐
                  │ HUMAN drives    │  │ Agent SEMI-AUTONOMOUS  │
                  │ (with agent     │  │ (planner → generator → │
                  │ as research)    │  │ evaluator → human OK)  │
                  └─────────────────┘  └────────────────────────┘
```

---

## The three questions in detail

### 1. Is the contract verifiable?

> Can I describe what "done" looks like in a way another agent could check?

- **Yes** — there's a test that should pass, an output shape, a behaviour visible from outside, a UI state. Proceed.
- **No** — "make this nicer", "improve performance", "tidy this up". The contract is fuzzy. Either tighten it (write the contract, then delegate) or do it by hand.

### 2. Is the blast radius small and reversible?

> If the agent gets this completely wrong, can I revert in <10 minutes?

- **Yes** (small): typo fixes, doc updates, new components in isolation, refactors with tests, scaffolding. Agent can run.
- **No** (large): production database mutations, payment-flow changes, public API breaking changes, customer comms going out, irreversible migrations. Human drives, agent supports.

The trick: **the blast radius is determined by the system, not the task.** The same SQL line can be `1×` blast (in a dev DB) or `100×` blast (in prod). Ask about the deploy surface, not just the code.

### 3. Does the agent have enough context to be calibrated?

> Is the answer here findable from the codebase, or does it require team history / business strategy / unwritten rules?

- **Findable in code** — agent has what it needs.
- **Requires unwritten context** — agent will hallucinate confidently. Human drives.

Examples of "requires unwritten context":
- "Why does the Tuesday job run at 3am instead of 2am?" (Probably a one-time decision based on a vendor's TZ)
- "Should we use SQS or Pub/Sub here?" (Depends on platform investments and team skills)
- "Is this customer behaviour expected?" (Depends on history with that customer)

---

## Three concrete examples

### Task A: Add a new GET endpoint that returns a paginated list of rooms.

- Verifiable? **Yes** — clear input/output, can write a test.
- Reversible? **Yes** — new endpoint, doesn't touch existing.
- Context sufficient? **Yes** — the codebase has other endpoints to pattern-match against.

→ **Agent autonomous.** Single agent, PR review at merge.

### Task B: Migrate the rooms table to add a `dynamic_pricing_enabled` column with a backfill default.

- Verifiable? **Yes** — schema diff, backfill row count, all rows have the column populated.
- Reversible? **No** — production data mutation, schema-bound.
- Context sufficient? **Mostly** — but the rollout strategy (online vs maintenance window) is a human call.

→ **Agent semi-autonomous.** Planner produces the migration script and rollback plan, generator implements, evaluator audits, human approves and runs in production.

### Task C: Decide whether to support multi-currency pricing.

- Verifiable? **No** — the answer depends on customer demand, payment-provider capabilities, and pricing strategy.
- Reversible? Doesn't apply yet.
- Context sufficient? **No** — requires sales conversations, finance input, product positioning.

→ **Human drives.** Agent can research patterns, summarize competitor approaches, draft tradeoff doc — but the decision is human.

---

## Common failure modes (and which question they map to)

| Failure | Root cause |
|---|---|
| "Agent built the wrong thing" | Q1: contract was fuzzy, agent guessed |
| "Agent broke production" | Q2: blast radius was bigger than assumed |
| "Agent confidently said wrong thing" | Q3: context was insufficient, agent didn't know what it didn't know |
| "Agent went off on a tangent" | No multi-agent pattern: scope drift mid-implementation |
| "Agent re-implemented existing logic" | No skill enforcing reuse audit |

If you find yourself debugging an agent failure, work backward through the tree — you'll find which question was answered wrong.

---

## The meta-rule

> **Default to agent autonomous. Reserve human drive for the calls that earn it.**

The instinct of most teams new to AI agents is to keep humans on every task and use the agent as autocomplete. That's the easy mistake — it doesn't capture the output multiple, and it makes the human a bottleneck.

The other instinct (less common, more dangerous) is to delegate everything to agents. That doesn't capture quality, and it's how production breaks.

The right answer is in the middle, and the tree above is how I locate it.
