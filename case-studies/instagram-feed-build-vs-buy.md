# Case Study: Instagram Feeds on 12 Brand Sites, $0 in Licenses

A build-vs-buy call where building won. The reason wasn't that the build was clever. The access we needed already existed, and the security boundary was easy to draw. **Public version: tokens, account IDs and repo names are redacted.**

---

## The problem

Nightlife brand sites go stale fast: photos from last season, events that already happened. Leadership asked for every venue site to show its latest Instagram posts, so nobody has to update photos by hand.

The scope was **15 sites and 27 Instagram accounts**. Several brands run more than one location, each with its own account, and one brand has five.

---

## The constraints

- **License cost scales with the fleet.** Third-party widgets charge per site and often per page view. The October 2026 prices to cover the 15 sites:

  | Option | Cost |
  |---|---|
  | SnapWidget | ~US$140 / year |
  | LightWidget | ~US$225 one-time (US$15 per widget) |
  | Elfsight | US$240–480 / year |
  | Behold | ~US$720 / year |
  | Juicer, Curator, EmbedSocial | Higher, or Enterprise-only |

  Elfsight, Behold and EmbedSocial count every page load as a view, whether or not anyone scrolls down to the widget.
- **A mixed stack.** Static HTML exports, Next.js SSG apps and a Framer export. One pattern had to drop into all of them.
- **A token that must never reach a website repo.** The group's in-house social analytics platform already had Graph API access to every brand through a system-user token. That token can manage the business and read messages and comments for *every brand*. More people push to the site repos than should ever hold it.
- **Egress is billed.** The sites run on Vercel, which bills egress per GB (see the [bandwidth case study](./bandwidth-spikes-two-diagnoses.md)), so images must not be proxied through it.
- **Instagram image URLs expire** after about 5 days; after that they return 403.

---

## Architecture

```mermaid
flowchart LR
    V["Visitor's browser"] -- "GET /api/instagram" --> F["Serverless function<br/>in each site's own project"]
    F -- "Bearer page token" --> G["Instagram Graph API"]
    F -- "6 latest posts<br/>edge cache 1 h, stale-while-revalidate 24 h" --> V
    V -- "img src, loaded directly" --> CDN["Instagram CDN"]
    S["Provisioning script<br/>(in-house social platform)"] -- "derive page token, verify,<br/>store as a Sensitive env var" --> F
```

- The function asks the Graph API for the latest posts. For a video it uses the cover image, and for a carousel the first image. It checks that both the link and the image are Instagram hosts.
- The section fetches `/api/instagram` at runtime. If the response fails or comes back empty, the section and its footer link don't render.
- **Multi-location brands:** each location gets its own token variable. Each location page shows its own account, and the home page merges all of them by date.

---

## Key decisions

### 1. Build, not buy

The expensive part of a widget is the Graph API integration, and we already had that. What was left was a short serverless function and a grid. The deciding argument was the license line, US$0 against US$140–720 a year.

### 2. A page token, not the system-user token

Each site gets a token for **its own brand's Facebook Page**. It is derived from the system user, doesn't expire, and reaches only that brand. If it leaks, the exposure is one brand's public posts. If the system-user token leaked from a site repo, it would expose messages and comments for every brand. The token goes in an `Authorization: Bearer` header, so it never appears in a URL or an access log.

### 3. Fetch at runtime with an edge cache, never at build time

Image URLs expire in about 5 days, so an SSG build that baked them in would ship broken images within a week. The response is cached at the edge for 1 hour with 24 hours of stale-while-revalidate. On the Next.js sites, the fetch lives in a route handler (or ISR with a revalidate of 1 day or less), never in the static build.

### 4. Load images straight from Instagram's CDN

**Discarded:** copying images into our own object storage, which another project had chosen for the same problem. It turned out to be unnecessary. Instagram's CDN sends `cross-origin-resource-policy: cross-origin`, so browsers can load the images directly, and the 1-hour cache keeps every URL fresh. Not a single image byte goes through Vercel.

### 5. Fail closed and quietly

If the token dies, for example because someone unlinks the Instagram account from its Facebook Page, the endpoint returns an error and the section disappears. A broken grid never reaches visitors.

### 6. Multi-location: one account per location page, everything merged on the home page

There were three options: tabs per city on the home page, one account for the whole brand, or each location page showing its own account with the home page merging all of them. I picked the third on the first multi-location brand, and it became the rule for every brand with more than one location, so it didn't have to be decided again site by site.

### 7. Provisioning in one command

```bash
npm run ig:token -- --instagram=<handle> --proyecto=<vercel-project>             # write
npm run ig:token -- --instagram=<handle> --probar                                 # dry run
npm run ig:token -- --instagram=<handle> --proyecto=<project> --llave=IG_PAGE_TOKEN_<LOCATION>
```

The script:

1. Finds the Page linked to that Instagram account across the group's three business portfolios.
2. Checks that the token is a permanent **page** token and that it can read a post.
3. Stores it in the Vercel project as a Sensitive variable for Production and Preview.
4. Prints the Instagram user ID the function needs.

It never prints the token.

---

## How AI agents were used

- **Research before the decision.** An agent priced seven vendors and searched the repos, the persistent memory, the wikis and email for any earlier attempt. It found none. A vague "we tried that once and it was expensive" turned into a dated price table.
- **A same-day pilot.** The function, the section and the token flow shipped to production on the first site the day the feature was requested.
- **A codified playbook.** Token, function, section, preview check, plus the known traps: URL expiry, SSG builds, allowlist `.vercelignore` files. After that, every site was a copy-and-adapt PR, not a new design.
- **Tooling.** Agents wrote the provisioning script, then extended it for multi-location brands two weeks later.
- **What I decided:** build vs. buy, the multi-location layout, and a voice rule for the section. Its title follows each brand's voice, never a plain "Instagram". The security boundary is that no system-user token ever goes to a website.

---

## Results

- **Pilot in production the day it was requested** (October 20, 2026).
- **Seven public sites within ten days. Twelve public brand sites by early November**, covering **24 Instagram accounts**, including brands with two, four and five locations. All twelve endpoints answered `200` on a check on December 10, 2026.
- **US$0 in licenses**, against the US$140–720 a year quoted for the same fleet.
- **0 image bytes served from Vercel.** Images load straight from Instagram's CDN.
- **One command per site** to provision a token, plus one variable per location for multi-location brands.

---

## What I'd do differently

1. **Design for multi-location in v1.** The script started out single-account, and the sites still pending were exactly the multi-location brands. The `--llave` flag arrived two weeks later; it should have been there on day one.
2. **Monitor token health.** Failing silently is right for visitors and wrong for operations. A per-site uptime check on `/api/instagram` would tell us a token died before marketing notices a missing section.
3. **Extract a shared handler once the pattern stabilizes.** Copy-and-adapt was the right speed trade-off across three different stacks. Now that the function is copied across twelve repos, though, a fix means twelve PRs.

---

## What's not in this writeup

Tokens, account and Page IDs, business portfolio names and repo names. The pattern is portable. The contents are not.
