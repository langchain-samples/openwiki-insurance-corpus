---
type: coverage
title: Roof Settlement
description: Explains when roof damage is settled at replacement cost or actual cash value, how depreciation, roof age and condition, and deductibles affect payment, and how the 2018 and 2025 HO 23 74 editions relate to base policy forms.
tags: [roof settlement, replacement cost, actual cash value, depreciation, deductibles, policy endorsements]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-662caafdca8e6cd719c848e2
    resource: repo://bulletins/CO/doi-2022-08-roof-settlement.md
  - id: openwiki-source-bd188977e852f2ea442dcec3
    resource: repo://bulletins/FL/oir-2019-11-roof-age.md
  - id: openwiki-source-3e56fc05a722b22e22786e30
    resource: repo://bulletins/FL/oir-2023-04-roof-age-nonrenewal.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-a7812317f4b735061e88f5bb
    resource: repo://forms/HO/MS/HO-23-74/2018-09.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-25d651d4a45fc0fd8ab047e2
    resource: repo://forms/HO/MS/HO-5/2022-06.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Roof Settlement

Roof settlement is a valuation question after coverage has been established. The policy and any attached endorsement determine the contract settlement basis; a bulletin may explain regulatory expectations, and internal claims guidance may describe handling practice, but neither replaces the policy wording.

## The settlement decision

```mermaid
flowchart TD
    A["Covered direct physical loss to roof surfacing"] --> B["Identify the policy form and attached endorsements"]
    B --> C{"Actual cash value roof schedule attached?"}
    C -->|Yes| D["Apply the attached HO 23 74 edition"]
    C -->|No| E["Apply the base policy dwelling loss settlement"]
    D --> F["Establish roof age and pre-loss condition"]
    E --> G["Replacement cost if the form's conditions are met"]
    F --> H["Calculate repair or replacement cost less supported depreciation"]
    G --> I["Apply the applicable deductible and policy limit"]
    H --> I
    I --> J["Determine the amount payable"]
```

*This flow summarizes the contract sequence; coverage, exclusions, limits, conditions, and applicable law still control the individual loss.*

### Replacement cost under a base form

