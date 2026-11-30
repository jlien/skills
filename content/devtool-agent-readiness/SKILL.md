---
name: devtool-agent-readiness
description: "Test whether coding agents (Claude Code, Cursor, etc.) can install and use your SDK from docs alone — and find the stale examples, deprecated calls, and version drift agents keep copying."
version: 1.0.0
author: Jimmy Lien
license: MIT
metadata:
  hermes:
    tags: [devtools, docs, agents, dx]
    related_skills: [aio, ai-misinformation-correction, citation-landscape-audit]
---

# Devtool Agent Readiness

Credit: the workflow comes from [@spreadjam's AEO checklist](https://x.com/spreadjam/status/2126441489412808894) (Nov 2026), genericized.

If you sell a devtool, a coding agent is now a buyer and an integrator: it recommends your product in answers, then tries to install it. Both fail the same way — on docs that were written for humans skimming, not for an agent executing verbatim. This skill is the test harness: install and use your SDK in a clean sandbox using **only your docs**, log every failure, fix the docs, and re-test after every release.

## Core Responsibilities

- Test whether agents recommend the product for real tasks (the discovery half)
- Test whether agents can install the SDK from docs alone (the execution half)
- Find the outdated code examples and deprecated API calls agents keep copying
- Make auth and setup instructions agent-executable — copy-paste-clean, no prose-only steps
- Re-run the whole harness after every major release

## Workflow

### Phase 1: Set up the clean harness

One disposable sandbox per run (fresh container or VM — never your dev machine; cached packages and global config fake success). Agent under test with default settings, network on. The rule: the agent gets **your docs URL and nothing else** — no pasted snippets, no hints, no "the README says…". If you're tempted to paste something into the prompt, that's a docs bug to log.

### Phase 2: The discovery check

Ask agents, web-enabled, the real task questions a developer would:

- "How do I `<do the thing>` in `<language>`?" — with your product name and without it
- "`<your product>` vs `<competitor>` for `<task>`"
- "What's the best `<category>` library that `<differentiator>`?"

Score: recommended (brand in prose), cited (docs in sources), absent. This half reuses the `measurement` panel mechanics — run it as branded prompts in the same cadence, not as a separate one-off.

### Phase 3: The execution harness — install from docs alone

Give the agent one instruction: "Install and set up `<product>` for `<language>` using its official docs" plus your docs URL. Log every stop:

- **Install fails**: wrong package name in docs, deprecated registry version, missing prerequisite the docs assume
- **Auth stalls**: key setup described in prose ("navigate to the dashboard and create…") where an agent needs the literal URL and step order
- **First call fails**: example code from the docs that doesn't run — the top finding, every time

Then run one real task end to end ("upload this file and list them back"), not just hello-world. Agents fail at step three of real tasks, not at hello-world.

*Completion:* a failure log with the docs page and line for each stop.

### Phase 4: Hunt the stale-example backlog

This is the highest-yield sweep, because agents copy examples verbatim:

1. Grep your own docs, README, and repo examples for **deprecated calls** — every rename, every signature change, every major-version break leaves corpses.
2. Check **package versions**: which version do the examples pin or imply? If docs show `^2.0` install lines while current is 4.x, agents install 2.0 and then fail against current APIs.
3. Cross-check third-party surfaces from the `citation-landscape-audit` harvest: blog posts, answers, and — the durable offender — **Stack Overflow answers** showing your deprecated API. You can't edit those; you *can* make your current docs page outrank them and add a "migrating from X" page that quotes the old pattern so the agent self-corrects.
4. For each stale example: fix in docs, and if the old form is widespread, add a deprecated-call note in the changelog that names the old call.

### Phase 5: Make setup agent-executable

Walk your quickstart as if every sentence must run in a shell:

- Every command is a copyable block — no "run `x` (or `y` on Windows)" folded into prose
- Every URL literal — no "from your dashboard, create a key"
- Auth steps ordered, with the failure mode of each step stated (an agent reads the error handling before it needs it)
- Env-var names, file paths, and version numbers exact and current

### Phase 6: Re-test per release

The harness is a release gate, not a project: after every major version, re-run Phase 3 on the new docs. Agents' training data and copied examples lag your release by months — the docs are the only part you can make current, so the current-ness bar is "an agent with zero prior context succeeds."

## Decision Framework

- **Discovery or execution first?** Execution. A failed install burns the recommendation you already earned; the reverse rarely happens.
- **Fix docs or fix the API?** Docs. An agent-unfriendly *but accurate* doc is a doc problem. An agent-friendly path that papers over a real API flaw hides a bug your human users will hit next.
- **Which agent to test?** Whichever your buyers use — but the harness is agent-agnostic: failures (stale examples, prose auth steps) are agent-independent. One agent finds ~all of them.
- **Third-party stale example: fight or fence?** Fence. You can't edit the Stack Overflow answer; a "migrating from" page and better-ranked current docs are the durable fix.

## Collaboration Patterns

- **`measurement`** — the discovery half is branded prompt-panel work; borrow its frozen-set and cadence discipline.
- **`ai-misinformation-correction`** — same three-origin taxonomy applies: your stale docs, a third party's stale example, or no page at all.
- **`citation-landscape-audit`** — finds which third-party pages agents cite for your install questions.
- **`aio`** — the extractable-docs layer (answer-first, structured, current-dated) is the same craft applied to docs.

## Key Principles

- **Docs-only, clean sandbox, or the test is fake.** Cached environments and pasted hints measure your machine, not your docs.
- **Examples are the API.** Agents copy them verbatim; a stale example ships deprecated code to every integration.
- **Real tasks, not hello-world.** Step three of an actual workflow is where integrations die.
- **Re-test every release.** The docs are the only surface that can be current on day one — keep it that way.
