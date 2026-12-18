---
type: operational reference
title: Rating Inputs and Adjustments
description: Operational reference for the property, occupancy, location, coverage, deductible, and account inputs used in personal-lines rating. Explains base-rate selection, approved adjustments, peril-specific deductible handling, validation, referral, and recordkeeping.
tags: [rating, underwriting, inputs, adjustments, deductibles, personal-lines]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-add01ee6690ea277c5253419
    resource: repo://manuals/rating/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---
# Rating Inputs and Adjustments

Rating is a controlled underwriting process, not a way to infer coverage. Assemble a complete submission, verify material facts, select the applicable rating basis, and preserve the evidence for the result. The rating manual requires the file to support the classification, coverage treatment, and premium; unsupported verbal assumptions are not sufficient ([rating manual](../../../manuals/rating/manual.md)). The underwriting manual likewise requires current, reliable information and referral of material uncertainty ([underwriting manual](../../../manuals/underwriting/manual.md)).

## Rating workflow

```mermaid
flowchart TD
    A["Complete submission"] --> B["Verify material facts"]
    B --> C{"Location and product eligible"}
    C -->|No or unclear| R["Refer or resolve"]
    C -->|Yes| D["Select territory and base rate"]
    D --> E["Apply approved adjustments"]
    E --> F["Confirm deductible treatment"]
    F --> G{"Inputs and system result agree"}
    G -->|No| R
    G -->|Yes| H["Recalculate and final review"]
    H --> I["Record and release rate"]
```

This flow summarizes the rating manual’s required sequencing: establish supportable inputs and eligibility before applying rates or adjustments, then validate the final result before release.

## Material inputs

### Submission and risk classification

Do not assign a final rating basis to an incomplete submission. Confirm and document:

- **Occupancy and use:** owner-occupied, tenant-occupied, seasonal, vacant, under renovation, incidental business, short-term rental, or other nonstandard use. Unclear occupancy or use can change the rating path and requires referral.
- **Location:** verify the insured location before applying territory, protection, or catastrophe treatment. Do not substitute a nearby territory. A changed location requires deductible eligibility to be revalidated.
- **Product and form:** select the form for the property type, occupancy, and requested coverage. A base-rate table does not replace eligibility review or underwriting judgment.
- **Property characteristics:** construction, dwelling age, roof covering and condition, material renovation, additions, and electrical, plumbing, heating, or roofing updates. Apply age, construction, and roof factors only when the underlying information is reliable.
- **Valuation and limits:** establish replacement cost with approved methodology, reconcile the dwelling limit to that estimate, and document material variances. Review limits when valuation or coverage changes affect the rating basis.
- **Protection and catastrophe exposure:** verify protection-class information and protective-device credits; identify coastal, wind-prone, flood-prone, brush, woodland, or similar catastrophe exposure when applicable.
- **Loss and condition information:** review prior losses, open claims, unrepaired damage, and known conditions before binding. Current adverse conditions can require referral even where loss history is favorable.
- **Account and requested treatment:** verify prior coverage, package or companion relationships, requested credits, discounts, endorsements, and interested-party data. Interested-party data supports administration but does not replace risk evidence.

The practical rule is to record the source of every material input and resolve conflicts affecting eligibility, classification, valuation, or premium. If reliable evidence cannot resolve the conflict, refer it rather than estimate a favorable value.

## Base rates and adjustments

For HO-3, use the territory table to identify the applicable base rate after confirming that the risk location supports the territory. For eligible HO-4 and HO-6 risks, use the corresponding territory, construction, and protection-class table. The selected territory and base rate belong in the rating record. The tables are starting points, not authority to bypass underwriting ([rating tables and procedure](../../../manuals/rating/manual.md)).

Apply approved rating adjustments **after** selecting the applicable base rate. A factor tied to a limit, such as loss of use, is applied to the premium developed before that adjustment. Apply only factors supported by the underlying property or account facts; do not manufacture an adjustment from an incomplete description. Credits, discounts, package treatment, and account-related adjustments must be verified and documented.

Keep adjustment types distinct:

- A deductible factor reflects the insured’s retained loss participation and must correspond to the final deductible.
- A coverage-limit or form adjustment reflects the selected coverage basis and should be applied in the order specified by the rating table or approved system.
- A discretionary credit or discount requires its own verified eligibility; it cannot substitute for an unresolved underwriting decision.

Use the approved rating tool and current workflow. Do not manually substitute a factor, retain a factor after changing its input, or use a system result that conflicts with the documented facts without authorized review. Recalculate after an accepted change and perform a final reasonableness review before releasing the quote or policy.

## Deductibles

For standard Section I handling, the all-other-perils (AOP) deductible is no lower than **$500**. Reject an entry below that floor. Select only an option available in the rating system and applicable to the coverage package and location. Do not create a custom deductible, waive a deductible, or infer an absent selection without underwriting authority. An absent, conflicting, unvalidated, or unavailable selection is incomplete rating information and requires clarification or referral.

Confirm that the narrative description matches the coded system selection. Once confirmed, use the system-generated deductible factor. If the deductible changes, recalculate the premium and do not retain the prior factor. Preserve the existing deductible for an unrelated transaction change only when eligibility is unchanged; revalidate it when location, occupancy, construction, protection, limits, covered perils, or other eligibility facts change.

Peril-specific treatment controls when it applies:

- Apply a peril-specific deductible before applying the AOP deductible to that peril.
- Do not use the AOP deductible for a loss subject to a separate peril deductible, or apply a separate deductible to excluded coverage.
- Confirm cause-of-loss coding identifies the applicable deductible.
- Confirm named-storm minimums, wind deductible ceilings, and whether wind or named-storm coverage is actually present before accepting those selections.
- Use the most restrictive applicable requirement unless underwriting directs otherwise; do not replace a mandatory deductible with an optional one.

A deductible does not cure unacceptable property conditions. Reducing one on a loss-affected risk, applying different deductibles to similarly rated coverages, backdating a change, or using a deductible to offset another rating characteristic requires review or referral. See [Endorsements and Deductibles](../manual/endorsements-and-deductibles.md) and [Wind and hail deductibles](../../coverage/perils/wind-hail-deductibles.md) for related handling.

## Final controls and record

Before binding or releasing the final rate:

1. Verify the final location, product, territory, classification, limits, coverage package, adjustments, and deductible.
2. Confirm that system selections, factor outputs, narrative descriptions, and issued terms agree.
3. Recalculate after every accepted input or deductible change.
4. Resolve or refer conflicts, missing material information, system errors, unsupported credits, and results that do not reasonably match the documented exposure.
5. Record the sources, selected rating basis, factors and adjustments, deductible and coverage part, approvals, referrals, corrections, and final review.

Do not bind while a required deductible, eligibility fact, or referral remains unresolved. Underwriting direction controls risk selection and file handling; the issued policy and attached forms determine coverage.

## Sources

- [Homeowners and Dwelling Rating Manual](../../../manuals/rating/manual.md)
- [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md)
- [Endorsements and Deductibles](../manual/endorsements-and-deductibles.md)
