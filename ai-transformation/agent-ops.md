---
name: agent-ops
description: >
  Runtime and operations for a business agent — persistent headless
  runtime with durable checkpoints, event-driven triggers with
  dead-letter handling, idempotent writes, canary rollouts, the single
  LLM gateway, immutable backups, and FinOps unit economics. Use when
  moving an agent from demo to production or auditing how one is run.
---

# Agent Runtime & Operations

One-line summary: **the agent runs on infrastructure you operate — headless, checkpointed, idempotent, and priced per case — not on someone's laptop.**

Credit: checklist items from [Mar deHaym's post on X](https://x.com/mardehaym/status/2129886891575275864).

## The Checklist

- load testing against peak-season concurrency and API rate limits, not Tuesday afternoon traffic
- event-driven triggers (webhooks, queues, schedules) with dead-letter handling for after-hours failures
- a persistent, headless runtime outside anyone's laptop
- durable state and database checkpoints (e.g., Postgres) so a failure at step 9 resumes instead of restarting at step 1
- canary rollouts and independent rollback for prompts, tools, and model configs
- DRY_RUN=true as the default ship state for every new workflow — the agent logs each action it would have taken, and the flip to live runs on shadow evidence, not a calendar date
- prompts, schemas, and agent definitions version-controlled in Git with mandatory PR review
- idempotency keys on every write tool so retries never double-pay an invoice or double-send an email
- hard timeouts, retry caps, and loop breakers so one stuck task cannot hang the queue
- actionable error telemetry, an internal status page, and alerts when escalation rates spike or silently drop to zero
- a single LLM gateway inside your perimeter with pinned model versions, logical model aliases, and automated provider fallback
- model-deprecation tracking and regression checks after every ERP or upstream API upgrade
- immutable backups with tested restore drills and event replay for failed batches
- FinOps visibility: predictable unit economics (cost per completed case), per-key spend caps with hard circuit breakers, and anomaly alerts
- tiered model routing (smaller/cheaper models for classification, frontier models only where evals prove the lift) and prompt caching
- token cost plus human-review overhead tracked by cost center and tied to an approved budget

## Conventions That Carry the Value

- **The runtime is persistent and headless,** outside anyone's laptop. If it dies when a laptop sleeps, it's a demo.
- **State is durable.** Database checkpoints (e.g. Postgres) mean a failure at step 9 resumes at step 9, not step 1.
- **Triggers are event-driven** — webhooks, queues, schedules — with dead-letter handling for after-hours failures; load is tested at peak-season concurrency and API rate limits, not Tuesday afternoon traffic.
- **Deploys are canaried and independently rollback-able:** prompts, tools, and model configs each roll back on their own.
- **New workflows ship in DRY_RUN=true.** The agent logs every action it would have taken; the flip to live runs on shadow evidence, not a calendar date.
- **Definitions live in Git.** Prompts, schemas, and agent definitions are version-controlled with mandatory PR review.
- **Every write tool takes an idempotency key.** Retries must never double-pay an invoice or double-send an email.
- **Runaway is bounded:** hard timeouts, retry caps, and loop breakers, so one stuck task cannot hang the queue.
- **Telemetry is actionable:** error signals an engineer can act on, an internal status page, and alerts when escalation rates spike — or silently drop to zero.
- **One gateway, inside the perimeter:** pinned model versions, logical model aliases, automated provider fallback. Deprecation tracking plus regression checks after every ERP or upstream API upgrade.
- **Backups are immutable and restore is drilled,** with event replay for failed batches — an untested restore is a hope, not a backup.
- **FinOps is designed in:** unit economics per completed case, per-key spend caps with hard circuit breakers, tiered model routing (cheap models for classification, frontier models only where evals prove the lift) with prompt caching, and cost tracked by cost center against an approved budget.

Credit: [Mar deHaym's post on deterministic-code guardrails](https://x.com/mardehaym/status/2136408361570898255) (DRY_RUN-by-default shipping).

## Decision Framework

- **Where does the agent run?** A persistent headless runtime you operate. Nowhere else counts.
- **A write tool call is retried?** Idempotency key first. Without one, the retry is a second payment.
- **A model or upstream API upgraded?** Deprecation check plus the regression suite before cutover, every time.
- **What does a completed case cost?** A number you can state — token cost plus human-review overhead, by cost center, against an approved budget.

The gateway pattern in depth: see `software-factory/factory-gateway.md`. PR review discipline: see the `code-review` skill.
