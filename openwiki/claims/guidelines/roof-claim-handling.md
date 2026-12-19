---
type: claims-guidance
title: Roof Claim Handling
description: Operational workflow for investigating roof age, condition, wind and hail causation, roof surfacing settlement, ACV schedules, and referral decisions. Separates internal handling thresholds from the policy terms and Colorado roof-settlement disclosure requirements that control the claim.
tags: [claims, roof, wind-hail, actual-cash-value, settlement, referrals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-662caafdca8e6cd719c848e2
    resource: repo://bulletins/CO/doi-2022-08-roof-settlement.md
  - id: openwiki-source-a7812317f4b735061e88f5bb
    resource: repo://forms/HO/MS/HO-23-74/2018-09.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-a831e6cf8f75394917fb0dc8
    resource: repo://forms/HO/MS/HO-23-77/2022-07.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-bd72217ccf2c34d71ac4e618
    resource: repo://training/roof-claims-and-the-schedule.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Roof Claim Handling

## Purpose and governing layers

<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h0-purpose-and-status] heading anchor "h0-purpose-and-status" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
Use this page to move a roof claim from first notice through a documented coverage and payment position. It is an operational guide, not a coverage grant. The internal guidance expressly says that the policy form, endorsements, declarations, and applicable law control, and that the guidance must not expand, restrict, or replace coverage ([internal roof guidance, H.0](../../../guidelines/claims/roof-claim-handling.md#h0-purpose-and-status)).

Keep these layers separate:

| Layer | What it answers | Primary authority |
| --- | --- | --- |
<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h0-purpose-and-status] heading anchor "h0-purpose-and-status" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h7-authority-limits] heading anchor "h7-authority-limits" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
| Handling direction | What to inspect, document, explain, or refer | Internal H sections: [H.0](../../../guidelines/claims/roof-claim-handling.md#h0-purpose-and-status) through [H.7](../../../guidelines/claims/roof-claim-handling.md#h7-authority-limits) |
| Coverage and settlement | Whether the loss is covered and how covered roof surfacing is valued | The declarations, base policy, and the [HO 23 74 2018-09 endorsement](../../../forms/HO/MS/HO-23-74/2018-09.md) or [HO 23 74 2025-05 endorsement](../../../forms/HO/MS/HO-23-74/2025-05.md), whichever governs the policy |
| Cause-specific deductible | Whether wind or hail changes the deductible calculation | [HO 23 77 2022-07](../../../forms/HO/MS/HO-23-77/2022-07.md) and the policy terms in force |
<!-- openwiki: broken internal link [../../../bulletins/CO/doi-2022-08-roof-settlement.md#b1-purpose-and-applicability] heading anchor "b1-purpose-and-applicability" does not exist in "../../../bulletins/CO/doi-2022-08-roof-settlement.md". Fix the href or restore the target, then delete this comment. -->
| Disclosure and communication | What the insured must be told about roof valuation, scope, deductible, and limitations | [Colorado DOI-2022-08, B.1–B.3](../../../bulletins/CO/doi-2022-08-roof-settlement.md#b1-purpose-and-applicability) |

<!-- openwiki: broken internal link [../../../training/roof-claims-and-the-schedule.md#l2-key-concepts] heading anchor "l2-key-concepts" does not exist in "../../../training/roof-claims-and-the-schedule.md". Fix the href or restore the target, then delete this comment. -->
Do not use an ACV schedule to decide whether an event is covered. Training states that coverage comes first from the cause of loss, coverage terms, exclusions, and claim facts; the schedule values covered roof surfacing only after coverage is established ([training, L.2.1–L.2.3](../../../training/roof-claims-and-the-schedule.md#l2-key-concepts)).

## Operating flow

```mermaid
flowchart TD
    A["Receive roof claim"] --> B["Confirm policy, location, date, cause, and damaged property"]
    B --> C["Protect property and preserve evidence"]
    C --> D["Inspect roof, related components, and relevant interior areas"]
    D --> E["Separate covered event damage from age, wear, maintenance, defects, and prior damage"]
    E --> F{"Is coverage and causation supportable?"}
    F -->|No or material uncertainty| G["Request focused evidence or refer for specialist or supervisory review"]
    F -->|Yes| H["Define covered scope and repair or replacement method"]
    H --> I["Identify governing endorsement and cause-specific deductible"]
    I --> J["Apply settlement terms to roof surfacing and separately evaluated components"]
    J --> K["Issue clear estimate, explanation, and payment or limitation"]
    G --> D
    K --> L["Preserve chronology and close or reopen when material new information arrives"]
```

*This flow shows the handling sequence and the decision point for additional evidence or referral.*

## 1. First notice, safety, and evidence

<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
At assignment, confirm the reported date and discovery date, insured location and building, reported cause, weather conditions, and the property claimed to be damaged. The claims manual requires confirmation that the report concerns roof covering, roof components, drainage, or roof-related interior damage, followed by review of declarations, endorsements, deductibles, exclusions, and roof settlement terms before discussing payment ([claims manual, 4.1–4.4](../../../manuals/claims/manual.md#chapter-4-roof-losses)).

<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
Ask the insured to protect property from further damage when safe, and distinguish temporary protection from permanent repair. The manual permits emergency repair expense up to $5,000 without prior approval when immediate action is needed to protect covered property; work above that authority, or work that appears unrelated to mitigation, requires advance claim review ([claims manual, 4.5–4.8](../../../manuals/claims/manual.md#chapter-4-roof-losses)). Record the condition, work performed, invoices or receipts, and whether the work was temporary or permanent. Do not allow permanent repair or disposal to remove evidence before a reasonable inspection opportunity unless delay would cause greater damage ([claims manual, 4.27, 4.58](../../../manuals/claims/manual.md#chapter-4-roof-losses)).

<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
Treat unsafe roof access, structural instability, electrical exposure, and active weather as inspection hazards, not as reasons to guess. Refer for specialized inspection handling and document the hazard and safe inspection plan ([claims manual, 4.10–4.11](../../../manuals/claims/manual.md#chapter-4-roof-losses)). Request photographs of roof surfaces, edges, penetrations, drainage, damaged interiors, temporary repairs, and detached materials when safe. Preserve both damaged and representative undamaged areas.

## 2. Establish cause and separate conditions

<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h1-in-appetite] heading anchor "h1-in-appetite" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
Inspect or arrange qualified inspection when the available information does not establish source, extent, or character of damage. Identify whether the claim involves roof surfacing, decking, framing, flashing, vents, gutters, attached structures, roof-mounted equipment, or interior property; do not apply roof-surfacing settlement treatment to every roof component ([internal guidance, H.1.5–H.1.8 and H.2.7–H.2.18](../../../guidelines/claims/roof-claim-handling.md#h1-in-appetite)).

<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
Build the causation record from the reported event, physical observations, weather information, prior records, and any qualified opinion. Inspect for wind, hail, fallen objects, water entry, wear, deterioration, installation defects, prior repairs, and long-term moisture. Contractor scope and causation opinions are evidence to evaluate, not the coverage determination ([claims manual, 4.13–4.18](../../../manuals/claims/manual.md#chapter-4-roof-losses)).

Separate:

- **New direct physical damage:** observable change tied to the reported covered peril.
- **Pre-loss condition:** age, wear, weathering, granule loss, brittleness, curling, cracking, patching, corrosion, prior repairs, staining, or maintenance issues.
- **Excluded or otherwise unsupported work:** defective installation or repair, deterioration, chronic leakage, elective upgrades, code work without applicable coverage, and replacement of undamaged property without a supported repair necessity.

<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h2-roof-age-and-condition] heading anchor "h2-roof-age-and-condition" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
An old or poorly maintained roof is not automatically a denial. The internal guidance requires evaluation of whether a covered cause produced separate direct physical damage and says not to deny solely because a roof is aged or shows maintenance concerns ([internal guidance, H.2.21–H.2.29](../../../guidelines/claims/roof-claim-handling.md#h2-roof-age-and-condition)). Conversely, interior staining alone does not prove a covered roof loss. Trace the water path and determine whether a covered opening created by the reported event caused the interior damage ([claims manual, 4.23–4.25](../../../manuals/claims/manual.md#chapter-4-roof-losses)).

### Wind and hail

<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h3-wind-and-hail] heading anchor "h3-wind-and-hail" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
For an alleged wind or hail loss, document the event statement, weather information, impact or displacement evidence, roof openings, collateral damage, prior condition, and the relationship between roof and interior damage. The [internal H.3 procedures](../../../guidelines/claims/roof-claim-handling.md#h3-wind-and-hail) require separating wind or hail damage from flood, surface water, ordinary wear, deterioration, and maintenance conditions.

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-77/2022-07.md#w0-preamble-and-attachment] heading anchor "w0-preamble-and-attachment" does not exist in "../../../forms/HO/MS/HO-23-77/2022-07.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-77/2022-07.md#w0-preamble-and-attachment] heading anchor "w0-preamble-and-attachment" does not exist in "../../../forms/HO/MS/HO-23-77/2022-07.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-77/2022-07.md#w0-preamble-and-attachment] heading anchor "w0-preamble-and-attachment" does not exist in "../../../forms/HO/MS/HO-23-77/2022-07.md". Fix the href or restore the target, then delete this comment. -->
The 2022-07 [HO 23 77 windstorm or hail deductible endorsement](../../../forms/HO/MS/HO-23-77/2022-07.md#w0-preamble-and-attachment) applies its percentage deductible to direct physical loss caused by windstorm or hail, including covered roof damage, and applies it whether wind or hail acts alone or with another cause. It also addresses wind-driven rain when the required opening was created by windstorm or hail; water entering through an opening not created by windstorm or hail is not brought within that coverage by the deductible provision ([HO 23 77 2022-07, W.5–W.22](../../../forms/HO/MS/HO-23-77/2022-07.md#w0-preamble-and-attachment)). Determine applicability from the facts, physical evidence, reports, and observations, then apply the deductible required by the governing terms; do not assume a wind or hail label is enough ([HO 23 77 2022-07, W.40–W.48](../../../forms/HO/MS/HO-23-77/2022-07.md#w0-preamble-and-attachment)).

## 3. Roof age and condition

<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h2-roof-age-and-condition] heading anchor "h2-roof-age-and-condition" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
Age is a valuation input, not by itself proof of cause or a denial threshold. Record whether the evidence describes the damaged surfacing or merely the underlying structure. Identify material type and condition, and record the source of each age conclusion. The internal H.2 direction calls for installation records, invoices, warranties, prior inspections, photographs, contractor information, inspection findings, and available underwriting information, while cautioning against relying on an unsupported age estimate or a contractor statement when stronger evidence exists ([internal guidance, H.2.1–H.2.10](../../../guidelines/claims/roof-claim-handling.md#h2-roof-age-and-condition)).

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided] heading anchor "w1-coverage-provided" does not exist in "../../../forms/HO/MS/HO-23-74/2025-05.md". Fix the href or restore the target, then delete this comment. -->
Document localized repairs, overlays, mismatched materials, and the age of the damaged portion. Under the 2025-05 endorsement, Roof Age is the age of damaged roof surfacing at loss, and a limited-area replacement does not establish the age of surfacing outside that area unless evidence shows one installation ([HO 23 74 2025-05, W.4–W.8](../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided)).

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided] heading anchor "w1-coverage-provided" does not exist in "../../../forms/HO/MS/HO-23-74/2025-05.md". Fix the href or restore the target, then delete this comment. -->
Record condition indicators and compare damaged with undamaged areas. Do not convert visible wear into covered damage, but do not use pre-loss wear to reduce damage caused by the covered event. The 2025-05 form says payment is based on the condition immediately before loss and does not reduce payment for covered-event damage merely because prior wear or weathering existed ([HO 23 74 2025-05, W.34](../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided)).

## 4. Select the governing form edition

<!-- openwiki: broken internal link [../../../bulletins/CO/doi-2022-08-roof-settlement.md#b2-requirements] heading anchor "b2-requirements" does not exist in "../../../bulletins/CO/doi-2022-08-roof-settlement.md". Fix the href or restore the target, then delete this comment. -->
Confirm the policy effective period and the endorsement actually attached before applying an age trigger, schedule percentage, labor depreciation rule, or payment floor. The Colorado bulletin requires the insurer to maintain the policy language in effect when the claim is adjusted and to use that language rather than an earlier or later version ([Colorado DOI-2022-08, B.2.33–B.2.37](../../../bulletins/CO/doi-2022-08-roof-settlement.md#b2-requirements)).

### HO 23 74, Edition 2018-09

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2018-09.md#w1-coverage-provided] heading anchor "w1-coverage-provided" does not exist in "../../../forms/HO/MS/HO-23-74/2018-09.md". Fix the href or restore the target, then delete this comment. -->
The 2018-09 edition applies ACV settlement to covered direct physical loss to roof surfacing when the surfacing has reached **15 years** at the time of loss. It defines ACV as like-kind-and-quality repair or replacement cost less depreciation, permits depreciation to differ by material, component, or roof area, and permits labor depreciation when labor is necessary to repair or replace roof surfacing ([HO 23 74 2018-09, W.1.1–W.1.8](../../../forms/HO/MS/HO-23-74/2018-09.md#w1-coverage-provided)).

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2018-09.md#w1-coverage-provided] heading anchor "w1-coverage-provided" does not exist in "../../../forms/HO/MS/HO-23-74/2018-09.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2018-09.md#w1-coverage-provided] heading anchor "w1-coverage-provided" does not exist in "../../../forms/HO/MS/HO-23-74/2018-09.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2018-09.md#w2-limit-of-liability] heading anchor "w2-limit-of-liability" does not exist in "../../../forms/HO/MS/HO-23-74/2018-09.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2018-09.md#w4-what-remains-excluded] heading anchor "w4-what-remains-excluded" does not exist in "../../../forms/HO/MS/HO-23-74/2018-09.md". Fix the href or restore the target, then delete this comment. -->
For this edition, pay repair when repair restores like kind and quality and is reasonably available; replacement is considered when repair is not reasonably feasible, but replacement remains ACV. Do not include undamaged surfacing unless needed to complete covered repairs, and do not expand payment for betterment, greater quality, elective redesign, or uniform appearance alone ([HO 23 74 2018-09, W.1.9–W.1.23](../../../forms/HO/MS/HO-23-74/2018-09.md#w1-coverage-provided)). The form requires reasonable inspection access and evidence of age and condition, and allows age to be determined from available information when reliable proof is unavailable ([HO 23 74 2018-09, W.1.12–W.1.20](../../../forms/HO/MS/HO-23-74/2018-09.md#w1-coverage-provided)). Its applicable schedule provisions state a **25% minimum payable percentage** for composition-shingle roof surfacing and a **25% minimum** of roof-surfacing replacement cost; apply those figures only when this edition and its conditions govern ([HO 23 74 2018-09, W.2.3–W.2.5](../../../forms/HO/MS/HO-23-74/2018-09.md#w2-limit-of-liability); [HO 23 74 2018-09, W.4](../../../forms/HO/MS/HO-23-74/2018-09.md#w4-what-remains-excluded)).

### HO 23 74, Edition 2025-05

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided] heading anchor "w1-coverage-provided" does not exist in "../../../forms/HO/MS/HO-23-74/2025-05.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2025-05.md#w0-preamble-and-attachment] heading anchor "w0-preamble-and-attachment" does not exist in "../../../forms/HO/MS/HO-23-74/2025-05.md". Fix the href or restore the target, then delete this comment. -->
The 2025-05 edition is effective 2025-05-01 and uses a **12-year** Roof Age trigger: when Roof Age is 12 years or greater, covered roof surfacing is settled on an ACV basis whether or not it is repaired or replaced ([HO 23 74 2025-05, W.4–W.6](../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided)). It defines ACV as value at loss after depreciation, condition, age, and obsolescence, and bases depreciation on supported pre-loss condition. It also states that the endorsement does not create coverage or change an applicable exclusion, condition, limit, or deductible ([HO 23 74 2025-05, W.0 and W.3–W.10](../../../forms/HO/MS/HO-23-74/2025-05.md#w0-preamble-and-attachment)).

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided] heading anchor "w1-coverage-provided" does not exist in "../../../forms/HO/MS/HO-23-74/2025-05.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2025-05.md#w4-what-remains-excluded] heading anchor "w4-what-remains-excluded" does not exist in "../../../forms/HO/MS/HO-23-74/2025-05.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided] heading anchor "w1-coverage-provided" does not exist in "../../../forms/HO/MS/HO-23-74/2025-05.md". Fix the href or restore the target, then delete this comment. -->
The 2025-05 edition separately evaluates roof surfacing and other covered property when reasonably possible. It includes reasonable disposal, detach-and-reset, emergency protection, and applicable code costs only when those costs are covered and supported. Matching is limited to what is required to repair direct physical damage using like-kind-and-quality materials; appearance difference alone does not establish replacement of undamaged surfacing ([HO 23 74 2025-05, W.21–W.29](../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided)). Its exclusions section sets a **30% minimum** of applicable replacement cost for covered roof-surfacing loss subject to ACV; this is an edition-specific contract term, not a universal handling threshold ([HO 23 74 2025-05, W.4](../../../forms/HO/MS/HO-23-74/2025-05.md#w4-what-remains-excluded)). It also states that payment cannot be reduced by depreciation more than once for the same element and that labor depreciation is not applied unless applicable law permits it ([HO 23 74 2025-05, W.34–W.40](../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided)).

<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h2-roof-age-and-condition] heading anchor "h2-roof-age-and-condition" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
**Practical consequence:** never carry the 2018-09 15-year trigger, a 2025-05 12-year trigger, or any schedule floor across editions without confirming the governing endorsement. If the form, age, material, condition, or calculation does not fit the available evidence, pause the calculation and refer for review ([internal guidance, H.2.38–H.2.42](../../../guidelines/claims/roof-claim-handling.md#h2-roof-age-and-condition)).

## 5. Scope and settlement calculation

Use this order:

1. **Coverage first:** establish the reported peril, direct physical loss, insured property, exclusions, and any covered and uncovered contributing causes.
2. **Supported scope second:** itemize damaged surfacing and separately evaluate decking, framing, flashing, vents, gutters, interiors, detached structures, and equipment.
3. **Repairability third:** determine whether repair restores function and required appearance; replace only when repair is not reasonably feasible under the governing terms.
4. **Cost basis fourth:** prepare a supported like-kind-and-quality repair or replacement estimate, separating surfacing, labor, removal, disposal, code, mitigation, and unrelated work.
5. **Settlement method fifth:** apply the governing endorsement’s age, condition, depreciation, floor, limit, and deductible provisions to the covered scope only.
6. **Communication last:** explain the coverage position, scope, calculation, deductible, limitations, and unresolved items in writing.

<!-- openwiki: broken internal link [../../../training/roof-claims-and-the-schedule.md#l2-key-concepts] heading anchor "l2-key-concepts" does not exist in "../../../training/roof-claims-and-the-schedule.md". Fix the href or restore the target, then delete this comment. -->
The training material cautions that an ACV schedule applies to roof surfacing rather than automatically to interiors, gutters, decking, or flashing; each component needs its own material, damage, scope, and valuation analysis ([training, L.2.16–L.2.23 and L.2.35–L.2.40](../../../training/roof-claims-and-the-schedule.md#l2-key-concepts)).

<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
Review contractor estimates for duplicate operations, unsupported quantities, material assumptions, broad replacement, code upgrades, maintenance, and betterment. The manual requires independent evaluation, itemized component treatment, and written support for the scope and estimate differences ([claims manual, 4.16, 4.21–4.22, 4.40–4.43](../../../manuals/claims/manual.md#chapter-4-roof-losses)). Do not expand replacement solely because the insured prefers replacement, materials are unavailable, or a uniform appearance is desired; test the request against physical damage, repair feasibility, matching terms, and applicable law.

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided] heading anchor "w1-coverage-provided" does not exist in "../../../forms/HO/MS/HO-23-74/2025-05.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
For code-related work, obtain written direction from the authority having jurisdiction, plans, permits, inspection records, or applicable code provisions. Separate covered direct repair from additional work and apply ordinance-or-law coverage only when the policy and facts support it ([HO 23 74 2025-05, W.27–W.28](../../../forms/HO/MS/HO-23-74/2025-05.md#w1-coverage-provided); [claims manual, 4.38–4.40](../../../manuals/claims/manual.md#chapter-4-roof-losses)).

## 6. Colorado disclosure and communication controls

<!-- openwiki: broken internal link [../../../bulletins/CO/doi-2022-08-roof-settlement.md#b1-purpose-and-applicability] heading anchor "b1-purpose-and-applicability" does not exist in "../../../bulletins/CO/doi-2022-08-roof-settlement.md". Fix the href or restore the target, then delete this comment. -->
For Colorado roof claims, the 2022-08 bulletin requires clear, accurate, accessible disclosures when communicating a roof estimate, settlement, payment, or coverage determination. The disclosure must distinguish coverage from amount, identify the valuation method and depreciation, identify the roof components and limitations, and explain the deductible and material exclusions ([Colorado DOI-2022-08, B.1.1–B.1.7 and B.2.1–B.2.18](../../../bulletins/CO/doi-2022-08-roof-settlement.md#b1-purpose-and-applicability)).

<!-- openwiki: broken internal link [../../../bulletins/CO/doi-2022-08-roof-settlement.md#b3-notice-and-disclosure] heading anchor "b3-notice-and-disclosure" does not exist in "../../../bulletins/CO/doi-2022-08-roof-settlement.md". Fix the href or restore the target, then delete this comment. -->
Before issuing a settlement offer that includes a roof valuation, provide the required notice. The written estimate must identify the scope used, material differences from the insured’s estimate, included and excluded components, repair versus replacement, and the factual and policy basis for a wear, deterioration, defect, maintenance, unrelated-loss, denial, or partial-denial position ([Colorado DOI-2022-08, B.3.1–B.3.21](../../../bulletins/CO/doi-2022-08-roof-settlement.md#b3-notice-and-disclosure)).

<!-- openwiki: broken internal link [../../../bulletins/CO/doi-2022-08-roof-settlement.md#b2-requirements] heading anchor "b2-requirements" does not exist in "../../../bulletins/CO/doi-2022-08-roof-settlement.md". Fix the href or restore the target, then delete this comment. -->
The bulletin also requires a written explanation on request, consideration of reliable age and condition information from insureds and other sources, a reasonable opportunity to submit information in an age, condition, or settlement dispute, records supporting the method and policy language used, and correction of noncompliant settlements ([Colorado DOI-2022-08, B.2.23–B.2.37](../../../bulletins/CO/doi-2022-08-roof-settlement.md#b2-requirements)). Do not describe scheduled ACV as replacement cost or imply that the schedule decides coverage. Use plain language without narrowing or expanding the form terms.

<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
When coverage and amount are established for only part of the claim, issue undisputed payment promptly while preserving the disputed issues for review. The manual directs this approach and requires a clear explanation of the remaining open scope ([claims manual, 4.46–4.57](../../../manuals/claims/manual.md#chapter-4-roof-losses)).

## 7. Referral and authority thresholds

Refer or obtain supervisory or specialist review when:

- unsafe access, structural instability, electrical exposure, active weather, or another hazard prevents a reliable inspection;
- causation, roof age, condition, repairability, matching, code impact, or water path remains materially uncertain after reasonable investigation;
- suspected fraud, altered evidence, inconsistent reporting, duplicate invoices, unexplained contractor activity, or duplicate recovery appears;
- prior damage overlaps current claimed damage, or prior repairs may involve workmanship, materials, or contractor responsibility;
- the claim involves suspected collapse, earth movement, chronic or repeated seepage, major code scope, appraisal, threatened litigation, or represented-insured communications; or
- authority, payment amount, or repeated handling activity requires controlled review.

<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h5-prior-losses-and-referral] heading anchor "h5-prior-losses-and-referral" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
The internal guidance’s H.5 section requires review of prior losses, separation of previously paid or unrepaired damage, preservation of original evidence, and referral of material overlap or suspected duplicate recovery ([internal guidance, H.5.1–H.5.42](../../../guidelines/claims/roof-claim-handling.md#h5-prior-losses-and-referral)). The manual separately directs referral for unusual causation, significant coverage issues, extensive scope disputes, and repeated handling activity ([claims manual, 4.26–4.30 and 4.52–4.61](../../../manuals/claims/manual.md#chapter-4-roof-losses)).

A referral should state the question to be resolved and include the current estimate, photographs, weather and inspection evidence, policy and endorsement review, prior-loss records, communications, and recommended next action. Do not make unsupported fraud accusations; describe the inconsistency or evidence and route it through the established investigation process.

<!-- openwiki: broken internal link [../../../guidelines/claims/roof-claim-handling.md#h7-authority-limits] heading anchor "h7-authority-limits" does not exist in "../../../guidelines/claims/roof-claim-handling.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
Authority is separate from coverage analysis. Authorize payment, emergency mitigation, inspection expense, specialist retention, denials, compromises, releases, and material coverage correspondence only within delegated authority; obtain higher authority before exceeding it, committing to unresolved or disputed coverage, waiving a policy term, or making a fraud-based denial. Record the authority request and approver in the file ([internal guidance, H.7.1–H.7.18 and H.7.24–H.7.32](../../../guidelines/claims/roof-claim-handling.md#h7-authority-limits)). The manual’s $5,000 emergency-repair amount is an operational approval threshold for immediate protection work, not a coverage limit and not permission to approve unrelated permanent work ([claims manual, 4.5–4.8](../../../manuals/claims/manual.md#chapter-4-roof-losses)).

## 8. File completion checklist

Before communicating a final position or closing the claim, confirm that the file contains:

- policy period, declarations, applicable endorsements and edition, insured property, date of loss, and reported cause;
- safe inspection findings, roof material and damaged portion, photographs of damaged and representative undamaged areas, weather information, and interior water-path evidence where relevant;
- age and condition sources, prior repairs and losses, contractor information, expert findings, and unresolved factual conflicts;
- a componentized estimate distinguishing roof surfacing, other roof components, interior damage, mitigation, removal, disposal, code work, betterment, and excluded or unrelated work;
- repair-versus-replacement reasoning, governing settlement method, depreciation inputs, any floor or limit, and the applicable wind or hail deductible;
- written explanation of coverage, scope, payment or limitation, deductible, valuation, matching, code, and undisputed versus disputed amounts; and
- chronology, referral decisions, payment records, outstanding requests, and the basis for closure or reopening.

<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-4-roof-losses] heading anchor "chapter-4-roof-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
The claims manual requires a clear chronology, preservation of inspection and payment materials, prompt undisputed payment where established, and closure only after coverage, payment, communications, recoverable items, and investigation needs are resolved ([claims manual, 4.53–4.60](../../../manuals/claims/manual.md#chapter-4-roof-losses)).

### Related pages

- [Property perils and loss types](../manual/property-perils-and-loss-types.md)
- [Wind and hail deductibles](../../coverage/perils/wind-hail-deductibles.md)
- [Roof settlement](../../coverage/settlement/roof-settlement.md)
