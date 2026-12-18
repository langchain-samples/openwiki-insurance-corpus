---
type: coverage
title: Windstorm, Hail, and Named-Storm Deductibles
description: Explains fixed-dollar and percentage wind or hail deductibles, named-storm periods, state caps and notice rules, deductible interaction, and the 2014-02 and 2022-07 HO 23 77 editions. Use it to identify the controlling state, form edition, trigger, calculation base, and notice before applying a deductible.
tags: [windstorm, hail, named storm, deductibles, homeowners insurance]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-ea49da73d188dae27727c39a
    resource: repo://bulletins/CO/doi-2019-05-hail-deductibles.md
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-38049e374f54d1eb9a15f4ef
    resource: repo://bulletins/TX/b-2021-08-windstorm-deductibles.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-822f35c9e6943f4967e8b585
    resource: repo://forms/HO/CO/HO-01-05/2022-10.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-884e0e1bd1dfb4241d618135
    resource: repo://forms/HO/MS/HO-23-77/2014-02.md
  - id: openwiki-source-a831e6cf8f75394917fb0dc8
    resource: repo://forms/HO/MS/HO-23-77/2022-07.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---
# Windstorm, Hail, and Named-Storm Deductibles

## At a glance

A wind, hail, or named-storm deductible is a **loss-sharing term**, not a coverage grant. The claim still must involve covered property and covered direct physical loss. The deductible then reduces the amount payable; it does not make an excluded cause covered or increase a policy limit.

The controlling answer is document-specific. Before quoting a percentage or deciding whether a deductible applies, identify:

1. the state and insured location;
2. the policy and endorsement editions in force when the loss occurred;
3. the declarations or policy record showing the selected deductible;
4. the cause and timing of the claimed damage; and
5. any state amendatory endorsement and applicable state bulletin.

The [2024-03 HO-3](../../../forms/HO/MS/HO-3/2024-03.md) supplies the underlying policy framework. A state amendatory endorsement changes that contract where its terms differ; a bulletin is a separate state constraint on how the insurer may offer, disclose, or administer the deductible. A bulletin should not be treated as a substitute for the attached endorsement or declarations.

```mermaid
flowchart TD
    start["Reported wind or hail damage"] --> identify["Identify state and policy edition"]
    identify --> docs["Read declarations and attached endorsements"]
    docs --> cause["Establish covered cause and loss timing"]
    cause --> named["Does a named storm period or named storm term apply"]
    named -->|"yes"| period["Apply the state or endorsement period"]
    named -->|"no"| base["Use the applicable wind or hail trigger"]
    period --> amount["Determine covered loss under coverage terms"]
    base --> amount
    amount --> calc["Calculate fixed or percentage deductible"]
    calc --> interaction["Apply occurrence and other-deductible rules"]
    interaction --> payment["Subtract deductible and apply limits"]
```

*This flow shows the document-and-loss sequence for selecting and applying a peril deductible.*

## Fixed-dollar versus percentage deductibles

### Fixed-dollar deductible

A fixed deductible is a stated dollar amount. The underlying form ordinarily applies it to the covered loss before payment. For example, the 2024-03 HO-3 says that the insured recovers only the amount remaining after the deductible and that the insurer may deduct it from payment; it also states a $1,000 minimum for Section I loss unless modified by an endorsement. The 2026-01 DP-3 instead states a $1,500 minimum and directs the insurer to use the most specific deductible when more than one could apply.

A fixed deductible is therefore not calculated from the repair estimate or from the amount of damage unless the policy says so. Confirm the dollar amount in the declarations or policy record, then determine the covered loss under the applicable valuation and coverage provisions.

### Percentage deductible

A percentage deductible is calculated from the contractual **deductible base**, not automatically from the contractor's estimate:

> percentage deductible = applicable percentage × contractual limit or other stated base

The 2014-02 HO 23 77 uses the limit of insurance for the covered dwelling as its calculation base. The 2022-07 HO 23 77 defines the percentage deductible by reference to the applicable limit of liability and says that the calculation may be made separately for each covered property when the applicable basis requires it. Those are materially different edition-specific mechanics; do not silently use the newer calculation rule for a policy written under the older edition.

Example only: if the controlling endorsement applies 2% to a $400,000 dwelling limit, the deductible is $8,000. If the covered loss is $30,000, the amount remaining before other policy limits and adjustments is $22,000. If the covered loss is less than or equal to the deductible, the covered loss can produce no payment after the deductible, but that result is not the same as an exclusion.

