---
name: agent-evals
description: >
  Evals and quality gates for a business agent — the versioned golden
  set, per-risk-tier thresholds, CI-gated regression on every prompt
  or model change, invariance and hallucination tests, and drift
  detection. Use when deciding whether an agent change can ship, when
  a production mistake needs a permanent fix, or when proving accuracy
  against human operators.
---

# Agent Evals & Quality Gates

One-line summary: **an agent without a golden set is a demo — quality is a gate that runs in CI on every change, not a feeling after launch.**

Credit: checklist items from [Mar deHaym's post on X](https://x.com/mardehaym/status/2129886891575275864).

## The Checklist

- a versioned golden-set eval suite built from real historical cases, including audit edge cases and disputed tickets
- separate eval slices by customer tier, format, language, and region
- minimum pass thresholds per risk tier, with deterministic reconciliation to the penny on any financial output (the database and plain code do the math, never the LLM)
- CI-gated regression runs triggered on every prompt edit, model update, or upstream data change
- every production mistake and every human override of a proposed action converted into a permanent regression test so neither recurs
- invariance tests confirming minor rephrasing does not flip the decision
- hallucination checks, grounded source citations, and LLM-as-a-judge evals calibrated against human domain experts
- baseline comparisons against human operator accuracy, verified outside the build team
- ongoing human sampling of full traces and automated drift detection

## Conventions That Carry the Value

- **The golden set is built from real historical cases** — including audit edge cases and disputed tickets, the ones nobody volunteers — and it is versioned.
- **Eval slices mirror the business:** customer tier, format, language, region. A global pass rate hides the slice that fails.
- **Thresholds are per risk tier, and financial math is never the LLM's job.** The database and plain code do the math and reconcile to the penny.
- **CI gates every change:** prompt edit, model update, upstream data change — each triggers the regression run, and a failure blocks ship.
- **Every production mistake becomes a permanent regression test.** The fix that doesn't leave a test behind will recur — and the same goes for every human override of a proposed action: the frozen golden set only grows, so each real-world override is the next test case in it.
- **Invariance is tested:** minor rephrasing must not flip the decision.
- **Hallucination is measured, not assumed:** grounded source citations and LLM-as-a-judge evals calibrated against human domain experts.
- **The baseline is verified outside the build team,** against human operator accuracy — and after launch, humans keep sampling full traces while automated drift detection watches.

## Decision Framework

- **Can a prompt edit ship?** Only after the CI-gated golden-set run passes. No run, no ship.
- **A production mistake just happened?** Permanent regression test the same week, sliced the same way as the eval suite. A human override of a proposed action counts the same way — it's the next test case.
- **Who says the agent is as good as the humans it replaces?** A baseline comparison against operator accuracy, verified outside the build team.

Judge scoring and verification design: see the `llm-as-a-verifier` skill. CI-as-the-decider pattern for code agents: see `software-factory/factory-verification.md`.
