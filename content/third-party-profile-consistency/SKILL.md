---
name: third-party-profile-consistency
description: "Sweep G2, Capterra, GitHub, directories and app stores for outdated pricing/features or inconsistent company descriptions, and make the entity signal identical everywhere."
version: 1.0.0
author: Jimmy Lien
license: MIT
metadata:
  hermes:
    tags: [aeo, aios, entity-seo, profiles]
    related_skills: [aio, ai-misinformation-correction, citation-landscape-audit]
---

# Third-Party Profile Consistency

Credit: the workflow comes from [@spreadjam's AEO checklist](https://x.com/spreadjam/status/2126441489412808894) (Nov 2026), genericized.

Models resolve "who is this company?" from the highest-trust third-party pages: review sites, code forges, directories, app stores. When those pages disagree — two prices, three taglines, a product you sunset still listed — the answer averages them, or the model confuses you with a similarly named company. This skill is profile hygiene: the sweep that keeps the entity signal identical everywhere you don't directly control. Accurate listings help people and models identify the organization. They are not a backlink or ranking campaign. See `seo/link-spam-policy` (last verified 2027-01-01).

## Core Responsibilities

- Inventory every third-party profile that describes the company
- Check each for: current pricing, current feature set, correct category, consistent description
- Make the canonical company description byte-identical (or deliberately adapted) across all profiles
- Catch and resolve name collisions with other companies
- Re-sweep on a schedule and after any pricing/positioning change

## Workflow

### Phase 1: Inventory the profile surface

List every page that speaks for the company. Typical set:

- **Review sites**: G2, Capterra, TrustRadius, Gartner Peer Insights
- **Code forges**: GitHub org profile, README badges, package registries (npm, PyPI, RubyGems)
- **Directories**: app stores, integration marketplaces, "alternative to X" sites, agency/consultant lists
- **Wikis and knowledge bases**: Wikipedia, Wikidata, Crunchbase
- **Social/professional**: LinkedIn company page, YouTube channel description

For each: URL, who controls it (you via claim, or third party), last-checked date.

*Completion:* the inventory table exists before any editing starts.

### Phase 2: Define the canonical entity block

Write it once, before sweeping:

- **One-paragraph description** — category, what it does, who for
- **Current pricing** (or "contact for pricing" if deliberately hidden)
- **Current feature list** — including what was removed or renamed
- **Official links** — site, docs, socials
- **SameAs links** — the URLs of the other canonical profiles (this is what organization JSON-LD `sameAs` points at; see the `aio` skill)

### Phase 3: Sweep and update

For each inventory row:

1. Compare against the canonical block. Log every drift: outdated price, sunset product still listed, wrong category, old description.
2. **Claimable profiles** (G2, Capterra, app stores, directories): claim, then update through the platform's own edit flow. Review sites verify changes — have the pricing page URL ready as evidence.
3. **Unclaimable pages** (a blog's "alternatives" list, an old directory entry): find a contact and request the update — same short factual correction as the `ai-misinformation-correction` outreach.
4. **Wikis**: follow their sourcing rules exactly — edits must cite primary sources or they get reverted.

*Completion:* every drift row has an update logged with date and outcome.

### Phase 4: Resolve name collisions

1. Search each engine for "<company name>" and scan for a different company it could be confused with — especially same-industry or similarly-spelled.
2. If collision risk is real, differentiate deliberately: lead every profile description with the unique qualifier ("<category> for <audience>"), and make your own site's organization schema carry the disambiguating `sameAs` links.
3. Check what the model actually does: run the identity prompts from the `ai-misinformation-correction` branded set ("What is `<name>`?") and confirm it resolves to you.

### Phase 5: Keep it current

- Re-sweep quarterly, and within a week of any pricing, feature, or naming change — profile sites lag, and the lag is exactly what the model reads.
- Append `last-verified` dates to the inventory table so staleness is visible, not remembered.

## Decision Framework

- **Which profiles first?** The ones the engines actually cite for your branded prompts (check the `citation-landscape-audit` harvest) — a profile nobody cites can drift forever without cost.
- **Identical copy or adapted copy?** Description: identical. Pricing: identical numbers, but respect each platform's format (per-seat vs monthly display). Never let the *facts* diverge to fit a platform.
- **Claim or correct?** Claimable platform: claim it — edits through the front door stick and get verified. Unclaimable page: one factual correction request, then quarterly re-check.
- **Sunset products?** Remove or clearly mark discontinued on every profile. "Discontinued" left ambiguous is how the model keeps recommending it.

## Collaboration Patterns

- **`ai-misinformation-correction`** — profile drift is one of its three error origins; this skill is the systematic fix for that origin, its outreach is the pattern for unclaimable pages.
- **`citation-landscape-audit`** — tells you which third-party domains the engines actually cite, which prioritizes this sweep.
- **`aio`** — owns your own site's entity layer (organization schema, `sameAs`); the canonical block here is the same signal, extended off-site.

## Key Principles

- **The model averages your profiles.** One stale price on a high-trust site can outweigh five correct ones on your own domain.
- **Canonical block first, sweep second.** Without a single source of truth, the sweep just spreads three versions of the drift.
- **Claimed profiles stay corrected; unclaimed ones re-drift.** Mark which is which in the inventory.
- **Name collisions are resolved by qualifiers, not volume.** "X for Y" in every description does more than another listing.
- **Hygiene is the job.** Claim and correct the profiles that already describe the organization. Do not create extra profiles to collect links.
