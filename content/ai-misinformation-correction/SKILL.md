---
name: ai-misinformation-correction
description: "Find and fix what AI says wrongly about your company: audit branded prompts for wrong prices and made-up features, trace each false claim to its source page, and correct it at the origin."
version: 1.0.0
author: Jimmy Lien
license: MIT
metadata:
  hermes:
    tags: [aeo, aios, misinformation, brand-safety]
    related_skills: [aio, measurement, citation-landscape-audit, third-party-profile-consistency]
---

# AI Misinformation Correction

Credit: the workflow comes from [@spreadjam's AEO checklist](https://x.com/spreadjam/status/2126441489412808894) (Nov 2026), genericized.

AI answers about your company are written from pages you don't control. When they're wrong — an old price, a feature you killed, a claim nobody made — the fix is never "prompt the model." You find the page the model read and correct it there. This skill is the correction loop; the `measurement` skill's panel only tells you *that* something is wrong.

## Core Responsibilities

- Run branded prompt audits (pricing, features, comparisons, identity) across engines
- Classify each error: stale source, third-party invention, or identity confusion
- Trace every false claim back to the specific URL the model drew from
- Correct at the origin: your page, a third party's page, or the profile sites
- Verify the correction by re-running the prompt after sources refresh

## Workflow

### Phase 1: The branded prompt audit

Run a fixed branded prompt set — freeze and version it like any panel (see `measurement`) — across your engines:

- **Pricing**: "How much does `<product>` cost?" / "Is `<product>` free?"
- **Features**: "Does `<product>` do `<X>`?" — include features you removed and features competitors have that you don't (the invented-feature trap)
- **Limits**: plan caps, usage quotas, integration availability
- **Identity**: "What is `<product>`?" — watch for the model describing a different company with a similar name, or merging you with one
- **Comparisons**: "`<product>` vs `<competitor>`" — wrong winner claims cut both ways; a comparison where the model credits you with the competitor's strengths is also misinformation

Score each answer: correct / outdated / fabricated / confused-identity. Log engine, date, and the exact claim.

*Completion:* an error table with one row per wrong claim, its class, engine, and date.

### Phase 2: Trace every error to its source

For each wrong claim, ask the model **which sources it used** (or read the citations panel from the `measurement`/`citation-landscape-audit` runs). Then triage:

1. **Your own page** says something different or outdated → fix is yours; go to Phase 3.
2. **A third-party page** (blog, listicle, review site, docs of an integration partner) has the stale or wrong fact → correction outreach; go to Phase 4.
3. **No source says it** — the model confabulated or pulled from training-data memories → check whether any authoritative page states the correct fact *extractably*; if none, the fix is publishing one (Phase 3), not arguing with the model.
4. **Identity confusion** → the fix lives in consistent entity signals, not one page: see `third-party-profile-consistency`, and make your own site's organization schema unambiguous (`aio`).

### Phase 3: Correct your own layer

- Update the wrong page(s): prices, feature tables, plan limits — with visible dates (`dateModified`).
- Prefer a dedicated, extractable pricing/features page over prose mentions. One fact per location; contradictory mentions on multiple pages is a common cause of the model "averaging" two prices.
- If the model invented a feature, publish an explicit features list that includes what you **don't** do where the confusion is likely — a plain "X vs Y" or "what we don't support" section closes fabrication gaps faster than silence.
- Re-run the branded prompts after recrawl (days, not hours).

### Phase 4: Correct third parties

1. Find a human contact for the page (author byline, site contact, repo issues for open-source docs).
2. Send a short, factual correction: the exact claim, the correct fact, a link to your authoritative page. No legal tone; authors fix typos they can verify in one click.
3. Track open corrections like outreach: page, contact, sent date, outcome. Re-ping once after two weeks, then let it go and re-check next audit cycle.
4. Review sites (G2, Capterra, app stores) have their own claim-update flows — that path is covered in `third-party-profile-consistency`.

### Phase 5: Verify and re-run

Re-run the full branded prompt set after each correction cycle. An error isn't closed because the source was fixed — it's closed when the answers changed. Expect multi-week lag: retrieval sources refresh faster than training-data memories.

## Decision Framework

- **Which errors first?** Ones costing money or trust: wrong current prices, "does X" answers where X is your core feature, identity confusion. Cosmetic wording drift — never.
- **Fix the source or publish a new one?** If an authoritative extractable page stating the correct fact exists anywhere, get the model to it (update, correct, cross-link). If none exists, write it — you're the only one who will.
- **Competitor advantage in a comparison answer?** Correct it the same way — but check your own comparison pages aren't the source of *their* misinformation exposure. Honesty compounds.
- **When is it done?** A claim is closed when re-runs across engines return correct answers twice in a row. Then move it to the monitoring list (next audit cycle) — sources drift again.

## Collaboration Patterns

- **`measurement`** — the panel harness and branded-prompt cadence; this skill adds the error taxonomy and correction loop to its output.
- **`third-party-profile-consistency`** — profile-site claim updates and the entity-consistency layer that prevents identity confusion.
- **`citation-landscape-audit`** — same citation harvest, different question: it maps who wins; this skill audits what they say about you.
- **`aio`** — the extraction/structured-data layer that makes your corrected facts the easiest ones to quote.

## Key Principles

- **Never argue with the model.** Correct the source; the answer follows.
- **Errors have three origins** — your stale page, someone else's stale page, or no page — and each has a different fix. Diagnose before editing.
- **Fabrications close with explicit pages, not corrections.** If no extractable statement of the true fact exists, writing one *is* the fix.
- **Closed means re-verified, not fixed-at-source.** The correction loop ends at the answer, not the edit.
