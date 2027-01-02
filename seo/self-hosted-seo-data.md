---
trigger: self-hosted SEO data, GSC sync, own your SEO data, AI visibility tracking, brand mention rate in LLMs, niche backlink monitoring, competitor sitemap, Common Crawl, Wayback Machine, avoid Semrush subscription
---

# Self-Hosted SEO/AEO Data Store

Replace SERP-vendor subscriptions with a small self-owned data store when the
need is "data about MY domains and MY niche" rather than "an index of the
whole web". A single SQLite file plus a thin CLI covers the four workflows
vendors charge for: rank positions, AI-visibility mention rate, backlink news
in your niche, and competitor inventories. A few MB of storage, zero paid API
calls, one cron job.

## What you own vs what you rent

| Data | DIY path | When to pay a vendor instead |
|---|---|---|
| Your own rankings | GSC Search Analytics API (free, service account) | never — GSC is ground truth for your own properties |
| AI visibility (does an LLM mention you) | Prompt your own inference box; string-match domains in the response | never for mention-rate tracking; vendors add citation links you can also collect yourself |
| Niche backlink news | Crawl a curated seed list of pages whose outbound links matter; diff over time | when you need a web-scale index or links far outside your niche |
| Competitor page inventory | Fetch their sitemap.xml; titles are their keyword targets | for their keywords, pay per call (treg/DataForSEO), never subscribe |
| Historical page content | Wayback Machine CDX + raw snapshot fetch; Common Crawl CDX + WARC range-fetch | same as above |

The only honest reason to open a wallet: web-scale backlink indexes and
competitor data outside your niche. Buy that per-call, never on a
subscription.

## Store design

One SQLite DB, four tables is enough:

- `gsc_daily (site, date, query, page, clicks, impressions, position)` —
  primary key on `(site, date, query, page)` makes re-syncs idempotent via
  `INSERT OR REPLACE`.
- `aiv_checks (ts, engine, model, prompt, domains, hit_domains,
  response_chars)` — one row per AI-visibility check; mention rate is a
  `SUM(hit_domains != '[]') / COUNT(*)` per prompt.
- `pages (url, domain, status, fetched_at, title)` — crawled pages and
  competitor sitemap URLs.
- `links (source_url, target_url, target_domain, anchor, first_seen,
  last_seen)` — `ON CONFLICT DO UPDATE SET last_seen` so **first_seen ==
  last_seen rows in the newest crawl are the new links**.

## Workflow 1: GSC sync (free rank data)

Service-account JWT → access token, then one Search Analytics query per day
(analytics rows are per `(query, page)` with fractional metrics; ~25k rows/day
is the cap). Two quirks that cost a debugging cycle each:

- The API lags 2–3 days — default the window to end 3 days ago, or accept
  partially-fresh tail days knowingly.
- Tokens last 60 min; a long backfill outlives them. Re-mint once on a 401
  and retry the request.

Python route for the token: sign the JWT with `cryptography`
(`private_key.sign(input, padding.PKCS1v15(), hashes.SHA256())`), base64url
via `base64.urlsafe_b64encode(...).rstrip(b'=')`. This avoids the
Ruby/OpenSSL PEM-extraction dance in the `gsc-ga4-data-access` companion
entirely.

## Workflow 2: AI visibility on your own inference box

Send each tracked prompt to any OpenAI-compatible endpoint you control, then
substring-match your domains against the response. Two rules:

- Send `reasoning_effort: "none"` (or a large `max_tokens`) for small token
  budgets — thinking traces consume the budget and return `content: null`
  with `finish_reason: length`, which reads like a server failure.
- Store the engine/model with every check so mention-rate trends survive a
  model swap.

If the inference server's IP moves (any head/worker-style cluster), probe
`GET /v1/models` before trusting a stored IP.

## Workflow 3: niche backlink monitoring

Curate `seeds.txt`: resource lists, blogs, and competitor pages in your
niche — pages whose *outbound* links are news. Crawl on a schedule, extract
`<a href>` + anchor text + `<title>`, store with first/last-seen. A link that
gains `first_seen == last_seen` in the newest crawl is new since the last
run: check whether it points at one of your domains (a win to replicate) or
at a competitor (a pitch opening). Politeness rules: robots.txt via stdlib
`robotparser` (skip disallowed seeds), 1 rps, a descriptive UA — a resource
list that 403s your scraper is a seed lost forever.

## Workflow 4: free historical backfill

- **Wayback Machine CDX**: `http://web.archive.org/cdx/search/cdx?url=
  DOMAIN/*&output=json&filter=statuscode:200&collapse=urlkey&limit=N` —
  works, no key. Fetch raw content (no toolbar injected) with the `id_` flag:
  `https://web.archive.org/web/{ts}id_/{original_url}`. Parse and store like
  a crawl. Caveat: a minority of snapshots return an archive.org placeholder
  page ("Welcome to the US Petabox" title) instead of the content — check
  the `<title>` before storing, and skip placeholders.
- **Common Crawl CDX**: same shape, `https://index.commoncrawl.org/
  CC-MAIN-YYYY-WW-index?url=DOMAIN/*&matchType=domain&output=json
  &filter=status:200`. Gotcha: the server 504s even for single-URL queries
  on crawl-release days — retry with backoff, or fall back to Wayback and
  retry CC later. Range-fetch WARC records (`bytes={offset}-{offset+length-1}`
  on `https://data.commoncrawl.org/{filename}`), gzip-decompress, parse.

## Decision framework

- Need a number about **your own properties** (positions, queries,
  indexation)? → GSC, free, done. No vendor.
- Need **mention rate in AI answers**? → own box, prompt, string-match.
  Vendors' $/check is a markup on a string match.
- Need to know **who linked to whom in your niche**? → seeds + crawl +
  diff. Add seeds until coverage feels boring.
- Need **anything about the whole web** (any domain's full backlink graph,
  keyword volumes beyond your GSC)? → per-call purchase; set a budget cap
  and trigger the fallback (GSC / your own store) at design time.

## Collaboration patterns

- `backlinks` and `link-building-strategy` — the acquisition playbooks; this
  skill supplies the *detection* half: knowing a competitor gained a link is
  the input to a Moving-Man or pitch campaign.
- `link-spam-policy` — when a newly seen link looks bought, exchanged, or
  auto-generated, treat it as a spam-policy problem rather than a tactic to
  copy. Last verified 2027-01-01.
- `gsc-question-farming` — its query mining runs on the same
  `gsc_daily` table this skill syncs.
- `gsc-ga4-data-access` (content/content-gap-analysis companion) — the
  Ruby/OpenSSL auth recipe; see its Python-route addendum if you prefer
  staying in Python.
- `citation-hub` — the store's link diff is how you find out the hub finally
  got cited.
