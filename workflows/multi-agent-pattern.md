# The Multi-Agent Pattern: Planner → Generator → Evaluator

The single most useful workflow shape I've found for high-stakes agent work.

---

## The shape

```
            ┌────────────┐
   Task ──▶ │  Planner   │ ──▶ Plan (PRD-shaped, file list, test list)
            └────────────┘
                  │
                  ▼
            ┌────────────┐
            │ Generator  │ ──▶ Diff (code + tests)
            └────────────┘
                  │
                  ▼
            ┌────────────┐
            │ Evaluator  │ ──▶ Audit report (pass / fix / reject)
            └────────────┘
                  │
       ┌──────────┴──────────┐
       ▼                     ▼
    PASS → merge        FAIL → loop back to Generator
                        with the audit findings
```

Three agent roles. Each with its own system prompt, its own model choice, its own context window.

## What each role does

### Planner

**Goal:** Produce a written contract for the work before any code is touched.

**Input:** Task description + relevant codebase context.

**Output:**
- A scoped goal (one sentence)
- An out-of-scope list
- File-by-file change plan
- Test list (what proves it works)
- Risk list (what could go wrong, mitigations)

**Why a separate agent:** Planning is a different cognitive task than implementation. Letting the same agent plan and code is how you get implementations that drift from the spec mid-flight. Splitting forces the plan to be written down in a form another agent can verify against.

**Model choice:** Best reasoning model available. The plan compounds.

---

### Generator

**Goal:** Implement the plan exactly. Not "the plan plus what feels right" — exactly the plan.

**Input:** The plan from the Planner + access to the codebase.

**Output:** A diff — code changes, test additions, docs updates.

**Why a separate agent:** The Generator is graded against the plan, not against vibes. If something feels off mid-implementation, it raises that as a question — it doesn't quietly diverge. This matters because silent divergence is the #1 way agent code goes wrong.

**Model choice:** Capable code model. Doesn't need top-tier reasoning if the plan is good.

---

### Evaluator

**Goal:** Audit the diff against the plan. Produce a verdict.

**Input:** The plan + the diff.

**Output:** An audit report:
- Did the diff implement every item in the plan? (Coverage check.)
- Did the diff add anything not in the plan? (Scope check.)
- Are there standards violations? (Quality check.)
- Are tests present and passing?
- Verdict: **PASS** (merge) / **FIX** (specific items, loop back) / **REJECT** (re-plan).

**Why a separate agent:** The Generator can't audit its own work — confirmation bias is real even for agents. Fresh context, no investment in the work, graded against the spec.

**Model choice:** Same tier as Planner. The Evaluator is a quality gate.

---

## When to use this

This pattern earns its overhead on:
- Features that touch >3 files
- Anything that affects production data
- Anything customer-facing
- Anything where "I'll just fix it after if it's wrong" is too expensive

For one-line config changes, trivial bug fixes, doc updates — single agent is fine. Don't overbuild.

## When NOT to use this

- **Exploratory / research work.** When you don't know what you're looking for, planning prematurely closes the search. Use a single agent in exploration mode.
- **Highly ambiguous specs.** If the Planner can't produce a coherent plan, the issue is upstream — go talk to the human.
- **Time-critical incident response.** The latency of three agent loops is too long when something is on fire.

## How to actually run it

You can run all three roles on the same model (e.g., Claude in three separate Claude Code sessions or three subagent invocations) — what matters is the **role separation**, not the model separation.

Concretely, in Claude Code:
1. Start a session, give it the planner role + task. Output the plan to a file.
2. Start a fresh session, give it the generator role + the plan file + repo access. It produces the diff.
3. Start a third session, give it the evaluator role + the plan + the diff. It produces the audit.

The plan file and audit file are version-controlled artifacts — you can review the trail later.

## What this prevents

- **Silent scope creep.** The plan is the contract; the audit checks against it.
- **"Vibe completion."** The diff has to actually implement the plan, not "do something in the spirit of it."
- **Quality regression.** The Evaluator is a fresh pair of eyes that didn't write the code.

## What this costs

- More tokens (3 agent runs vs 1)
- More wall-clock time (sequential, not parallel)
- More artifacts to keep track of (plan + diff + audit)

For high-stakes work, the cost is worth it. For low-stakes work, it isn't. **Match the workflow to the blast radius.**
