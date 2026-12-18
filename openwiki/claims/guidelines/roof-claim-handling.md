---
type: claims-guidance
title: Roof Claim Handling
description: Internal workflow for investigating and settling roof losses, with separate checks for cause, age, condition, scope, actual cash value, documentation, and escalation. Includes edition-specific roof settlement terms and Colorado and Florida state overlays.
tags: [claims, roof-loss, actual-cash-value, property-claims, state-overlays]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-662caafdca8e6cd719c848e2
    resource: repo://bulletins/CO/doi-2022-08-roof-settlement.md
  - id: openwiki-source-bd188977e852f2ea442dcec3
    resource: repo://bulletins/FL/oir-2019-11-roof-age.md
  - id: openwiki-source-3e56fc05a722b22e22786e30
    resource: repo://bulletins/FL/oir-2023-04-roof-age-nonrenewal.md
  - id: openwiki-source-a7812317f4b735061e88f5bb
    resource: repo://forms/HO/MS/HO-23-74/2018-09.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---

# Roof Claim Handling

## Purpose and boundaries

<!-- openwiki: broken internal link [../manual/manual.md] file "../manual/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Use this page to handle a reported roof loss from first notice through closure. It is an **internal handling workflow**, not a policy term. The declarations, policy, attached endorsement in force on the date of loss, and applicable law control coverage and payment. The internal [Claims Manual](../manual/manual.md) supplies the broader operational controls; this page concentrates them for roof losses.

Keep three questions separate:

1. **Coverage and cause:** Did a covered peril cause direct physical loss to insured roof property, and what portion is excluded, pre-existing, maintenance-related, or otherwise unrelated?
2. **Age and condition:** What roof surfacing was damaged, what was its condition immediately before the loss, and what reliable evidence establishes its age, material, and history?
3. **Settlement:** What repair or replacement scope is reasonably necessary, what valuation method and deductible apply, and what amount is payable under the policy and endorsement?

A prior underwriting decision, inspection, renewal, or nonrenewal does not decide claim coverage. Conversely, a claim settlement does not by itself decide whether a roof remains eligible for future underwriting.

```mermaid
flowchart TD
    A["Report roof loss"] --> B["Verify policy, location, date, endorsement, and claimed property"]
    B --> C["Protect property and preserve evidence"]
    C --> D["Investigate cause and direct physical damage"]
    D --> E{"Covered cause and scope supported?"}
    E -->|No or mixed| F["Separate covered, excluded, and unresolved portions"]
    E -->|Yes| G["Establish roof surfacing, age, condition, and repairability"]
    F --> G
    G --> H["Select policy settlement method and calculate scope, depreciation, deductible, and limits"]
    H --> I{"Material uncertainty or dispute remains?"}
    I -->|Yes| J["Request relevant information, review or reinspect, and escalate"]
    I -->|No| K["Explain decision and issue payment or denial"]
    J --> K
    K --> L["Issue undisputed benefits, preserve chronology, and close or reopen when warranted"]
```

*This flow shows the handling sequence; it does not replace the policy or a state-specific requirement.*

## 1. First notice and safe inspection

At assignment, confirm the insured location, building, policy status, date of loss, discovery date, reported cause, and whether the claim concerns roof surfacing, decking, framing, flashing, vents, gutters, attached structures, roof-mounted equipment, or resulting interior damage. Review the declarations, exclusions, deductibles, and roof settlement endorsement **before discussing payment**. Record the source of each reported fact and unresolved timing or cause issue.

Tell the insured to take reasonable steps to prevent further damage when safe, distinguishing temporary protection from permanent repair. Preserve detached or removed material and give the insurer a reasonable opportunity to inspect before permanent repair, replacement, or disposal. Request photographs of the roof, interior effects, temporary work, and detached material when safe. Do not require unsafe access; refer unsafe roof access, structural instability, electrical exposure, active weather, or other hazards for specialized inspection handling.

