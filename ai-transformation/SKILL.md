---
name: ai-transformation
description: >
  AI-native transformation playbook for PE-backed companies — the order that
  works: people first, then data, then one workflow at a time. Use when a
  portfolio company or team wants to "go AI-native", when evaluating an AI
  adoption plan, when pilots are multiplying without production, or when an
  agent rollout needs governance (gateway, budget, kill switch, golden set).
---

# AI Transformation Playbook

One-line summary: **skip the boring half and you end up with 40 pilots and nothing in production.**

Credit: this playbook comes from [Mar deHaym's post on X](https://x.com/mardehaym/status/2122456596483883466).

The companies that get AI-native do it in this order: people, data, workflows, guardrails, engineering. The phases are sequenced on purpose — workflows can't move until data agrees with itself, and nothing ships until a person approves it.

## Phase 1 — The People

1. Give everyone a paid AI seat, with a budget per team so the bill doesn't surprise your CFO.
2. Find the 5 people already using it every day. They teach everyone else.
3. Ask every team lead to write down the 10 most boring tasks their team does each week.
4. Sit with your best people and write down how they do the job. If it only lives in their head, an agent can't do it.

## Phase 2 — The Data

1. List every system you run. After a few acquisitions it's usually a zoo, with Excel holding it together.
2. Pick one source of truth for revenue, customers and headcount. Agents can't fix numbers that disagree.
3. Give agents read access first. Write access gets earned, same as a new hire.

## Phase 3 — The Workflows

1. Put a dollar number next to each boring task. Hours saved only count if somebody spends them on something else.
2. Pick one workflow, with one owner and one number you want to move.
3. Put every fixed rule in plain code. The model only handles the judgment calls.
4. Build a golden set: 100 past cases your best people already judged.
5. Run it in shadow mode next to your team for a few weeks and read every disagreement.
6. The agent prepares, a person approves. Anything touching money or customers waits for a human.
7. Ship it in weeks. If it takes a quarter, the scope is wrong.

## Phase 4 — The Guardrails

1. Every model call goes through one gateway, with logs and a budget.
2. Keep a kill switch, and test it.
3. Re-run the golden set every time the model changes.

## Phase 5 — The Engineering Team

1. Small teams ship. Two or three engineers with agents and one tech lead reviewing everything.
2. Every pull request goes through the same checks, whoever or whatever wrote it.
3. Measure AI spend against what shipped to customers.

## The Part Nobody Wants to Hear

1. Never vibe-code your ERP or your billing.
2. Finish one workflow properly before you start the next five.

## Decision Framework

![Subway-style decision map: 40 decisions across six phases — frame, understand, prove, harden, adopt, expand](references/decision-map.jpeg)

The map above lays out the same decisions as a subway map: six lines (strategy & value, people & ownership, data & context, security & control, testing & quality, delivery & operations), 40 stations, six phases from Frame to Expand. Pick your goal station and follow its connections to the decisions it depends on.

Station-by-station transcription of the map:

- [Line A — Strategy & value (01–07)](references/decision-map-A-strategy.md)
- [Line B — People & ownership (08–13)](references/decision-map-B-people.md)
- [Line C — Data & context (14–19)](references/decision-map-C-data.md)
- [Line D — Security & control (20–27)](references/decision-map-D-security.md)
- [Line E — Testing & quality (28–33)](references/decision-map-E-testing.md)
- [Line F — Delivery & operations (34–40)](references/decision-map-F-delivery.md)

- **Where to start?** Phase 1 step 3 — the boring-task lists. Not the model, not the vendor.
- **Which workflow first?** The one with a dollar number, one owner, and no money-or-customer write access.
- **Is it safe to expand?** Only after the golden set passes on the current model and the kill switch has been tested.
- **Is the program working?** AI spend shipped-to-customers, not pilots started.

## Companion Skills

These companions expand [Mar deHaym's enterprise-agent readiness checklist](https://x.com/mardehaym/status/2129886891575275864) — the 72 items an agent needs before it mutates a system of record, plus the 13 human roles it still assumes exist — into per-domain audit guides. Use this page for the adoption order and a companion when building or auditing that layer. The same author's code-agent twin lives in `software-factory/` (its `factory-*.md` companions cover the same ground for agents that ship code).

| File | Covers | One-liner |
| --- | --- | --- |
| `agent-objectives.md` | Scope & policy | Bounded spec, code-enforced policy boundary, the 0% AI zone, tenant/regional scope, abstention policy. |
| `agent-data.md` | Data & integrations | Dependency map, semantic layer and precedence, deterministic lookups, defensive parsing, feed-health monitoring. |
| `agent-security.md` | Security & access | Read-only default, per-agent principals, vault secrets, injection defenses, sandboxed egress, ephemeral credential-free sandboxes, OBO federated identity, PII tokenization, approved MCP tool registry, 30-second kill switch. |
| `agent-evals.md` | Quality gates | Golden set, per-risk thresholds, CI-gated regression, invariance and hallucination tests, overrides and mistakes become permanent test cases, drift detection. |
| `agent-oversight.md` | Human oversight | Explicit handoff, stateful escalation, HITL gates with SLA timers, dual control, feedback capture. |
| `agent-ops.md` | Runtime & operations | Headless runtime, checkpoints, idempotent writes, DRY_RUN-by-default shipping, canary rollouts, one gateway, FinOps per case. |
| `agent-governance.md` | Launch, audit & lifecycle | Contracts, shadow-mode parity, manual fallback, append-only audit logs, agent registry, handover plan. |
| `agent-roles.md` | People | The 13 named owners the checklist assumes exist, each mapped to its failure mode. |

## Collaboration With the Other Skills

- `code-review/SKILL.md` — Phase 5's "every PR goes through the same checks" is that skill's process applied to agent-authored code.
- `CTO.md` — the technical-strategy owner for this playbook's build-vs-buy and gateway decisions.
- `theory-of-constraints/SKILL.md` — Phase 3's dollar-per-task sizing is a throughput question: find the constraint before automating around it.
- `software-factory/SKILL.md` — the code-agent sibling: when the workflow is software delivery, its 10-part factory and `factory-*.md` companions apply instead of (or alongside) these agent companions.
