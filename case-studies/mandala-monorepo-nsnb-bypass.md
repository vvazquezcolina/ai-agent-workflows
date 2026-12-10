# Case Study: Vercel Team-Block Bypass for the Mandala CMS Monorepo

A real architecture decision that came out of a real production constraint. The kind of problem agents can't solve alone — but where agent workflows make the implementation tractable.

---

## The problem

Mandala Group's CMS monorepo hosted eight brand sites in a single Turborepo. The intended deploy flow:

```
git push → Vercel detects new commit → builds & deploys
```

Standard, well-documented, the path of least resistance.

**It didn't work.** Vercel rejected the deploys silently, marking them as `ERROR` with no build logs. Direct git pushes were being blocked — by what we eventually identified as a **team-level git-author block** (we call it "NSNB" internally). The deployment dies in the queue before a build machine is assigned. Its only tell in the API is a `seatBlock` field on the deployment object, with `blockCode: "TEAM_ACCESS_REQUIRED"`.

The block is a team-wide security setting with three values: `block`, `manual-approval` and `auto-approval`. It checks the git author of the commit, not file content or repo configuration, and there is no per-project override. Standard Vercel troubleshooting (re-link the project, re-auth GitHub, regenerate tokens) didn't address the root cause because the cause was team-level policy, not project-level config.

---

## The constraint

The obvious fixes all had a cost we didn't want to pay:
- **Flip the team setting to `auto-approval`.** It is free and instant, but it applies to the whole team. Unblocking eight brand sites would have changed the deploy policy for all 47 projects in the team, including revenue-critical ones.
- **Add every commit author to the Vercel team.** That is $20 per seat for 4–5 people, a recurring cost for a deploy problem. Marketing's commits through the CMS editor were also tripping the block.
- Switch hosting platforms (everything else in the org is on Vercel)
- Refactor the monorepo into separate repos (the shared design system depends on the monorepo shape)

We had to deploy via Vercel from the same monorepo, with the same git authors, without touching the rest of the team's projects.

---

## The solution

Bypass the git-author block by **decoupling the git push from the Vercel deploy**:

1. Developers push to GitHub as normal
2. A GitHub Action runs in CI, authenticated with a scoped `VERCEL_TOKEN`
3. The Action invokes `vercel deploy --prod` from inside the workflow
4. Vercel sees the deploy as coming from the GitHub Action's identity (which is on the allowlist), not from the developer's git author (which is blocked)

The architecture:

```mermaid
flowchart LR
    DEV["Commit author<br/>(developer or CMS editor)"] -- "git push" --> GH["GitHub repo"]
    GH -. "native git integration<br/>(switched off)" .-> X["Vercel queue:<br/>ERROR, no build logs<br/>TEAM_ACCESS_REQUIRED"]
    GH -- "push to main or a branch" --> GA["GitHub Actions<br/>matrix: 8 brand sites"]
    GA -- "vercel pull / build / deploy<br/>with a scoped VERCEL_TOKEN" --> V["Vercel deploys<br/>preview or production"]
```

Once the workflow was live, Vercel's native git integration was switched off on all eight projects. Before that, every commit produced a phantom `ERROR` deployment next to the real one.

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

## Where the human was the critical path

The session log from that day shows the split clearly. Twice, the agent's first answer was wrong, and both times the correction came from operational context, not from code:

1. **Diagnosis.** The agent's first read was that "Vercel deploys regardless of git author." I pushed back: in my experience, Vercel requires the commit author to be on the team. That was the root cause.
2. **The fix.** The agent then proposed flipping the team-wide setting to `auto-approval`. I asked whether that applied to every repo in the team, not just this one. It did: all 47 projects.

Both corrections went into the agent's persistent memory as a standing rule: when I push back on a diagnosis, re-verify against primary sources (docs, API, config) instead of defending the first answer.

---

## What this proves

A few things relevant to a senior engineering role:

1. **Real systems hit real platform constraints.** Production engineering is half "write the right code" and half "work around the constraints you can't control."
2. **The right architecture decision is often the one that side-steps the problem, not solves it head-on.** "Decouple push from deploy" is a different shape than "lift the block."
3. **Agents make implementation cheap, which redistributes where the engineering effort goes.** The hard part of this incident was the diagnosis and the architectural call. The implementation, which would have been most of the time without agents, was a couple of hours.
4. **You need the depth to do the diagnosis.** Agents won't tell you "it's a team-level git-author policy block" because they don't have the context. The human is irreplaceable at the *what's actually going on* layer.

---

## Update: the pattern outlived the monorepo

By mid-2026 the brands had moved out of the monorepo into their own repositories, and the deploy path went with them. In October 2026, seven new brand sites were set up the same way from day one: each got a Vercel project with the git integration disabled and a GitHub Actions deploy workflow with its own token. What started as a workaround became the default.

---

## What I'd document differently next time

I wrote up this case study a year after it happened, reconstructing details from chat logs and the Action's git history. **Document the diagnosis as it happens.** Future-you (and future hires) will need it.
