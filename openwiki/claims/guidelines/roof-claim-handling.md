---
type: claims-guidance
title: Roof Claim Handling
description: Internal workflow for receiving, investigating, scoping, settling, paying, and escalating residential roof-loss claims. Separates operational handling direction from the causation, code, deductible, and roof-surfacing settlement terms that control the claim.
tags: [claims, roof, property, wind, hail, water, settlement]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-a7812317f4b735061e88f5bb
    resource: repo://forms/HO/MS/HO-23-74/2018-09.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Roof Claim Handling

## Purpose and control hierarchy

Use this page for residential roof-loss intake through closure. It is internal claims direction, not an insurance contract. The applicable declarations, policy form, attached endorsements, and law control the coverage decision. The claims manual and this roof guideline control the handling workflow and review thresholds; they do not create coverage.

Keep three questions separate in the file:

1. **What happened?** Establish the reported event, timing, physical damage, and water path.
2. **What is covered?** Apply the policy form, exclusions, conditions, deductibles, limits, and attached endorsements to the established facts.
3. **What is payable and who may approve it?** Scope only covered damage, apply the applicable settlement basis and deductible, and stay within delegated authority.

The current base form is [HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md). If [HO 23 74 2025-05](../../../forms/HO/MS/HO-23-74/2025-05.md) is attached, it **changes** the loss settlement applicable to roof surfacing under its W.60 provision; it does not create a covered peril or override unrelated policy terms. The 2018-09 endorsement states that it is superseded for policies effective on or after 2025-05-01 but remains in force for policies written under that edition, so confirm the policy’s edition and attachment before using any roof-age threshold.

## Handling flow

```mermaid
flowchart TD
    A["Open roof claim"] --> B["Verify policy, location, date, and reported cause"]
    B --> C["Give protection instructions and record mitigation"]
    C --> D{"Safe and adequate evidence?"}
    D -- "No" --> E["Arrange qualified or specialized inspection"]
    D -- "Yes" --> F["Inspect roof, components, interior, and water path"]
    E --> F
    F --> G["Separate event damage from prior condition and exclusions"]
    G --> H["Scope covered repair, code work, and settlement basis"]
    H --> I{"Material dispute, authority issue, or exposure threshold?"}
    I -- "Yes" --> J["Escalate and document review"]
    I -- "No" --> K["Apply deductible and issue supported payment"]
    J --> K
    K --> L["Communicate, preserve file, and close or reopen"]
```

This flow summarizes the [claims manual Chapter 4 roof procedures](../../../manuals/claims/manual.md) and the roof guideline’s handling and authority controls. It is not a substitute for the policy analysis at the decision points.

## 1. Intake and immediate protection

Open the claim promptly and record who reported it, the named insured, insured location and building, date of loss, discovery date, reported cause, and affected property. Confirm coverage and applicable endorsements before discussing payment. The claims manual requires these intake facts and a policy review before payment discussion ([Chapter 4, rules 4.1–4.4](../../../manuals/claims/manual.md)); the roof guideline also requires prompt file opening, coverage confirmation, and neutral cause documentation ([H.6.1–H.6.4](../../../guidelines/claims/roof-claim-handling.md)).

At first contact:

- Tell the insured to protect the property from further damage and record the instruction, response, and any safety or access barrier.
- Confirm whether mitigation began within **3 days after discovery**, the operational checkpoint in guideline H.6.6. Do not treat that checkpoint alone as a coverage decision; assess the actual policy condition and the facts.
- Distinguish temporary protection from permanent repair. Request photographs, invoices, receipts, and descriptions of emergency work before inspection when available.
- Ask the insured to retain removed roof material when practical. The HO-3 duties after loss require protection, preservation, access, cooperation, and relevant records (A.18–A.23).
- Permit immediate roof emergency work up to **$5,000 without prior approval** when needed to protect covered property, as directed by claims-manual rule 4.6. Review or escalate work above that authority or work unrelated to mitigation under rule 4.7.

Do not promise coverage, full replacement, or a net payment at intake. A roof claim may involve covered storm damage, excluded deterioration, defective installation, and a separate water-entry issue in the same presentation.

## 2. Safety, inspection, and evidence

Do not send personnel onto a roof when access is unsafe, the structure is unstable, electrical exposure exists, or active weather creates a hazard. Refer for specialized inspection handling as required by claims-manual rule 4.11 and guideline H.6.9–H.6.10. Record the hazard and the safe inspection plan.

Use a qualified field representative when photographs and the reported facts do not establish cause, extent, or repairability. Inspect, when accessible and relevant:

- roof surfacing, slopes, edges, ridges, valleys, penetrations, flashings, vents, skylights, gutters, drainage, and roof-mounted equipment;
- decking, framing, underlayment, fasteners, and attached structures when the evidence indicates involvement; and
- attic, ceilings, walls, insulation, and other interior areas that may show the path, timing, or extent of water entry.

Record the roof material, apparent age, slope, condition, prior patching or overlay, repair history, and representative unaffected areas. Preserve photographs before destructive testing, tear-off, or disposal. Claims-manual rules 4.9, 4.12, 4.17–4.20 and 4.24–4.30 require this focused inspection, preservation, and expert referral when ordinary adjustment cannot resolve a material issue.

