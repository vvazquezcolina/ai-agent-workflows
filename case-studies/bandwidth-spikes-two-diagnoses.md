# Case Study: Two Bandwidth Spikes, Two Opposite Diagnoses

Cost engineering on a Vercel team of about 50 projects. The two spikes looked the same on the bill. The first was crawlers and the second was paying customers, so they needed opposite responses. **Public version: site names, account IDs and analytics IDs are redacted.**

---

## The problem

Mandala Group runs about 50 projects in one Vercel team. Many of them are static sites migrated out of Framer and WordPress exports. Vercel bills **Fast Data Transfer** (egress from the edge to the client) per GB above what the plan includes.

- **May 16–18, 2026.** Six projects spiked on the same days, and one static site pulled **~1 TB in 48 hours**.
- **August 13, 2026.** Team-wide egress jumped from **~15 GB/day to 45–70 GB/day**. The billing cycle closed at **~1.03 TB**, against the **1 TB** the plan includes.

On the usage chart the two events had the same shape. Underneath, they were opposite problems.

---

## The constraints

- **Static sites, no app server.** Every fix had to happen in files, headers or `robots.txt`.
- **No visible quality loss.** These are brand sites, and the photography is the product.
- **Framer exports keep image URLs in two places:** the HTML and the JavaScript bundle that rebuilds the DOM on hydration. Rewrite one without the other and the page breaks.
- **Real customers must never be blocked.** Several of these sites are landing pages for paid campaigns.
- **Caching doesn't lower this bill.** `Cache-Control` saves origin transfer, but every edge cache hit is still billed as egress to the client. Cache headers alone don't fix a bandwidth bill.

---

## Architecture: diagnosis first, then the defenses that fit

```mermaid
flowchart TD
    S["Egress spike"] --> A["Read the evidence:<br/>top paths, verified-bot share,<br/>ISPs, user agents, hourly curve"]
    A --> B{"Who is downloading?"}
    B -- "Crawlers: heavy assets repeated,<br/>several projects on the same day" --> M["May 2026"]
    B -- "People: residential ISPs, mobile browsers,<br/>day-night curve, 0.5% verified bots" --> G["August 2026"]
    M --> M1["robots.txt allowlist<br/>(search engines + link-preview bots)"]
    M1 --> M2["Long-lived cache headers<br/>on binary assets"]
    M2 --> M3["Shrink the heavy assets:<br/>hero video, og:image, srcset variants"]
    G --> G1["Keep bot protection off<br/>(it would risk paying visitors)"]
    G1 --> G2["Rank sites by KB per request"]
    G2 --> G3["Compress first,<br/>then add cache headers"]
```

---

## Key decisions

### May: crawlers

1. **An allowlist `robots.txt`, not a blocklist.** An empty `Disallow:` means "allow everything", and a blocklist only stops the bots you thought to name. The allowlist admits the major search engines and the link-preview bots (WhatsApp, Facebook, X, LinkedIn, Discord) and disallows everything else. The known limit: `robots.txt` is opt-in, and real enforcement needs a firewall.
2. **Hero video loads only when it makes sense.** The video uses `preload="none"`, and its sources are injected only on desktop-width viewports when the connection isn't Save-Data or 2G/3G. It was re-encoded as AV1 WebM with an MP4 fallback: **11.5 MB → 5.4 MB (−55%)**.
3. **og:image as a JPEG.** Every share on WhatsApp, Facebook or X triggers a crawler that downloads the full preview image. One site referenced a **3.3 MB PNG from 42 pages**. As a JPEG it is **684 KB at SSIM 0.978**.
4. **A cap on `srcset` variants.** The Framer exports shipped variants up to 7360×4912. No browser picks those, but greedy crawlers fetch them all. Capping at 2400 px took one site from **163 MB to 71 MB (−57%)**. Later rounds of trimming and WebP conversion took that same site's image folder from **65 MB to 10 MB (−85%)**.
5. **A smaller fallback `src`.** Clients that ignore `srcset` (bots, link unfurlers, in-app browsers) download the raw `src`, and Framer sets that to the largest variant. The tell: the 2048 px variant had **8.7K hits against 240** for the 1024 px variant of the same image. Repointing only `src`, with `srcset` untouched, changes nothing for real browsers.
6. **Shrink by dimension, not by re-encoding.** Framer already exports efficient WebP. Re-encoding at the same dimensions saved only 1–9%, while downscaling 2048 px variants to 1536 px saved 48%. Subsetting fonts that shipped without `unicode-range` saved 49% (**744 KB → 382 KB**).

