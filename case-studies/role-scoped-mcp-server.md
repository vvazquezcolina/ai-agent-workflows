# Case Study: A Role-Scoped MCP Server Over Production Business Systems

Questions about sales, reservations and occupancy, asked in plain language from Claude, ChatGPT or an internal WhatsApp agent, get answers from live production systems. Each person sees only their venues and the kinds of data their role allows. **Public version: endpoints, the role roster and the data itself are redacted.**

---

## The problem

A hospitality group's operating data (nightlife venues in Mexico and Madrid) lives in four systems that were never designed to talk to each other: the ticketing platform, the point-of-sale back office, the reservations platform and a content catalog of venues and products. Answering "how did Saturday go in Madrid?" meant opening several admin panels, knowing which one is authoritative for what, and reconciling them by hand.

MCP lets LLM clients call tools directly. The idea was to put one server in front of the four systems and let people ask from the chat app they already use.

The plumbing was not the hard part. The hard part was that one server serves people who must see very different things. A venue manager sees their own venue's operations. Marketing sees aggregate revenue but never what an individual customer paid. Only finance roles see order-level money. Customer contact data and staff performance each have their own gate.

---

## The constraints

- **Read-only over production.** Every upstream is a live production system. No tool over the business systems writes anything.
- **Per-person permissions on top of APIs that have none.** Some upstream endpoints don't even filter by venue. The ticketing orders endpoint returns the whole day for every venue, so scoping had to be ours.
- **Consumer clients, non-technical users.** People connect from claude.ai or ChatGPT, not from a terminal. Auth had to fit those clients' connector flows, and that includes the free tier of ChatGPT.
- **The model is not a security boundary.** Anything enforced in a prompt can be talked around.
- **The four systems disagree on basic semantics:**
  - The same numeric ID points to different venues in different systems.
  - One system converts every amount to MXN, even for venues that charge in euros.
  - The systems overlap instead of adding up: ticketing sales are a subset of point-of-sale sales.

---

## Architecture

```mermaid
flowchart LR
    subgraph clients["Clients"]
        A["claude.ai"]
        B["ChatGPT"]
        W["Internal staff agent<br/>on WhatsApp"]
    end

    subgraph mcp["MCP server (TypeScript)"]
        AUTH["Identity<br/>OAuth 2.1 + PKCE, per-user key,<br/>or act-as for the staff agent"]
        P1["1. tools/list filtered by role"]
        P2["2. Arguments narrowed<br/>to the role's venues"]
        CALL["Upstream call"]
        P3["3. Rows filtered by venue"]
        P4["4. Fields: whitelist only"]
        P5["5. Totals re-aggregated"]
        TAG["Every venue tagged<br/>with name, city, currency"]
        AUD[("Audit log")]
    end

    A --> AUTH
    B --> AUTH
    W --> AUTH
    AUTH --> P1 --> P2 --> CALL
    CALL <--> S1["Ticketing"]
    CALL <--> S2["Point-of-sale back office"]
    CALL <--> S3["Reservations"]
    CALL <--> S4["Content catalog"]
    CALL --> P3 --> P4 --> P5 --> TAG
    AUTH -.-> AUD
```

There are five control points, all on the server. A role is **scope × capabilities**. Scope always normalizes to a list of venue IDs, so the whole codebase runs one kind of check. Capabilities open classes of data: operations, aggregate finance, order-level finance, customer contact data, leads, payments, staff performance and secondary systems.

---

## Key decisions

### 1. Enforcement lives in code, never in the prompt

The design rule fits in one line of the README: *the model never filters; a model can be persuaded by a prompt, code can't.* A tool the role can't use doesn't show up in `tools/list`. Venue arguments are narrowed in the schema and validated again on the server. Rows, fields and totals are filtered before anything reaches the model.

### 2. Deny by default, and a whitelist for fields

A tool with no policy entry is exposed to nobody, not even `admin`, so adding a tool without thinking about permissions fails safe. Only declared fields leave the server. If an upstream API adds a new field tomorrow, say a margin, it doesn't leak by omission. A test fails when an unclassified field appears, so silence never passes for correctness.

Combinations matter too. Each ticket comes with a PDF link that shows the amount and the buyer's details. A field-by-field filter would let the link through, so it requires the order-level-finance and customer-data capabilities *together*.

### 3. Aggregate vs. order-level money

Marketing gets aggregate revenue but not order-level amounts. That is enough to compute ROAS and not enough to see what any one customer paid. That one split decided most of the role matrix.

### 4. Narrow arguments, don't remove them

For single-venue roles, the first design removed the venue argument from the tool schema. The schema validator drops unknown keys, so when a manager passed another venue's ID, the ID vanished silently and the engine filled in their own venue. Nothing leaked: they still saw only their data. But the data came back **labelled as the venue they asked for**, and a misattributed number does as much damage in a report as a leaked one. Arguments are now narrowed to an enum of allowed venues and revalidated, with a regression test.

