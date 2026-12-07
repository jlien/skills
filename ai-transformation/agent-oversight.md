---
name: agent-oversight
description: >
  Human oversight of a business agent — the explicit handoff point,
  stateful escalation, HITL approval gates with SLA timers, dual
  control above dollar limits, feedback capture, and the escape hatch
  to a person. Use when designing what the agent may do alone and what
  always waits for a human.
---

# Agent Human Oversight

One-line summary: **every irreversible action has a named human behind it, with an SLA, a queue that fits the volume, and a way back.**

Credit: checklist items from [Mar deHaym's post on X](https://x.com/mardehaym/status/2129886891575275864).

## The Checklist

- an explicit state transition defining where agent execution ends and human ownership starts
- confidence-threshold escalation rules with full stateful handoffs, so a human takes over without restarting the case
- human-in-the-loop (HITL) approval gates with SLA timers for every irreversible write, refund, or customer-facing commitment
- dual-control approval thresholds above set dollar limits
- feedback capture where human corrections persist into rules or evals instead of disappearing in chat
- escalation queue capacity planning and backup reviewers when someone is out
- clear AI disclosure and an immediate escape hatch to a human

## Conventions That Carry the Value

- **The handoff point is explicit.** A state transition defines where agent execution ends and human ownership starts — drawn before launch, not improvised at the first escalation.
- **Escalation carries full state.** Confidence-threshold rules hand the case to a human with everything loaded, so nobody restarts from step one.
- **HITL gates cover every irreversible action:** each write, refund, or customer-facing commitment has an approval gate with an SLA timer, so the queue can't silently rot.
- **Dollar limits get dual control.** Above the threshold, two approvals — the agent can never be the second one.
- **Corrections persist.** Human feedback lands in rules or evals, never in chat scrollback; a correction that disappears is a mistake scheduled to recur.
- **The queue is planned like any capacity:** escalation volume sized, backup reviewers named for when someone is out.
- **Disclosure is always on:** clear AI disclosure and an immediate escape hatch to a human, visible in the product, not buried in docs.

## Decision Framework

- **Is this action reversible?** No — it waits behind a HITL gate with an SLA timer. Reversibility, not confidence, decides.
- **Is the dollar amount above the threshold?** Dual control. Two humans, always.
- **A human just corrected the agent?** The correction persists into a rule or an eval, or it didn't happen.
- **Someone is out and the exception queue fills?** Backup reviewers were named in advance; the SLA timers expose the shortfall before customers do.

Reviewing the prompt/tool/policy PRs these gates produce: see the `code-review` skill.
