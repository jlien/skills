---
name: question-sourcing
description: "Source the real questions buyers ask AI from sales calls, support tickets, Reddit and reviews — then split them by persona, budget, country, and jargon-vs-plain-language before they enter the prompt panel."
version: 1.0.0
author: Jimmy Lien
license: MIT
metadata:
  hermes:
    tags: [aeo, aios, research, voice-of-customer]
    related_skills: [measurement, gsc-question-farming, content-gap-analysis, icp-seo-inventory, citation-landscape-audit]
---

# Question Sourcing

Credit: the workflow comes from [@spreadjam's AEO checklist](https://x.com/spreadjam/status/2126441489412808894) (Nov 2026), genericized.

The prompt panel is only as good as its question set — and questions mined from search data are systematically wrong in one way: **people google one way and ask AI another.** Search is keywords; prompts are full sentences with context ("I have a 12-person team and budget of X, which…"). The richest source of real prompts isn't search logs, it's the words customers already said out loud. This skill builds and segments the question set; the `measurement` skill runs it.

## Core Responsibilities

- Harvest buyer questions from sales calls, support tickets, Reddit, reviews, and community threads
- Convert each into a realistic AI prompt (context-rich sentences, not keywords)
- Test industry jargon against plain buyer language — keep the phrasing buyers actually use
- Split the set by persona, budget, country, and use case
- Separate branded from non-branded prompts so discovery scores stay honest

## Workflow

### Phase 1: Harvest from the five veins

Work each source for *verbatim* questions — the phrasing is the payload:

- **Sales calls** — the exact words prospects use to describe their problem, and the questions that stall the deal. Pull from recordings/transcripts, not the CRM summary fields.
- **Support tickets** — confusion questions ("how do I", "why doesn't it", "can it"), which are exactly the prompts a pre-sale buyer asks too.
- **Reddit and forums** — search your category, competitors' names, and the job-to-be-done across relevant subreddits and communities. Save threads where people *ask for recommendations*: those are live AI-prompt transcripts.
- **Review sites** — the "what it does well / what it lacks" prose in G2, Capterra, app-store reviews reveals the comparison axes buyers actually score.
- **Chat transcripts** — site chat and email pre-sale threads, if you have them.

Log each as: verbatim quote, source, persona, stage (pre-sale / in-use), date.

### Phase 2: Convert to prompts

Turn each quote into a question shaped the way the person would type it into an assistant — full sentence, context included, no keywords:

- Ticket: "export doesn't include custom fields" → *"I exported my data and the custom fields were missing — is there a way to include them?"*
- Review: "great for small teams, pricey at scale" → *"What's the best `<category>` tool for a 10-person team, and does pricing hold up as you grow?"*

Write 5–15 prompts per vein. Keep the customer's words for the load-bearing nouns; resist translating into your marketing vocabulary.

### Phase 3: Jargon vs buyer language

For each core concept, write both variants:

- Industry jargon: what your team and competitors call it
- Plain buyer language: what a customer calls it

Run both against the engines and compare answers. Where answers differ, you've learned which phrasing the models resolve well — and which one your pages must use to be found by it (feed findings to the `aio` extraction layer). Keep **both** variants in the frozen set; the delta is the measurement.

### Phase 4: Segment the set

Split prompts along the axes that change answers:

- **Persona** — the role asking (the admin vs the exec vs the practitioner)
- **Budget** — "cheap", "enterprise", unstated
- **Country/locale** — same question, different markets (answers change by country; see the geo note in `measurement`)
- **Use case** — the 3–5 jobs buyers actually hire the product for

Not every prompt needs every axis — segment the ones where sales calls showed real divergence.

### Phase 5: Brand-separate and freeze

1. Tag each prompt branded (contains your or a competitor's name) or non-branded.
2. **Keep branded prompts out of discovery scores** — "is `<you>` good at X" measures memorized reputation, not discoverability. Use them only for the branded audits (`ai-misinformation-correction`).
3. Freeze and version the non-branded set — comparability across runs beats size (the `measurement` rule). New harvests queue for the next version, they don't edit the live set.

## Decision Framework

- **Which vein first?** Sales calls. Prospect words in the first five minutes of a call are closer to real prompts than anything in your analytics.
- **Verbatim or cleaned-up prompts?** Verbatim first pass, light cleanup only for grammar. A prompt too polished is a prompt nobody would type.
- **Jargon or plain language on the page?** Whichever the buyers used in the harvest — that's what they'll prompt with. Test both; publish the winner; keep the loser in the panel to watch the delta.
- **How many prompts is enough?** 30–50 non-branded across the segments, frozen. Growth comes from segment splits, not raw count.

## Collaboration Patterns

- **`measurement`** — owns the panel harness, engines, scoring, and cadence; this skill owns set construction. Hand off a frozen, tagged, versioned set.
- **`gsc-question-farming`** — the search-data complement: 7+ word GSC queries are the closest *search* signals to prompts. Use it for volume confirmation; use this skill for the phrasing search data can't give.
- **`content-gap-analysis`** — clusters search queries by topic; its clusters are a good skeleton for organizing the harvested prompts.
- **`icp-seo-inventory`** — the persona/use-case splits here should match the ICP definitions there, so the panel and the content map measure the same buyers.
- **`citation-landscape-audit`** — consumes the same panel runs; the question segmentation makes its landscape table cut by persona and market.

## Key Principles

- **Buyers don't prompt like they search.** Keyword-derived question sets measure the wrong dialect; harvest where people spoke in sentences.
- **Verbatim or nothing.** Paraphrase into marketing-speak and the panel stops measuring the buyer.
- **Jargon is a hypothesis, plain language is the default.** Test the pair; the delta is the finding.
- **Branded prompts measure reputation, not discovery.** Separate them or your discovery score is fiction.
