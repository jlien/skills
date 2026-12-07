---
name: agent-objectives
description: >
  Objective, scope and policy boundaries for a business agent — the
  bounded spec, the code-enforced policy line, the 0% AI zone, tenant
  and regional scope, and the abstention policy. Use when scoping a
  new agent that touches ERP, money or customers, writing its spec, or
  deciding what the agent is never allowed to do.
---

# Agent Objectives & Scope

One-line summary: **an agent with a fuzzy objective and a polite policy is an incident on a delay — bound both in code before it ships.**

Credit: checklist items from [Mar deHaym's post on X](https://x.com/mardehaym/status/2129886891575275864).

## The Checklist

- a single bounded objective, written as a spec your COO would sign
- a deterministic policy boundary enforced in code outside the prompt, not polite instructions the model can ignore
- a 0% AI zone for authentication, key management, and moving money
- formal acceptance criteria for what "done" means on every task type
- explicit tenant, business-unit, and regional scope boundaries
- multilingual handling and locale-aware formatting across every market you serve
- an explicit abstention policy so the agent returns "I don't know" instead of fabricating an answer

## Conventions That Carry the Value

- **One bounded objective per agent.** Written as a spec an executive would sign — if the COO wouldn't put a signature on it, it isn't an objective, it's a wish.
- **Policy boundaries are enforced in code outside the prompt.** A prompt instruction the model can ignore is not a boundary; the enforcement lives in the surrounding system.
- **The 0% AI zone is absolute.** Authentication, key management, and moving money are never agent actions, in any configuration.
- **Scope is explicit.** Tenant, business-unit and regional boundaries are written down and tested, not implied by whatever data the agent happens to reach.
- **Abstention is a feature.** "I don't know" is the correct output when the data doesn't support an answer; fabricating one is the failure mode.
- **"Done" is defined per task type** with formal acceptance criteria before launch, not negotiated after the first dispute.

## Decision Framework

- **Can the objective be written as a spec the COO would sign?** No — the agent isn't ready to build. Shrink the scope until it is.
- **Does the task touch authentication, keys, or money movement?** 0% AI zone. A human or deterministic code owns it; the agent at most prepares it.
- **Where does agent execution end and human ownership start?** Draw the explicit state transition before launch, not after the first escalation.
- **Which markets does the agent serve?** Every one of them gets locale-aware formatting and multilingual handling on day one, not as a follow-up.
