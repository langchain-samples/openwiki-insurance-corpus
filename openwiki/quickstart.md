---
type: policy-assembly
title: Coverage Wiki Quickstart
description: Compact routing map for moving from a coverage question to the governing edition, assembled policy, state overlay, and separate claims or operational guidance. Includes the HO 04 90 2026-01 water-loss route.
tags: [coverage, policy-assembly, claims, editions, water-loss, navigation]
verified:
  - by: openwiki/0.6.1
    at: 2026-12-03T04:22:18.873Z
sources:
  - id: openwiki-source-36bcf8e9754ce8cd9b63db52
    resource: repo://forms/HO/MS/HO-04-90/2026-01.md
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-da67a262bebb42780999bd2a
    resource: repo://guidelines/appetite/tx-homeowners.md
  - id: openwiki-source-fe5cf28f9b15285dd496cba1
    resource: repo://guidelines/claims/water-loss-handling.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
  - id: openwiki-source-8460fe3c58470ce6ec8d9b51
    resource: repo://training/choosing-the-governing-edition.md
  - id: openwiki-source-a6e7a7f52df2ed58605a3898
    resource: repo://training/guidance-versus-contract.md
generated: { by: "openwiki/0.6.1", at: "2026-12-03T04:22:18.873Z" }
---

# Coverage Wiki Quickstart

Use this page as the entry point, not as a substitute for an issued policy, endorsement, state requirement, claims procedure, or underwriting rule. The corpus intentionally cross-wires forms, endorsements, state forms, bulletins, guidance, manuals, memoranda, and training; follow those relationships rather than answering from one isolated document ([corpus relationships](repo://README.md#L119-L122)).

## Source roles

- **Forms and attached endorsements** are contract wording. The applicable edition, Declarations, and complete issued package control.
- **State amendatory forms** are contract wording for their scope; **regulator bulletins** constrain carrier conduct and do not silently create coverage or a deductible.
- **Claims, underwriting, and rating manuals and guidelines** are internal operating controls, not contract authority.
- **Filing memoranda and training** explain changes or teach a method; they do not replace the issued form or create coverage ([document families](repo://README.md#L15-L27), [guidance boundary](repo://training/guidance-versus-contract.md#L15-L23)).

Frozen forms and bulletins remain live by edition, while guidelines and manuals are revised in place; an older form continues to govern policies written under it ([source lifecycle](repo://README.md#L33-L41)). When documents compose, say whether the acting document `supersedes`, `writes back`, `preserves`, `modifies`, `implements`, or `constrains` the other.

## Route every question

```mermaid
flowchart TD
  Q["Coverage or operational question"] --> I["Identify line and state"]
  I --> D["Confirm policy effective date"]
  D --> P["Read Declarations and complete issued package"]
  P --> E["Select governing base and endorsement editions"]
  E --> S["Add applicable state form and regulatory overlay"]
  S --> C["Read exact contract grant exclusions conditions limits"]
  C --> R{"What work remains"}
  R --> CL["Claims guidance and evidence"]
  R --> UW["Underwriting authority and eligibility"]
  R --> RT["Rating controls"]
```
*Caption: Route by policy identity and issued wording before branching to claims, underwriting, or rating operations.*

The repository path carries line, state, form, and edition context for retrieval ([path model](repo://README.md#L26-L31)). In practice:

1. Identify the line (HO-3, HO-4, HO-5, HO-6, or DP-3), state, policy term, and loss or transaction date.
2. Select the edition whose effective interval contains the policy date. Do not replace an older governing edition with the newest repository file.
3. Check Declarations, schedules, referenced pages, and every endorsement. A listed-but-missing endorsement is not an attached write-back; hold and obtain the complete package ([attachment workflow](repo://training/attaching-endorsements.md#L65-L87)).
4. Read the base form, attached endorsement, and state form together. Apply bulletins and internal guidance only for their regulatory or operational purpose.
5. Link to the focused page below, then keep coverage, causation, scope, valuation, payment, authority, and rating as separate work products.

For the full assembly procedure, use [Editions, Endorsements, and State Attachments](policy-assembly/editions-and-state-attachments.md). For the base-form comparison, use [HO-3 Homeowners Special Form Editions](coverage/forms/ho-3.md).

## Focused routes

| Question | Start here | Then verify |
| --- | --- | --- |
| HO-3 edition or base-form wording | [HO-3 editions](coverage/forms/ho-3.md) | Effective date, Declarations, state form, attached endorsements |
| Sewer, drain, or sump backup | [Water backup and sump discharge](coverage/perils/water-backup.md) | Endorsement edition, attachment, water path, preserved exclusions, limit, deductible |
| Policy assembly or edition conflict | [Editions and state attachments](policy-assembly/editions-and-state-attachments.md) | Complete issued package and applicable state overlay |
| Water-loss claim handling | [Water loss claim handling](claims/guidelines/water-loss-handling.md) | Cause, evidence, mitigation, exact contract, scope, valuation, payment, escalation |

## Worked water-loss example: HO 04 90 2026-01

For a policy written on or after **2026-01-01**, route the attached **HO 04 90 2026-01** endorsement; do not import 2010-10 or 2027-01 terms. The 2026-01 endorsement covers direct physical loss to Coverage A, B, and C property from sewer or drain backup or sump, sump-pump, or related-equipment discharge or overflow, including mechanical breakdown. Its default policy-period sublimit is **$10,000** unless the Declarations show more, it is part of—not additional to—the applicable Coverage A–C limits, and a separate **$1,000** deductible applies ([exact 2026-01 grant and amount](repo://forms/HO/MS/HO-04-90/2026-01.md#L1-L23)).

The endorsement does not erase the surrounding contract. Flood, surface water, waves, tidal water, storm surge, body-of-water overflow, and below-ground water remain excluded; known, unreasonable maintenance failure can bar the endorsement loss; and a finished below-grade area requires an operable backwater valve or equivalent device at the time of loss ([2026-01 exclusions and condition](repo://forms/HO/MS/HO-04-90/2026-01.md#L25-L47)). Coverage A and B use the policy settlement basis, while Coverage C is actual cash value unless the Declarations say otherwise ([2026-01 settlement](repo://forms/HO/MS/HO-04-90/2026-01.md#L49-L56)). The base HO-3 still supplies unmodified terms, and a declarations reference alone does not create coverage without the attached endorsement ([HO-3 water exclusions](repo://forms/HO/MS/HO-3/2024-03.md#L593-L601)).

For a claim, confirm the endorsement is actually attached, trace the water source and path, preserve evidence, separate resulting damage from failed-equipment repair or maintenance, then consult the exact edition before applying the sublimit, deductible, and settlement basis. Claims guidance is operational: an inspection, estimate, mitigation authorization, reservation, or partial payment is not acceptance of the whole claim ([water-loss guidance](repo://guidelines/claims/water-loss-handling.md#L12-L24)). Escalate unresolved causation, coverage, valuation, or authority issues rather than guessing ([claims controls](repo://guidelines/claims/water-loss-handling.md#L77-L87)).

## Final check

Before publishing a position, confirm the line, state, effective date, Declarations, base form, endorsement edition and attachment, state overlay, exact grant and exclusions, limits, deductibles, settlement, and evidence. Keep internal guidance, bulletins, memoranda, and training labeled by role. If the package or facts conflict, preserve the uncertainty and route to the assembly or claims page instead of selecting the wording that produces the preferred result.
