---
trigger: competitor tracking, GTM container ID, GTM-, google tag manager competitor, gtm.js container, AW- conversion id, google ads account ids, competitor conversion events, demo_booked event, retargeting stack, clearbit 6sense hubspot linkedin insight tag, what are competitors optimizing for, competitor paid ads intelligence
---

# Competitor Tag Recon — Read Their Tracking Setup From Their Own Container

A competitor's measurement stack is publicly fetchable: their own website has to load it, so nothing blocks you from loading it too. One view-source plus one URL gives you their entire tracking setup — which ad accounts they run, which tools identify their buyers, and the exact conversion events they pay Google to find more of.

Credit: this comes from [Waqas (@googlewaqas)'s post on X](https://x.com/googlewaqas/status/2130390961524191643) (Dec 2026) — 9 years inside Google.

## Core Responsibilities

- Extract a competitor's Google Tag Manager container ID from their site source and fetch the container JavaScript directly
- Inventory the tracking setup found inside: Google Ads accounts, identification/retargeting tools, and conversion event names
- Turn the findings into bidding and positioning decisions — not just a list of tools

## The Recon, Step by Step

### 1. Get the container ID

Open the competitor's homepage, press Ctrl+U (view source), Ctrl+F for `GTM-`. The first hit is their Google Tag Manager container ID (format `GTM-XXXXXXX`). Copy it.

Check sibling TLDs before concluding anything — one domain may serve a bare landing page with no tags at all while the real site sits on another.

### 2. Fetch the container itself

Open `https://www.googletagmanager.com/gtm.js?id=GTM-XXXXXXX` in a browser. The full container loads as plain JavaScript. It has to be public — their own website loads it on every pageview — so there is nothing to log into and nothing to bypass. What you are reading is their entire tracking setup in one file.

### 3. Search `AW-` — their Google Ads accounts

Every `AW-` hit is a Google Ads conversion/account ID. More than one ID means more than one ads account — a direct read on how much paid infrastructure they run.

### 4. Search tool names — their identification stack

Search the container for `linkedin`, `6sense`, `clearbit`, `hubspot` (and similar vendor strings). Each hit is a tool they use to identify and follow buyers around the internet — LinkedIn Insight Tag, intent data, de-anonymization, marketing automation.

**A zero here is usually a false negative, not absence.** Third-party tags ship inside the container as custom HTML with the payload escaped — grep for `hubspot` returns 0 while `js.hs-scripts.com/<portal-id>.js` sits right there in an escaped `\u003Cscript src=…` tag. When a vendor grep comes back empty, extract every `"__html"` tag, decode the `\u003C`/`\/` escapes, and read the script URLs before concluding the tool is absent. The same applies to `AW-`: grep the homepage HTML too, since ids sometimes inline on the page but not in the container.

### 5. Search event names — what they optimize for

Look for event names like `demo_booked`, `trial_start`, `pricing_view`. These are the exact actions they fire conversion pings on — the actions they are paying Google to find more of.

Verify before reporting: `generate_lead`, `conversion`, `remarketing`, and `ads_event_page_view` appear in **every** gtm.js as Google-tag library internals. A hit is their configuration only when it sits inside a `"vtp_"`-keyed template structure, not in the library's constant tables.

### 6. Combine the four layers

- The container gives you their whole setup
- `AW-` tells you how many Google Ads accounts they run
- The tool names tell you how they track and retarget buyers
- The event names tell you what they're optimizing for

The strategic payoff: if they optimize for form fills and you optimize for closed deals, you are in the same auctions with a smarter bidder. Knowing their optimization target tells you where you can out-bid them on quality, not just budget.

## Decision Framework

- **What do I do with their event names?** Treat each one as their declared conversion target. If their events are shallow (form fills, pricing views) while yours are deep (closed deals), keep your bids on deep events — you win the same auction at a lower effective cost per real outcome.
- **What does the `AW-` count tell me?** Multiple ads accounts usually mean segmented campaigns or agency-managed spend — expect a more sophisticated bidder and check competitor-term keywords (see `content/paid-ads/SKILL.md` Google Ads workflow).
- **What do the tool names tell me?** De-anonymization and intent tools (6sense, Clearbit) mean they run an account-based motion — their ads follow target accounts, so expect them on competitor and category terms too.
- **Should I copy their event set?** No — use it to position against it. Their container shows what they bid on today, not what outcomes are worth. Optimize for the deepest event your funnel supports.

## Collaboration With the Other Skills

- `content/paid-ads/SKILL.md` — the conversion-event intel feeds its Google Ads workflow: set your own conversion events (signup, payment) at the deepest available stage and use event knowledge to pick bottom-of-funnel keyword groups.
- `content/aio` skill, "Competitor recon via their llms.txt" — the sibling recon move: llms.txt gives their *positioning* in their own words; the GTM container gives their *measurement*. Run both on the same competitor in one sitting.
- `gtm/abm-and-paid-ads.md` — explains the account-based motion you are detecting when the container names intent/de-anonymization tools.
