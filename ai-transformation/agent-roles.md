---
name: agent-roles
description: >
  The 13 human roles an enterprise agent still needs, mapped to the
  failure each owns and to the skills in this repo that cover parts of
  the work. Use when staffing or auditing an agent program, or when
  someone claims the agent needs no owners.
---

# The People an Agent Still Needs

One-line summary: **the roles are named owners with failure modes, not headcount requests — if nobody holds a role, that failure is unowned.**

Credit: checklist items from [Mar deHaym's post on X](https://x.com/mardehaym/status/2129886891575275864).

## The Checklist

- fixing broken pipelines during month-end close (an engineer who knows your systems)
- reviewing every prompt, tool, and policy PR before merge (a senior engineer)
- maintaining the golden set as business rules shift (the domain process owner)
- repairing upstream schema drift and broken feeds (a data engineer)
- managing the LLM gateway, unit costs, and model migrations (a platform engineer)
- answering the 3am page when the order queue stalls (on-call SRE)
- patching CVEs and reviewing MCP/tool supply-chain risk (InfoSec)
- walking auditors through decision traces and model provenance (compliance)
- clearing the low-confidence exception queue (the ops team that knows the edge cases)
- explaining adverse decisions to customers (customer operations)
- renegotiating provider pricing and DPAs (procurement)
- blocking scope creep that breaks three downstream workflows (a tech lead)
- owning the P&L outcome and deciding what ships next (a business owner with budget)

## Conventions That Carry the Value

- **Each role owns a specific failure.** The list is the agent's implicit org chart: remove a role and its failure mode becomes unowned.
- **Several roles are part-time by design.** An engineer who knows your systems is paged for month-end; a senior engineer reviews PRs; nobody is hired full-time just to hold a title.
- **The P&L owner decides what ships next.** Every other role advises; the one with budget decides.

## Decision Framework

- **Who owns the 3am page?** The on-call SRE, by name — if you can't answer this from the roster, the program isn't in production.
- **Who blocks scope creep?** The tech lead. An agent feature that breaks three downstream workflows is a blocked PR, not a lesson.
- **Is a role vacant?** Treat it as an open incident on that failure mode, not a hiring backlog line.

Repo skills covering parts of these roles: PR review — `code-review`; adversarial testing and supply-chain checks — `security/web-pentest`; judge/eval calibration — `llm-as-a-verifier`; gateway and platform decisions — `software-factory/factory-gateway.md` and `CTO.md`; pre-launch QA — `launch-qa`.
