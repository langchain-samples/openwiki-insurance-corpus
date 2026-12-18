---
type: coverage
title: Roof Settlement
description: Explains base-form roof surfacing valuation, the governing HO 23 74 actual-cash-value schedule editions, age triggers, depreciation, payment floors, scope boundaries, and the Colorado disclosure overlay. Use it to separate coverage and causation from the later roof settlement calculation.
tags: [roof settlement, roof surfacing, actual cash value, homeowners insurance, dwelling fire, claims handling, Colorado]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-662caafdca8e6cd719c848e2
    resource: repo://bulletins/CO/doi-2022-08-roof-settlement.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-a7812317f4b735061e88f5bb
    resource: repo://forms/HO/MS/HO-23-74/2018-09.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
  - id: openwiki-source-bd72217ccf2c34d71ac4e618
    resource: repo://training/roof-claims-and-the-schedule.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---
# Roof Settlement

“Roof settlement” has two different meanings in a claim file. The base policy may exclude loss caused by structural settling of a roof, while a roof-settlement endorsement changes how otherwise covered **roof surfacing** is valued. Do not treat an age-based actual-cash-value (ACV) schedule as a grant of coverage or as a finding that the roof structurally settled.

## Governing order

Use this order for a roof claim:

```mermaid
flowchart TD
  Start["Reported roof damage"] --> Policy["Identify the policy edition and attached endorsements"]
  Policy --> Cause["Determine covered cause and direct physical loss"]
  Cause --> Scope["Separate roof surfacing from decking framing and interior property"]
  Scope --> Trigger["Test the age and attachment trigger in the governing wording"]
  Trigger --> Scheduled["Apply the applicable HO 23 74 valuation and payment rules"]
  Trigger --> Base["Use the base-form settlement rules for covered roof surfacing"]
  Scheduled --> Amount["Calculate covered repair or replacement amount"]
  Base --> Amount
  Amount --> Adjust["Apply depreciation percentage rules and any payment floor"]
  Adjust --> Deductible["Apply the applicable deductible"]
  Deductible --> Explain["Explain coverage scope valuation and payment separately"]
```

This flow shows why the schedule is applied only **after** causation and covered scope are established. The final payment explanation should identify the covered damage, valuation basis, adjustments, deductible, and result separately.

## Base-form treatment

The base form remains the starting point unless an applicable endorsement changes it:

- The **HO-3 2024-03** form settles covered dwelling damage on the dwelling’s applicable basis, including replacement-cost treatment when the form’s insured-to-value condition is met. Its roof-surfacing provision says to use that dwelling basis unless an ACV roof schedule endorsement is attached. The endorsement therefore changes the valuation of roof surfacing, not the coverage analysis for other dwelling property. See [HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md).
- The **DP-3 2026-01** form expressly settles roof surfacing on an ACV basis unless an ACV roof schedule endorsement is attached, and limits that basis to roof surfacing. The form points to the 2025-05 HO 23 74 wording when the endorsement is attached. See [DP-3 2026-01](../../../forms/DP/MS/DP-3/2026-01.md).

The declarations, policy jacket, and attached endorsement control the particular risk. Do not select an HO 23 74 edition because it produces a preferred result. Confirm which wording was issued and made part of the policy.

### Structural settling is a separate coverage question

Both the HO-3 2024-03 and DP-3 2026-01 base forms exclude loss caused by settling, shrinking, bulging, or expansion of a roof. The HO-3 separately addresses direct physical loss caused by covered collapse; the DP-3 separately limits its settling exclusion and treats cracking caused directly by a covered peril differently. This exclusion analysis precedes any ACV schedule calculation. See [HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md) and [DP-3 2026-01](../../../forms/DP/MS/DP-3/2026-01.md).

## Which HO 23 74 edition governs?

The endorsement is not interchangeable across policy periods:

