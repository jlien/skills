---
trigger: package graph, layering, layered architecture, dependency inversion, import direction, architecture drift, spaghetti code, LLM architecture, code map, blast radius, fan-in, dependency cone, architectural fitness, module boundaries
---

# Package Layering — Force the Graph Before the Code

One-line summary: make the agent produce a **package graph with layers as a first-class artifact** — every package assigned to a layer, dependencies only pointing downward — and iterate on the graph until the layering makes sense *before* letting it write code. Layer inversion is the one invariant, and it is mechanically checkable.

Credit: this comes from [Matt's (tantaman) post on X](https://x.com/tantaman/status/2135392044642365885) (Dec 2026): "The simplest trick I found to keep llm code from becoming spaghetti is to force it to generate a package graph where each package is in a layer and layers must never invert. Then we iterate till dependencies and layering make sense." His screenshot shows the artifact in practice: a 23-package workspace in 6 named layers (Foundations & vocabulary → Pure formats → Storage, search & extensions → Runtime & SQL core → SQL planners & engines → Runtime API, bridges & products), with a cross-layer dependency matrix and per-package fan-in, blast-radius, and dependency-cone rankings.

## Core Responsibilities

- Generate the package graph **as a file, not prose** — packages, layer assignments, dependency edges — so it can be diffed, validated, and visualized
- Enforce one invariant: **layers never invert**. A lower layer never imports from a higher one. This is a build failure, not a style preference
- Iterate on the graph (move packages between layers, split packages, re-home edges) until the layering is defensible, then write code that matches it
- Re-scan real imports against the declared graph on a cadence so drift is caught as it lands, not at the next audit

## Why This Works for Agent-Written Code

LLM code turns into spaghetti through quiet dependency decisions made one file at a time. Nobody writes "let me couple the planner to the HTTP layer" — it happens one import at a time, and prose architecture guidance ("keep concerns separated") gives the model nothing to check against.

Forcing the graph first changes three things:

1. **The invariant is mechanical.** "Layers must never invert" is decidable by a linter. The agent cannot weasel a dependency in because the build fails. Prose rules are unfalsifiable; a layer rule is a test.
2. **Iteration happens on the cheap artifact.** Moving a package between layers or splitting one is a graph edit; doing the same refactoring after the code exists is weeks of work. "Iterate till dependencies and layering make sense" is affordable only at the graph level.
3. **The structure becomes reviewable in one screen.** A reviewer (human or agent) looks at 6 layer bands and 23 boxes instead of inferring architecture from file trees.

## The Workflow

### 1. Generate the graph first

When starting a project (or a significant feature), the agent's first deliverable is the package graph: each package, its layer, its dependencies on other packages. Layer names should say what the layer *is* — "Foundations", "Storage", "SQL planning" — not "Layer 3".

### 2. Validate no inversion

Every dependency edge must point from a higher layer to a lower one (or within a layer, if allowed — decide and enforce the same rule everywhere). Wire this into CI from day one; an unenforced layering is a suggestion.

### 3. Iterate on the graph, not the code

If two layers feel wrong — a package needs something above it, a layer is a grab-bag — edit the graph: move the package, split it, redraw the edge. Only write code once the graph survives scrutiny. The dependency matrix makes weak spots visible: a layer that depends 13× on a layer two bands down is telling you something is in the wrong band.

### 4. Use the rankings to target refactoring

The three numbers worth tracking per package:

- **Fan-in** (how many packages depend on it) — high fan-in on a shallow layer is correct; high fan-in on a high layer is a smell
- **Blast radius** (what breaks if it changes) — identifies what deserves stability investment and test coverage
- **Dependency cone** (total transitive dependencies) — the deepest cones are the packages most worth keeping small

### 5. Keep the graph honest over time

The declared graph and the real imports diverge the moment someone (or some agent) adds an unchecked import. Treat the graph like a schema: re-scan actual imports against it on every PR or on a schedule, and diff the cross-layer matrix — a new non-zero cell is drift.

## Enforcing the Invariant

The artifact format is generic (packages + layers + edges); any of these standard tools express it:

- **dependency-cruiser** (JS/TS) — rules like "modules in `layer-2` may not depend on `layer-3`+"
- **eslint-plugin-boundaries** (JS/TS) — element types + allowed dependency rules
- **import-linter** (Python) — layered contracts that fail on upward imports
- **madge** — quick circular-dependency and layer sanity checks

For agent workflows, the graph file is also **code-map context**: hand it to the agent alongside the task so it knows where new code belongs before it writes anything. See `software-factory/` (code-map context as a factory prerequisite) and `code-review/SKILL.md` (layer checks as one of the layered review gates).

## Decision Framework

- **New project or major feature** → generate the graph before code; iterate on it until the layering holds
- **Existing codebase without layers** → extract the current dependency graph first, layer what *is*, then enforce going forward — do not invent an aspirational layering the code already violates
- **Agent keeps producing coupled code** → stop reviewing the code; check whether the graph artifact exists, is valid, and was given to the agent. Spaghetti is usually a missing graph
- **A layer inversion appears in review** → the fix is a graph decision (move, split, or introduce an interface in a lower layer), then a code change — not a local workaround
- **One package dominates fan-in/blast radius** → invest in its stability and tests before adding features that deepen its cone

## Collaboration Patterns

- `architecture-drift-agent.md` — the scheduled agent that keeps this artifact honest; it diffs real imports against the declared layers on a cadence
- `architecture-review-agent.md` — the per-PR agent that reviews dependency changes against this graph instead of re-deriving architecture from the file tree
- `code-review/SKILL.md` — the no-inversion check is a mechanical layer of its review stack; the graph gives reviewers the context to judge whether a PR's new dependency is structurally sound
- `software-factory/` — the graph *is* the code-map context layer that a factory needs before its first PR on real code
- `llm-as-a-verifier/` — drift tracking (declared graph vs. real imports over time) is a `track` use case: a continuous probabilistic monitor of a long refactor
- `CTO.md` — architecture ownership is the CTO role's responsibility; this skill is its mechanical form for agent-era codebases

## Key Principles

- **One invariant beats ten guidelines.** "Layers never invert" is checkable; "keep concerns separated" is not.
- **Graph first, code second.** Refactoring the graph is minutes; refactoring the code is weeks.
- **The artifact is the architecture.** If the layering only exists in a README paragraph or the model's head, it is already drifting.
- **Enforce in CI, not in review.** A human reviewer will not catch import 412 of 800; the linter will.
