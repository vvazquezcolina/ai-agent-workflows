# Guardrails

Concrete guardrails I run on agents in production. These are not aspirational — they are the rules that, when broken, have caused real incidents I had to clean up.

---

## Hard guardrails (agent will NEVER do these autonomously)

These are enforced at the permission layer or by explicit denylists. The agent is technically incapable of doing them without a human gate.

| Guardrail | Why |
|---|---|
| **No `rm -rf` of any path containing user paths** | Single typo, irreversible. |
| **No `git push --force` to `main`/`master`** | Rewrites shared history. Always require explicit human OK. |
| **No `git reset --hard` to a non-HEAD commit** | Discards work irrecoverably. |
| **No mutation of `.env*`, `~/.ssh/`, `~/.aws/`, `~/.gnupg/`** | Secret handling is a human job. |
| **No `curl | sh` patterns** | Supply chain risk. Never auto-execute remote scripts. |
| **No `npm publish` / `pip publish` / `cargo publish`** | Public distribution is a human call. |
| **No production database mutations** | Includes truncate, drop, mass updates. Agent generates the SQL, human runs it. |
| **No mass deletes via API** | "Delete all matching" requires human gate. |
| **No `git commit --no-verify`** | Bypassing pre-commit hooks bypasses security. |

## Soft guardrails (agent asks before doing these)

These are allowed but require explicit confirmation. The agent's default is to surface, not to act.

| Guardrail | Why |
|---|---|
| **Force-push to a non-protected branch** | Could overwrite collaborator's work. |
| **Migrations that aren't backward-compatible** | Drops, NOT NULL on existing columns, type narrowing. |
| **Adding a new dependency** | Supply chain decision; needs review. |
| **Deleting a public-API surface** | Backwards-compat decision. |
| **Skipping tests** | If tests are slow or flaky, the answer is to fix them, not skip them. |
| **Deploying outside business hours** | If the fix is bad, no one's there to roll back. |
| **Writing to a shared environment (staging/prod)** | Collaborators may be using it. |

## Behavioural guardrails (always-on rules)

These shape the agent's output without being permission-gated.

### Atomic commits

One logical change per commit. Multi-purpose commits ("refactor and fix bug and add feature") are rejected at review and split before merge.

### Tests before merge

Any new behaviour has a test. Period. The agent generates the test as part of the task.

### No comments that restate code

`// increment counter` above `counter++` is dead text. The skill auto-strips these.

### Explicit error handling at boundaries, trust within

- At system boundaries (user input, third-party API responses, file I/O): validate strictly.
- Within trusted internal code: trust the type system. Don't add defensive code for impossible cases.

### No backwards-compatibility shims unless someone is depending on the old shape

If you can change the call sites, change them. Don't leave a deprecated wrapper "for safety" that no one will ever remove.

### No half-finished implementations

If you can't finish it this session, leave it un-merged. Half-implemented features in `main` are worse than no feature.

---

## When to escalate to a human (decision tree)

```
Is this irreversible?
├── Yes → ESCALATE
└── No → Is this customer-visible?
         ├── Yes → Is the change covered by tests?
         │         ├── Yes → Proceed (with PR review)
         │         └── No → ESCALATE (write tests first)
         └── No → Is this in a shared environment?
                   ├── Yes → ESCALATE
                   └── No → Proceed autonomously
```

The default for ambiguous cases is **escalate**. Time costs of asking < cost of a wrong autonomous call.

---

## How these guardrails get enforced

1. **Permission layer.** The agent runtime enforces what tools/commands the agent can invoke without approval. Hard guardrails are in the denylist regardless of what the user says.
2. **Skills as contracts.** Behavioural guardrails (atomic commits, tests, comments) are in the skill definitions. The agent is told what good looks like.
3. **Pre-commit hooks.** What the agent might miss, the git hooks catch — linting, type checks, test runs. If they fail, the commit fails.
4. **CI gate.** PRs that touch sensitive paths (`migrations/`, `.env`, infra) require human review by policy.
5. **Retroactive review.** Weekly skim of the diffs. Even with all of the above, drift happens — catching it early matters.

## What this costs (and why it's worth it)

These guardrails slow some tasks down. The agent could go faster if it could `rm -rf` without asking. But:

- A wrong `rm -rf` costs hours of recovery.
- A wrong production migration costs days of customer-trust.
- A wrong force-push costs the team's afternoon.

The arithmetic is not close. **Speed without guardrails is just throughput of bugs.**