The percentage base is separate from claim valuation. Replacement-cost or actual-cash-value rules determine the covered amount; the deductible provision identifies the base and the point at which the deductible is applied. For roof claims, keep the deductible calculation separate from the roof settlement method described in [roof settlement](../settlement/roof-settlement.md).

## What triggers the deductible

The 2014-02 and 2022-07 HO 23 77 endorsements apply to covered direct physical loss caused by windstorm or hail. Both editions address wind, hail, wind-driven objects, and resulting water entry only within the stated coverage conditions. The 2022-07 edition expressly requires that windstorm or hail create the opening for covered wind-driven rain, and it says that the percentage deductible applies when windstorm or hail is a cause of loss, including when another cause also contributes.

A weather report or the presence of a storm nearby is not enough by itself. Determine whether the claimed damage is covered and whether windstorm or hail caused it. Separate covered storm damage from wear, deterioration, defective construction, maintenance conditions, excluded water, and other uncovered damage before calculating the deductible. The state forms likewise require a factual cause-of-loss determination rather than an automatic deduction merely because a named storm or weather event occurred.

## How the HO 23 77 editions differ

HO 23 77 is contract language only when it is attached to the policy. It controls over conflicting underlying policy language within its scope, while unchanged policy terms remain applicable.

| Edition | Status | Core calculation and interaction rules |
| --- | --- | --- |
| [HO 23 77, 2014-02](../../../forms/HO/MS/HO-23-77/2014-02.md) | Superseded for policies effective on or after 2022-07-01; remains applicable to policies written under it | Declarations percentage is subject to a 1% minimum and 5% maximum. The base is the limit of insurance for the covered dwelling. It applies separately to each covered loss, but related damage from the same windstorm or hail event may be treated as one loss. The form says not to apply more than one deductible to the same covered loss unless the policy requires otherwise. |
| [HO 23 77, 2022-07](../../../forms/HO/MS/HO-23-77/2022-07.md) | Current replacement edition in the supplied source; effective 2022-07-01 | Defines a percentage deductible by the applicable limit of liability and can determine it separately for each covered property when the stated basis requires. It applies to each Windstorm or Hail Loss and is not duplicated with another deductible for the same loss unless the policy terms require that result. |

The 2022-07 edition also expressly applies its percentage deductible to loss of use when that loss is part of a covered Windstorm or Hail Loss. That does not create loss-of-use coverage; the underlying policy must provide it. The edition also preserves the underlying policy's exclusions, conditions, property limits, and valuation rules.

## Named-storm periods

A named-storm period is a timing rule, not proof that damage is covered. The state amendatory forms supplied here define it through an official named-storm designation. In both the 2023-07 Florida HO 01 09 and the 2022-01 Texas HO 01 45, the period begins when the governmental weather authority's designation begins and continues for **72 hours after the designation ends**. The forms permit the insurer to use official weather records and other reliable information to determine when the loss occurred. The date a claim is reported, or the date damage is discovered, does not necessarily establish when the loss occurred.

A named-storm designation does not itself establish direct physical loss, coverage, causation, or the applicable deductible. Check the policy's named-storm or hurricane term, the state amendment, the declarations, and the facts of the loss. A later designation does not change the timing of an earlier loss, and a named-storm period does not turn an excluded peril into a covered one.

## State caps, floors, and notice rules

The figures below are tied to the cited state and edition. They are not portable rules for every policy.

| State and contract document | Contract term | Separate state constraint or disclosure rule |
| --- | --- | --- |
| **Colorado — HO 01 05, 2022-10** | The Colorado endorsement sets a 1% minimum and 5% maximum for the windstorm and hail deductible and applies it to covered windstorm or hail loss. It also provides one-deductible treatment for related damage from the same occurrence. | Colorado Bulletin DOI-2019-05 likewise caps a windstorm and hail deductible at 5% of applicable covered loss, requires the policy to identify the value used for a percentage calculation, and requires clear pre-bind disclosure. The bulletin constrains administration and disclosure; the endorsement supplies the contractual term. See the [Colorado state overlay](../../state-overlays/colorado.md). |
| **Florida — HO 01 09, 2023-07** | The Florida endorsement states a 2% minimum and 15% maximum for its Windstorm and Hail Deductible and says it applies separately from another deductible when the endorsement's terms require it. Its named-storm period runs through 72 hours after the official designation ends. | Florida Bulletin OIR-2022-01 requires disclosure of the trigger, calculation basis, deductible relationship, and selected percentage. It states a 2% minimum for named-storm deductible disclosures, a 10% maximum for hurricane deductible disclosures, and at least 45 days' notice before an increase in a windstorm deductible takes effect. Thus the bulletin is a regulatory constraint and disclosure rule distinct from the endorsement's 2%-to-15% contract wording. See the [Florida state overlay](../../state-overlays/florida.md). |
| **Texas — HO 01 45, 2022-01** | The Texas endorsement sets a 1% minimum and 10% maximum for the Windstorm and Hail Deductible. Its named-storm period continues for 72 hours after the official designation ends, and its endorsement notice provision requires 45 days before an increase in the windstorm deductible. | Texas Bulletin B-2021-08 sets a 1% minimum for a named-storm windstorm and hail deductible, caps a hurricane deductible at 5%, caps a seacoast-territory windstorm deductible at 10%, and requires at least 30 days' written notice before a windstorm deductible increase. The bulletin constrains the endorsement's otherwise broader 1%-to-10% range; the 45-day endorsement notice is a separate contract requirement when it governs. See the [Texas state overlay](../../state-overlays/texas.md). |

