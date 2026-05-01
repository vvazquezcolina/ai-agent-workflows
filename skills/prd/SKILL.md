---
name: prd
description: Generate a deployment-aware PRD before writing any code. No PRD, no code.
---

# PRD

Before an agent writes any non-trivial feature, this skill forces a written contract that captures what "done" means.

The unspoken rule: **no PRD, no code.** If you can't write down what you're building in 200 words, the agent will hallucinate the spec — and you'll spend more time fixing what it wrote than you saved.

## When to trigger

- New feature larger than 1 file
- Anything customer-facing
- Anything touching a database schema
- Anything that could affect billing, auth, or data integrity

## What the skill does

Generates a PRD with these sections:

1. **Goal.** One sentence. What user problem does this solve?
2. **Out of scope.** What this is NOT. (This section is more important than goal.)
3. **User flow.** Step-by-step, in plain English.
4. **Data model changes.** Tables/columns/indexes added or modified.
5. **API surface.** Routes added, payload shapes, error cases.
6. **Frontend surface.** Components added/modified, states, edge cases.
7. **Tests required.** Unit / integration / E2E coverage expectations.
8. **Observability.** What metrics/logs/traces are emitted.
9. **Release plan.** Feature flag? Staged rollout? Migration order?
10. **Failure modes.** What happens when X fails? Y times out? Z is malformed?

## What good looks like

- **Out-of-scope is non-empty.** If it says "n/a", you haven't thought about scope.
- **Failure modes covers at least 3 cases.** Not every case — but at least the obvious ones.
- **Release plan is specific.** "Ship it" is not a release plan; "feature-flag for 1 week, then ramp 10/50/100" is.
- **Sized small enough.** A PRD that takes more than 30 minutes to read is a roadmap, not a PRD.

## What to skip

- One-line config changes
- Pure refactors (no behaviour change)
- Bug fixes with a clear repro

For these, the test/repro IS the PRD.

## Anti-patterns this skill exists to prevent

- "I'll figure out edge cases as I go" — agents won't, they'll hallucinate them
- "We can wire up monitoring later" — later doesn't happen
- "This is small, no PRD needed" — and then it grows mid-implementation
- "The PRD is in the Figma" — agents can't read Figma; they need text

## Iteration

Once a PRD is approved, the agent treats it as a contract. Mid-implementation pivots require updating the PRD first. This is annoying. It also prevents the most common agent failure mode (silent scope creep).
