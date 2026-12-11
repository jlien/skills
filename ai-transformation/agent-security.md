---
name: agent-security
description: >
  Security and access for a business agent — read-only by default,
  per-agent service principals, vault-held secrets, injection defenses,
  sandboxed egress, scoped tool allowlists, and a tested 30-second kill
  switch. Use before granting an agent any credential, write
  permission, or external tool, and when answering a security review.
---

# Agent Security & Access

One-line summary: **default read-only, vault-held secrets, sandboxed egress, and a kill switch that works without the builder — trust is earned by metrics, never granted up front.**

Credit: checklist items from [Mar deHaym's post on X](https://x.com/mardehaym/status/2129886891575275864).

## The Checklist

- read-only access by default until the agent earns write permissions through production metrics
- in-tenant deployment inside your own VPC (Azure Foundry, AWS Bedrock, or private cloud) with zero-retention endpoints and regional data residency
- a PII/PHI classification map with deterministic redaction or masking before data hits the model boundary
- retention TTLs and cascading deletion across databases, vector stores, logs, and eval datasets
- dedicated, least-privilege service principals per agent, never a developer's personal OAuth token
- RBAC and row-level security enforced at the data and MCP layer so the agent inherits the requesting user's permissions
- strict cross-tenant and cross-business-unit isolation tested with negative permission tests
- separated dev, staging, and production environments with isolated credentials
- secrets stored in a vault and injected by a restricted execution service, never exposed to the model's context window or shell
- short-lived credentials, automated key rotation, and instant offboarding revocation
- indirect prompt-injection defenses and strict separation between untrusted external content and system instructions
- sandboxed execution (Docker/Fargate) with egress allowlists (network policy/iptables) blocking unapproved endpoints
- an allowlist of scoped tools with strict parameter validation, where the agent cannot escalate its own permissions
- rate limits on tool calls, bulk exports, and outbound communications
- a pre-launch security review and adversarial red-teaming on every customer-facing surface
- a tested kill switch that revokes access in under 30 seconds without paging the original builder

## Conventions That Carry the Value

- **Read-only until metrics earn write.** A new hire doesn't get production write access on day one; neither does an agent.
- **Identity is per-agent and least-privilege.** A dedicated service principal, never a developer's personal OAuth token — offboarding one person must never break the agent.
- **Permissions inherit the requesting user.** RBAC and row-level security enforced at the data and MCP layer, so the agent can never see more than the human behind the request.
- **Isolation is tested negatively.** Cross-tenant and cross-business-unit attempts must demonstrably fail — a negative permission test is a test, not an assumption.
- **Secrets never touch the model.** Vault-stored, injected by a restricted execution service, short-lived, rotated, and revoked instantly at offboarding. Not in the context window, not in a shell.
- **PII/PHI is classified and redacted deterministically before the model boundary,** and retention TTLs with cascading deletion cover databases, vector stores, logs and eval datasets.
- **Untrusted content is quarantined from system instructions.** Every external text is an injection surface until proven otherwise.
- **Execution is sandboxed with an egress allowlist.** Docker/Fargate plus network policy blocking unapproved endpoints; tools are a scoped allowlist with strict parameter validation, and the agent cannot escalate its own permissions.
- **Abuse has hard limits:** rate limits on tool calls, bulk exports, and outbound communications.
- **Red-team before launch, kill switch always.** Security review and adversarial red-teaming on every customer-facing surface; the kill switch revokes access in under 30 seconds without paging the original builder, and it is tested.

## Decision Framework

- **Does the agent need write access?** Not until production metrics earn it. Read-only is the default state, not the starting discount.
- **A new tool or endpoint is proposed?** Allowlist entry, parameter validation, and a rate limit before the first call — not after.
- **Deployment outside your VPC?** No. In-tenant (Azure Foundry, AWS Bedrock, private cloud) with zero-retention endpoints and regional residency, or the data doesn't go.
- **Who can trip the kill switch?** Anyone on call, in under 30 seconds, without finding the original builder. If only the builder can stop it, it isn't a kill switch.

Adversarial red-teaming methodology: see the `security/web-pentest` skill. Prompt-level review before merge: see the `code-review` skill.