The claims manual calls for a qualified field adjuster or appropriate vendor when ordinary information is insufficient, and for expert evaluation when causation, structural condition, repairability, or code impact cannot be reasonably resolved. Contractor scope, pricing, and causation opinions are evidence to evaluate, not the coverage decision.

## 2. Cause, coverage, and scope

Document reported facts, observed facts, and expert opinions separately. Inspect or obtain qualified findings on the location, pattern, character, and extent of damage. Check for evidence consistent with the reported peril—such as wind, hail, fallen objects, or a storm-created opening—and separately record wear, deterioration, repeated seepage, faulty installation or repair, maintenance conditions, and prior damage. Interior staining alone does not establish a covered roof loss: identify the water path and whether a covered opening caused the resulting damage.

When covered and uncovered causes contribute, allocate the loss where the evidence permits. Do not label a condition as wear, defect, neglect, or an excluded cause without supporting observations or expert analysis. Separate direct physical loss to the roof from resulting interior damage and from unrelated maintenance or improvement work. Confirm whether detached structures, personal property, loss of use, code work, or roof-mounted equipment require a different coverage analysis.

The controlling settlement distinction is direct physical loss versus a pre-existing condition. The 2018 endorsement says, **“We will pay only for direct physical loss caused by a covered peril”** and **“We will not pay for loss attributable to preexisting damage”** ([HO 23 74, 2018-09](../../../forms/HO/MS/HO-23-74/2018-09.md)). The 2025 endorsement similarly requires the determination to be based on available evidence and permits distinguishing covered damage from **“wear, deterioration, defective installation, mechanical damage, or other conditions not caused by the Covered Loss”** ([HO 23 74, 2025-05](../../../forms/HO/MS/HO-23-74/2025-05.md)). Apply the edition actually attached to the policy; do not import a later term into an earlier policy.

## 3. Roof age, material, and condition

Establish the age of the **damaged roof surfacing**, not automatically the age of the residence or supporting structure. Identify material and roof sections; a limited replacement does not prove that other sections have the same age unless the evidence supports a common installation. Record the source of every age conclusion: permits, installation or repair invoices, contracts, warranties, inspection reports, photographs, statements, underwriting records, or other reliable evidence. Distinguish a repair or maintenance record from a full roof-covering replacement. Resolve conflicting evidence consistently and identify any assumption made from incomplete records.

Record observable condition before loss as far as the evidence permits: weathering, wear, curling, displacement, fractures, patching, overlays, mismatched materials, moisture exposure, rot, corrosion, algae or biological deterioration, and the condition of flashings, vents, valleys, ridges, penetrations, and transitions. Compare damaged and representative undamaged areas. Do not treat age, normal weathering, or a maintenance concern as a coverage denial without separately deciding whether a covered peril caused new direct physical damage.

The 2018 endorsement makes actual cash value applicable when roof surfacing **“has reached fifteen years of age at the time of loss”** and allows age to be determined from reliable evidence; it also permits available condition, construction, material, and history information when reliable age evidence is absent. The 2025 edition instead defines Roof Age as the age of the damaged surfacing and states: **“When the Roof Age is twelve years or greater, we will settle a Covered Loss to Roof Surfacing on an Actual Cash Value basis.”** These are edition-specific policy terms, not a general twelve- or fifteen-year rule. Verify the attached edition and effective policy terms before applying a threshold. The 2025 edition further states that, for composition shingle roof surfacing within the applicable age category, the payable percentage is twenty percent before the deductible, and that covered ACV roof-surfacing loss will not be less than thirty percent of applicable replacement cost. Apply those 2025 terms only to a policy to which that edition applies.

## 4. Settlement and actual cash value

