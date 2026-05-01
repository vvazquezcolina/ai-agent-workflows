# Case Study: Mandala WhatsApp Agent + CRM

The architecture of a production AI agent built and operated under this workflow. **Public version — proprietary specifics redacted.**

---

## What it is

A WhatsApp customer-service AI agent for Mandala Group, handling first-touch inquiries across all venues in five Mexican cities and Madrid. Live in production since mid-2024.

- **Inbound rate:** ~hundreds of messages/day across all numbers
- **Coverage:** all venue brands (Mandala, Mandala Beach, La Vaquita, Bonbonniere, Tehmplo Tulum, etc.)
- **Languages:** Spanish (primary), English, French
- **Modes:** auto-reply (fully automated) or draft-for-review (human approves before send)

It is the **primary first-touch channel** for the entire group. When it goes down, customer service goes down.

---

## The architecture

```
WhatsApp Cloud / Personal Numbers
            │
            │  (messages in/out)
            ▼
   ┌────────────────────┐
   │  Go WhatsApp Bridge │  (port 8080, SQLite for message store + LID map)
   │  (whatsapp-mcp)     │
   └─────────┬──────────┘
             │  HTTP
             ▼
   ┌────────────────────┐         ┌──────────────────────┐
   │  Bot Engine        │ ◀────▶  │  Inference Layer     │
   │  (TypeScript +     │         │  Grok (x.ai)         │
   │   Express, ts-node)│         │  Claude (fallback)   │
   └─────────┬──────────┘         └──────────────────────┘
             │
             │  (writes to)
             ▼
   ┌────────────────────┐
   │  CRM Database      │  (SQLite — drafts, contacts, messages, mode toggle)
   │  (crm.db)          │
   └─────────┬──────────┘
             │
             │  HTTP API (port 3001)
             ▼
   ┌────────────────────┐
   │  CRM Dashboard     │  (React + Vite, port 5173, proxy to 3001)
   │  - Draft review    │
   │  - Contact mgmt    │
   │  - Mode toggle     │
   │  - Bot status      │
   └────────────────────┘
```

Three databases:
- `messages.db` (Go bridge) — raw WhatsApp message log + LID/phone-number map
- `crm.db` (Express server) — domain data (drafts, contacts, conversations, settings)
- `whatsapp.db` (LID map) — denormalized lookup for hot path

---

## Key design decisions

### 1. Decouple the WhatsApp bridge from the bot logic

The Go bridge handles only WhatsApp protocol concerns: connection, decryption, message routing, LID-to-phone mapping. The TypeScript bot handles only domain concerns: AI inference, conversation state, CRM updates.

**Why:** the WhatsApp protocol is unstable. Decoupling means a protocol-layer bug doesn't take down the bot logic, and vice versa.

### 2. Dual-mode (auto / draft)

Every incoming message goes through the same AI pipeline. The mode toggle determines whether the response is:
- **`auto`:** sent immediately to WhatsApp
- **`drafts`:** stored in `draft_replies`, surfaced in the CRM for human approval

**Default mode is `drafts`.** This is the safe fallback: if AI behavior degrades, no bad messages reach customers — they sit in the queue for review.

### 3. SQLite, not Postgres

For this scale (hundreds of msgs/day, single deployment), SQLite is right:
- One file per concern, easy to backup/restore
- No server to operate
- No connection pool to tune
- Performance well within the workload

When the load grows past single-host capacity, this is the first thing that has to change. Until then, the simpler choice wins.

### 4. AI provider is configurable, not hardcoded

The inference layer abstracts over Grok (x.ai) and Claude. Switching is a config change, not a code change. This matters because:
- Models get deprecated faster than codebases get rewritten
- Cost/quality tradeoffs change with model releases
- Some queries route better to one provider than another

### 5. Self-message filter is mode-dependent

In `auto` mode, the bot filters out messages it sent itself (avoiding loops). In `drafts` mode, the filter is disabled — humans need to see what the bot did to evaluate it.

This is a small detail that took an incident to discover. Documenting subtle mode-dependent behaviors is itself part of the standard.

---

## What agents did during build and operations

### During build:
- Drafted the initial CRM schema
- Generated React dashboard components (RoomCard equivalent, draft review panel, mode toggle)
- Wrote integration tests for the message flow
- Generated the deployment scripts

### During operations:
- Diagnosed LID-mapping bugs from logs (when a phone number changes representation in WhatsApp's protocol)
- Drafted CRM features (search, filtering, conversation timelines)
- Generated migration scripts for schema additions
- Wrote runbook entries for common failure modes

### What humans drove:
- The mode-toggle decision (when to switch to auto vs stay in drafts)
- Tuning the AI prompts for tone and brand voice
- Incident response when the bridge crashed
- The dual-mode safety architecture (the design decision, not the code)

---

## What this proves

This is the kind of system Pricepoint — and any AI-native SaaS — wants to ship: **production AI in customer-facing systems, with a clear model for human gating, observable, dual-mode for safety, and built under a workflow where most of the implementation work was agent-executed.**

It's also the kind of system that exposes the limits of agent autonomy. The mode toggle, the SQLite-vs-Postgres call, the bridge-vs-bot decoupling — these are human architectural decisions. Agents implemented all of them. Agents proposed none of them.

That's the right shape. Architecture human, implementation agent. Quality up, output up, ownership unchanged.

---

## What's NOT in this writeup

The proprietary specifics: prompt templates, the exact LID-mapping logic, the brand-voice tuning, the incident timeline. Those stay in the private repo.

The pattern is portable. The contents are not.
