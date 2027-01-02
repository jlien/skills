---
name: citation-landscape-audit
description: "Aggregate every URL AI answers actually cite for your prompt set, find the domains dominating citations in your niche, and reverse-engineer why AI trusts them."
version: 1.0.0
author: Jimmy Lien
license: MIT
metadata:
  hermes:
    tags: [aeo, aios, citations, competitive-analysis]
    related_skills: [aio, measurement, gsc-question-farming, citation-hub, skyscraper-approach]
---

# Citation Landscape Audit

Credit: the workflow comes from [@spreadjam's AEO checklist](https://x.com/spreadjam/status/2126441489412808894) (Nov 2026), genericized.

You know *whether* you get cited. This skill answers the next three questions: **who else** gets cited, **which domains** dominate the niche, and **why** the models trust them. The `aio`/`measurement` pair scores your own visibility per query; this skill aggregates the *sources side* of the same panel runs — the citations you already collected but never analyzed.

## Core Responsibilities

- Capture every URL cited across a frozen prompt set (from the `measurement` prompt-panel harness)
- Aggregate citations into a per-domain leaderboard for the niche
- Identify competitors appearing in answers that you weren't tracking
- Find questions where **nobody** gets recommended (white space)
- Reverse-engineer why the dominant domains win citations
- Turn the "best X tools" articles AI keeps quoting into outreach targets

## Workflow

### Phase 1: Harvest the citation set

1. Run the frozen prompt set from `measurement` across your web-enabled models.
2. For **every** response, save each cited URL — not just whether your domain appeared. Store per query: engine, cited URL, was the brand recommended in prose (yes/no).
3. Minimum viable corpus: 20 queries × 3 engines, run twice before analyzing. One run's citations are noise; two runs separate stable citations from one-off fetches.

*Completion:* a table with one row per (query, engine, cited URL).

### Phase 2: Aggregate into a domain leaderboard

1. Group citations by domain; count distinct queries and engines each domain appeared in.
2. Rank by breadth (queries covered), not raw count — a domain cited for 15 different questions beats one cited 20 times for two.
3. Mark domains you had never tracked as competitors — they are competitors now.

*Completion:* leaderboard with columns: domain, distinct queries, engines, brands recommended alongside.

### Phase 3: Reverse-engineer the winners

For each top-cited domain, open the pages actually being cited and score what they have that you don't:

- **Original data?** Benchmarks, surveys, pricing aggregates, public datasets (see the `citation-hub` skill — this is often the whole answer)
- **Comparison structure?** Honest X-vs-Y tables, alternatives pages, "best X for Y" splits
- **Extractability?** Answer-first openings, clean headings, one fact per line (the `aio` extraction layer)
- **Third-party trust signals?** Named authors, dates, methodology notes, citations of *their* sources
- **Age and freshness?** `dateModified` current, but domain history the model may have memorized

Write one sentence per winner: "Domain X wins `<query class>` because `<property>`."

### Phase 4: Find the white space

1. From the Phase 1 table, list queries where **no** brand was recommended in prose — citation happened, recommendation didn't.
2. These are the cheapest wins: the model is already fetching sources for the question but isn't confident enough to name anyone. Build the page that settles the question (comparison, pricing, use-case) and re-run.

### Phase 5: Get into the articles AI keeps quoting

1. Identify the handful of human-written pages that dominate citations ("best X tools" listicles, comparison posts, benchmarks).
2. Treat them as skyscraper-outreach targets with higher stakes: getting into the article the model quotes beats outranking it. Use the `skyscraper-approach` playbook — pitch a concrete addition (your data, a missing competitor row, a correction), not a link request. Do not add self-promotional citations on Wikipedia or Reddit to manufacture a source; see `seo/link-spam-policy`.
3. Log each target's status; re-check the citation table quarterly to see whether the article's citation share moved.

## Decision Framework

- **Citation vs recommendation?** Citations are the supply chain; recommendations are the outcome. Fix citations first (get fetched and quoted), recommendations second (be the confident answer).
- **A dominant domain you can't beat?** Don't compete head-on — get *into* it (Phase 5) or build the white-space page the domain doesn't cover.
- **Query with zero citations at all?** The model likely answers from training data — the question is un-answerable by retrieval in its current phrasing. Rephrase toward questions that force sources (pricing, recent, comparison).
- **How often re-run?** Fold into the `measurement` panel cadence (weekly runs, quarterly landscape re-aggregation).

## Collaboration Patterns

- **`measurement`** — owns the prompt-panel harness; this skill consumes its citation output. Don't duplicate the runner.
- **`aio`** — owns making your pages citable; apply its extraction layer to the gaps Phase 3 exposes.
- **`citation-hub`** — the play if Phase 3 shows winners have original data and you have none.
- **`skyscraper-approach`** — the outreach mechanics for Phase 5.
- **`seo/link-spam-policy`** — paid placements, user-generated citations, and other link tactics that do not belong in this outreach. Last verified 2027-01-01.
- **`gsc-question-farming`** — sources the queries that feed the panel in the first place.

## Key Principles

- **Citations are data you're already collecting.** The panel run you use for scoring is the same run that maps the landscape — no extra cost, only extra parsing.
- **Breadth beats volume.** A domain cited across many distinct questions owns the niche; count queries, not mentions.
- **The untracked competitor is the finding.** If a domain appears in answers before it appears in your competitor spreadsheet, your tracking was the gap.
- **Zero-recommendation queries are the cheapest wins.** The model is already looking; nobody has given it a confident answer yet.
