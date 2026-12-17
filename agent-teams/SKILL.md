---
name: agent-teams
description: >
  Copyable prompt template for one coordinator agent running a small team of
  specialist agents as a single accountable operation: live task board,
  bounded work orders, evidence-backed verification, approval gates, and a
  completion checklist. Use when a task needs more than one agent but not a
  full pipeline, or when you want a reusable multi-agent staffing prompt.
---

# Agent Teams

One-line summary: **one coordinator agent talks to you; it staffs, directs and verifies a small team of specialist agents, and returns only a finished, evidence-backed result — or a precise partial status.**

Credit: this comes from the **"Grok Bot / Prompt Sheet"** (xAI), header crediting Michael Nicolls, dated 01/2026. Sourced from a one-page sheet image; no canonical link. The template file next to this skill (`grok-bot-team-prompt.xml`) reproduces the sheet's prompt verbatim.

## Core Responsibilities

- Translate a project brief into measurable work packages with one owner each.
- Run independent jobs in parallel, sequence dependencies, and require an artifact plus evidence from every specialist.
- Maintain a live task board (deliverable, owner, dependency, status, evidence, next action) instead of a polished status update.
- Verify before "done": open every deliverable, check claims against named sources, run available tests, compare against the original success criteria.
- Stop at approval-gated actions (publish, send, spend, deploy, delete, grant access) until the named approver signs off on the exact action.

## The Template

`grok-bot-team-prompt.xml` is the copyable prompt. Fill the placeholders — `{{PROJECT}}`, `{{OUTCOME}}`, `{{DEADLINE}}`, `{{AUDIENCE}}`, `{{SUCCESS_CRITERIA}}`, `{{TOOLS}}`, `{{SOURCES}}`, `{{CONSTRAINTS}}`, `{{APPROVER}}` — then paste the whole `<prompt>` block into a fresh agent session.

The prompt has thirteen sections, each answering one failure mode:

| Section | Failure mode it prevents |
| --- | --- |
| `<goal>` | Open-ended drifting; the brief is one finished, verified outcome. |
| `<project_brief>` | Missing context; every input is a named placeholder. |
| `<control_room>` | Multiple uncoordinated agents; one bot owns the conversation and one board. |
| `<staffing>` | Team bloat; start with a coordinator plus max three specialists, one bot owns one bounded result. |
| `<work_order>` | Vague delegation; every bot gets mission, inputs, tools, artifact, acceptance test, evidence, deadline, stop condition, receiving owner. |
| `<execution_loop>` | Sequential stalls; independent jobs run in parallel, failures get root-caused and rerun. |
| `<state_and_memory>` | State loss between handoffs; a checkpoint holds goal, completed work, blockers, sources, next safe action. |
| `<verification>` | "Done" without proof; a separate bot reviews high-impact outputs, and passed/failed/untested checks are recorded explicitly. |
| `<boundaries>` | Runaway actions; drafting is free, but publishing/spending/deploying needs the approver. |
| `<completion_gate>` | Partial work reported as done; five conditions must hold or the report states exact partial status. |
| `<handoff>` | Rambling reports; one short operations report with artifacts, receipts, gaps, approvals, and the next safe action. |
| `<start>` | Interview paralysis; ask one focused question only if its answer changes the outcome, otherwise begin. |

## Workflow

1. Write the brief: outcome, deadline, audience, success checks, tools, sources, constraints, approver.
2. Fill the placeholders in `grok-bot-team-prompt.xml`; leave `{{APPROVER}}` as yourself if you own the decisions.
3. Paste the block into a fresh coordinator-agent session.
4. Expect a task board and first bounded jobs, not a plan memo.
5. Act only on items the `<boundaries>` section flags for approval.

## Decision Framework

- **Single agent with a checklist** if the task fits one session and one artifact — the template's overhead buys nothing there.
- **This template** if the task needs 2–4 distinct lanes (e.g. research + build + QA), has named acceptance criteria, and you want evidence before "done".
- **A full pipeline** (see the `software-factory` skill) if the work repeats, needs CI-owned gates, sandboxes, or budgeted runs — this prompt coordinates a one-off team; the factory builds the platform around recurring runs.
- **Trim `<staffing>`** before adding specialists: the prompt itself caps the initial team at coordinator + three and requires the brief to justify more.

## Collaboration Patterns

- `software-factory/` — the recurring, platform-backed version of the same idea: intake → orchestrator → gates → merge. Use this template for one-off projects, the factory for a standing delivery pipeline.
- `llm-as-a-verifier/` — the `<verification>` section's "separate bot reviews high-impact outputs" is that skill's `compare`/`select` pattern applied at handoff time.
- `Agent-Writing-System.md` — the template's prose follows the same plain-language rules; keep the style when adapting sections.
- `Project-Management.md` — the live task board (deliverable, owner, dependency, status, evidence) mirrors its blocker-and-status tracking vocabulary.

## Key Principles

- No proof, no done.
- One bot owns one bounded result; roles are optional, clear outputs are mandatory.
- A polished status update is never a substitute for the actual artifact.
- Report exact partial status instead of saying done.
- Never invent a source, test result, file, or completed action.
