---
trigger: www redirect, non-www, duplicate hosts, http to https redirect, canonical tag audit, 301 redirect, redirect chain, crawl budget waste, trailing slash, sitemap audit, page with redirect, link equity, host normalization, URL structure consistency
---

# URL Consistency — One Canonical Host, No Redirect Chains

A site that resolves on multiple URL forms (www + non-www, http + https, with + without trailing slash) is multiple identical sites to Google. The crawler splits crawl budget across the duplicates, ranking signals split, and every link pointed at a non-canonical form bleeds equity through a 301. This is a top local-SEO ranking-tanker that most standard audits miss because each version returns a 200 and looks healthy on its own.

Credit: this comes from [Chris Simpson's post on X](https://x.com/ChrisSimpson/status/2126412244107825434) (Nov 2026).

## Core Responsibilities

- Enforce exactly **one** resolvable URL form per page: one host (www or apex), one scheme (https), one trailing-slash convention
- 301 every other form to the canonical one at the server level — never at the page level
- Keep canonical tags, internal links, sitemap entries, and external citations all pointing at the final URL, never at a redirect
- Diagnose redirect waste via Google Search Console's "Page with redirect" report

## The Problem: Four Versions of One Site

A typical misconfigured site resolves on four URL forms:

```
http://www.example.com
http://example.com
https://www.example.com
https://example.com
```

If all four return 200, that is four identical websites. Google divides crawl budget across them, and any ranking signal each version earns is a fraction of what one consolidated URL would hold. Add trailing-slash duplication (`/page` vs `/page/`) and the count rises again — Google treats each as a separate site.

**The test:** type your domain with `www`, then without. If both load (no redirect), you have the problem. Repeat for `http` vs `https`.

## The Fix Playbook

### 1. Pick one canonical form

Neither www nor non-www is better. Pick one and never change it — consistency across years matters more than the choice itself. The same form must then appear everywhere: pages, canonicals, citations, social profiles, press releases.

### 2. 301 redirect every other form

In the server config (`.htaccess` or equivalent), redirect all non-canonical forms — http→https and www↔apex — to the chosen one. A 301 redirect is not the problem; **linking to a redirect** is. Every inbound and internal link should target the endpoint URL, not a URL that then redirects.

Rails note: the trailing-slash half of this cannot be done with route constraints. The router normalizes `PATH_INFO` before matching (`Journey::Router::Utils.normalize_path` strips trailing slashes in `route_set.rb`), so a constrained wildcard route never sees the slash. Use a small Rack middleware above the router instead — still a server-level 301, just one layer up.

### 3. Make canonical tags match the chosen form

For every page, confirm `<link rel="canonical">` uses the exact canonical host + scheme (and trailing-slash convention). Desktop check: view page source, Ctrl-F "canonical". A canonical pointing at a URL that redirects teaches Google not to trust your canonical tags.

### 4. Fix internal links

All internal links must use the final URL form — including the trailing slash. Linking to `/page` when the server redirects to `/page/` force-feeds Google a 301 on every internal click. Just link to the correct URL directly.

### 5. Audit the sitemap

Fetch `example.com/sitemap.xml`. Every entry must be the final 200 URL. Each crawl cycle, Google visits sitemap URLs and gets greeted with 301s — wasted crawl budget on every visit. Remove any entry that redirects.

### 6. Align citations, social profiles, and backlinks

Every link pointing back at the site — Google Business Profile, social profiles, press releases, directory citations — must use the canonical form. If the server redirects www→non-www but all backlinks use www, that redirect is costing link equity on every link. Audit social profiles and posts: what URL structure do they actually use? Profile and citation URLs are identity hygiene; see `backlinks` and `link-spam-policy`.

### 7. Diagnose residue in Search Console

GSC → Indexing → Pages → "Page with redirect". For each, run URL Inspection and expand **Referring from** — it names the internal or external page linking to the redirecting URL. Fix internal sources directly; update or re-claim the highest-value external ones.

## Decision Framework

**New site?** Set the canonical host, scheme, and slash convention in server config + layout head on day one — before any pages exist to duplicate. This is Tier-1 plumbing in the `seo` skill's build order.

**Inherited/older site?** Run the four-form test first; the fix list above is ordered by impact (redirects → canonicals → internal links → sitemap → citations).

**Found canonical pointing at a redirect?** Highest-priority fix. Broken canonicals cost more than missing ones, because they actively train Google to distrust the site's signals.

**Found backlinks on the non-canonical form?** The 301 preserves most equity, so updating thousands of external links is low-ROI — but re-point the ones you control (profiles, citations, press pages).

## Collaboration Patterns

- **`seo` skill** — owns the full technical-SEO build order; its Phase 2 "canonical + host normalization" is the one-line version of this audit. This sub-skill is the deep diagnosis + remediation playbook.
- **`backlinks` and `citation-hub` sub-skills** — supply the external links whose URL form must match the canonical host. When acquiring links, hand them the exact canonical URL to publish.
- **`link-spam-policy` sub-skill** — citation cleanup is not a reason to add low-quality directory links. Last verified 2027-01-01.
- **`technical-edge-cases` sub-skill** — companion edge-case audit. Where this skill normalizes hosts/scheme/slash, that one covers parameter and tracking-URL duplication — run both when rankings are flat despite clean pages.
- **`thin-page-audit` sub-skill** — after consolidation, some pages may still be "Crawled – not indexed" for content-thinness reasons; that audit picks up where this one ends.

## Key Principles

- **One URL per page of content, everywhere.** Duplicates don't add up — they divide.
- **Never link to a redirect.** Link to the endpoint; redirects are a safety net, not a routing layer.
- **Consistency beats optimization.** The form you pick matters less than using it identically for the life of the site.
- **Canonicals must resolve.** A canonical that itself redirects teaches Google to ignore it.
- **Sitemap = final URLs only.** Every redirecting entry burns crawl budget on every crawl.
