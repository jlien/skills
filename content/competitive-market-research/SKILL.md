---
name: competitive-market-research
description: "Run a raw-material-first competitive market brief: fan out four parallel evidence streams (competitor pricing pages, 100+ reviews, earnings calls, forum complaints), classify every player's role and floor of engagement, then destroy the strongest thesis before writing recommendations."
version: 1.0.0
author: Jimmy Lien
license: MIT
metadata:
  hermes:
    tags: [market-research, competitive-analysis, research-fanout, pricing]
    related_skills: [citation-landscape-audit, third-party-profile-consistency, icp-and-tam, gtm]
---

# Competitive Market Research — Raw-Material-First Brief

The failure mode of "ask AI to research market X" is a confident essay assembled from training-data residue. The method that works is the reverse: gather the raw material first, in four parallel evidence streams, then force the model to answer questions that only the material can answer. Credit: the method skeleton comes from [pierreeliottlal's post on X](https://x.com/pierreeliottlal/status/2133972653748949391) (25–40 competitor sites, 3–5 earnings calls, 100+ reviews, forum complaints, then steelman-and-destroy). This file is the agent-grade version: parallel fan-out with output schemas, role classification, and the verification rules that survived a live run against a full market brief.

## Core Responsibilities

- Turn a market thesis into four parallel evidence streams, each returning structured data, not prose
- Classify every player's ROLE (competitor / supplier / proof-point) and FLOOR OF ENGAGEMENT before writing anything
- Anchor pricing against the alternative the buyer would actually replace
- Treat showcase-customer stats as ceilings, never baselines
- Pressure-test the surviving thesis by trying to destroy it
- Close with a 90-day plan and a list of what could not be verified

## The four evidence streams (run in parallel, not sequence)

Each stream gets its own research pass and a structured output contract. Sequential research biases stream 1's framing into streams 2–4.

### Stream 1 — Competitor landscape and pricing (target 20–30 players)

Extract vendor marketing and pricing pages directly. For each player record: what they sell, floor of engagement (minimum units / contract shape), funding (last round/year or public ticker), pricing signal, and which product line of the target company it overlaps. Rules that carry the value:

- **Classify role before writing the table.** A product that consumes the output of the named "competitors" sits on top of them, not against them. Pricing the proposal against the upstream tool instead of the downstream alternative makes the whole savings story wrong.
- **Resolve canonical domains from search-result URLs, not company name.** A short plausible domain can belong to an unrelated business. One real case: `fiix.com` is a squatter lead-gen site — the real vendor is `fiixsoftware.com`.
- **Pricing pages bind prices client-side.** A static fetch returns the feature table but no dollar figures. Follow up with a rendered browser pass (`document.body.innerText` for `$` lines, click each plan tab) before recording "unpublished".
- **Verify defunct vendors before citing them.** Niche tools die; domains get parked. If a category specialist's site is parked/for-sale, that is a *finding* (the niche is unowned), not a footnote — verify the domain directly and prune the name from active competition.
- **Record negative findings.** Names that resolved to unrelated products get pruned explicitly, so a future pass doesn't re-chase them.

*Completion:* a per-segment table with 20–30 named players, every row carrying a source URL.

### Stream 2 — 100+ customer reviews

Harvest G2, Capterra, TrustRadius, Software Advice for the target and its 5–6 closest competitors. Per product: rating, review count, top 3 praised themes, top 3 complaint themes, 1–2 verbatim quotes with reviewer role. Watch for cross-product patterns — the complaint that repeats in 6 of 7 products is a category failure mode, not one vendor's bug.

Aggregators bot-wall. G2 collapses some free-text fields (work around via the "what problem does it solve" field); TrustRadius login-walls (skip to the Gartner properties). Rate limits: pace and retry, never fabricate.

*Completion:* 100+ review data points with source URLs, plus a cross-product recurring-complaints section.

### Stream 3 — Earnings calls and market data

Pull the last 4 quarters of the biggest public player in the market (Motley Fool transcripts, IR press releases). Extract every statement about the product category's economics. Add 4–6 hard market numbers from industry data vendors (they blog annual stats to market themselves) with URLs.

**The ceiling rule:** when a platform publishes an efficiency claim ("53% of requests resolve without a work order"), it comes from named showcase/beta customers and is a *ceiling*, not a baseline. A new entrant's ROI story must claim value incremental to what the incumbent already banks, or it double-counts. Check whether the vendor publishes a fleet-wide average — usually they don't, and saying so is part of the brief.

*Completion:* per-quarter themes with dates, plus sourced market numbers.

### Stream 4 — Forum complaints

Reddit (r/<vertical>), BiggerPockets, LinkedIn posts, vertical forums. 15–25 concrete complaint threads with quote, poster role, URL. Reddit blocks datacenter IPs — pull threads via the pullpush.io archive API with backoff, or aggregation pages. Auth-walled sources get flagged, not fabricated.

*Completion:* 15–25 sourced complaint threads plus a list of pains mentioned repeatedly but poorly addressed.

## Synthesis: the questions that force thinking

Only after all four streams land, answer from the evidence:

1. What do the winners understand about customers that competitors miss?
2. What assumptions does the industry take for granted — and what happens if they're wrong?
3. Which pains repeat across sources but stay poorly addressed?

Then write 3 testable bets, each falsifiable in one sentence. Then **flip it**: take the strongest bet and destroy it — steelman like a top-tier VC, then show exactly where it fails (bundling dynamics, incumbents' release cycles, adoption failure modes documented in your own review data). What survives destruction is the real thesis. If a reframe happens mid-review (the product definition changes), re-run the pricing research for the NEW anchor before rewriting — price comparisons, unit economics, and charts all hang off the anchor and none survive a reframe.

## Brief structure

Landscape table (role + floor of engagement) → market ground truth → earnings-call signals (with the ceiling caveat) → review/forum verdict → the bets → where the strongest thesis fails → unit economics (every number labeled **verified** or **estimate** inline; an estimate never inherits a verified citation's credibility) → 90-day plan → what couldn't be verified, as named phone calls. The unverifiable list is the deliverable's honesty marker, not an appendix.

## Decision Framework

- **How many streams?** Always four. Cutting the review stream loses the complaint data; cutting earnings calls loses the incumbent's own accounting of the market.
- **When to stop widening the landscape?** When a new segment produces players that overlap the target's lines in a way no existing segment does. In the live run, the initial 26 players missed whole swaths (mid-market PMS, CMMS, labor marketplaces) — three additive sweeps took it to ~65 and changed two conclusions. Wide beats deep for the table.
- **Which price do you quote?** The downstream alternative the buyer replaces, per unit of the buyer's volume. Publish ranges, not points — pricing converges across segments, and the convergence itself is a finding (an opaque pricer in a transparent market is the outlier).
- **Is the niche real?** Dead competitors validate demand but change the pitch: position against the funded player's segment floor, and note why the dead ones died if the record shows it.

## Collaboration patterns

- `citation-landscape-audit` — the AI-visibility counterpart: that skill finds who gets cited for buyer questions; this skill prices and positions against the same competitive set.
- `third-party-profile-consistency` — the maintenance counterpart for the competitive data this skill collects: profiles and pricing move, so sweep claimed listings on the same cadence.
- `gtm/icp-and-tam.md` — the ICP definition for interview targeting comes from there; the 90-day problem interviews here feed the verbatim buyer language back.

## Key Principles

- Raw material first, questions second, bets third. Never the reverse.
- Parallel streams, structured outputs, source URLs on every row.
- One unverified number presented as verified poisons the whole brief — label everything.
- The strongest thesis must survive a deliberate destruction pass before it earns the word "recommendation."
