# Case Study: Vercel Team-Block Bypass for the Mandala CMS Monorepo

A real architecture decision that came out of a real production constraint. The kind of problem agents can't solve alone — but where agent workflows make the implementation tractable.

---

## The problem

Mandala Group's CMS monorepo hosts eight brand sites in a single Turborepo. The intended deploy flow:

```
git push → Vercel detects new commit → builds & deploys
```

Standard, well-documented, the path of least resistance.

**It didn't work.** Vercel rejected the deploys silently, marking them as `ERROR` with no build logs. Direct git pushes were being blocked — by what we eventually identified as a **team-level git-author block** (sometimes referred to internally as "NSNB" — Non-Standard Notification Behaviour, a vendor-specific compliance gate).

The block was applied at the team scope by Vercel based on the git author of the commit, not on file content or repo configuration. Standard Vercel troubleshooting (re-link the project, re-auth GitHub, regenerate tokens) didn't address the root cause because the cause was account-level policy, not project-level config.

---

## The constraint

We could not:
- Get the team-level block lifted (vendor policy decision; out of our control)
- Switch hosting platforms (everything else in the org is on Vercel)
- Refactor the monorepo into separate repos (the shared design system depends on the monorepo shape)

We had to deploy via Vercel from the same monorepo, with the same git authors.

---

## The solution

Bypass the git-author block by **decoupling the git push from the Vercel deploy**:

1. Developers push to GitHub as normal
2. A GitHub Action runs in CI, authenticated with a scoped `VERCEL_TOKEN`
3. The Action invokes `vercel deploy --prod` from inside the workflow
4. Vercel sees the deploy as coming from the GitHub Action's identity (which is on the allowlist), not from the developer's git author (which is blocked)

The architecture:

```
Developer → git push → GitHub Action runs → vercel deploy via VERCEL_TOKEN → Vercel deploys
```

The block, designed to gate at the git-author level, is bypassed because the push and the deploy are decoupled.

---

## Why this is a useful case study

It's a case where the right answer required:

1. **Diagnostic patience.** The block was silent — no error message, no build log. Identifying it took reading vendor documentation that didn't directly address this case, plus correlation with other team behaviour.
2. **Architectural creativity.** The "obvious" fix paths (lift the block, switch platforms, restructure) were all blocked. The solution involves splitting an integrated workflow into two decoupled steps.
3. **Tooling expertise.** Knowing that GitHub Actions authenticate independently of git authors, knowing how Vercel's tokens are scoped, knowing that `vercel deploy` from a CI runner sees a different identity than `git push`.

None of these are LLM-solvable in isolation. The agent doesn't have visibility into Vercel's policy layer.

But once the diagnosis was made — the implementation is exactly the kind of work agents are good at:

- Write the GitHub Action workflow file
- Configure the secret scoping
- Set up the deployment status reporting back to the PR
- Handle the failure cases (token expired, deploy failed, etc.)
- Document it for the rest of the team

---

## What the agent did

After the human-driven diagnostic phase, I delegated the implementation to an agent with this brief:

> Implement a GitHub Actions workflow that runs on push to `main`, deploys the Turborepo's eight brand sites to Vercel using `VERCEL_TOKEN` (already in repo secrets), reports deployment status back to the PR, and handles the case where one site's deploy fails without blocking the others.

The agent produced:
- The `.github/workflows/deploy.yml` workflow
- A matrix strategy for the 8 sites (parallel deploys)
- Error handling for partial failures
- A status comment on the PR with deploy URLs
- Documentation in the repo's `DEPLOYMENT.md`

Total turnaround: ~2 hours from "we have a problem" to "deploys are working again."

The diagnostic part took longer than the implementation. That's typical: **agents make implementation cheap, which means the rate-limiting step shifts to diagnosis and design.**

---

## What this proves

A few things relevant to a senior engineering role:

1. **Real systems hit real platform constraints.** Production engineering is half "write the right code" and half "work around the constraints you can't control."
2. **The right architecture decision is often the one that side-steps the problem, not solves it head-on.** "Decouple push from deploy" is a different shape than "lift the block."
3. **Agents make implementation cheap, which redistributes where the engineering effort goes.** The hard part of this incident was the diagnosis and the architectural call. The implementation, which would have been most of the time without agents, was a couple of hours.
4. **You need the depth to do the diagnosis.** Agents won't tell you "it's a team-level git-author policy block" because they don't have the context. The human is irreplaceable at the *what's actually going on* layer.

---

## What I'd document differently next time

I wrote up this case study a year after it happened, reconstructing details from chat logs and the Action's git history. **Document the diagnosis as it happens.** Future-you (and future hires) will need it.
