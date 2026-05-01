# Standard: Testing

Tests are the verification surface that makes agent autonomy possible. Without tests, every agent change requires manual verification — which kills the throughput multiple.

---

## The non-negotiable rule

**New behaviour requires a test.** Period.

If an agent introduces new behaviour without a test, the PR is rejected. The agent generates the test as part of the task. Tests aren't "later work."

---

## What to test (and what not to)

### Test these
- **Public API surfaces.** Anything called from outside the module.
- **Error paths.** Especially the ones that look impossible — those are where prod breaks.
- **Boundary conditions.** Empty arrays, max-length strings, off-by-one cursors, null vs undefined.
- **Bugs you've fixed.** Every fix gets a regression test. No exceptions.
- **Anything you'd be embarrassed to ship broken.**

### Don't waste time testing
- **Trivial getters/setters.** If `user.name` returns `this.name`, no test needed.
- **Framework code.** Don't test that React renders. Test your component's behaviour.
- **Configuration.** If `port = 3000`, no test needed.
- **Code you don't own.** Test the boundary, not the third-party library.

---

## Tests > coverage

Coverage targets (`80% line coverage`) optimize for the wrong thing. They reward shallow tests that touch every line, and don't reward deep tests that exercise real edge cases.

A better metric:
- **Boundary coverage** — every external API surface has a test for valid input, invalid input, and error response.
- **Failure coverage** — every error path has a test that exercises it.

A 60% line-coverage suite that exercises every error path beats a 95% suite that just tests happy paths.

---

## Test types and when to use each

### Unit tests
- **Use for:** pure functions, business logic, data transformations
- **Should be:** fast (<100ms each), no I/O, no time, no random
- **Run on:** every commit

### Integration tests
- **Use for:** code that crosses a boundary (DB, HTTP, message queue)
- **Should be:** seeded with known data, isolated per test, idempotent
- **Run on:** every PR

### E2E tests
- **Use for:** critical user journeys (signup, checkout, the 3 things that must never break)
- **Should be:** few in number (5-15 total), high-signal, debuggable
- **Run on:** before deploy to production

**Don't write E2E tests for everything.** The maintenance cost is brutal. Reserve E2E for "if this breaks, customers leave."

---

## Tests for agent-written code

When an agent writes a feature, the test it generates **must**:

1. Cover the happy path
2. Cover at least one error path
3. Cover at least one boundary case
4. Be readable by a human (no "magic" setup)

If the test the agent generated doesn't meet these, regenerate it before merge. Don't merge undertested agent code.

---

## Mocking

### Mock external services
- HTTP clients (use a recorded fixture or `msw`)
- Third-party APIs (you don't control their availability)
- Time (use a clock abstraction, not `new Date()`)
- Randomness (seed it, or inject the seed)

### Don't mock the database in integration tests
- Mocked DB tests pass in CI and fail in prod
- Use a real ephemeral DB (testcontainers, sqlite-in-memory for simple cases)
- The marginal cost of a real DB is low; the value of catching real bugs is high

This rule is from a real incident: mocked DB tests passed; the migration failed in prod because the mock didn't reflect the real schema constraint.

---

## What good looks like (test PR checklist)

- [ ] Every new public function has a test
- [ ] Every error path has a test
- [ ] Every boundary case (empty, single, many, max) has a test
- [ ] Tests run in <30s total in CI
- [ ] Tests are deterministic (no flakes from time / random / order-dependence)
- [ ] Tests don't mock the DB in integration cases

---

## Anti-patterns

- **Tests that just pass.** A test that doesn't fail when the code is broken is not a test.
- **Tests with broad assertions.** `expect(result).toBeTruthy()` doesn't catch most bugs. Be specific.
- **Tests with internal-state assertions.** Test behaviour, not implementation. Otherwise refactors break tests.
- **Slow test suites.** A suite that takes 30 minutes is a suite that doesn't run on every commit. Speed matters.
- **Tests skipped because flaky.** Either fix the flake or delete the test. Skipped tests rot.
