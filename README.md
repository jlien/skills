# Skills Repository

This repository contains specialized agent skills for various roles and workflows.

## Skills

### Core Development

- **Ruby-on-Rails.md** - Rails development with BDD, planning, and automated code review
- **code-review/SKILL.md** - Agent-era review process (from the Claude Code team's practice): layered checks (verify-before-review, AI review, blocking security review, risk-tiered human approval), REVIEW.md guidance, findings protocol (Important/Nit/Pre-existing), convergence rules to break agent author/reviewer loops, and where humans stay in the loop
- **ruby-on-rails/crap.md** - CRAP (Change Risk Anti-Patterns) triage: Savoia's comp² · (1 − cov/100)³ + comp score per method from RuboCop cyclomatic complexity + SimpleCov coverage, act per quadrant (spec missing branches, extract the method), escalate to mutation testing
- **ruby-on-rails/mutation-testing.md** - mutant: Ruby mutation testing — mutant-rspec/rails config, subject expressions, Rails hooks (eager load + per-worker DB isolation), incremental CI discipline, handling alive mutants, commercial-license caveat
- **Project-Management.md** - Blocker tracking, dependency management, and status updates

### Software Engineering

- **software-engineering/package-layering.md** - Force the package graph before the code (Matt / tantaman): agent generates a package graph with layers as a file artifact, layers must never invert (enforced in CI via dependency-cruiser / eslint-plugin-boundaries / import-linter), iterate on the graph until layering holds, then write code; covers fan-in / blast-radius / dependency-cone rankings, drift re-scans against declared layers, and where the graph check slots into the `code-review` stack and `software-factory` code-map context
- **software-engineering/architecture-drift-agent.md** - Scheduled agent that diffs the declared package-layer artifact against the real import graph: per-PR lint gate for inversions plus a periodic scan for staleness (moved packages, cross-layer matrix deltas, cone growth), ranked by blast radius, with re-baseline rules for when the code outgrows the declaration
- **software-engineering/architecture-review-agent.md** - Per-PR review agent that loads the layer artifact + drift log and judges dependency changes structurally: five ordered checks (undeclared package, inversion, hub-bound edge, layer-crossing move, no-op pass), findings carry graph evidence, converges when graph and code agree

### Product & Technical Leadership

- **CPO.md** - Chief Product Officer: strategic direction, market analysis, and roadmap
- **CTO.md** - Chief Technology Officer: technical strategy, architecture, and team leadership
- **Product-Manager.md** - Product backlog management, requirements, and execution
- **ai-transformation/** - AI-native transformation playbook for PE-backed companies, in the order that works: paid AI seats with budgets and daily-user champions (people), one source of truth and read-first agent access (data), one workflow with one owner and a dollar number, golden set, shadow mode, human approval on money and customers (workflows), single gateway with logs/budget/kill switch (guardrails), and small shipping teams where every PR gets the same checks (engineering). Skip the boring half and you end up with 40 pilots and nothing in production. Eight companion checklists (`agent-objectives.md`, `agent-data.md`, `agent-security.md`, `agent-evals.md`, `agent-oversight.md`, `agent-ops.md`, `agent-governance.md`, `agent-roles.md`) expand the same author's enterprise-agent readiness list — the 72 items an agent needs before it mutates a system of record, plus the 13 human roles it still assumes exist — into per-domain audit guides. A later deHaym post on deterministic-code guardrails adds the credential-free ephemeral sandbox, OBO federated identity, PII tokenization with rehydration, the pre-approved MCP tool registry, DRY_RUN-by-default shipping, and overrides-as-test-cases
- **software-factory/** - The 10 parts of a software factory (Mar deHaym): intake with code-checkable acceptance criteria, human-approved spec, budgeted orchestrator, disposable sandbox, self-hosted model gateway, code-map context, CI-owned gates, git-versioned prompts with evals, session-to-epic measurement, and metadata-only seat tracking. Build the platform (gateway, measurement, gates, evals) before the agent; what stays with people (architecture, greenfield, big refactors, discovery) is named; rent-vs-own test: stop paying the vendor, does it keep running? Companion to `ai-transformation/`. Nine companion checklists (`factory-intake.md`, `factory-runs.md`, `factory-gateway.md`, `factory-security.md`, `factory-verification.md`, `factory-evals.md`, `factory-observability.md`, `factory-ops.md`, `factory-roles.md`) expand the same author's 125-item readiness list — everything the factory needs before its first PR on real code — into per-layer audit guides

### Frontend & Design

- **design-system/** - Design tokens, component API conventions, accessibility baselines, and Tailwind mapping (framework-agnostic; basis for the Rails ViewComponent skill)
- **hotwire-crud/** - Canonical admin CRUD: table index, row opens Show, Edit/Delete in the last column, Show edits via turbo-frame modal, nested records as tables on the parent
- **tailwind/** - Tailwind CSS configuration, customization, composition patterns, and common pitfalls

### Marketing & Growth

- **seo/** - Technical & on-page SEO: metadata, canonicals, sitemaps/robots, JSON-LD structured data (incl. video), Core Web Vitals, and internal linking
- **content/aio/** - AI / answer-engine optimization: get cited by ChatGPT, Perplexity & Google AI Overviews via extractable answer blocks, `FAQPage` schema, `llms.txt`, and a deliberate AI-crawler policy
- **content/aio/measurement.md** - Measure AI visibility (the tracking counterpart to aio): AI referral traffic in GA4, a prompt-panel harness for citation-rate & share-of-voice across web-enabled models, AI-crawler log coverage, and GSC as a proxy — with a runnable Perplexity-first panel script
- **content/aio/google-ai-search-guide.md** - Google's official stance on generative AI search (2026-07): RAG grounding + query fan-out, non-commodity content as the main lever, the official ignore-list (llms.txt, chunking, AI-rewrites, inauthentic mentions, AI-required schema), GSC's Generative AI performance report, and agentic readiness — the counterpoint that scopes the `aio` tactics for Google specifically
- **seo/backlinks.md** - Top 50 high-quality backlink sources organized by tier (editorial/media, Web 2.0, document sharing, image/video, bookmarking, business/directory), with DA scores, dofollow status, and best-use guidance
- **seo/link-building-strategy.md** - Tactical execution playbook: broken link building (Moving Man Method), digital PR with localized data, guest posting for the Citation Core, unlinked brand mentions, outreach templates, and case studies
- **seo/citation-hub.md** - Citation Hub tactic: earn links passively by publishing a primary-sourced statistics hub (50+ verified stats, question-style headings, quotable Key Takeaways block) that writers and AI engines cite by reflex — no outreach
- **seo/indexing-and-freshness.md** - Faster discovery/recrawl: IndexNow (Bing/Yandex — Google isn't a participant), why the sitemap-ping and general Indexing API are dead, honest sitemap `lastmod` (incl. section indexes), and video sitemaps (`<video:video>`)
- **seo/url-consistency.md** - One canonical URL form per page: the four-version duplicate-site problem (www/non-www × http/https), why it splits crawl budget and link equity, and the fix order — server-level 301s, matching canonicals and internal links, redirect-free sitemap, citation alignment, and GSC "Page with redirect" cleanup
- **seo/thin-page-audit.md** - Why pages get crawled but not indexed ("Crawled/Discovered – currently not indexed"): sample live pages, measure per-template main-content words + unique-text coverage, and thicken thin templates (transcripts, FAQ, unique prose); GSC Pages report as ground truth
- **seo/search-engine-submission.md** - First-time indexation across engines: which submission channel exists per engine (Google GSC, IndexNow bulk for Bing/Yandex, Brave's submit-url form with its silent per-IP rate limit, Apple's robots-only path) and the bulk-initial-submission playbook — robots/sitemap prep, IndexNow ≤500-URL batches, homepage-seed submission, 3-day-later GSC coverage audit
- **seo/self-hosted-seo-data.md** - Replacing a SERP-vendor subscription with a self-owned SQLite store: free GSC rank sync (service account), AI-visibility mention rate via your own inference box, niche seed-list backlink diffing, competitor sitemap inventories, and Wayback/Common Crawl CDX backfill — plus the build-vs-pay decision framework for web-scale data
- **content/paid-ads/** - SaaS paid ads framework: Google Ads bottom-of-funnel keyword + phrase match bidding, Facebook Ads 20-creative/week testing cycle, landing page matching, and ROI measured by CAC vs LTV. Companion `competitor-tag-recon.md` reads a competitor's public GTM container (`gtm.js?id=GTM-…`) to inventory their Google Ads accounts (`AW-`), tracking/retargeting stack (LinkedIn, 6sense, Clearbit, HubSpot), and the conversion events they optimize for
- **content/llm-artifact-sweep/** - QA sweep for LLM-generated copy before it ships: regex artifact patterns (instruction leakage, placeholders, doubled words, truncation), language-bleed checks, a full read of the rendered page, and a post-deploy re-sweep of the live URL
- **content/llm-output-deslop/** - Deslop pass for LLM-generated prose: the ten rhetorical tics (negation-first reveal, abstraction agency, straw-man knockdown, fragment cadence, ...) with tells and rewrite rules — the stylistic layer the regex-based `llm-artifact-sweep` can't see
- **content/content-gap-analysis/** - SEO content gap analysis from live GSC/GA4 data (service-account auth, no CSV exports needed): clusters queries into topic groups, then flags missing content, striking-distance (pos 8-20), underperforming CTR vs the site's own position bands, and answer-style/AI-citation opportunities; outputs a prioritized cluster table + top-5 new pages + top-5 quick wins. Companion `gsc-ga4-data-access.md` holds the live-verified pull recipes (JWT auth, search-analytics + runReport endpoints, row caps)
- **content/gsc-question-farming/** - Mine GSC for question-shaped queries and turn them into on-page Q&A that AI answers cite: two regex filters (7+ word queries, question-word queries of any length), a three-way triage (improve the ranked page / rewrite the title / write new), one query per edit, and a verification checklist. Companion to `content/content-gap-analysis/` (which clusters the data) and `content/aio/` (which makes pages extractable)
- **content/gsc-page2-recovery/** - Recover page-2 rankings from GSC data: keywords ranking 10-30 that the ranking URL doesn't fully cover get the missing section (H2, paragraph, FAQ) added additively on the page Google already trusts, reindexed, and re-run on a 28-day cadence; outputs a prioritized opportunity CSV. Sibling lane to `content/gsc-question-farming/` (that one mines question-shaped queries for AI citations; this one recovers impressions)
- **content/question-sourcing/** - Build the AI-prompt question set from where buyers actually speak in sentences: sales calls, support tickets, Reddit, reviews; jargon-vs-plain-language testing; persona/budget/country/use-case splits; branded prompts kept out of discovery scores. Feeds a frozen, versioned set to the `content/aio/measurement.md` panel
- **content/citation-landscape-audit/** - Aggregate every URL AI answers cite across the panel runs into a per-domain leaderboard: find competitors you weren't tracking, questions where nobody gets recommended, why the dominant domains win, and turn the "best X tools" articles AI quotes into outreach targets
- **content/ai-misinformation-correction/** - Find and fix what AI says wrongly about the company: branded prompt audits (wrong prices, made-up features, identity confusion), trace each false claim to its source page, correct at the origin (own page, third-party outreach, or publish the missing extractable fact), and close only when re-runs are correct twice in a row
- **content/third-party-profile-consistency/** - Sweep G2, Capterra, GitHub, directories and app stores for outdated pricing/features or inconsistent descriptions; define one canonical entity block, update claimed profiles through the front door, correct unclaimable ones, and resolve name collisions with deliberate qualifiers
- **content/devtool-agent-readiness/** - Test whether coding agents can install and use your SDK from docs alone in a clean sandbox: the execution harness (install/auth/first-call/real-task failure log), the stale-example and deprecated-call hunt agents copy verbatim, agent-executable setup instructions, and re-test per release
- **content/geo-variant-testing/** - Two panel run-modes most tracking skips: run the frozen set from other countries (answers change by market — diff citations, competitors, and sources) and compare API answers against the consumer apps (the app is what buyers use); quarterly, folded into the standing panel
- **gtm/** - GTM operating system for a B2B company past PMF (Alex Vacca): the full domain map — RevOps, ICP/TAM, signals, scoring, data/enrichment, outbound, inbound, content, ABM, partnerships, community, AEO, AI agents, reporting — organized by workflow instead of tool, with numbered "1" entries as single sources of truth and one leaf = one procedure. Ships with 13 companion files (one playbook per section: `revops.md`, `icp-and-tam.md`, `signals.md`, `scoring.md`, `data-and-enrichment.md`, `outbound.md`, `inbound-and-pipeline.md`, `content.md`, `abm-and-paid-ads.md`, `partnerships.md`, `community.md`, `ai-agents.md`, `reporting.md`); the AEO/SEO/paid-ads leaves already live in `content/aio/`, `seo/`, `content/paid-ads/`. Companion `discovery-calls.md` adds the call-structure layer the map implies but doesn't cover (OLDCARTS discovery framework, credited to Shimmy Savitsky)
- **pagespeed/** - Run PageSpeed Insights / Lighthouse, read field (CrUX) Core Web Vitals before lab scores, and turn the results into a ranked fix list — with a companion `audit-triage.md` catalog that separates real, first-party, metric-moving findings from third-party / already-passing / negligible noise

### Security

- **security/web-pentest/** - Ethical-hacking agent for testing your own web apps: phased methodology (recon → surface mapping → OWASP Top 10 → APT-grade deep pass → report), an exhaustive local toolchain (`toolkit.md`), a concrete OWASP test checklist (`owasp-web-checklist.md`), authenticated-area testing — sessions, IDOR, privilege escalation, auth-flow abuse, CSRF (`authn-authz.md`), an API-layer checklist — BOLA, mass assignment, GraphQL, resource abuse (`api-testing.md`), a source-assisted white-box pass — route/guard maps, config review, secret sweeps, lockfile verification (`white-box.md`), state-actor tradecraft emulation — APT29/APT28/Lazarus patterns: edge-appliance CVE exposure, credential-attack realism, business-logic races, supply chain, exploit chains, detection validation (`apt-ttps.md`), a remediation/retest loop — verified-done criteria, fresh evidence, risk acceptance (`remediation.md`), and an evidence-based findings report (`report-template.md`). Guardrails first: written scope file, authorized targets only, no destructive payloads, rate-limited, verified findings. Complements the `code-review/SKILL.md` blocking security review — that covers code, this covers the running app

### Process & Systems Analysis
- **theory-of-constraints/** - A team of TOC specialist agents: Constraint-Finder locates the binding constraint with falsifiable evidence (capacity vs. policy vs. market); Five Focusing Steps runs Exploit → Subordinate → Elevate → Repeat; the Thinking Processes agents reason with sufficiency logic — Current Reality Tree (many UDEs → one root cause), Evaporating Cloud (dissolve speed/quality-type conflicts, no compromise), Future Reality Tree with Negative Branch Reservation (prove the fix, trim what it breaks first); Transition Tree turns the fix into an obstacle-driven plan; Throughput Accounting scores decisions in T/I/OE. Entry point routes by engagement stage; wired into the CTO/PM org chart.

### Agent Workflow

- **Agent-Writing-System.md** - Orwell's six rules from "Politics and the English Language" (1946): short words, active voice, cut the fluff, fresh language, plain English. Paste into CLAUDE.md / AGENTS.md for instant writing quality.
- **goal/** - Long-horizon goal-mode persistence with `goal.md`, audit discipline, and budget awareness (modeled on Codex CLI's `/goal`)
- **llm-as-a-verifier/** - Verification as a scaling axis: continuous, probabilistic scoring (`select` best-of-N, `compare` pairs, `track` progress) replaces coarse 1-5 judging; used to rank candidate implementations and monitor long refactors (arXiv 2607.05391)
- **common-qa/** - Common QA as a standing 25-scenario checklist, not a launch-only gate: auth edge cases, empty/invalid form submissions, upload limits, double-click and refresh-during-transaction, slow-network and mid-action disconnects, keyboard-only navigation, 404s and empty states, transactional emails, error logging, console data leaks, post-logout access revocation, and backup restore. Document every failure, rank by severity, fix nothing until the plan is approved; re-run affected sections after any auth/forms/payments/infra change. Pairs with `launch-qa` at ship time
- **launch-qa/** - Launch QA via five simulated first-time users (impatient, skeptic, mobile, non-native English speaker, breaker): five parallel browser subagents walk landing → first success and screenshot every confusion, findings merge ranked by how many users hit each, one-pass fix, rerun to prove it
- **simulated-customers/** - Pre-test an idea, price, or copy with simulated customer personas instead of market research: role-play one specific person, show the artifact verbatim, collect unfiltered written reactions, convert text to intent in a separate pass (Semantic Similarity Rating, arXiv 2510.08338 — ~90% of real test-retest reliability across 57 surveys / 9,300 human answers). Tests whether a persona would WANT it and at what price; pairs with `launch-qa`, which tests whether the flow works
- **agent-teams/** - One coordinator agent runs a small team of specialist agents as a single accountable operation: live task board, bounded work orders (mission, artifact, acceptance test, evidence, deadline, stop condition), approval-gated actions, and a five-condition completion gate that reports exact partial status instead of "done". Copyable 13-section XML prompt template (Michael Nicolls / xAI "Grok Bot / Prompt Sheet", 01/2026). One-off alternative to `software-factory/`; its verification pass pairs with `llm-as-a-verifier/`
- **dnc-complaint/** - File FTC Do Not Call registry complaints in bulk from spam-call screenshots: vision extraction of call-log rows, title-line contact screening, the verified donotcall.gov wizard field map (JS-driven AJAX, instant-submit step 2), and the silent-429 rate-limit trap with pacing and resume-from-JSON
- **creative-agent-personas/** - Get more divergent ideas from a model with a two-round, two-agent dialogue and one tested persona on the agent that answers last: extroverted, antagonistic, conscientious, emotionally stable, open to experience (Big Five E+ A− C+ N− O+). From a Toyota Central R&D Labs study that raced all 1,024 persona pairs on the two-agent Divergent Association Task (arXiv 2612.11008): 17 of 18 surviving pairs used that persona, the first agent's persona did not matter, and the gain held on persona-sensitive models only. Pairs with `agent-teams/` (coordination, not ideation) and `llm-as-a-verifier/` (scoring what it produces)

### 3D Printing

- **3d-printing/** - Programmatic mesh CAD without CAD software: parse STL/3MF, measure real geometry in a derived design frame, build mating parts (flanges, enclosures, bolt bosses) with trimesh + manifold3d booleans, verify by numeric clash checks before handoff. Includes `case-study-rack-enclosure.md` (3-iteration bolt-down tub build with iteration log) and `destaco-rack-reference.md` (measured geometry of the rack the case study used, for future lid/panel work).

## Usage

These skills are designed to be read by AI agents to understand role-specific responsibilities, workflows, and best practices. Each skill provides:

- Core responsibilities and accountabilities
- Decision-making frameworks
- Collaboration patterns with other roles
- Key principles and best practices
- Integration points with tools and processes

## Contributing

When creating new skills or updating existing ones, follow the established pattern:

1. Clear title and one-line summary
2. Core responsibilities section
3. Detailed workflows and processes
4. Decision frameworks
5. Collaboration patterns
6. Key principles

## Related

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Agent Skills](https://clawhub.ai)
