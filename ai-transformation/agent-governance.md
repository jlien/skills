---
name: agent-governance
description: >
  Launch, audit and lifecycle governance for a business agent —
  contracts and sign-offs, shadow-mode parallel runs against a
  finance-verified baseline, manual fallback playbooks, append-only
  audit logs, regulator-ready reporting, the enterprise agent registry,
  and the handover plan. Use before go-live, when preparing for an
  audit, or when deciding whether a production agent should retire.
---

# Agent Launch, Audit & Lifecycle

One-line summary: **launch is a contract with legal, finance, and the org chart — and every agent carries an expiry date in the registry.**

Credit: checklist items from [Mar deHaym's post on X](https://x.com/mardehaym/status/2129886891575275864).

## The Checklist

- reviewed enterprise DPAs, BAAs (where HIPAA applies), and procurement-approved model contracts
- a finance-verified before-state baseline and shadow-mode parallel runs until outputs match the legacy process
- a documented manual fallback and incident playbook for month-end close and peak seasons
- frontline operator training on exception handling, plus a clear plan for where freed capacity goes
- sign-off from legal, InfoSec, compliance, and works councils or unions where applicable
- immutable, append-only audit logs scrubbed of PII/PHI, recording the exact prompt version, model ID, tool calls, inputs, and approver for every decision
- explainability for adverse decisions and regulator-ready incident reporting within statutory deadlines
- an enterprise agent registry with risk classifications, review dates, and lifecycle TTLs to retire dead agents
- all code, evals, accounts, and IP owned in the company's repos and cloud tenants
- architecture docs, 2am runbooks, a change-control owner, a named person on the org chart, and a handover plan for when the original builder leaves

## Conventions That Carry the Value

- **Contracts come first:** reviewed enterprise DPAs, BAAs where HIPAA applies, and procurement-approved model contracts — before the first production call, not after the first vendor invoice.
- **Go-live is earned by parity.** A finance-verified before-state baseline and shadow-mode parallel runs continue until outputs match the legacy process.
- **The manual path survives launch.** A documented manual fallback and incident playbook covers month-end close and peak seasons, when the agent is busiest and help is scarcest.
- **Operators are trained on exceptions,** and the plan names where freed capacity goes — otherwise the transformation reads as a headcount threat.
- **Sign-offs precede launch:** legal, InfoSec, compliance, and works councils or unions where applicable.
- **The audit log is append-only and immutable,** scrubbed of PII/PHI, recording the exact prompt version, model ID, tool calls, inputs, and approver for every decision.
- **Adverse decisions are explainable,** and incident reporting meets regulator deadlines — the explanation is prepared before the regulator asks.
- **Every agent is registered** with a risk classification, a review date, and a lifecycle TTL to retire dead agents. Retiring is a scheduled event, not an archaeology project.
- **The company owns everything:** code, evals, accounts, and IP in company repos and cloud tenants.
- **The org chart holds the agent:** architecture docs, 2am runbooks, a change-control owner, a named person, and a handover plan for when the original builder leaves.

## Decision Framework

- **Is it launch day?** Only with contracts reviewed, baseline parity reached, sign-offs collected, and the manual fallback documented — all four, or no.
- **An auditor asks what the agent did on a date?** The append-only log answers: prompt version, model ID, tool calls, inputs, approver.
- **The original builder resigns?** The handover plan and named owner absorb it. If the agent depends on one person's head, that's the finding.

Technical-strategy ownership for these decisions: see `CTO.md`.