Prepare an estimate that connects each line item to covered damage. First determine whether repair can restore the damaged material to like kind and quality without impairing roof function. Replacement is appropriate when repair is not reasonably feasible under the controlling terms—not merely because the insured or contractor prefers replacement. Separate damaged from undamaged material, matching or access work, tear-off, disposal, code work, maintenance, upgrades, and unrelated improvements. Support any inclusion of undamaged material, matching, detachment/reset, ordinance or law, or emergency work with the policy and evidence.

For a covered roof-surfacing loss settled on actual cash value, determine the reasonable repair or replacement cost with like kind and quality, then apply supported depreciation, the applicable limit, and the deductible as the controlling terms require. Actual cash value is determined as of the time of loss; later pricing may test estimate reasonableness but does not change pre-loss condition. Depreciation must reflect the damaged property’s age, condition, wear, useful life, and obsolescence, and must not be applied twice to the same element. Depreciate labor only where the law and applicable terms permit it. Do not pay for betterment, upgrades, or value added by replacement.

The 2018 form states: **“Actual cash value” means the amount required to repair or replace damaged property with material of like kind and quality, less a deduction for depreciation** ([2018-09, W.1](../../../forms/HO/MS/HO-23-74/2018-09.md)). The 2025 form states that actual cash value is the value at loss after deduction for depreciation, condition, age, and obsolescence, and that payment may be less than repair or replacement cost ([2025-05, W.0–W.1](../../../forms/HO/MS/HO-23-74/2025-05.md)). The 2025 edition also says **“We will not deny payment solely because an insured does not repair or replace”** the damaged surfacing; do not make permanent repair a precondition to an ACV determination.

The claims manual requires the handler to record the roof-age source and schedule result, separate roof surfacing from other building components when settlement differs, document the calculation inputs, review estimates for unsupported scope, and issue undisputed payment promptly when coverage and amount are established. Apply any roof payment floor only when the applicable policy, endorsement, or state overlay actually calls for it.

## 5. Documentation and communications

The file should contain, as applicable:

- policy declarations, attached endorsement and edition, applicable deductibles, limits, exclusions, and state overlay;
- first notice, date and cause information, chronology, insured and representative statements, and mitigation instructions;
- safe inspection assignment, qualifications, scope, photographs, measurements, weather information, reports, samples, and damaged-material preservation or disposal record;
- roof material, surfacing age, installation and repair history, prior claims or damage, pre-loss condition, and the source and reliability of each conclusion;
- estimate comparisons separating covered damage, other property, labor, materials, tear-off, disposal, emergency protection, code work, matching, maintenance, and upgrades;
- depreciation and ACV calculations, deductible and limit application, payment authorization, invoices or completion evidence when relevant, and any undisputed payment; and
- requests for additional information, responses, coverage letters, partial denial rationale, supervisory or expert review, escalation, and final disposition.

Explain the coverage determination separately from the amount offered or paid. A partial denial must identify the affected portion and factual and policy basis. Explain the settlement method, scope, depreciation, deductible, limit, and any disputed age, condition, matching, code, or causation issue in clear language. Give a reasonable opportunity to submit material additional information, and consider it before finalizing when practicable. Keep claim communications factual and neutral; an inspection conclusion is not a finding of fraud or neglect.

For Colorado claims, [DOI-2022-08](../../../bulletins/CO/doi-2022-08-roof-settlement.md) requires clear, accurate roof-settlement disclosures. Before an offer that includes roof valuation, identify whether the method is replacement cost, ACV, or another permitted method; explain depreciation, deductible, material limitations, estimate scope, included and excluded components, and the reason for a partial or unrelated-damage determination. Colorado also requires the applicable schedule to be made available, reliable age information to be considered, records supporting the method and policy language in force to be retained, and a reasonable opportunity to submit information about a disputed age, condition, or settlement method. The bulletin’s controlling floor is: **“When roof surfacing is replaced, an insurer must pay not less than twenty-five (25) percent of the applicable roof surfacing replacement cost, subject to the policy deductible.”** Apply that Colorado requirement only with its stated policy and claim conditions.