Contractor estimates and opinions are evidence, not the coverage determination. Compare each estimate with the inspection, weather information, prior records, and reported cause; identify assumptions, unsupported quantities, duplicate operations, and unrelated work. Obtain an expert opinion only for a defined question such as causation, structural condition, repairability, matching, or code impact.

## 3. Causation: storm-created openings, water, and deterioration

The 2024-03 HO-3 provides direct physical loss coverage subject to its exclusions (P.37). For interior damage, P.38 requires the direct force of wind or hail to damage the building and create an opening; interior loss is covered only through that opening. Therefore, establish the physical opening, its location, the force that created it, and the observed path from the opening to the interior. Interior staining, a weather report, or a contractor’s conclusion alone is not proof of a covered roof opening.

For roof surfacing, HO-3 P.40 excludes cosmetic wind or hail damage—appearance changes that do not impair the ability to shed water. P.41 covers direct physical loss to roof surfacing from wind or hail when the loss impairs that ability, but the roof-schedule trigger age does not itself establish coverage. Inspect for impact, creasing, displacement, fracture, puncture, uplift, missing material, and collateral damage; distinguish those findings from blistering, granule loss, ordinary weathering, mechanical damage, or installation defects.

The attached 2025-05 endorsement does not broaden coverage: W.1 applies its settlement only to roof surfacing damaged by a “Covered Loss,” and its preamble says it does not create otherwise unavailable coverage. Apply the policy’s causation terms first, then use the endorsement for valuation. The endorsement’s W.41–W.42 provisions permit distinguishing covered damage from wear, deterioration, defective installation, mechanical damage, and other conditions using the available evidence.

For rain or other interior water damage, document the source and complete path. Separate:

- rain entering through an opening created by covered wind or hail;
- leakage through an opening caused by wear, deterioration, defect, or lack of maintenance;
- seepage, repeated or chronic moisture, condensation, or preexisting staining; and
- flood, surface water, or another excluded water source.

The claims manual’s roof rule 4.23 and water-loss rule 3.N require this opening-and-path analysis. The roof guideline H.1.12–H.1.13 and H.3.14–H.3.16 likewise require separating a covered opening from preexisting conditions and do not treat staining alone as proof of coverage. Allocate covered resulting damage separately from the excluded source condition; do not convert an excluded opening or maintenance problem into a covered roof loss merely because a storm occurred nearby.

## 4. Prior condition, age, and scope

Review prior claims, inspections, photographs, repair invoices, permits, warranties, and recurring-leak information when they may bear on cause or scope. Compare current and prior evidence by roof slope, component, material, and condition. Do not pay again for damage shown to have been included in a prior payment unless new covered damage is separately supported. An inconsistency is a reason for focused fact gathering, not by itself proof of fraud.

The estimate must identify covered damaged materials separately from:

- wear, deterioration, deferred maintenance, rot, corrosion, or long-term leakage;
- faulty, inadequate, or defective construction, repair, or installation;
- undamaged materials claimed only for uniform appearance or elective replacement; and
- betterment, redesign, modernization, or unrelated work.

Evaluate repair before full replacement. Include undamaged adjoining material only when it is necessary to perform covered repair, prevent water intrusion, or is otherwise supported by the applicable policy and endorsement. The claims manual requires this separation in rules 4.18–4.22 and 4.41–4.43; guideline H.3.20–H.3.24 and H.6.29–H.6.33 require independent estimate review and repair-feasibility analysis.

### Code and ordinance work

Treat code or ordinance costs as a separate coverage question, not as automatic roof scope. Under HO-3 A.27, increased costs caused solely by ordinance or law are not covered unless the policy otherwise provides coverage. The claims manual Chapter 16 requires confirmation from the authority having jurisdiction and separate baseline and compliant estimates (16.C–16.N and 16.Y). Obtain written enforcement information, confirm that it applies to this location and covered repair, and separate mandated work from contractor preference or elective upgrade.

## 5. Settlement terms: use the attached edition

Operational rules in the claims manual mention a 15-year roof schedule and a 20-year shingle percentage (rules 4.31–4.38). Those are not universal thresholds. Do not apply them until the policy’s actual roof settlement provision and endorsement edition are confirmed.

| Policy configuration | Handling rule | Controlling provision |
|---|---|---|
| No HO-23-74 endorsement attached | HO-3 A.10 provides replacement-cost treatment for covered dwelling damage when the dwelling meets the 80% insured-to-value threshold; A.13 says covered roof surfacing follows the dwelling basis unless an actual-cash-value roof endorsement is attached. | [HO-3 2024-03, A.10 and A.13](../../../forms/HO/MS/HO-3/2024-03.md) |
| HO-23-74, edition 2018-09 | The endorsement applies ACV to covered roof surfacing when the surfacing has reached **15 years** at loss (W.2); it does not provide replacement cost for that roof surfacing (W.4). | [HO-23-74 2018-09, W.1–W.12](../../../forms/HO/MS/HO-23-74/2018-09.md) |
| HO-23-74, edition 2025-05 | The endorsement applies ACV when the **damaged roof surfacing is 12 years or older**, whether or not it is repaired or replaced (W.4). Determine the damaged portion’s age from reliable evidence and do not use a limited-area replacement to age undamaged areas (W.5–W.6). | [HO-23-74 2025-05, W.1–W.10](../../../forms/HO/MS/HO-23-74/2025-05.md) |

