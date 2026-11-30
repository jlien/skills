---
name: geo-variant-testing
description: "Test the same prompt set across countries and compare API answers against the consumer apps — the two panel variants that change results most, and that most tracking skips."
version: 1.0.0
author: Jimmy Lien
license: MIT
metadata:
  hermes:
    tags: [aeo, aios, geo, testing]
    related_skills: [measurement, citation-landscape-audit, question-sourcing, third-party-profile-consistency]
---

# Geo Variant Testing

Credit: the workflow comes from [@spreadjam's AEO checklist](https://x.com/spreadjam/status/2126441489412808894) (Nov 2026), genericized.

Two properties of AI answers break naive tracking assumptions:

1. **The same question gets different answers in different countries** — retrieval pools, local competitors, and localized rankings all shift by market.
2. **API answers differ from the consumer apps** — different grounding, different search backends, different system prompts. A panel run only through APIs measures a product your buyers don't use.

The `measurement` skill runs the core panel. This skill adds its two variants: geography and app-vs-API parity. Skip them and your citation rates are numbers about a market you may not sell in, measured on a client nobody uses.

## Core Responsibilities

- Run the frozen prompt set from at least one non-home market and diff against home results
- Compare API-model answers against the same provider's consumer app for the same prompts
- Quantify the deltas so panel scores are interpreted with the right error bars
- Localize follow-up content where a market's answers diverge

## Workflow

### Phase 1: Pick the markets

1. Home market baseline you already have from `measurement`.
2. One to two additional markets — chosen by where customers are (sales data, referral geo in GA4), not by convenience. A market with one customer and no pipeline isn't a market, it's noise.
3. Keep the market list stable across cycles, like the prompt set itself.

### Phase 2: Run the geo variant

1. Execute the frozen non-branded prompt set against the same engines, from the additional market — VPN exit node or a geo-configurable API endpoint, applied consistently to every run.
2. Record per prompt per market: cited (yes/no), recommended (yes/no), which competitors appeared, which sources.
3. Diff against home: prompts where recommendation flips, competitors that only appear in one market, sources that only get cited locally.

*Completion:* a diff table; every flip has a market attached.

### Phase 3: Interpret the geo delta

- **You recommended at home, absent abroad** → retrieval sources are local-first; check whether any page of yours (or about you) exists in that market's language or on its local domains. If the market matters, localize — a translated comparison page beats waiting.
- **A different competitor wins abroad** → they have local presence you don't. Note it in the competitive landscape (`citation-landscape-audit`); don't fight it with home-market pages.
- **Same everywhere** → the question resolves from global sources; no market-specific action needed. Log it so future runs compare against a known invariant.

### Phase 4: Run the API-vs-app parity check

For a representative slice of the frozen set (10–15 prompts covering the main question classes):

1. Run each through the API (same model, parameters documented) **and** through the provider's consumer app.
2. Diff: cited sources, recommendations, and — the subtle one — **answer confidence and framing**.
3. Where they diverge, treat the **consumer app as ground truth for buyer-facing questions** (it's what buyers use), and the API as the scalable signal. Re-weight panel interpretation accordingly: an API-only miss on a prompt that the app answers correctly is not a real gap.

### Phase 5: Fold into the cadence

- Geo runs: quarterly, or after entering a new market.
- Parity checks: quarterly, or when a provider ships a notable model/search-backend change — parity is a moving target.
- Both produce deltas against the standing `measurement` panel, not separate dashboards.

## Decision Framework

- **Which variant first?** Parity, if your panel is API-only today — it corrects the numbers you already report. Geo, if you sell in more than one country.
- **VPN or infrastructure?** VPN exit nodes are fine for diffing *presence* (cited/recommended); for anything price- or availability-sensitive, prefer geo-configurable API endpoints or local infrastructure — consumer apps detect and degrade some VPN exits.
- **When does a geo delta demand action?** When the market has pipeline. A flip in a market you don't sell in gets logged, not chased.
- **API or app when they disagree?** App for buyer-facing truth, API for scale. Report both when they diverge; never silently average.

## Collaboration Patterns

- **`measurement`** — the base panel and its frozen set; this skill defines two extra run-modes over the same set. Nothing here replaces the weekly cadence.
- **`question-sourcing`** — harvest prompts per market from that market's own customers; the persona/country splits there are what makes Phase 2's diff meaningful.
- **`citation-landscape-audit`** — the per-market citation tables extend its landscape into "who wins *where*".
- **`third-party-profile-consistency`** — geo flips often trace to profiles localized differently per market; that sweep is part of the fix.

## Key Principles

- **Answers are local.** Same prompt, different country, different answer — panel results without market labels are half-data.
- **The app is what buyers use.** API-only panels drift from reality; check parity on a schedule, not once.
- **Deltas need pipeline to matter.** Chase the flips where you sell; archive the rest.
- **Same frozen set, new run-modes.** Variants only stay comparable if the questions don't move.