## 6. State overlays: do not confuse underwriting with claims

### Florida

For Florida, use the bulletin effective for the relevant underwriting or nonrenewal action and the policy form in force for the claim. [OIR-2019-11](../../../bulletins/FL/oir-2019-11-roof-age.md) is marked superseded by OIR-2023-04 for policies effective on or after April 11, 2023, but remains in force for policies written under it. The 2019 bulletin describes a fifteen-year ACV schedule, reliable age evidence, and a twenty-year pre-binding inspection requirement under that edition. Its claim rule is controlling for its scope: a roof-age underwriting guideline may not independently deny, limit, or delay a claim, and the claim must be evaluated under the policy terms in force at loss.

[OIR-2023-04](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md) distinguishes roof eligibility and nonrenewal from loss valuation. It states that roof age alone is not a substitute for condition when reliable information shows the roof may remain serviceable, requires consideration of credible replacement or improvement evidence, and requires the applicable policy form before applying an ACV schedule. Its claim standards require a reasonable investigation of the reported cause and roof condition, consideration of relevant wear, deterioration, prior damage, installation defects, and maintenance facts, and clear communication of the basis for any limitation. Do not use an underwriting age rule as a claim denial or a claim settlement term as a nonrenewal reason.

### Colorado

Colorado’s DOI-2022-08 is primarily a roof-settlement disclosure and payment overlay. It requires the disclosure to distinguish coverage from amount, identify the method and affected surfacing, explain depreciation and deductible, and provide a written estimate and reasons for material differences. Treat those disclosure duties as state requirements in addition to the internal workflow and the endorsement; they do not replace the policy’s coverage analysis.

## 7. Escalation, review, and closure

Escalate before a final adverse or disputed position when causation, structural condition, repairability, code impact, roof age, condition, matching, mixed causes, or the applicable edition cannot be resolved through reasonable ordinary adjustment. Refer unsafe inspections, altered or unavailable evidence, suspected fraud or material misrepresentation, prior-loss conflicts, collapse or earth movement, repeated seepage, represented-insured or litigation communications, appraisal demands, and significant scope disputes through the appropriate specialist, supervisory, legal, SIU, safety, or state process. Document the issue presented and the evidence—not an unsupported accusation.

Reinspect when new evidence, disputed conditions, tear-off, temporary work, or supplemental damage may materially change the evaluation. Review supplemental requests under the same causation, scope, and settlement standards; a higher contractor estimate without new supporting evidence alone does not reopen settled scope. Issue undisputed benefits promptly while a separable disputed portion remains under review. Before closure, confirm that coverage, payment, communications, recoveries, outstanding requests, and escalation tasks are resolved or transferred. Reopen for material new information, supported supplemental damage, or a handling error.

## Related material

- [Property perils and loss types](../manual/property-perils-and-loss-types.md)
- [Roof settlement](../../coverage/settlement/roof-settlement.md)
- [Colorado overlay](../../state-overlays/colorado.md)
- [Florida overlay](../../state-overlays/florida.md)
- [Property and water risk](../../underwriting/manual/property-and-water-risk.md)
<!-- openwiki: broken internal link [../manual/manual.md] file "../manual/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Claims Manual](../manual/manual.md)

## Source editions and internal authorities

- [Colorado DOI-2022-08](../../../bulletins/CO/doi-2022-08-roof-settlement.md)
- [Florida OIR-2019-11](../../../bulletins/FL/oir-2019-11-roof-age.md)
- [Florida OIR-2023-04](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md)
- [HO 23 74, 2018-09](../../../forms/HO/MS/HO-23-74/2018-09.md)
- [HO 23 74, 2025-05](../../../forms/HO/MS/HO-23-74/2025-05.md)
- [Internal roof claim guidance](../../../guidelines/claims/roof-claim-handling.md)
- [Claims Manual](../../../manuals/claims/manual.md)