### 5. LLM-facing responses describe themselves

Early responses were bare arrays of products. A model presented one venue's sales under another venue's name, with the wrong currency label. Now every response that mentions a venue carries the venue's name, city and currency. When a cross-system mapping hasn't been verified, the response says `UNVERIFIED` instead of guessing.

A human reading a dashboard notices a currency that looks wrong. A model formats it confidently, so the response has to carry its own context.

### 6. A verified crosswalk instead of trusting IDs

IDs that look the same in two systems can name different venues, so a hand-verified crosswalk table does the translation. It launched with 16 verified equivalences, and the mappings that couldn't be resolved from data waited for operations to confirm them. The table was fully closed in October 2026, once a canonical catalog endpoint existed. Currency is fixed for the source that converts everything to MXN and derived from the city for the others. Because the systems overlap, ticketing's share is a ratio, never a sum.

### 7. On-behalf-of for agents

The internal WhatsApp staff agent has no permissions of its own. It calls the server with a service key plus the phone number of the person writing to it, and the request is processed **exactly as that person**: same role, scope, tool list and field redaction.

- The service key on its own sees zero tools.
- An unknown, ambiguous or inactive phone number gets a 403.
- A normal user who sends the act-as header gets a 403; the header is not silently ignored.
- The audit log records both the person and the service.

### 8. Auth that non-technical people can actually use

- **OAuth 2.1 with dynamic client registration and PKCE.** The user enters their email, gets a 6-digit code and is in. This is the flow claude.ai and ChatGPT use. ChatGPT's free tier connects through developer mode (verified August 2026).
- **Self-serve per-user API keys.** The request page gives the same answer whether or not an email is authorized, so nobody can enumerate who has access.

### Alternatives discarded

- **Per-role dashboards.** More panels was the original problem.
- **Scoping in the system prompt** ("only answer about venue X"). That is not a security boundary.
- **Removing arguments for narrow roles.** Covered in decision 4.
- **Trusting IDs across systems.** Covered in decision 6.

---

## How AI agents were used

**Implementation: agents, from a written plan.** The first two phases landed on day one (August 7, 2026): the policy engine with role permissions, then the HTTP transport, per-user keys, the audit log and deployment. By the end of August the server had 131 automated tests.

**Verification: a live smoke test.** A script connects as the affected role, calls every tool with plausible arguments against the real APIs, and regex-searches the JSON for forbidden fields. It then runs the same calls as a role that *should* see those fields. If both roles get the same answer, the filter isn't doing anything.

**Why the smoke test is a hard gate.** After amounts were removed from the marketing role, the unit tests passed and the code read correctly. The smoke test over all 21 tools still found one reservations tool returning price fields. The cause was that two upstream systems expose the same reservation data, and the policy had been written tool by tool, so one door was closed and the other left open. The rule now: a permission change isn't done until the live smoke test passes.

**A guardrail for agent edits.** Several tools share the same response shape. An edit that pattern-matches on the shape can land on the wrong tool, so policy edits are anchored on the tool's name.

**Documentation as part of the work.** The README has a "traps that already bit us" section, written during the work, so each new agent session starts with them.

**What I decided:**

- The security model: server-side enforcement, deny by default, the field whitelist.
- The split between aggregate and order-level money.
- Which roles exist and who gets them.
- That an unverified cross-system mapping is labelled as unverified rather than guessed.

---

## Results

- **In production since August 2026.** It is used from claude.ai, ChatGPT (including the free tier) and the internal WhatsApp staff agent.
- **21 read-only tools at launch** over **4 production systems**, covering a catalog of **62 venues**. Roles range from admin down to a single-venue manager.
- **131 automated tests** by the end of August 2026, plus the live smoke test as the release gate for permission changes.
- **Cross-system crosswalk:** 16 verified equivalences at launch, fully closed by October 2026.
- **Every tool over the business systems is read-only.** Scoping, field redaction and re-aggregation all happen on the server, never in the model.

---

## What I'd do differently

1. **Write the field policy per data shape from day one, not per tool.** When two systems expose the same underlying table, per-tool policies drift apart.
2. **Make the live smoke test a CI gate from the first commit.** It caught what unit tests couldn't, both times. Bugs like these live in the seam between schema and policy, and only real calls with real roles reach that seam.
3. **Make responses self-describing in v1.** Venue name, city and currency should have shipped with the first tool, not after a model mislabelled a number. An API that LLMs consume needs more context in each response than one built for humans.

---

## What's not in this writeup

Upstream endpoints, the crosswalk table, role assignments, hostnames and anything about the data itself. Those stay in the private repo.

The pattern is portable. The contents are not.
