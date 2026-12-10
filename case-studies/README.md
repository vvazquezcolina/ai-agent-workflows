# Case Studies

Real systems built and operated under the workflow in this repo. These are the receipts.

---

## What's here

| Case study | What it covers |
|---|---|
| [40 repos, one engineer](./40-repos-one-engineer.md) | The math: how the workflow translates to a real maintenance load across 40+ repositories. |
| [Mandala monorepo NSNB bypass](./mandala-monorepo-nsnb-bypass.md) | Architectural workaround for a vendor-imposed deploy block. The kind of problem agents can't solve alone — but where agent implementation makes the workaround tractable. |
| [WhatsApp Agent + CRM architecture](./whatsapp-agent-architecture.md) | Production AI agent with dual-mode (auto / draft) safety. What humans drove, what agents implemented, where the boundary sits. |
| [Role-scoped MCP server](./role-scoped-mcp-server.md) | One MCP server over four production business systems, used from Claude, ChatGPT and an internal WhatsApp agent. Per-role scope and field redaction enforced in code, never in the prompt; on-behalf-of auth for agents; a live smoke test as the release gate. |
| [Instagram feeds, build vs. buy](./instagram-feed-build-vs-buy.md) | Latest posts on 12 brand sites (24 accounts) for $0 in licenses vs. US$140–720/year quoted. Least-privilege tokens, runtime fetch with edge cache, zero image bytes through the host. |
| [Two bandwidth spikes, two diagnoses](./bandwidth-spikes-two-diagnoses.md) | Same symptom on the bill, opposite causes: crawlers in May, paid campaign traffic in August. The evidence that told them apart and the fixes that fit each. |

---

## Why case studies (and not screenshots)

Screenshots prove a thing exists. Case studies prove a person *operates* the thing.

The case studies in this folder document:
- The constraint we hit
- The decision we made
- What was the architectural call (human)
- What was the implementation work (agent)
- What we'd do differently next time

That's the reasoning trail an engineering hire is actually evaluated on. Anyone can ship a screenshot.
