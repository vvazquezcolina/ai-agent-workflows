# Standard: Code Quality

The rules. These apply equally to human-written and agent-written code.

---

## 1. Atomic commits

One logical change per commit. The commit message describes the *why*, not the *what* — the diff already shows the *what*.

**Good:** `Fix off-by-one in pagination cursor; was returning N+1 results when limit was a multiple of page size`

**Bad:** `bug fixes and refactor`

If you find yourself writing "and" in a commit message, it's two commits.

---

## 2. No dead code

- Functions added but never called → delete
- Variables introduced but never read → delete
- Imports that aren't used → delete
- Conditional branches that can never execute → delete
- Files that aren't referenced from any entrypoint → delete (after grep confirms)

If unsure, leave it — but flag it for the next sweep. **"Just in case" is not a reason to keep code.**

---

## 3. No premature abstraction

- One caller? Inline it.
- Two callers? Probably inline it.
- Three callers? Maybe extract — but only if the duplication will keep growing.

The bar for extracting: there is a clear, named concept that lives in 3+ places and is likely to live in more. Otherwise, three slightly-different copies are better than one over-flexible abstraction.

---

## 4. Comments are for *why*, never *what*

If a comment restates the code below it, delete the comment. The code is already there.

Comments that earn their keep:
- A non-obvious constraint (`// must be < 4096 because vendor X truncates`)
- A subtle invariant (`// caller guarantees this is sorted`)
- A workaround for a specific bug (`// upstream bug #1234, remove when fixed`)
- Behaviour that would surprise a reader

Comments that don't:
- `// increment counter` above `counter++`
- `// loop through users`
- `// check if valid`
- Anything that paraphrases the function name

---

## 5. No defensive code for impossible inputs

If the type system says `value: User`, don't `if (!value) return null`. The type system already handled that case.

Validate at **boundaries** (HTTP input, third-party API output, file I/O, user input). Trust internal calls.

Defensive code for impossible cases isn't safety — it's **noise that obscures the real edge cases**.

---

## 6. No half-finished implementations in `main`

If you can't finish it this session, leave the branch un-merged. Half-finished features hiding in `main` behind broken-but-untested code paths are worse than no feature.

Specifically:
- No `// TODO: actually implement this` checked into `main`
- No `throw new Error("not implemented yet")` in production code paths
- No "I'll wire up the test next week"

Either finish it, or don't merge it.

---

## 7. Naming

- Names should describe **what something is**, not **how it's used today**
- A function called `getUserById` is more durable than `getUserForLoginPage`
- A variable called `user` is fine; `userVar` is not
- A class called `OrderProcessor` is fine; `OrderProcessorImpl` is not

---

## 8. Function size

- A function that doesn't fit on one screen is too long
- A function that needs internal section comments (`// step 1: validate`) wants to be split
- A function with >5 parameters wants to take an object

---

## 9. No backwards-compat shims unless someone is depending on the old shape

If you can update the callers, update the callers. Leaving a deprecated wrapper "for safety" guarantees no one ever removes it.

The exception: public APIs with external consumers. For those, deprecation cycles are mandatory.

---

## What good looks like (PR checklist)

A reviewer should be able to answer YES to all of these before merging:

- [ ] Each commit is one logical change
- [ ] No commented-out code (`// const old = ...`)
- [ ] No `console.log` / debug prints left in
- [ ] No dead imports / unused variables
- [ ] No comments restating the code
- [ ] No new abstractions with fewer than 2 callers
- [ ] Diff size matches the task size (no scope creep)
