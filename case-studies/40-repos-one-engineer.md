# Case Study: 40+ Repositories, One Engineer

How the workflow in this repo translates to a real maintenance load.

---

## The setup

I am the sole engineer on Mandala Group's commerce stack. The portfolio looks like this:

- **8 brand sites** (Mandala Beach, Bonbonniere Tulum, Bonbonniere Marbella, La Vaquita, Hotel Melanie, Mandala Nightclub, others) on Next.js + Tailwind, in a Turborepo monorepo
- **15+ legacy static sites** (migrated from WordPress to HTML/Vercel) for venues that don't justify a full Next.js footprint
- **MandalaTickets bot + CRM** in production: TypeScript + Express + React/Vite dashboard, Go WhatsApp bridge, SQLite stores, Grok + Claude inference
- **MandalaTickets API** (Node.js + Express + MySQL) — the source-of-truth for ticketing
- **Reporting pipelines** (Vercel cron + Google Sheets API + TypeScript)
- **Internal tools**: per-venue dashboards, reservation checker, blog generator, weekly reports
- **Infrastructure repos**: shared web kit, brand guidelines as Claude skills, deployment configs

Across two GitHub orgs (`MandalaGroup`, `vvazquezcolina`) and ~85 repositories total when you count clients and side work.

I am one person.

---

## What the load looks like in a typical week

- **2–4 brand-site updates** (event listings, copy changes, new venues, seasonal landing pages)
- **1–2 bug fixes** in the bot or CRM (LID mapping issues, draft-mode edge cases, message ordering)
- **1 new feature** somewhere in the stack (new report, new endpoint, new dashboard tile)
- **Multiple deploys** across the monorepo and standalone sites
- **CRM operational work** (reviewing draft replies, updating bot training, tweaking the model behavior)
- **Plus**: marketing operations work (SEO, ads, analytics) which is my actual job title

The engineering load alone, without an agent workflow, would be ~1.5 FTE. With agents, it fits inside the engineering portion of one role.

---

## What the workflow does for each load type

### Brand-site updates
- **Pattern:** new event listing or seasonal copy change
- **Agent role:** read the existing pattern, modify the relevant page, regenerate translations, commit, deploy
- **Human role:** review the diff (typically a few minutes), approve
- **Multiplier:** ~5×. What was a 30-min task is a 5-min review.

### Bot / CRM bug fixes
- **Pattern:** failing message, edge case in the LID-to-phone-number map
- **Agent role:** read the production logs, find the failing path, propose the fix with a test, apply
- **Human role:** verify the fix in staging-equivalent (a separate WhatsApp number), approve to prod
- **Multiplier:** ~3×. Investigation is faster; the fix-and-test loop is faster.

### New endpoints / features
- **Pattern:** new dashboard tile, new report, new API integration
- **Agent role:** PRD generation → planner → generator → evaluator (multi-agent pattern)
- **Human role:** approve the PRD; approve the diff; approve the deploy
- **Multiplier:** ~3×. Planning is faster; implementation is much faster; review is similar.

### Migrations / refactors
- **Pattern:** dependency upgrade, framework version bump, codebase-wide rename
- **Agent role:** identify all call sites, generate the codemod, run on the whole repo, run tests, fix what's broken
- **Human role:** review the diff (this can be slow for large diffs), approve
- **Multiplier:** ~10×. This is where agents shine — boring, mechanical, error-prone for humans.

### Operations / on-call
- **Pattern:** site is down, bot stopped responding, deploy failed
- **Agent role:** read the logs, identify the cause, propose a fix
- **Human role:** decide whether to roll forward or roll back, drive the response
- **Multiplier:** ~2×. The agent helps, but the latency of incident response means humans drive.

---

## What this is NOT

- **Not zero-touch.** I review every diff. I sign off every deploy. I drive every incident.
- **Not 10×.** The honest multiplier is 3–5× across the load mix. Some categories get 10×; others get 1.5×.
- **Not without errors.** Agents make mistakes. The reason this works is the *cost of catching the mistakes is low* (atomic commits, tests, observability).
- **Not without quality cost.** Quality is up, not down — but only because the standards in this repo are enforced at every gate. Without those, more code = more bugs.

---

## What I would NOT have shipped without this workflow

These are real systems that exist because of the throughput multiple:

- The blog generator (442 SSG pages, 4 languages) — would not have been worth a manual build
- The weekly reporting pipeline — would have stayed a half-day manual task
- Per-venue sales dashboards — would not have been built (low ROI for the time)
- The brand-site monorepo migration — would have stayed as 8 separate repos
- The cross-org GitHub Projects sync — would have been a Notion board

Each of these creates business value. None of them existed before the workflow made them affordable.

---

## What I'd do differently

If I were starting this workflow over:

1. **Invest in observability earlier.** I added it incrementally; should have been Day 1.
2. **Write the standards before scaling output.** I wrote them retroactively after I noticed quality drift. They should have been Day 1.
3. **Standardize the multi-agent pattern earlier.** I used single-agent flows for too long; the planner→generator→evaluator pattern would have caught more drift.
4. **Document the case studies as I went.** This document is reconstructed; some context is lost.

---

## What this proves for a Senior AI Engineer role

If you're hiring for "use AI agents to execute development at dramatically higher speed and scale — while keeping quality, reliability, and accountability high":

This is the proof. Not a demo, not a hackathon project — a portfolio of production systems built and operated under this workflow over real time.

The skills in this repo are the contracts.
The workflows are the patterns.
The standards are the floor.
The case studies are the receipts.
