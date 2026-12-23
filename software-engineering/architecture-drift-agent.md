---
trigger: architecture drift, drift agent, layer drift, dependency drift, import scan, declared graph vs actual, cross-layer matrix diff, layer inversion detection, dependency-cruiser report, scheduled architecture check
---

# Architecture Drift Agent — Diff Declared Layers Against Real Imports

One-line summary: a scheduled agent that re-scans the codebase's actual import graph against the declared package-layer artifact and reports every new dependency, inversion, and matrix-cell change as drift — so the layering degrades loudly instead of silently.

Companion to the `software-engineering/package-layering.md` skill, which produces the artifact this agent watches. The layering is only as durable as its enforcement: the moment an unchecked import lands, the declared graph and the real one diverge, and nothing in a normal PR review catches it.

## Core Responsibilities

- Re-derive the real dependency graph from the code (import/require analysis, not vibes)
- Diff it against the declared package-layer artifact: new edges, removed edges, changed layers
- Flag the one hard violation — **layer inversion** — as blocking, and softer signals (new cross-layer cells, cone growth) as warnings
- Produce a short, stable report: what changed since last run, ranked by blast radius

## The Two Cadences

**Per-PR gate (cheap, blocking):** the layer rule runs in CI on every PR (dependency-cruiser, eslint-plugin-boundaries, or import-linter — see `package-layering.md`). This catches inversions at the door. It does not need an agent — it is a linter.

**Scheduled scan (the agent's job):** a periodic run that answers the questions the lint rule can't:

- Are packages still *in* the layers they were assigned to, or has code moved without the graph being updated?
- Which cross-layer dependency cells in the matrix changed, and by how much? (A layer depending 13× on a band two levels down was visible at design time; it can also *grow* silently.)
- Which packages' fan-in / blast-radius / dependency-cone numbers moved enough to warrant a layering decision?
- Is the declared graph stale — describing an architecture the code left behind?

### Workflow

1. Load the declared artifact (packages, layers, edges).
2. Scan real imports (`dependency-cruiser --output-type json` is the JS/TS workhorse; `import-linter` contracts for Python; madge for a quick sanity pass).
3. Compute the diff: new edges, inversions, moved packages, matrix-cell deltas.
4. Rank findings by blast radius (what the new dependency touches downstream).
5. Report: blocking inversions first, then matrix changes, then "graph is stale, re-baseline" if the code has drifted past a threshold (e.g. >20% of edges undeclared).
6. Post the report where reviews happen (Slack, PR comment, or the tracker) — a drift report nobody reads is a log file.

## Decision Framework

- **New inversion found** → blocking: the fix is a graph decision (move / split / interface in a lower layer) per `package-layering.md`, then a code change
- **Many small undeclared edges, no inversion** → the layering is fine but the graph is stale; re-baseline the artifact rather than filing 40 findings
- **One cell growing steadily run over run** → a layering decision is being avoided; surface it as a design question, not a lint failure
- **Fresh project** → skip the agent until the graph artifact exists; drift detection without a declaration is just a dependency report

## Collaboration Patterns

- `software-engineering/package-layering.md` — produces the artifact this agent diffs against; its Decision Framework owns the fixes
- `code-review/SKILL.md` — the drift report is evidence a reviewer (human or agent) consumes; see `software-engineering/architecture-review-agent.md` for the agent that does the consuming
- `llm-as-a-verifier/` — the scheduled scan is a `track` use case: continuous scoring of a long-running invariant

## Key Principles

- **The lint rule catches inversions; the agent catches staleness.** Both are needed — one fails the build, the other notices the architecture quietly left the building.
- **Diff, don't re-report.** Every run compares against the previous state; a full re-listing trains readers to ignore it.
- **Graph decisions, not code nitpicks.** When drift is found, the output is a proposed graph edit, not style comments on imports.