For the 2025-05 edition, calculate the reasonable cost to repair with like-kind-and-quality materials and apply supported depreciation reflecting the damaged surfacing’s pre-loss condition (W.3, W.8–W.12). Do not depreciate a condition created by the covered event. The endorsement says the amount is determined without requiring repair or replacement (W.18), is subject to ACV, limit, and deductible (W.19–W.20), and may be adjusted separately from other covered property (W.21). It also states that payment is not denied solely because the insured does not repair or replace the damaged surfacing (W.45).

For matching, do not expand scope for appearance alone. Under HO-23-74 2025-05 W.24–W.26, matching is payable only to the extent necessary to repair direct physical damage with like-kind-and-quality material; identical color, pattern, texture, manufacturer, or product line is not required when reasonably comparable material is available. Include detachment/reset, disposal, connection, and emergency protective work only when reasonably necessary for the covered repair (W.22–W.23 and W.29, W.43, W.57). Keep these settlement terms distinct from causation: an applicable ACV endorsement values a covered loss; it does not make deterioration or cosmetic-only damage covered.

For the 2018-09 edition, apply its own ACV, depreciation, repairability, and age provisions. Do not import the 2025-05 12-year trigger into a 2018-09 policy, and do not import the guideline/manual 15-year or 20-year instruction into a 2025-05 policy. If the policy copy contains an unclear or malformed roof-floor provision, preserve the policy copy and escalate for policy-form review rather than inventing a floor or calculation.

## 6. Payment, communication, and escalation

After establishing covered scope and the applicable settlement basis:

1. Apply the deductible required by the policy and document the calculation. Explain the difference between covered amount and expected net payment; guideline H.6.35–H.6.38 and claims-manual rules 4.31–4.38 require this calculation and documentation.
2. Confirm any replacement-cost or withheld-depreciation conditions before representing that additional payment is available. For 2025-05 roof surfacing, the endorsement is ACV and does not turn into replacement cost merely because the insured repairs.
3. Issue undisputed payment promptly while separately investigating a disputed portion, as required by claims-manual rule 4.57 and guideline H.6.47. Identify the paid scope and the unresolved issue.
4. Use the correct payee and account for mortgagee or other protected interests. Confirm payment authority before issuing or promising payment.
5. Explain full, partial, or no coverage in writing using the observed condition, causation evidence, applicable provision, deductible, and remaining information needed. Do not call a condition “wear,” “defect,” or “fraud” without supporting observations, analysis, and required authority.

Escalate before final resolution when any of the following applies:

- the claim’s incurred amount is above **$10,000** before final payment (guideline H.5.28);
- unsafe access, structural instability, material causation conflict, substantial matching or code scope, or a specialist opinion may materially affect coverage or value (claims manual 4.11, 4.29–4.30; guideline H.7.8, H.7.14, H.7.34);
- prior-loss overlap, duplicate recovery, altered documents or photographs, staged damage indicators, or suspected misrepresentation is present (claims manual 4.26; guideline H.5.10, H.5.19, H.7.25–H.7.27);
- a denial, reservation, compromise, release, or payment exceeds delegated authority; or
- the insured demands appraisal, threatens litigation, or disputes a material scope or coverage issue (claims manual 4.52; guideline H.6.48–H.6.49).

Appraisal may address the amount of loss when applicable; do not use it to decide a pure coverage or causation dispute. Do not let a contractor decide coverage, waive a policy term, or commit the insurer to work beyond covered damage.

## 7. File completion and reopening

The file should contain the intake chronology, policy and endorsement review, reported facts, mitigation instructions, safety record, photographs of affected and representative unaffected areas, inspection and expert reports, weather information, prior-loss evidence, estimates, code authority information, deductible and settlement calculation, authority approval, payments, and all material communications. Claims-manual rules 4.53–4.60 and guideline H.6.50–H.6.54 require this record before closure.

Close only after coverage, scope, payment, recoverable items, communications, and outstanding investigation needs are resolved. Reinspect or reopen when new material evidence, supported supplemental damage, completed tear-off evidence, or a handling error could change causation, scope, or payment. Do not reopen a settled scope solely because a contractor supplies a higher estimate without new supporting evidence (claims manual 4.49–4.51).

For related concepts, see [Property Perils and Loss Types](../manual/property-perils-and-loss-types.md), [Ordinance or Law](../../coverage/conditions/ordinance-law.md), [Wind and Hail Deductibles](../../coverage/perils/wind-hail-deductibles.md), [Roof Settlement](../../coverage/settlement/roof-settlement.md), and [Binding Authority](../../underwriting/guidelines/binding-authority.md).