Replacement cost is the cost to repair or replace covered property with like kind and quality without deducting depreciation. The 2023 HO-6 definitions describe replacement cost this way and define ACV as value at the time of loss determined by replacement cost less depreciation; they also identify age, condition, and expected useful life as depreciation factors ([HO-6 2023-02, definitions](../../../forms/HO/MS/HO-6/2023-02.md#L37-L40)).

The 2024 HO-3 settles covered dwelling damage on a replacement-cost basis when the dwelling meets its 80% insured-to-value threshold, without deduction for depreciation, subject to the applicable loss-settlement provisions and policy limit ([HO-3 2024-03, A.10-A.12](../../../forms/HO/MS/HO-3/2024-03.md#L101-L112)). Its roof-specific provision says roof surfacing follows the dwelling basis unless an ACV roof schedule endorsement is attached; the endorsement is therefore the exception to the ordinary dwelling basis ([HO-3 2024-03, A.13](../../../forms/HO/MS/HO-3/2024-03.md#L113-L123)). The 2022 HO-5 similarly covers direct physical roof loss from a covered peril unless the ACV roof schedule endorsement is attached, while excluding roof damage caused solely by wear, marring, or deterioration ([HO-5 2022-06, A.24-A.25](../../../forms/HO/MS/HO-5/2022-06.md#L161-L165)).

The base-form result is not a promise to pay every roofing invoice. Payment remains limited to covered damage, like kind and quality, the applicable limit, and the policy’s conditions. The HO-3, for example, requires the repair or replacement to be necessary to restore the damaged property and excludes betterment or improvement ([HO-3 2024-03, A.10-A.12](../../../forms/HO/MS/HO-3/2024-03.md#L101-L112)).

### ACV under HO 23 74

When an ACV roof schedule endorsement is attached, the endorsement changes the settlement basis for the covered roof surfacing. It does not create coverage for an otherwise excluded loss, and it leaves other policy limits, exclusions, conditions, and deductibles applicable.

Both editions define the relevant property as roof surfacing and make the covered settlement ACV rather than replacement cost. The 2018 edition defines ACV as like-kind-and-quality repair or replacement cost less depreciation and says it will not pay replacement cost for roof surfacing within the section ([HO 23 74 2018-09, W.1](../../../forms/HO/MS/HO-23-74/2018-09.md#L17-L19), [W.2-W.4](../../../forms/HO/MS/HO-23-74/2018-09.md#L47-L55)). The 2025 edition likewise defines ACV as the value at the time of loss after deductions for depreciation, condition, age, and obsolescence, and warns that payment may be less than the repair or replacement cost ([HO 23 74 2025-05, W.0-W.3](../../../forms/HO/MS/HO-23-74/2025-05.md#L7-L35)).

ACV does not mean that a claim is automatically denied or that only materials are valued. The endorsement can pay the reasonable cost of necessary repair or replacement, including necessary labor, but the amount is capped at the ACV of the damaged roof surfacing. Under the 2018 edition, repair is preferred when it can restore like kind and quality; replacement is paid when repair is not reasonably feasible, but replacement remains subject to ACV ([HO 23 74 2018-09, W.9-W.11](../../../forms/HO/MS/HO-23-74/2018-09.md#L63-L71)). The 2025 edition states that the amount is determined without requiring repair or replacement, while any payment remains subject to ACV, the policy limit, and deductible ([HO 23 74 2025-05, W.18-W.20](../../../forms/HO/MS/HO-23-74/2025-05.md#L137-L151)).

## Comparing the HO 23 74 editions

| Edition | Roof-age trigger | Settlement effect | Age and condition handling |
| --- | --- | --- | --- |
| [2018-09](../../../forms/HO/MS/HO-23-74/2018-09.md) | ACV applies when the roof surfacing has reached **15 years** at the time of loss. | Covered roof surfacing within the section is paid at ACV; replacement cost is not paid. | Age is based on reliable evidence; if evidence is unavailable, the insurer may use available information about condition, construction, materials, and history. Depreciation may differ by material, component, and roof area. |
| [2025-05](../../../forms/HO/MS/HO-23-74/2025-05.md) | ACV applies when the roof age is **12 years or greater**. | The ACV basis applies whether or not the insured repairs or replaces the damaged roof surfacing. | Roof age is based on the directly damaged portion. Depreciation must reasonably reflect pre-loss condition and is not allowed for a condition that did not exist before the loss. |

The 2018 edition’s threshold and evidence rules appear in W.2 and W.17-W.18 ([2018-09, W.2 and W.17-W.18](../../../forms/HO/MS/HO-23-74/2018-09.md#L49-L51), [W.17-W.18](../../../forms/HO/MS/HO-23-74/2018-09.md#L79-L81)). The 2025 edition’s 12-year threshold, damaged-portion rule, and depreciation rules appear in W.4-W.10 ([2025-05, W.4-W.10](../../../forms/HO/MS/HO-23-74/2025-05.md#L101-L125)).

Do not select an edition by claim-file preference. The 2018 source identifies itself as superseded for policies effective on or after 2025-05-01, while preserving the 2018 edition for policies written under it ([HO 23 74 2018-09, supersession notice](../../../forms/HO/MS/HO-23-74/2018-09.md#L8-L9)). Confirm which endorsement is actually attached and the policy effective date before applying the age threshold.

## Depreciation, age, and condition

Depreciation is not a flat substitute for an inspection. The relevant facts include:

- the age of the damaged roof surfacing;
- its pre-loss condition, wear, weathering, maintenance, and expected useful life;
- the material and component affected; and
- reliable records such as installation records, permits, invoices, inspections, photographs, maintenance records, and prior-damage information.

The 2018 endorsement allows depreciation to differ among materials, components, and areas and permits depreciation of necessary labor when reasonably and consistently tied to the damaged property’s condition ([HO 23 74 2018-09, W.5-W.8](../../../forms/HO/MS/HO-23-74/2018-09.md#L55-L61)). The 2025 edition requires depreciation to be supported by the pre-loss condition and says it may be revised when reliable later information establishes a different age, condition, or value ([HO 23 74 2025-05, W.8-W.10](../../../forms/HO/MS/HO-23-74/2025-05.md#L115-L125)).

Age evidence should be tied to the damaged portion, not automatically imputed from a limited repair. The 2025 endorsement says that replacing a limited area does not establish the age of roof surfacing outside that area unless the evidence shows the roof was replaced as one installation ([HO 23 74 2025-05, W.5-W.6](../../../forms/HO/MS/HO-23-74/2025-05.md#L107-L113)). The 2018 edition permits an age determination from available construction, material, condition, and history information when reliable proof does not establish age ([HO 23 74 2018-09, W.17-W.18](../../../forms/HO/MS/HO-23-74/2018-09.md#L79-L81)).

The endorsements do not pay for betterment or an upgrade. The 2018 edition limits payment to like kind and quality and makes the insured responsible for the additional cost of greater quality, durability, or value ([HO 23 74 2018-09, W.20-W.23](../../../forms/HO/MS/HO-23-74/2018-09.md#L85-L91)). The 2025 edition defines like kind and quality by comparable type, function, durability, and performance rather than requiring identical color, pattern, manufacturer, or product line ([HO 23 74 2025-05, W.11-W.14](../../../forms/HO/MS/HO-23-74/2025-05.md#L127-L135)).

## Deductibles

A deductible is applied to the covered loss under the applicable policy terms; it is not depreciation. Under the 2025 HO 23 74, the deductible applies to the covered loss before payment under the endorsement, and the endorsement’s maximum payment is subject to the applicable limit and deductible ([HO 23 74 2025-05, W.19-W.20](../../../forms/HO/MS/HO-23-74/2025-05.md#L145-L151)). The 2024 HO-3 likewise says the insured recovers only the amount remaining after the deductible and permits the deductible to be deducted from payment ([HO-3 2024-03, S.29-S.34](../../../forms/HO/MS/HO-3/2024-03.md#L769-L779)).

The deductible can be a flat amount or a cause-specific percentage under the policy or an endorsement. Use the declarations and applicable deductible endorsement, not a generic roof rule. The 2025 DP-3 applies the most specific deductible when more than one could apply and says it will not apply more than one deductible to the same covered loss unless the policy records provide otherwise ([DP-3 2026-01, S.22-S.25](../../../forms/DP/MS/DP-3/2026-01.md#L1796-L1814)). A wind, hail, named-storm, or other cause-specific deductible may therefore change the net payment even when the valuation basis is otherwise clear.

## Form scope and other policy sections

The base form still matters because it supplies coverage, exclusions, limits, conditions, and the ordinary dwelling settlement basis. For example, the DP-3 2026-01 describes dwelling coverage and states that roof surfacing is settled at ACV unless the ACV roof schedule endorsement is attached ([DP-3 2026-01, A.1-A.2](../../../forms/DP/MS/DP-3/2026-01.md#L151-L164)). The HO-6 2023-02 has specific roof-covering exclusions and limitations, including exclusions for wear, deterioration, mechanical damage, defective installation, and cosmetic damage ([HO-6 2023-02, P.60-P.62](../../../forms/HO/MS/HO-6/2023-02.md#L646-L650)); its general definitions and deductible provisions do not by themselves establish that a roof claim is covered ([HO-6 2023-02, definitions](../../../forms/HO/MS/HO-6/2023-02.md#L37-L40), [S.31-S.34](../../../forms/HO/MS/HO-6/2023-02.md#L916-L924)).

A roof claim must therefore be analyzed in this order: identify the insured property and covered peril; apply exclusions and roof-specific limitations; identify the base-form valuation rule; check for the attached HO 23 74 edition; establish age and pre-loss condition; calculate the supported repair or replacement amount; and apply limits and the correct deductible. This page does not turn a bulletin or handling recommendation into a coverage grant.

## State overlays and operational handling

### Colorado: disclosure and minimum-payment requirements

Colorado’s DOI-2022-08 bulletin is a regulatory claims and disclosure overlay, not a substitute for the policy. It requires the insurer to identify the settlement method, distinguish roof surfacing from other property, explain depreciation and the deductible, and identify the information used to determine roof age ([Colorado DOI-2022-08, B.2.1-B.2.16](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L109-L176)). It permits an ACV roof schedule only when the roof is at least 15 years old and requires reliable roof-age information to be considered ([B.2.6-B.2.9](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L128-L145)).

For Colorado claims, the bulletin also requires a written explanation before acceptance of a proposed settlement, identification of the valuation method and roof components, and an itemized estimate showing material, labor, and deductions ([Colorado DOI-2022-08, B.4.1-B.4.6](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L461-L482)). When roof surfacing is replaced, it states that the insurer must pay at least 25% of the applicable roof-surfacing replacement cost, subject to the policy deductible, and may not use depreciation or a schedule adjustment to avoid that requirement ([B.2.30](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L225-L234)). Apply that state requirement alongside the governing policy and confirm the current Colorado overlay before issuing a payment position.

### Florida: keep underwriting separate from claim valuation

The Florida OIR-2019-11 bulletin is marked superseded by OIR-2023-04 for policies effective on or after 2023-04-11; it remains in force for policies written under the earlier bulletin ([Florida OIR-2019-11, supersession notice](../../../bulletins/FL/oir-2019-11-roof-age.md#L1-L9)). The earlier bulletin addresses underwriting and says roof age cannot be the sole indicator of remaining useful condition when reliable condition information exists; it also says the bulletin does not itself establish an insured-to-value threshold ([OIR-2019-11, B.1.2-B.1.13](../../../bulletins/FL/oir-2019-11-roof-age.md#L13-L39)). For claims, it says the policy terms in force at the time of loss control and an underwriting age guideline cannot independently deny, limit, or delay a claim ([OIR-2019-11, B.4.1-B.4.7](../../../bulletins/FL/oir-2019-11-roof-age.md#L221-L237)).

The current OIR-2023-04 bulletin likewise separates roof-age underwriting and nonrenewal from claim valuation, says the bulletin does not amend the policy, and requires credible replacement or condition information to be considered before a roof-age-based nonrenewal ([Florida OIR-2023-04, purpose and B.2.1-B.2.7](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md#L11-L75)). Its claim-facing distinction is important: coverage is evaluated under the policy and facts developed during the investigation, and a prior underwriting decision does not establish that a later loss is covered or uncovered ([OIR-2023-04, B.4.1-B.4.7](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md#L163-L181)). Do not carry a nonrenewal decision into claim valuation, and do not carry a claim’s ACV calculation into an underwriting notice.

### Internal roof-claim guidance

The roof-claim guide expressly states that it is internal direction, not part of the insurance contract, and that the policy, endorsements, declarations, and applicable law control ([Roof Claim Handling Guidance, H.0.1-H.0.6](../../../guidelines/claims/roof-claim-handling.md#L15-L27)). Operationally, it calls for identifying coverages, exclusions, limits, deductibles, and endorsements; separating direct physical loss from wear, deterioration, maintenance, and workmanship; and preserving cause, scope, repair-history, and weather evidence ([H.0.7-H.0.10](../../../guidelines/claims/roof-claim-handling.md#L27-L39)).

The guide directs adjusters to compare contractor estimates with inspection findings, document preexisting damage and matching issues, explain depreciation or condition adjustments, and escalate unresolved age, condition, causation, or settlement questions ([Roof Claim Handling Guidance, H.2.30-H.2.42](../../../guidelines/claims/roof-claim-handling.md#L201-L240)). For wind and hail, it requires identifying the applicable deductible before calculating payment, documenting the deductible calculation, applying ACV when the loss-settlement terms require it, and considering replacement-cost benefits only after their conditions are met ([H.3.5-H.3.12 and H.3.25-H.3.26](../../../guidelines/claims/roof-claim-handling.md#L277-L289), [H.3.25-H.3.26](../../../guidelines/claims/roof-claim-handling.md#L309-L314)). These are handling controls, not additional coverage grants.

## Contract, bulletin, and claims-guidance sources

- **Contract language:** The [HO 23 74 2018-09 endorsement](../../../forms/HO/MS/HO-23-74/2018-09.md) and [HO 23 74 2025-05 endorsement](../../../forms/HO/MS/HO-23-74/2025-05.md) control ACV roof-surfacing settlement when attached. The [HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md), [HO-5 2022-06](../../../forms/HO/MS/HO-5/2022-06.md), [HO-6 2023-02](../../../forms/HO/MS/HO-6/2023-02.md), and [DP-3 2026-01](../../../forms/DP/MS/DP-3/2026-01.md) provide the relevant base-form coverage and deductible context.
- **Regulatory or public bulletins:** The [Colorado roof-settlement bulletin](../../../bulletins/CO/doi-2022-08-roof-settlement.md), [Florida roof-age bulletin](../../../bulletins/FL/oir-2019-11-roof-age.md), and [Florida roof-age/nonrenewal bulletin](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md) add state-specific disclosure, claims, underwriting, or nonrenewal expectations. They do not replace the governing policy language.
- **Internal handling guidance:** The [roof claim-handling guideline](../../../guidelines/claims/roof-claim-handling.md) is operational guidance for investigating and adjusting a claim. It should be used with, not instead of, the contract and applicable state overlay.

For wind or hail deductible questions, also consult the related [wind and hail deductibles page](../perils/wind-hail-deductibles.md). For jurisdiction-specific interpretation, consult the [Colorado state overlay](../../state-overlays/colorado.md) and [Florida state overlay](../../state-overlays/florida.md).