Read the state bulletin and the attached form together. A bulletin may constrain what an insurer may offer or how it must disclose and administer a contractual term, but it does not by itself replace the declarations or rewrite HO 23 77.

## Deductible interaction and claim calculation

Use this order unless the controlling policy or state amendment directs otherwise:

1. **Identify the governing documents.** Confirm the state, effective date, base form, attached endorsement edition, declarations, and any state-specific amendment.
2. **Establish coverage and cause.** Determine the covered property, direct physical loss, cause, and any concurrent or excluded cause. Do not apply a peril deductible to excluded damage.
3. **Group the loss under the contract.** Determine whether damage is one covered loss or separate occurrences. The 2014-02 HO 23 77 treats related damage from the same windstorm or hail event as one loss; the Colorado endorsement similarly applies one deductible to covered damage arising from the same occurrence. Separate weather events may produce separate deductibles.
4. **Select the most specific applicable deductible.** A base deductible and a wind, hail, hurricane, or named-storm deductible do not automatically stack. The 2026-01 DP-3 and Texas bulletin materials require the policy record and specific policy language to support any multiple-deductible treatment. The 2022-07 HO 23 77 generally bars duplicating a deductible for the same Windstorm or Hail Loss unless the policy requires it; Florida's endorsement and the applicable state rules must be read for the particular policy.
5. **Determine the covered amount.** Apply the coverage grant, exclusions, valuation, and applicable limits. Keep uncovered items and unrelated causes out of the deductible base.
6. **Calculate and subtract.** Apply a fixed dollar amount or the edition-specific percentage to its contractual base, then subtract the deductible from the covered loss. Payment remains subject to limits and other adjustments.
7. **Explain and document.** Identify the policy provision, deductible amount or percentage, calculation base, covered amount, occurrence treatment, and facts supporting causation. Preserve declarations, endorsements, weather information, inspection evidence, estimates, and notice records.

A repair estimate is evidence of the amount claimed, not automatically the percentage-deductible base. Likewise, a named storm report is evidence relevant to timing, not a coverage determination. When the declarations, endorsement, state amendment, and bulletin do not align, stop and reconcile the documents rather than choosing a number from the deductible label alone.

## Related pages and primary sources

- [Roof settlement](../settlement/roof-settlement.md) — keep roof valuation and settlement rules separate from deductible calculation.
- [Colorado state overlay](../../state-overlays/colorado.md)
- [Florida state overlay](../../state-overlays/florida.md)
- [Texas state overlay](../../state-overlays/texas.md)
- [HO-3 Special Form, 2024-03](../../../forms/HO/MS/HO-3/2024-03.md)
- [DP-3 Special Form, 2026-01](../../../forms/DP/MS/DP-3/2026-01.md)
- [HO 23 77, 2014-02](../../../forms/HO/MS/HO-23-77/2014-02.md)
- [HO 23 77, 2022-07](../../../forms/HO/MS/HO-23-77/2022-07.md)
- [Colorado HO 01 05, 2022-10](../../../forms/HO/CO/HO-01-05/2022-10.md)
- [Florida HO 01 09, 2023-07](../../../forms/HO/FL/HO-01-09/2023-07.md)
- [Texas HO 01 45, 2022-01](../../../forms/HO/TX/HO-01-45/2022-01.md)
- [Colorado Bulletin DOI-2019-05](../../../bulletins/CO/doi-2019-05-hail-deductibles.md)
- [Florida Bulletin OIR-2022-01](../../../bulletins/FL/oir-2022-01-hurricane-deductible.md)
- [Texas Bulletin B-2021-08](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md)
- [State Wind and Hail Deductibles Explained](../../../training/state-deductibles-explained.md)
