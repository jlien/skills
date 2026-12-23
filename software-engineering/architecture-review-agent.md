---
trigger: architecture review agent, PR dependency review, structural review, layer check in review, new dependency review, blast radius review, agent code review context, review with package graph
---

# Architecture Review Agent — Review PRs Against the Declared Graph

One-line summary: a review agent that loads the package-layer artifact and the drift log alongside every PR diff, so it judges whether a change is *structurally sound* instead of re-deriving the architecture from the file tree each time.

Companion to `software-engineering/package-layering.md` (the artifact) and `software-engineering/architecture-drift-agent.md` (the drift log this agent consumes). Without the graph, a reviewer asks "is this import OK?" with no basis for an answer; with it, the question is mechanical.

## Core Responsibilities

- Read the PR diff and identify every dependency change: new imports, new packages, moved code
- Check each one against the declared layer graph: direction, layer of the target, whether the package exists in the artifact at all
- Use the graph's rankings (fan-in, blast radius, dependency cone) to weigh findings — a new dependency into a fan-in-22 package is a different conversation than into a leaf
- Report findings as graph evidence: "this edge inverts Layer 2 → Layer 4", not "this seems coupled"
- Escalate to the drift agent's log when the PR conflicts with recent structural movement

## The Review Check (in order)

1. **New package not in the artifact?** → The PR is adding structure without declaring it. Block until the graph is updated — the graph edit comes first, the code second.
2. **Edge direction violates layering?** → Blocking, mechanically (CI should have caught it; the agent explains it and proposes the graph fix).
3. **New edge within the allowed direction but into a high fan-in / high cone package?** → Warning with numbers: this deepens the cone of `X` from 18 to 19; consider whether the dependency belongs in a lower layer.
4. **Code moved between files but graph unchanged?** → Check whether the move crossed a layer boundary; if so, the artifact is now stale — flag for the drift agent.
5. **Nothing structural changed?** → Pass quickly. The point of the graph is that most PRs have no structural content and can be approved on other grounds.

### Workflow

1. On PR open, load: the layer artifact, the latest drift report, the PR diff.
2. Extract dependency changes from the diff (added/removed imports, new files, renamed modules).
3. Run the five checks above.
4. Write findings in the format the `code-review` skill defines — each with the graph evidence attached and a severity (blocking / warning / note).
5. Converge: if the author updates the graph, re-check against the *new* declared layering, not the original — the loop ends when the graph and the code agree, per the `code-review` convergence rules.

## Decision Framework

- **PR touches no dependencies** → no structural review; approve on the remaining checks
- **PR adds an edge the graph forbids** → block with the fix proposal (move / split / lower-layer interface)
- **PR adds an edge the graph allows but into a hub** → warning with cone numbers; the author decides
- **PR and drift log disagree about a package's layer** → stop and reconcile the artifact first; reviewing against a stale graph validates fiction

## Collaboration Patterns

- `software-engineering/package-layering.md` — supplies the artifact and the fix vocabulary (move / split / interface)
- `software-engineering/architecture-drift-agent.md` — supplies the drift log; this agent is its per-PR consumer
- `code-review/SKILL.md` — this is one layer of that review stack, and its findings protocol (Important / Nit / Pre-existing) and convergence rules apply here unchanged
- `software-factory/` — in a factory setup this agent is the structural half of the CI-owned gates

## Key Principles

- **Review the delta against the declared graph, never against the file tree.** The artifact is the architecture; the tree is just where files happen to live.
- **Graph evidence or silence.** A structural finding without a layer/edge/number attached is an opinion, and opinions don't converge.
- **Most PRs are structurally empty.** The graph exists precisely so the agent can prove that quickly and get out of the way.
