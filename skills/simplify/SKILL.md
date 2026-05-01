---
name: simplify
description: Audit changed code for reuse, quality, efficiency. Fix issues found before merge.
---

# Simplify

After an agent (or human) writes a non-trivial change, run this skill to audit the diff before merge.

## When to trigger

- After any multi-file feature implementation
- After a refactor that touches >50 lines
- Before opening a PR for review
- When the user says "review this" or "is this clean?"

## What the skill does

1. **Read the full diff.** Not just the touched files — the diff in context.
2. **Look for reuse opportunities.**
   - Did the agent re-implement something that exists in the codebase?
   - Is there a shared utility that fits this case?
   - Is the new code introducing a third copy of a pattern that already exists twice elsewhere?
3. **Look for over-engineering.**
   - Abstractions with one caller (collapse them)
   - Defensive code for impossible inputs (delete it)
   - Fallbacks for cases the type system already excludes (delete it)
   - Comments that restate the code (delete them)
4. **Look for dead code.**
   - Functions added but never called
   - Variables introduced but never read
   - Imports that aren't used
   - Conditional branches that can never execute
5. **Look for missing tests.**
   - Did this change introduce behaviour that has no test?
   - Are edge cases covered?
6. **Apply the fixes** in a follow-up commit, separate from the original change.

## What good looks like

After running this skill on a diff:
- Net lines should usually go **down** or stay roughly flat — not up
- No abstraction with fewer than 2 real callers
- No defensive code for inputs the type system excludes
- Every new behaviour has a test
- Reviewers can describe what changed in a sentence

## What to skip

- **Don't** rewrite working code for style preferences. Only fix actual issues.
- **Don't** introduce abstractions to "make it cleaner" — that's how over-engineering ships.
- **Don't** delete code you can't prove is unused. If unsure, leave it.
- **Don't** rename things just because you'd have named them differently.

## Output format

```
SIMPLIFY AUDIT — <file count> files, <line count> diff

Findings:
1. <issue> — <file:line> — <suggested fix>
2. ...

Verdict: <SHIP | FIX-FIRST | NEEDS-DISCUSSION>
```

If verdict is `SHIP`, no changes needed. If `FIX-FIRST`, apply the fixes in a separate commit. If `NEEDS-DISCUSSION`, surface to the human.
