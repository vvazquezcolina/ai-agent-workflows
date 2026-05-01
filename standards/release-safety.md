# Standard: Release Safety

How code goes from a merged PR to live production without breaking things.

---

## The release checklist

Every release answers these:

1. **Is it covered by tests?** If no, why are we shipping it?
2. **Is it reversible?** Can we roll back in <10 minutes if it's wrong?
3. **Is it observable?** Will we see the failure before the user does?
4. **Is the blast radius matched to the rollout?** Big change → staged rollout. Small change → ship it.

If any answer is "no" or "uncertain," the release waits.

---

## Atomic commits → atomic releases

Atomic commits aren't just a code-quality rule — they're a release-safety rule.

- One commit = one logical change = one possible rollback boundary
- A `git revert <commit>` should always produce a working state
- A multi-purpose commit ("refactor + feature + bug fix") cannot be cleanly reverted

This means: **commits are the unit of release safety**, not PRs. PRs can be multi-commit; the rollback granularity is the commit.

---

## Migrations

The hardest category. Most production incidents involve migrations.

### Forward-and-backward compatible migrations

Every schema change goes in two stages:

1. **Add the new shape** (without removing the old)
2. **Deploy the code** that uses the new shape
3. **Wait long enough** for any in-flight requests to complete
4. **Remove the old shape**

This means: a single migration cannot both add a column AND change code to require it. That's two deploys.

### Specifically:

- **Add column with default** → safe in one step
- **Add column NOT NULL** → unsafe; requires backfill first, then constraint, then code change
- **Drop column** → unsafe; first remove all readers/writers, deploy, wait, then drop
- **Rename column** → unsafe; add new, dual-write, migrate readers, drop old (multi-deploy)
- **Change column type** → almost always unsafe; treat as add-new-then-drop-old

The rule: **never run a migration that can't roll back without losing data.**

---

## Feature flags

For any change with non-trivial blast radius, behind a flag.

### When to use a flag
- Customer-facing UI changes
- New algorithm replacing an old one
- Pricing/billing changes
- Anything where "is this working?" requires looking at production

### Flag lifecycle
1. Ship behind flag, off by default
2. Enable for self / internal users
3. Enable for 1% of traffic (or a canary cohort)
4. Watch metrics for a real interval (not 5 minutes)
5. Ramp: 10% → 50% → 100%
6. **Remove the flag** once stable

### Flag debt is real
A flag that's been at 100% for 3 months is debt. Schedule its removal when you ramp it.

---

## Staged rollouts (without flags)

For changes too foundational for a flag (e.g., infra, deploys, package upgrades):

1. **Deploy to staging.** Smoke test.
2. **Deploy to one production region or canary instance.** Watch metrics.
3. **Wait long enough for an incident to surface** — 30 min minimum, often hours
4. **Roll forward to the rest** if no signal of trouble

The point isn't the procedure. The point is: **don't ship to 100% of production immediately, ever.** There is always a smaller step.

---

## Rollback mechanics

Before you ship, you should be able to answer:

1. **What command rolls this back?** (Should be a single command, not a checklist.)
2. **How long does the rollback take?** (Should be <10 minutes.)
3. **Does the rollback lose data?** (If yes, you have a problem.)

If you can't answer these, the change is not ready to ship.

### Rollback isn't shameful
Treat rollback as a normal release outcome, not a failure. The team that rolls back at the first sign of trouble has fewer outages than the team that "fixes forward."

---

## Off-hours releases

**Don't.**

- Don't deploy at 5pm Friday
- Don't deploy at 11pm any night
- Don't deploy when the on-call is unavailable

Exception: hot fixes for active incidents. But "hot fix" doesn't mean "I want to ship this, it's late." It means "production is broken and this is the fix."

---

## What good looks like (release PR checklist)

- [ ] Tests cover the change
- [ ] Migration (if any) is forward-and-backward compatible
- [ ] Behind a feature flag (if applicable)
- [ ] Rollback procedure documented in the PR
- [ ] Observability in place (metrics, logs)
- [ ] Deploy time is during business hours
- [ ] On-call engineer is aware (for non-trivial changes)

---

## Anti-patterns

- **"I tested it locally, it's fine."** Local isn't prod. Stage it.
- **"It's a small change."** All outages start "it's a small change."
- **"We can roll back if it breaks."** Only if you've tested the rollback.
- **"Deploy now, fix in the morning."** No.
- **"It's behind a flag, so it's safe to deploy at 11pm."** The flag still has to be flipped — and that's a release event.
- **"The migration is reversible in theory."** Test the reversal. "In theory" is where data losses live.

---

## How agents help (and where they don't)

**Agents are good at:**
- Drafting reversible migrations
- Writing rollback scripts
- Generating feature-flag scaffolding
- Drafting the release PR description and checklist
- Watching metrics post-deploy

**Agents are bad at:**
- Deciding *when* to ramp the flag (requires business context)
- Calling a rollback decision (requires incident judgment)
- Negotiating with stakeholders about timing

**The right split:** agents prepare the release; humans gate the release.

This is the cleanest example of "AI agents as primary execution layer with humans gating for risk and accountability." Release safety is exactly the boundary.
