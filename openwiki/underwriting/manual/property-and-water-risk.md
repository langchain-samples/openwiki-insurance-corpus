---
type: underwriting-guidance
title: Property Condition, Roof, Water, and Plumbing Risk
description: Underwriting controls for construction, roof age and condition, water exposure, plumbing, drainage, moisture, and related physical-property referrals. Use the thresholds and state overlays here to decide when evidence, correction, inspection, or underwriting authority is required without treating an underwriting decision as a coverage determination.
tags: [underwriting, property-condition, roof-risk, water-risk, plumbing, drainage]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-1a7fd187295c6f9ef57d73cb
    resource: repo://guidelines/appetite/ca-homeowners.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-da67a262bebb42780999bd2a
    resource: repo://guidelines/appetite/tx-homeowners.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Property Condition, Roof, Water, and Plumbing Risk

This page is the underwriting control for physical conditions that can create recurring, concealed, or severe property loss. It organizes Rules 200–220 around four questions:

1. **What is the construction and present condition?**
2. **What evidence establishes roof age, material, and weather resistance?**
3. **Where can water enter, leave, or accumulate?**
4. **Is the condition corrected and documented well enough to accept, or does it require referral?**

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L1963-L2041] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2057-L2197] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2605-L2697] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The baseline manual requires a supported construction description, review of roof, foundation, basement, plumbing, moisture, and drainage conditions, and a clear record of the action taken. See [Rules 200–220](../../manuals/underwriting/manual.md#L1963-L2041), [Rule 200 construction and systems controls](../../manuals/underwriting/manual.md#L2057-L2197), and [Rule 220 water and plumbing controls](../../manuals/underwriting/manual.md#L2605-L2697).

## Operating rule: condition first, coverage separately

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-04-90/2027-01.md#L16-L80] file "../../forms/HO/MS/HO-04-90/2027-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/MS/HO-23-74/2025-05.md#L331-L385] file "../../forms/HO/MS/HO-23-74/2025-05.md" does not exist. Fix the href or restore the target, then delete this comment. -->
An underwriting referral or decline is a risk-selection decision. It does **not** decide whether a later loss is covered, whether a cause is excluded, or how much a claim will pay. The applicable policy and endorsement control the contract result. For example, the 2027 water-backup endorsement covers only direct physical loss caused by the defined water backup or sump discharge or overflow and says that it does not create coverage outside its terms ([HO-04-90, W.1–W.13](../../forms/HO/MS/HO-04-90/2027-01.md#L16-L80)). The 2025 roof-surfacing endorsement separately governs the amount payable for covered roof-surfacing damage and permits consideration of age and condition in actual-cash-value settlement ([HO-23-74, W.1–W.9](../../forms/HO/MS/HO-23-74/2025-05.md#L331-L385)).

<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L717-L789] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Underwriting should therefore record **the observed condition, the evidence, and the eligibility action**—not a promise that a future claim will be covered or excluded. For claim investigation, identify the source and path of water and distinguish a current event from pre-existing deterioration or maintenance conditions ([Claims Manual, water-source controls](../../manuals/claims/manual.md#L717-L789)).

## Decision path

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Parse error on line 4: ...ondition acceptable"] Roof ->|"No or Expecting 'DIAMOND_STOP', 'TAGEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'SQE' -->
```text
flowchart TD
  Start["Collect construction roof water and plumbing evidence"] --> Complete{"Material information complete"}
  Complete -->|"No"| Info["Request evidence and hold final action"]
  Complete -->|"Yes"| Roof{"Roof age and condition acceptable"]
  Roof -->|"No or uncertain"| RoofReview["Refer or require inspection and correction"]
  Roof -->|"Yes"| Water{"Active water or plumbing condition"]
  Water -->|"Yes"| WaterReview["Identify source and require correction or referral"]
  Water -->|"No"| Limits{"Threshold or state overlay applies"]
  Limits -->|"Yes"| Authority["Apply inspection or referral threshold"]
  Limits -->|"No"| Record["Document evidence and underwriting basis"]
  Authority --> Record
  Info --> Record
  RoofReview --> Record
  WaterReview --> Record
  Record --> Decision{"Authorized outcome supported"}
  Decision -->|"Yes"| Bind["Accept or bind within authority"]
  Decision -->|"No"| Escalate["Refer or decline"]
```

*This flow shows the underwriting sequence; it does not determine contract coverage.*

## 1. Construction and physical-property screen

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L1963-L2061] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Before accepting the risk, establish the reported construction from reliable application, inspection, image, or property data. Refer incomplete or conflicting construction information rather than assigning an unsupported position. Review the predominant wall construction, atypical or nonstandard work, additions and conversions, attached structures, foundation type, raised foundations, basements, and exterior finishes. Cracking, separation, settlement, seepage, flooding, mold, deteriorated supports, or compromised enclosure conditions require review because they can indicate structural movement, concealed moisture, or a broader property-condition problem ([Rule 200.A–Q](../../manuals/underwriting/manual.md#L1963-L2061)).

The same screen includes visible systems and maintenance signals:

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2099-L2107] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Refer active plumbing leaks, corroded piping, prior water loss, or visible moisture damage until the file establishes whether the condition is active or corrected ([Rule 200.X](../../manuals/underwriting/manual.md#L2099-L2107)).
- Evaluate heating and cooling equipment when deterioration, unsafe installation, or poor maintenance could create water or freeze exposure.
- Treat vacancy, neglect, and deferred maintenance as potential roof, plumbing, electrical, or structural conditions—not merely cosmetic issues.
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2177-L2197] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Evaluate drainage around the dwelling for ponding, poor grading, blocked gutters, or discharge toward the foundation. Refer recurring accumulation and document the observed condition ([Rule 200.AK–AM](../../manuals/underwriting/manual.md#L2177-L2197)).
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L1989-L2003] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- When Coverage A exceeds **$750,000**, obtain the required wind-mitigation inspection before final underwriting action. Review roof shape, attachment, opening protection, and any conflicting wind-resistance information ([Rule 200.F–G](../../manuals/underwriting/manual.md#L1989-L2003)).

<!-- openwiki: broken internal link [../../guidelines/appetite/ca-homeowners.md#L138-L207] file "../../guidelines/appetite/ca-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/appetite/fl-homeowners.md#L233-L257] file "../../guidelines/appetite/fl-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The California appetite guide allows consideration of a dwelling with documented or verifiable systems, a roof with material, condition, and visible-defect information, maintained plumbing without known active leaks, a stable foundation, and satisfactorily explained prior water damage ([California H.1.11–H.1.14 and H.1.28–H.1.29](../../guidelines/appetite/ca-homeowners.md#L138-L207)). Florida similarly requires no known active leak or unresolved water damage for a maintained plumbing system ([Florida H.1.28–H.1.32](../../guidelines/appetite/fl-homeowners.md#L233-L257)). These state appetite rules supplement the baseline review; they do not replace Rules 200–220.

## 2. Roof age, material, and condition

### Baseline age controls

Apply the manual thresholds consistently:

- At **15 years or older**, require roof inspection findings before binding and hold binding authority until the findings support acceptable condition.
- At **25 years or older**, decline under the baseline manual; discretionary authority does not override this appetite limit.
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2211-L2235] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Verify age from reliable evidence. An applicant statement, cosmetic appearance, estimate, overlay, repair, or partial replacement is not by itself proof of a full replacement. Refer uncertain age or scope and record the source and any discrepancy ([Rule 210.A–D](../../manuals/underwriting/manual.md#L2211-L2235)).

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-23-74/2025-05.md#L331-L385] file "../../forms/HO/MS/HO-23-74/2025-05.md" does not exist. Fix the href or restore the target, then delete this comment. -->
These are underwriting thresholds. Do not confuse the 15-year inspection trigger with a policy settlement rule. A roof-surfacing endorsement may use age and condition to calculate payment for a covered loss; that contract treatment neither makes an otherwise unacceptable roof eligible nor establishes that a loss is covered ([HO-23-74 settlement provisions](../../forms/HO/MS/HO-23-74/2025-05.md#L331-L385)).

### Condition and material controls

Refer or hold binding when any of the following is present or cannot be reliably evaluated:

- visible deterioration; missing, lifted, curled, cracked, brittle, worn, or damaged covering;
- active leakage, interior ceiling or wall staining, attic moisture, mold, rot, soft decking, sagging, uneven planes, or structural distortion;
- temporary, incomplete, patchwork, weather-damage, tree-damage, or undocumented repairs;
- damaged flashing, penetrations, vents, seals, valleys, edges, gutters, downspouts, skylights, chimneys, or roof-mounted equipment;
- standing water, blocked drainage, debris, moss, algae, vegetation, low-slope or flat-roof membrane or seam concerns;
- unknown, mixed, conflicting, or atypical materials; wood, slate, tile, or metal roof conditions requiring material-specific review; or
- inaccessible or obscured roof areas, stale inspection evidence, or conflicting exterior and interior observations.

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2237-L2602] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Do not accept a recently replaced roof on age alone. Confirm the work performed, the affected areas, installation quality, present condition, and whether every roof serving the dwelling and covered appurtenant structures was reviewed. Require evidence of completed correction for material defects; verbal assurances and planned repairs are insufficient ([Rule 210.E–BM](../../manuals/underwriting/manual.md#L2237-L2602)).

### State overlays

State appetite thresholds may be stricter than the baseline and must be applied for the state being written:

<!-- openwiki: broken internal link [../../guidelines/appetite/ca-homeowners.md#L302-L351] file "../../guidelines/appetite/ca-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **California:** obtain an acceptable roof inspection before binding at **20 years or greater**. Decline an actively leaking roof unless documented repairs are completed before binding; do not bind incomplete repair work without underwriting approval; refer missing, lifted, broken, curled, displaced, deteriorated, sagging, or otherwise objectively adverse conditions. Do not rely solely on the homeowner’s statement ([California H.2.1–H.2.10](../../guidelines/appetite/ca-homeowners.md#L302-L351)).
<!-- openwiki: broken internal link [../../guidelines/appetite/fl-homeowners.md#L403-L474] file "../../guidelines/appetite/fl-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **Florida:** obtain a roof inspection before binding at **15 years or greater**, and do not bind at **20 years or greater**. The Florida guide also requires credible age information, qualified inspection where condition cannot be verified, review of all roof areas and photographs, and referral for active leakage, damaged or mixed coverings, extensive repairs, or installation defects ([Florida H.2.1–H.2.22](../../guidelines/appetite/fl-homeowners.md#L403-L474)).

Where a state rule and the baseline rule differ, use the more restrictive applicable appetite instruction and document the state basis. Do not convert the state underwriting threshold into a statement about policy coverage or roof-claim payment.

## 3. Water entry, drainage, moisture, and below-grade areas

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2605-L2645] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2675-L2697] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Start with the source, path, and present status of water. Rule 220 requires identifying all water entering or leaving the location, obtaining a complete description of prior water damage, and referring active leakage, moisture staining, mold, wet materials, unexplained staining, or unresolved water entry. Verify whether the dwelling has a basement, crawlspace, slab, or other below-grade area; evaluate sump discharge, grading, roof runoff, foundation openings, window wells, and utility penetrations ([Rule 220.A–G and 220.S–U](../../manuals/underwriting/manual.md#L2605-L2645) and [Rule 220.S–U](../../manuals/underwriting/manual.md#L2675-L2697)).

Use these controls:

- **Drainage and grading:** refer surface water draining toward the dwelling, roof runoff discharged near the foundation, ponding, blocked paths, impaired gutters, or recurring accumulation. Require correction evidence where the condition concentrates water against the foundation.
- **Basements and crawlspaces:** review seepage, flooding, saturated soil, standing water, mold, plumbing leakage, damaged vapor barriers, and prior entry. Finished below-grade areas with prior water entry require particular review because damage can be more extensive.
- **Prior water loss:** obtain cause, affected areas, severity, repairs, remediation, and completion evidence. Refer recurring or similar-source losses, unknown cause, partial restoration, conflicting records, and repairs that appear temporary or cosmetic.
- **Moisture evidence:** treat stains, warped finishes, damaged flooring, ceiling discoloration, wet materials, mold, rot, and concealed leakage as evidence requiring source investigation—not as a cosmetic issue.
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2827-L2973] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **Evidence quality:** reconcile the application, inspection, claim history, photographs, invoices, contractor statements, and mitigation records. Do not bind with material water exposure that cannot be evaluated or with a source that remains unresolved ([Rule 220.AL–BH](../../manuals/underwriting/manual.md#L2827-L2973)).

<!-- openwiki: broken internal link [../../guidelines/appetite/ca-homeowners.md#L201-L207] file "../../guidelines/appetite/ca-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/appetite/ca-homeowners.md#L731-L875] file "../../guidelines/appetite/ca-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/appetite/fl-homeowners.md#L811-L879] file "../../guidelines/appetite/fl-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
California permits consideration of prior water damage only when the source and repairs are satisfactorily explained. Its water-backup guidance requires distinguishing sewer, drain, sump, or similar-system entry from building-envelope entry, referring recurring obstruction, sewage discharge, or sump malfunction, and referring incomplete or unsupported corrective work ([California H.1.29](../../guidelines/appetite/ca-homeowners.md#L201-L207) and [California H.4.1–H.4.28](../../guidelines/appetite/ca-homeowners.md#L731-L875)). Florida similarly permits an isolated prior backup only after review of cause, repair, and corrective action, while requiring referral for repeated discharge, damaged plumbing, neglected drains, or incomplete and unsupported work ([Florida H.4.16–H.4.31](../../guidelines/appetite/fl-homeowners.md#L811-L879)).

## 4. Plumbing and water-using equipment

For a plumbing or water-loss report, obtain the material, location, age or repair history where relevant, source of the water, affected areas, and evidence of correction. Refer or hold binding for:

- deteriorated, recalled, incompatible, corroded, oxidized, improvised, unauthorized, or exposed plumbing components;
- active or concealed leakage behind walls, ceilings, cabinets, flooring, or in vulnerable locations such as attics, exterior walls, garages, crawlspaces, or unheated areas;
- leaking or corroded water heaters, unsafe installation, a water heater above finished living space without adequate containment and drainage, or worn flexible supply lines;
- repeated fixture, drain, toilet, appliance, sewer, sump, or floor-drain overflow;
- inaccessible shutoffs, unreliable temperature control, freeze or burst-pipe history, or unoccupied and seasonal exposures without credible water-management practices;
- incomplete renovation or remodeling involving kitchens, bathrooms, laundry, additions, or plumbing systems; and
- repairs by an unidentified or unqualified party when the work relates to prior water damage, unless credible completion and condition evidence resolves the concern.

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2647-L2709] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2739-L2855] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2857-L2905] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
These controls are not limited to interior supply lines. Review appliances, water heaters, treatment equipment, irrigation, exterior spigots, hose connections, private sewer or septic systems, sump equipment, backwater valves, and sewer laterals when they may create or worsen discharge or backup exposure ([Rule 220.H–R](../../manuals/underwriting/manual.md#L2647-L2709), [Rule 220.Y–AQ](../../manuals/underwriting/manual.md#L2739-L2855), and [Rule 220.AR–AY](../../manuals/underwriting/manual.md#L2857-L2905)). Leak detection or automatic shutoff can reduce duration or severity but does not cure a known defect or replace correction and ordinary maintenance.

## 5. Water-backup limit and contract boundary

<!-- openwiki: broken internal link [../../guidelines/appetite/tx-homeowners.md#L371-L385] file "../../guidelines/appetite/tx-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2711-L2737] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Review the requested water-backup and sump-overflow limit against the property’s susceptible finished areas, contents, prior events, drainage arrangement, sump equipment, and corrective work. **Refer any request above $25,000 before binding** under the Texas appetite guide; do not present that referral threshold as a universal coverage limit or as a promise that a lower limit covers every water event ([Texas H.4.1–H.4.9](../../guidelines/appetite/tx-homeowners.md#L371-L385)). Rule 220 also requires applying the available sublimit and deductible only with authorized underwriting handling ([Rule 220.V–Z](../../manuals/underwriting/manual.md#L2711-L2737)).

The contract boundary is essential:

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-04-90/2027-01.md#L64-L80] file "../../forms/HO/MS/HO-04-90/2027-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Water-backup coverage addresses the cause and path defined by the attached endorsement, not simply the presence of water. The 2027 endorsement covers direct physical loss caused by Water Backup or Sump Discharge or Overflow and says the endorsement does not create insurance outside its terms ([HO-04-90 coverage grant](../../forms/HO/MS/HO-04-90/2027-01.md#L64-L80)).
- Underwriting should identify whether the reported condition is plumbing discharge, sewer or drain backup, sump discharge, seepage, flood, surface water, roof entry, or another source. The classification supports risk selection and later investigation; it is not a coverage decision.
- A deductible or sublimit is not a repair program for a defective system. Record the condition and required correction separately from the requested coverage terms.

## 6. File standard and disposition

The file should make the decision reproducible. Record:

- construction type, foundation and below-grade configuration, occupancy pattern, and relevant property alterations;
- roof age source, replacement scope, material by roof area, inspection date, photographs, access limitations, defects, and correction evidence;
- water source or sources, affected areas, prior loss details, drainage and sump arrangement, plumbing material and location, and equipment condition;
- documents reviewed and discrepancies reconciled, including inspections, invoices, contractor statements, claim information, photographs, and mitigation records; and
- the exact action: accept, bind, hold for information, require correction, refer, decline, or escalate for an exception, with authority and rationale.

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2588-L2602] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L2965-L2973] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/appetite/ca-homeowners.md#L297-L300] file "../../guidelines/appetite/ca-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Rule 220 requires a clear water-exposure note, and Rule 210 requires complete roof age, material, condition, inspection, referral, correction, acceptance, or declination documentation ([Rule 210.BM and Rule 220.BI](../../manuals/underwriting/manual.md#L2588-L2602) and [Rule 220.BH–BI](../../manuals/underwriting/manual.md#L2965-L2973)). California likewise requires documenting the basis for each appetite decision ([California H.1.50](../../guidelines/appetite/ca-homeowners.md#L297-L300)).

## Related pages

- [Inspection and records](./inspection-and-records.md) — evidence quality, inspection handling, and file support.
- [Authority, referrals, and clearance](./authority-referrals-and-clearance.md) — approval paths for exceptions and unresolved conditions.
- [Water backup](../../coverage/perils/water-backup.md) — contract peril and endorsement context.
- [Water damage](../../coverage/perils/water-damage.md) — water-source and peril distinctions.
- [Roof settlement](../../coverage/settlement/roof-settlement.md) — claim settlement context for roof damage.