| Edition | Governing policy population | Age trigger | Main payment rule |
| --- | --- | --- | --- |
| **2018-09** | Policies written under the 2018-09 wording. The form identifies this edition as superseded for policies effective on or after 2025-05-01, but it remains in force for policies written under it. | Roof surfacing has reached **15 years** at the time of loss. | ACV after depreciation. For qualifying composition shingle surfacing, the stated payable percentage is **25%**; the edition also states a **25% minimum payable percentage** of roof-surfacing replacement cost. |
| **2025-05** | Policies effective on or after **2025-05-01** when this endorsement is attached. The 2025-05 wording is referenced by both the current HO-3 and DP-3 seed forms. | Roof Age is **12 years or greater** at the time of loss. | ACV based on the damaged surfacing’s condition and supported depreciation. For composition shingle surfacing in the applicable age category, the deductible section states a **20% payable percentage**. Its exclusions section separately states that covered roof-surfacing payment will not be less than **30% of applicable replacement cost**. |

The table identifies the supplied endorsement wording; it does not replace the policy’s actual attachment and applicable state requirements. A policy with an older endorsement does not become a 2025 policy merely because the claim is adjusted later.

## Applying the 2018-09 edition

The 2018-09 endorsement applies its ACV settlement when the roof surfacing reached 15 years of age at the time of loss. ACV is the reasonable like-kind-and-quality repair or replacement amount less depreciation. Depreciation may reflect age, condition, useful life, wear, and obsolescence, and the endorsement permits depreciation of necessary labor when applied reasonably and consistently.

For composition shingle roof surfacing that has reached the applicable age, the endorsement states a 25% payable percentage. That percentage applies only to the covered amount attributable to the qualifying composition shingle surfacing, not to other covered property, and the covered amount is determined before the deductible. The same edition’s exclusions section states that the minimum payable percentage of roof-surfacing replacement cost is 25%. Keep the percentage rule, the covered-loss calculation, the floor, and the deductible visible as separate calculation steps.

The 2018-09 wording does not make replacement automatic. It pays for repair when repair can restore the damaged surfacing to like kind and quality and uses replacement when repair is not reasonably feasible. It does not pay for undamaged surfacing merely to obtain a uniform appearance, or for improvements, betterments, or higher-quality materials. Necessary work on undamaged surfacing must be tied to completing covered repairs and remains subject to the ACV basis.

See [HO 23 74 2018-09](../../../forms/HO/MS/HO-23-74/2018-09.md).

## Applying the 2025-05 edition

The 2025-05 endorsement triggers ACV when the damaged roof surfacing is at least 12 years old at the time of loss. Roof Age is the age of the damaged portion, not automatically the age of the underlying structure or of every other roof plane. The endorsement permits age to be established from installation records, permits, invoices, inspections, photographs, statements, or other reliable evidence.

The endorsement defines ACV as the value at the time of loss after deduction for depreciation, condition, age, and obsolescence. Depreciation must reasonably reflect the pre-loss condition of the damaged surfacing; it cannot be based on a condition that did not exist before the loss. The wording also says labor depreciation is not applied unless the law applicable to the loss permits it. Record the evidence supporting age, condition, useful life, repairability, and any depreciation rather than applying a fixed assumption to every old roof.

Two 2025-05 numerical provisions must not be conflated:

1. For composition shingle roof surfacing within the applicable age category, the deductible section states a **20% payable percentage**, applied only to that qualifying surfacing and determined before the deductible.
2. The “What Remains Excluded” section states that the amount payable for covered roof-surfacing loss will not be less than **30% of the applicable replacement cost**. This is a separate minimum-payment floor and does not create coverage for an excluded loss or increase the policy limit.

Apply the attached 2025-05 wording as a whole, including both provisions, and document how the percentage and floor interact in the actual calculation. Do not substitute the 2018-09 25% rule for the 2025-05 text.

As with the earlier edition, the 2025-05 endorsement does not pay for undamaged surfacing solely for uniform appearance, unrelated pre-loss conditions, or betterment. It can include associated materials, disposal, or detachment and resetting when reasonably necessary to complete covered repairs and otherwise covered by the policy. Building-requirement costs are handled separately under the applicable ordinance-or-law coverage rather than being silently folded into the surfacing valuation.

See [HO 23 74 2025-05](../../../forms/HO/MS/HO-23-74/2025-05.md).

## Covered-scope boundaries

The schedule is a valuation rule for covered roof surfacing. It is not a shortcut through coverage:

