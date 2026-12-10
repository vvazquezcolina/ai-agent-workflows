# AI Agent Workflows

**My production setup for running AI agents as the primary code-execution layer.**

This repo documents the system I use to ship and operate production software with AI agents doing most of the writing, testing, refactoring and reviewing — and humans gating only where judgment, risk or accountability requires it.

It is the system I use daily to maintain a 40+ repository portfolio as a single engineer (Mandala Group's commerce stack across five Mexican cities and Madrid, plus side-project SaaS work). It's the substance behind the headline.

> **Why this exists.** "AI-assisted coding" usually means *autocomplete*. This is something different: a layered workflow where agents own end-to-end tasks, with explicit guardrails for the places they shouldn't.

---

## Index

### How I think about it
- [`HOW-I-WORK.md`](./HOW-I-WORK.md) — The philosophy: agents as primary execution layer, humans as judgment layer.

### How it's built
- [`skills/`](./skills/) — Reusable Claude Code skills I run on every project.
- [`workflows/`](./workflows/) — Multi-agent patterns, guardrails, and the human-vs-agent decision tree.
- [`standards/`](./standards/) — Code quality, testing, observability, release safety — what stays high while output goes up.

### What it produced
- [`case-studies/`](./case-studies/) — Real systems I built and operate, with the agent workflow that produced them.

---

## What's in here

| Folder | What | Why it matters |
|---|---|---|
| `skills/` | Sanitized Claude Code skill definitions: `simplify`, `prd`, `claude-api`, etc. | Agents have a written contract for what good looks like — no ambient guesswork. |
| `workflows/` | Multi-agent patterns (planner → generator → evaluator), guardrails, decision trees | The shape of *how* tasks get executed, not just which model writes them. |
| `standards/` | Code quality, testing, observability, release safety | Output multiplies; quality has to multiply with it. |
| `case-studies/` | NSNB Vercel bypass, the 40-repos-one-engineer math, WhatsApp agent architecture, role-scoped MCP server, Instagram feed build-vs-buy, bandwidth cost diagnosis | Concrete evidence the workflow ships production software. |

---

## Quick claims (with receipts)

- **40+ repositories** maintained as a single engineer at Mandala Group
- **Output multiple of 3–5×** vs. the single-operator-without-agents baseline at the same headcount
- **+92 % annual online-sales lift** from a platform rebuild executed under this workflow
- **Eight brand sites** in a Turborepo monorepo, deployed via GitHub Actions (with a [Vercel team-block bypass](./case-studies/mandala-monorepo-nsnb-bypass.md) we engineered around)
- **Production AI WhatsApp agent + CRM** running across all venues, dual-mode (auto / draft), [architecture documented here](./case-studies/whatsapp-agent-architecture.md)
- **Role-scoped MCP server** over four production business systems: 21 read-only tools at launch, used from Claude, ChatGPT and an internal agent that acts on behalf of the person asking ([case study](./case-studies/role-scoped-mcp-server.md))
- **Instagram feeds on 12 brand sites** (24 accounts) for **$0 in licenses**, against US$140–720/year quoted for widgets ([case study](./case-studies/instagram-feed-build-vs-buy.md))
- **Two bandwidth spikes, opposite diagnoses** (crawlers vs. paid campaign traffic) on a ~50-project Vercel team ([case study](./case-studies/bandwidth-spikes-two-diagnoses.md))

---

## Status

This repo is a **living document of an opinionated setup, not a framework**. It changes as my workflow does. Everything here is content I run on real production code today.

If you're a recruiter or engineering leader landing here from my CV: the most useful 5-minute read is probably [`HOW-I-WORK.md`](./HOW-I-WORK.md) followed by a single case study like [`case-studies/40-repos-one-engineer.md`](./case-studies/40-repos-one-engineer.md), or, for production AI integration, [`case-studies/role-scoped-mcp-server.md`](./case-studies/role-scoped-mcp-server.md).

---

## License

MIT — take what's useful. Attribution appreciated; not required.

— Victor Vazquez · [vvazquezcolina@gmail.com](mailto:vvazquezcolina@gmail.com) · [linkedin.com/in/vvazquezcolina](https://www.linkedin.com/in/vvazquezcolina/)