### August: customers

7. **Bot protection stays off.** Verified bots were **~830 of 159K requests (0.5%)**. Turning on bot protection would have saved almost nothing and risked blocking visitors a campaign had paid for. This was my call.
8. **Rank by KB per request, not by GB.** The per-project table showed which problem each site had:

   | Site | GB in the cycle | KB / request | Cache headers |
   |---|---|---|---|
   | A | 427 | 64 | yes (since May) |
   | B | 164 | **104** | **no** |
   | C | 137 | 46 | yes (since May) |
   | D | 81 | **122** | **no** |

   Only B and D, the heavy sites without cache headers, got work. Their three hero MP4s went from **22.8 MB to 4.86 MB**, their four PNGs from **12.06 MB to 3.76 MB**, and they got cache headers.
9. **Merge order: compression first, cache headers second.** In the other order, long-lived headers cache the old heavy assets at the edge before the replacements ship.
10. **Scope the fix honestly.** The August work covered **245 GB of ~1,034 GB (24%)** of the cycle. The largest consumer, at **427 GB (41%)**, was already lean at 64 KB per request. Its egress was paid campaign volume, and whether a campaign is worth its traffic is a business question, not an engineering one.

### Alternatives discarded

- **Bot protection in August.** Covered in decision 7.
- **A blocklist `robots.txt`.** It only stops the bots you name (decision 1).
- **Same-dimension recompression of Framer WebP.** It saved 1–9% at best (decision 6).
- **Copying `cleanUrls` / `trailingSlash: false` into every site's config by default.** On wget mirrors that use relative paths, the trailing-slash redirect makes browsers resolve assets against the wrong directory. These flags go in only after a `grep` shows the HTML uses absolute paths.

---

## How AI agents were used

- **Diagnosis.** Agents read Vercel's per-path consumption breakdown and the firewall data (ISPs, user agents, the hourly curve, the verified-bot share). They built the requests / GB / KB-per-request table that set the August priorities.
- **Mechanical rewrites at scale.** One example: repointing the fallback `src` in **70 places in the HTML and 162 inside the JS bundle**. The regexes were anchored so they could never match `srcset`, because a rewrite has to touch the HTML and the bundle in lockstep.
- **Gated pipelines, not one-off edits:**
  - Every recompression passed an SSIM gate.
  - Color profiles were converted to sRGB before any metadata was stripped.
  - Font subsets were checked so every codepoint the site uses survived.
  - Bundles passed `node --check`.
  - Every Framer rewrite ended in a headless page load with hydration and zero 404s before merge.
- **Verification in production.** After the August deploys, response headers and file sizes were checked with `curl` against the live sites, along with 200s on the home and inner pages.
- **A playbook that compounds.** Each round went into a written playbook: symptoms, root causes ranked by impact, defenses in order and verification steps. The August incident record documents the opposite diagnosis right next to it. The next spike starts from a checklist instead of from zero.
- **What I decided:** keeping bot protection off, how much visual change is acceptable, and treating campaign volume as a business question instead of something to "optimize" away.

---

## Results

- **May: the daily overage cost was back to ~$0/day after five rounds of fixes.** The month's total overage was **~$25**, across six projects.
- **Asset-level savings, measured on files:** hero video −55%, og:image 3.3 MB → 684 KB, `srcset` cap −57%, one site's image folder 65 MB → 10 MB (−85%), fonts −49%.
- **August:** the sites with a per-request weight problem were fixed (video 22.8 → 4.86 MB, PNGs 12.06 → 3.76 MB, cache headers added). Each change was verified in production with `curl`. The remaining volume was identified as campaign traffic: a business question, not a bug.
- **One playbook across both incidents**, applied to six projects in May and reused in August.

---

## What I'd do differently

1. **Put a team spend cap and an org-wide firewall rule in place before the first spike.** Fixing `robots.txt` repo by repo doesn't scale to 50 projects, and a cap bounds the worst case.
2. **Bake the defenses into the migration template.** A site exported from Framer should ship on day one with the allowlist `robots.txt`, cache headers, capped `srcset` and a small fallback `src`, not after a spike.
3. **Read KB per request first.** In May we started from GB. In August, a single KB-per-request table separated the sites with a weight problem from the ones with a traffic problem, which is the whole diagnosis.

---

## What's not in this writeup

Site names, account and analytics IDs, and campaign details. The pattern is portable. The contents are not.
