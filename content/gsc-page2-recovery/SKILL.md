---
name: gsc-page2-recovery
description: "Harvest GSC keywords ranking 10-30 that existing pages don't fully cover, fix the coverage gap on the ranked URL, and re-run on a 28-day cadence."
version: 1.0.0
author: Jimmy Lien
license: MIT
metadata:
  hermes:
    tags: [seo, gsc, aeo, content]
    related_skills: [gsc-question-farming, content-gap-analysis, aio, citation-hub]
---

# GSC Page-2 Recovery

Steal back traffic from keywords you already rank for on page 2. Google is
already telling you what it wants the page to rank for — the query ranks 10–30,
which means the URL is close but the content doesn't fully cover what searchers
want. The fix is additive coverage on the page Google already trusts, not a new
page and not new content. Credit: this workflow comes from
[andrei saioc's post](https://x.com/asaio87/status/2132758847861280821)
(Dec 2026).

For pulling GSC data live instead of manual CSV exports, see
`content/content-gap-analysis/gsc-ga4-data-access.md`. For a different mining
lane — question-shaped queries turned into on-page Q&A for AI citations — see
`content/gsc-question-farming/`. For making pages machine-extractable once
they're fixed, see the `aio` skill.

## Why It Works

A keyword ranking 10–30 has already cleared relevance; what it hasn't cleared
is coverage. The page answers part of the intent, so Google parks it on page 2
while showing competitors that answer the whole thing. Adding the missing
section (an H2, a paragraph, a FAQ entry) on the URL Google already ranks is
the cheapest ranking move available: no new content, no backlinks, no
cannibalization risk from a new page.

## The Workflow

1. **Pull the window.** Google Search Console → Performance → last **28 days**
   → export the full query+page data (or pull it live via
   `gsc-ga4-data-access.md`). 28 days is long enough to surface low-volume
   striking-distance queries but short enough to reflect the current state of
   the pages.
2. **Filter to positions 10–30.** These are the keywords one content fix away
   from page 1. Below 10 the page is already winning (protect it — don't edit
   what works); above 30 the gap is usually the page itself, not a section.
3. **Check actual page coverage.** For each candidate keyword, open the
   ranking URL and confirm the keyword or topic is missing or insufficiently
   covered. Skip keywords the page already handles — adding them duplicates
   content and dilutes the page.
4. **Pick one target URL per keyword cluster.** Group related keywords aiming
   at the same intent and put them all on the single best existing page
   (highest position, most impressions). Splitting a cluster across two pages
   makes them cannibalize each other.
5. **Add the missing sections** — an H2, a paragraph, or a FAQ entry, whatever
   shape the uncovered intent takes. Keep the page's existing title,
   description, and winning sections untouched; the fix is additive.
6. **Request reindexing** in GSC for every touched URL.
7. **Repeat every 28 days.** Rankings move, so the opportunity set refreshes.
   A monthly cadence compounds: each run recovers the current page-2 set
   before impressions go stale.

## The Deliverable

A CSV, one row per opportunity, sorted by priority:

```
Keyword | Position | Impressions | Clicks | Target Page URL | Content Recommendation | Suggested Content | Priority
```

- **Content Recommendation**: where and how to add it (H2, paragraph, FAQ).
- **Suggested Content**: a short example of the section to add.
- **Priority**: rank by impressions × relevance × distance to page 1 — a
  position-11 query with 500 impressions beats a position-28 query with 40.

Only include real opportunities. Never invent data, and never recommend a
keyword the page already covers adequately.

## Decision Framework

- **Position < 10** → leave it alone. Additive protection only, if anything.
- **Position 10–30, page doesn't cover the intent** → the fix this skill
  exists for. Add the missing section on that URL.
- **Position 10–30, page already covers it** → the gap is elsewhere (title,
  internal links, page speed). Out of scope here; log it and move on.
- **Position > 30** → the page itself is wrong or absent. Route to
  `content/content-gap-analysis/` for new-page decisions.
- **Multiple pages rank for one keyword** → pick the best one, and consider
  whether the others should link to it rather than compete.

## Pitfalls

- **Positions are window averages**, not exact SERP slots — a "12" might be
  "always 12" or "half the time 8, half the time 16". Treat the band as
  heuristic and verify the page actually ranks before investing.
- **GSC data lags 2–3 days** — the most recent days are incomplete. Don't
  judge a fix's effect the morning after reindexing; wait a full cycle.
- **Verify true absence in the live page, not in memory or a cached copy** —
  a page that ranks for a query often mentions the topic somewhere the export
  doesn't reflect. Duplicate sections are the failure mode of skipping this.
- **Don't touch titles or existing sections to make room.** The page's current
  ranking proves those parts work; the fix rides alongside them.