1. **Cause first.** Identify the reported event and decide whether it caused direct physical loss under the base form. Wear, deterioration, defective installation, maintenance conditions, pre-existing damage, and structural settling are not converted into covered damage by the schedule. A covered peril may still cause new, distinguishable damage to an aged roof; age alone is not a denial.
2. **Property second.** Identify the damaged component. Roof surfacing is the exterior weather-resistant material that sheds water and protects the structure. Decking, framing, interior finishes, gutters, and personal property are not automatically roof surfacing and must be evaluated under their own applicable terms.
3. **Scope third.** Limit the estimate to damage caused by the covered loss. Replacement of undamaged surfacing for matching or uniform appearance is generally outside the schedule unless another applicable coverage, such as covered ordinance-or-law work, independently supports it. Separate covered and uncovered work and allocate an inseparable estimate reasonably.
4. **Valuation fourth.** Only after covered scope is established should the adjuster decide whether the governing edition triggers, determine repair versus replacement, calculate ACV and depreciation or the applicable percentage, apply any floor, and then apply the deductible.

For handling evidence, obtain photos of damaged and undamaged areas, identify the material, preserve samples when reasonably possible, and document installation history, prior repairs, maintenance, and prior damage. Contractor opinions and estimates are evidence of scope and cost, not the coverage decision. The [roof claim-handling guide](../../claims/guidelines/roof-claim-handling.md) provides the operational checklist.

## Colorado disclosure overlay

Colorado Bulletin DOI-2022-08 is a **regulatory constraint on disclosures and administration**, not an alternative policy endorsement. It applies to an admitted insurer writing property coverage in Colorado when it communicates a roof-related estimate, payment, settlement, or coverage determination. The bulletin requires clear, accurate, non-misleading disclosure of the settlement method, the role of depreciation, the affected roof materials, deductible, material exclusions, and the information used to determine age and condition.

The bulletin also contains numerical constraints that must be checked separately from the contract wording:

- An actual-cash-value roof schedule may be applied in Colorado only when roof age is at least **15 years**.
- When roof surfacing is replaced, the insurer must pay not less than **25% of applicable roof-surfacing replacement cost**, subject to the policy deductible. The bulletin says this is not an all-other-perils deductible minimum.
- The insurer must give required disclosures before binding and when a renewal or policy change changes the roof settlement method, make the applicable schedule available on request, communicate disputes about age or method, and allow relevant additional information to be submitted.

The Colorado overlay therefore can be more restrictive than a supplied form’s trigger or floor. For a Colorado claim, confirm the applicable filing and current regulatory requirements, then disclose the contract basis and any regulatory constraint without representing the bulletin as the policy language. Cite [Colorado Bulletin DOI-2022-08](../../../bulletins/CO/doi-2022-08-roof-settlement.md) separately from the [HO 23 74 endorsement](../../../forms/HO/MS/HO-23-74/2025-05.md).

## Calculation and communication checklist

Before issuing a roof payment or denial, the file should show:

- the base form, policy period, declarations, and attached HO 23 74 edition;
- the reported cause, coverage decision, direct physical damage, and any excluded or pre-existing condition;
- the damaged material and the boundary between roof surfacing and other property;
- reliable age and condition evidence for the damaged portion;
- the repair-versus-replacement basis and like-kind-and-quality cost;
- the applicable ACV depreciation, percentage rule, payment floor, limit, and deductible, each shown separately;
- any Colorado disclosure or other state-specific requirement; and
- a plain-language explanation that distinguishes coverage from valuation and payment.

For related analysis, see [Ordinance or law](../conditions/ordinance-law.md), [Wind and hail deductibles](../perils/wind-hail-deductibles.md), and [Property and water risk](../../underwriting/manual/property-and-water-risk.md).

## Sources

- [HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md)
- [DP-3 2026-01](../../../forms/DP/MS/DP-3/2026-01.md)
- [HO 23 74 2018-09](../../../forms/HO/MS/HO-23-74/2018-09.md)
- [HO 23 74 2025-05](../../../forms/HO/MS/HO-23-74/2025-05.md)
- [Roof claim-handling guide](../../claims/guidelines/roof-claim-handling.md)
- [Colorado Bulletin DOI-2022-08](../../../bulletins/CO/doi-2022-08-roof-settlement.md)
- [Roof claims and the schedule](../../../training/roof-claims-and-the-schedule.md)
