---
trigger: Google AI optimization guide, AI Overviews, AI Mode, query fan-out, RAG grounding, llms.txt myth, chunking myth, AEO vs SEO, GEO, generative AI search visibility, Search Console generative AI report, agent-friendly website, Universal Commerce Protocol
---

# Google's Official Guidance on Generative AI Search (2026)

Credit: distilled from [Google Search Central — "Optimizing your website for generative AI features on Google Search"](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) (last updated 2026-07-10).

This is Google's own position, so it overrides any third-party AEO/GEO advice where they conflict — including two tactics the sibling `aio` skill recommends. Use this skill to scope what Google actually rewards and what it explicitly ignores; use the `aio` skill for the citation playbook aimed at ChatGPT/Perplexity-class answer engines.

## How Google's AI features pick sources

- **RAG (grounding):** AI Overviews and AI Mode retrieve pages from the *core* Search index via normal ranking, then generate a response grounded in them with clickable links. If a page is indexed and snippet-eligible in Search, it's eligible for AI features — there is no separate AI submission path. (Indexing is never guaranteed.)
- **Query fan-out:** the model fires concurrent related queries around the user's question ("how to fix a lawn full of weeds" → "best herbicides for lawns", "remove weeds without chemicals"). A page can get cited for a fan-out query it never explicitly targeted, so covering a topic's facets matters more than exact keyword matches.
- **"AEO"/"GEO" = SEO:** Google's official line is that optimizing for its generative AI features is just SEO. Be skeptical of services selling either term as something new.

## What actually matters (per Google)

1. **Non-commodity content with a unique point of view** — the single biggest lever, in Google's own words "more than any of the other suggestions in this guide." First-hand experience, original data, expert takes. A summary of what everyone else already said is invisible: the AI already has that from a dozen sources.
2. **People-first organization** — clear headings, paragraphs and sections; write for readers, not for the model.
3. **High-quality images and video** — AI features pull in relevant images and video, so media on a page is extra surface area beyond text links.
4. **Plain technical health** — crawlable, indexable, snippet-eligible; verify in Search Console; reduce duplicate content. Semantic HTML helps screen readers but "don't worry about perfect code." Follow JS SEO if the content is client-rendered.
5. **Business/product data** — Merchant Center feeds and Google Business Profiles feed product and local info into AI responses.
6. **Don't overproduce.** Spawning a page per fan-out variation to game rankings violates the scaled-content abuse policy — and fails anyway, since Google claims relevance matching without exact keyword matches.
7. **Agentic readiness (emerging).** Browser agents read rendered pages, DOM, and the accessibility tree; the agent-friendly best practices guide and protocols like Universal Commerce Protocol (UCP) are worth tracking if agents will transact with your site.

## What Google says to ignore

- **`llms.txt`** — Google Search ignores it; it neither helps nor hurts rankings there. **Keep publishing it anyway** (see `aio/SKILL.md` Phase 4): assistant-style engines and crawlers do read it, it costs nothing to maintain, and Google's stance doesn't transfer to other platforms.
- **"Chunking" content** — no requirement to break content into small pieces; no ideal page length.
- **Rewriting for AI** — no special AI-friendly register; models handle synonyms and intent, so chasing long-tail phrasings is unnecessary.
- **Inauthentic "mentions"** — spam systems filter them; they don't move AI features.
- **Structured data for AI** — no schema is required for AI features (keep existing markup for rich results).
- **Third-party tools claiming "internal" Google metrics** — none exist.

## Measurement

- The **Generative AI performance report** in Search Console is the ground truth for impressions/clicks from AI Overviews and AI Mode (and Discover). Check it before and after any content change.
- No third-party tool can see Google's internal systems; treat their "AI visibility scores" as directional at best.

## Decision Framework

- **Tempted to build a page per fan-out query?** Ask: "would a visitor find this satisfying, or is it the same commodity content reworded?" If reworded, don't build it — cover the facet inside the stronger page instead.
- **Is tactic X worth it for Google?** If X is on the ignore list above, no. Spend the time on unique content or technical health instead.
- **Do the `aio` tactics still apply?** For ChatGPT/Perplexity-style engines, yes — that skill remains the playbook. For Google specifically: crawlable, snippet-eligible, unique-POV content is the whole game; answer-blocks and `FAQPage` markup are harmless but not the lever Google names.
- **Where to check first?** Search Console: indexing coverage, then the Generative AI performance report — before writing anything new.

## Collaboration Patterns

- **`content/aio/SKILL.md`** — the answer-engine citation playbook (extractable answer blocks, crawler policy, llms.txt for assistants that read it). This guide is its Google-specific counterpoint: it scopes which of those tactics Google rewards and which it ignores.
- **`seo/SKILL.md`** — the foundational practices Google says carry over unchanged (crawlability, snippets, page experience, dedupe).
- **`content/content-gap-analysis/SKILL.md`** — GSC-derived content gaps; the query clusters it flags are the fan-out surfaces.
- **`pagespeed/`** — the page-experience work Google names (device rendering, latency, main-content clarity).
