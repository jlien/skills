---
name: agent-data
description: >
  Data and integration readiness for a business agent — the dependency
  map, canonical semantic layer, deterministic lookups, defensive
  parsing of messy inputs, and feed-health monitoring. Use when wiring
  an agent to systems of record (CRM, ERP), ingesting documents and
  emails, or deciding how much an upstream feed can be trusted.
---

# Agent Data & Integrations

One-line summary: **agents fail at the data layer long before they fail at the model layer — deterministic code owns every boundary between them.**

Credit: checklist items from [Mar deHaym's post on X](https://x.com/mardehaym/status/2129886891575275864).

## The Checklist

- a complete dependency map of every upstream and downstream system of record, with named owners
- a canonical semantic layer and precedence rules for when the CRM and ERP disagree
- a versioned data dictionary encoding internal finance codes, legacy abbreviations, and post-acquisition product SKUs
- deterministic lookups for authoritative pricing, tax rules, currencies, and regional date formats
- deterministic pre-processing and schema validation for messy PDFs, scans, nested attachments, and unstructured emails
- defensive parsing that survives missing fields, "N/A" strings, and a model adding prose before its JSON
- upstream data-freshness checks and schema-drift alerts when a source feed breaks or stalls
- late-arriving data handling and backfill logic

## Conventions That Carry the Value

- **Map the systems before touching them.** Every upstream and downstream system of record gets a named owner; the dependency map is written, not tribal.
- **One canonical semantic layer decides disagreements.** When the CRM and the ERP disagree, a precedence rule answers — the model never adjudicates between systems of record.
- **The data dictionary is versioned and carries the org's history:** internal finance codes, legacy abbreviations, post-acquisition SKUs.
- **Authoritative values come from deterministic lookups,** never model recall: pricing, tax rules, currencies, regional date formats.
- **Messy inputs are pre-processed deterministically.** PDFs, scans, nested attachments and unstructured emails get schema validation before the model sees them; parsing survives missing fields, "N/A" strings, and a model adding prose before its JSON.
- **Feed health is monitored in both directions:** upstream freshness checks and schema-drift alerts when a source breaks, plus late-arriving data handling and backfill logic when it recovers.

## Decision Framework

- **CRM and ERP disagree on a value?** The canonical semantic layer's precedence rule decides. The model is never the tiebreaker.
- **A new input format arrives (a new PDF layout, a new email template)?** Extend the deterministic pre-processing and schema validation first; the model only sees validated input.
- **A source feed stalls?** Freshness check and drift alert fire, and backfill logic handles what arrived late. The agent does not silently proceed on stale data.
