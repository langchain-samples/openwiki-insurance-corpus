---
type: claims-guidance
title: Water Loss Claim Handling
description: Operational guidance for handling a residential water-loss claim from notice and mitigation through source identification, sudden-versus-gradual analysis, backup and microbial classification, scope, payment, and referral. Coverage conclusions must be traced to the applicable base form and attached endorsements.
tags: [claims, water-loss, mitigation, coverage-analysis, property-damage]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-af35759075f03e69c4b0c838
    resource: repo://forms/HO/MS/HO-04-27/2016-05.md
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-fe5cf28f9b15285dd496cba1
    resource: repo://guidelines/claims/water-loss-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Water Loss Claim Handling

## Purpose and governing rule

This page is operational guidance, not contract language. It does not create, expand, restrict, or waive coverage. The applicable policy, declarations, policy period, base form, and attached endorsements control the result. Use the [Property Claims Handling Manual](../../../manuals/claims/manual.md) for handling direction, and use the applicable [HO-3 Special Form](../../../forms/HO/MS/HO-3/2024-03.md), [HO 04 27 Limited Water Damage Coverage](../../../forms/HO/MS/HO-04-27/2016-05.md), and [HO 04 90 Water Backup and Sump Discharge or Overflow](../../../forms/HO/MS/HO-04-90/2027-01.md) wording for coverage.

The central discipline is to keep three questions separate:

1. **What caused the water and how did it enter?**
2. **What resulting physical damage did that water cause?**
3. **What reasonable mitigation was necessary to protect property or prevent additional covered damage?**

Do not treat the presence of water, a contractor estimate, a microbial finding, or a failed component as a coverage conclusion by itself. The HO-3 agreement covers direct physical loss to covered property caused by a covered peril, while its exclusions address, among other things, flood and surface water, backup absent applicable endorsement, repeated seepage or leakage, and fungi, wet rot, dry rot, or bacteria. See [HO-3 exclusions](../../../forms/HO/MS/HO-3/2024-03.md#L581-L637). An endorsement can change that result only to the extent its terms apply.

## End-to-end workflow

```mermaid
flowchart TD
    A["Notice received"] --> B["Open file and verify policy, location, date, form, and endorsements"]
    B --> C["Make safe, stop water, mitigate, preserve evidence"]
    C --> D["Inspect source, entry path, timing, affected property, and water condition"]
    D --> E{"Classify cause and coverage path"}
    E --> F["Internal accidental discharge: analyze base form and attached water endorsement"]
    E --> G["Sewer, drain, or sump: analyze water-backup endorsement"]
    E --> H["Outside water, seepage, deterioration, or uncertain cause: exclusions and referral review"]
    F --> I["Separate source component from resulting damage and mitigation"]
    G --> I
    H --> I
    I --> J["Review microbial, contamination, safety, and occupancy issues"]
    J --> K["Build supported scope and value covered damage"]
    K --> L["Apply deductible, limit, sublimit, and authority"]
    L --> M{"Resolved within evidence and authority?"}
    M --> N["Explain decision, pay or deny, document, and close"]
    M --> O["Refer for technical, coverage, legal, recovery, or authority review"]
```

*This flow shows the handling sequence and the points at which cause, scope, coverage, and authority can send a claim to referral.*

## 1. Notice, intake, and immediate protection

At first notice:

- Open the claim file and record the reported date of loss, discovery date, location, insured and claimant, source as reported, affected property, occupancy, and what remains unverified. Verify that the policy under review was in force for the reported event and identify the base form and every potentially applicable endorsement.
- Acknowledge the report, explain the next steps, and request only information reasonably related to cause, extent, ownership, value, mitigation, and the coverage question. Do not promise coverage based on the initial description.
- Address safety first. Active water, electrical exposure, sewage, structural instability, contaminated materials, or unsafe occupancy requires qualified handling and may require restricted access. Do not direct occupants or claim personnel to perform unsafe work.
- Tell the insured to stop or reduce the water when safe, protect covered property, and preserve damaged components and records. The manual directs prompt mitigation and requires mitigation to begin within three days after discovery when covered water affects insured property; record the discovery circumstances and any reason for delay. See [manual, Chapter 3](../../../manuals/claims/manual.md#L709-L743).
- Photograph and document conditions before demolition when feasible. If emergency work prevents a complete pre-demolition inspection, preserve representative samples, photographs, failed parts, invoices, and vendor reports.

Mitigation is not an admission of coverage. Authorize or consider only reasonable emergency work related to preventing further damage, and distinguish it from permanent repair, maintenance, renovation, or an upgrade.

## 2. Establish the source, pathway, and duration

Use a fact sequence rather than a label supplied by a caller or contractor:

1. **Origin:** Where did the water begin? Inspect accessible plumbing, supply lines, appliance connections, fixtures, roof components, drains, sewers, sump equipment, and exterior conditions as relevant.
2. **Pathway:** Did water escape from inside the residence premises, back up through a sewer or drain, discharge or overflow from a sump, enter through a roof or other opening, travel over land, or come from below the surface?
3. **Timing:** When did the event occur, when was it discovered, what was observed immediately before and after discovery, and is there evidence of prior leakage, recurring backup, staining, corrosion, or progressive deterioration?
4. **Impact:** Which building assemblies and contents were contacted, and what physical damage resulted? Inspect adjacent rooms, cavities, flooring, cabinetry, insulation, and connected assemblies rather than only the first visible stain.

The manual specifically requires source identification before a coverage position, inspection before demolition when possible, separation of internal discharge from surface water, seepage, and overflow, and referral when duration is uncertain, leakage repeated, or deterioration progressive. See [manual, Chapter 3](../../../manuals/claims/manual.md#L743-L803).

### Sudden versus gradual

Under the HO-3 definitions and exclusions, an accidental event can be sudden and unintended, but repeated seepage, leakage, gradual damage, deterioration, and maintenance conditions require separate analysis. Unexpected discovery does not make a long-standing condition sudden. Compare the insured's chronology with moisture patterns, corrosion, staining, repair history, vendor observations, and retained components.

The applicable endorsement may change this analysis. HO 04 27 describes covered water damage as accidental discharge or overflow and requires a sudden, unintended appliance discharge in its appliance provision; it excludes constant or repeated seepage or leakage and wear, deterioration, and mechanical breakdown. See [HO 04 27 coverage and exclusions](../../../forms/HO/MS/HO-04-27/2016-05.md#L40-L80). By contrast, HO 04 90 expressly covers qualifying water backup and sump discharge or overflow occurring suddenly **or gradually**, provided the event causes direct physical loss during the policy period. See [HO 04 90 coverage](../../../forms/HO/MS/HO-04-90/2027-01.md#L63-L113).

If the evidence cannot establish duration or the physical evidence conflicts with the reported account, keep the description neutral and refer for additional investigation before a final coverage position.

## 3. Analyze source damage separately from resulting damage

Build the file and estimate in separate categories:

| Category | Handling question |
| --- | --- |
| **Source or failed component** | What part released, backed up, or failed? Is repair or replacement of that part covered by the applicable wording, or is it excluded as wear, deterioration, corrosion, or mechanical breakdown? |
| **Resulting direct physical damage** | What covered property was physically damaged by the covered water, and can the damage be tied to the established pathway and period? |
| **Mitigation** | What drying, extraction, stabilization, temporary protection, removal, or access work was reasonable and necessary to prevent further covered damage? |
| **Unrelated condition** | Which work addresses prior staining, rot, deterioration, faulty construction, maintenance, elective remodeling, redesign, betterment, or an unverified condition? |

For HO 04 27, breaking, cracking, burning, bulging, or freezing of a listed system or appliance can include the cost to repair the portion from which water escaped, but the endorsement does not cover wear, tear, deterioration, or mechanical breakdown. Resulting damage and the failed part therefore cannot be combined into one unsupported scope. See [HO 04 27 coverage](../../../forms/HO/MS/HO-04-27/2016-05.md#L49-L80).

For HO 04 90, coverage is for direct physical loss caused by water backup or sump discharge or overflow. The endorsement covers resulting damage from covered water, but does not cover repair or replacement of equipment solely because it failed, wore out, corroded, deteriorated, or became defective. See [HO 04 90 causation limits](../../../forms/HO/MS/HO-04-90/2027-01.md#L175-L237).

Do not infer that the entire system, appliance, roof, room, or property must be replaced because one part failed or because a contractor proposes a broad renovation. Inspect and price only the supported covered damage, necessary access, and reasonable mitigation.

## 4. Backup, sump, and outside-water classification

The HO-3 form excludes water backing up through sewers, drains, or sump systems unless a water-backup endorsement applies. It also excludes flood, surface water, water below the surface, and related waterborne material. See [HO-3 water exclusions](../../../forms/HO/MS/HO-3/2024-03.md#L587-L597).

When backup or sump discharge is alleged:

- Establish whether water actually backed up through a sewer or drain, or discharged or overflowed from a sump, sump pump, or related equipment. Water in a basement or the existence of a sump system is not enough.
- Inspect the equipment, power supply, discharge route, blockage, obstruction, and backflow-prevention device. Determine whether the evidence instead shows surface water, groundwater, roof or exterior drainage, or a plumbing fixture overflow.
- Under HO 04 90, water backup includes water backing up through a sewer or drain and may originate away from the residence premises. Sump discharge or overflow must originate from equipment on the residence premises. The endorsement covers resulting direct physical loss and qualifying waterborne material, and permits sudden or gradual qualifying events.
- Do not pay repair or replacement of a failed pump or system merely because it failed, or corrective work intended only to prevent a future loss, unless the applicable wording independently provides coverage.
- Apply the endorsement's limit and deductible only after determining that the loss qualifies. The 2027-01 HO 04 90 endorsement states a $10,000 maximum for covered water-backup or sump loss and a $1,000 water-backup deductible; do not substitute these figures for another edition or another attached endorsement. See [HO 04 90 limit and deductible](../../../forms/HO/MS/HO-04-90/2027-01.md#L254-L270) and [deductible](../../../forms/HO/MS/HO-04-90/2027-01.md#L391-L425).

HO 04 27 contains a different water-backup and sump-overflow limit of $2,500. Treat that as endorsement-specific and verify which endorsement and edition are attached before applying any limit. See [HO 04 27 limits](../../../forms/HO/MS/HO-04-27/2016-05.md#L88-L119).

## 5. Microbial, contamination, and health review

Inspect for fungi, wet or dry rot, bacteria, and other microbial conditions when water affects concealed, organic, or absorbent materials. Visible growth is not the only relevant indicator; moisture history, material condition, odor, water quality, and remediation findings also matter. The manual directs referral for sewage, suspected contamination, or unsafe occupancy and directs a separate microbial review when concealed or absorbent materials are affected. See [manual, Chapter 3](../../../manuals/claims/manual.md#L815-L845).

Separate:

- physical damage from the initial covered water event;
- microbial damage or treatment caused by a covered event; and
- preexisting rot, staining, deterioration, contamination, or microbial growth unrelated to the reported event.

The base HO-3 form excludes fungi, wet rot, dry rot, bacteria, mold, mildew, moisture, dampness, condensation, humidity, and repeated seepage, subject to any attached limited fungi endorsement. A microbial remediation limit does not itself create coverage. See [HO-3 microbial exclusions](../../../forms/HO/MS/HO-3/2024-03.md#L631-L637).

If HO 04 27 applies, it provides a $5,000 maximum for otherwise covered loss caused by fungi, wet or dry rot, or bacteria and includes covered property requiring testing, monitoring, removal, or treatment because of such damage. The limit does not cover otherwise excluded loss or unrelated services. See [HO 04 27 microbial limit](../../../forms/HO/MS/HO-04-27/2016-05.md#L108-L119). Do not authorize testing or remediation as covered merely because a vendor recommends it; connect the service to covered damage and the applicable endorsement.

## 6. Scope and valuation

Inspect and document the full migration path, affected assemblies, contents, ownership, pre-loss condition, moisture readings, drying completion, and repairability. For each line item, identify whether it is observed, reported, inferred, or supported by a specialist. Ask for a reasonable scope that describes the damaged property and work needed; challenge generalized renovation estimates and supplements that lack new evidence.

Evaluate whether materials can be dried, cleaned, restored, repaired, or must be removed and replaced. Do not replace sound materials solely because they are stained, because matching is preferred, or because a contractor's estimate uses a whole-room or whole-system solution. Exclude betterment, redesign, elective upgrades, ordinary maintenance, and preexisting damage unless an applicable provision independently covers the item.

Keep emergency extraction, drying, temporary protection, and necessary access separate from permanent reconstruction. Review mitigation invoices for the affected area, equipment use, duration, materials, and relation to the established water event. Reinspect or obtain drying verification before closing the property-damage portion when the evidence does not establish that concealed materials are acceptably dry.

Evaluate building damage and personal property separately. For contents, establish ownership or insurable interest, pre-loss condition, direct physical damage, and whether cleaning or restoration is reasonable before replacement. Preserve failed components and damaged property where they may establish cause or support recovery.

## 7. Payment, communication, and referral

Use this order for the payment recommendation:

1. Verify the policy, date, coverage form, attached endorsement, covered property, cause, and any applicable exclusion.
2. Determine the supported covered scope, including reasonable mitigation, while separating source damage, resulting damage, microbial work, and unrelated work.
3. Apply the applicable valuation method, deductible, limit, sublimit, depreciation or replacement-cost rule, and any other policy restriction. A limit or deductible does not create coverage.
4. Confirm that the amount is supported by inspection, estimates, invoices, photographs, moisture records, and ownership or condition evidence.
5. Check payees and interests, prior payments, recovery rights, and delegated authority before issuing funds.

The manual requires referral before committing to settlement or payment when the evaluated amount exceeds $25,000, and approval for any payment exceeding assigned authority. It also requires clear explanations for payment, partial payment, or denial and review of reservation or denial communications. See [manual authority and payment controls](../../../manuals/claims/manual.md#L139-L177). Handle an undisputed covered portion only when the file supports it and doing so does not compromise the unresolved issue.

Refer rather than guess when any of the following remains material:

- source, entry path, duration, backup classification, or policy-period timing is uncertain;
- evidence conflicts, the insured's account changes, or a contractor's scope exceeds observed damage;
- sewage, contamination, microbial growth, unsafe occupancy, structural instability, or specialized contents require qualified handling;
- coverage ambiguity, a reservation or denial, code-related work, occupancy condition, fraud indicator, or significant dispute requires supervisory, legal, engineering, or specialist review;
- a responsible third party, failed product, contractor, utility, or other recovery source may exist; preserve the component and recovery rights; or
- the amount exceeds delegated authority or the claim is catastrophic or affects multiple locations.

Before closure, the file should explain the established source and duration, the base-form and endorsement provisions applied, the distinction between source damage, resulting damage, mitigation, microbial work, and excluded conditions, the scope and payment calculation, communications issued, and any referral or recovery action. Reassess the position when new evidence materially changes cause, duration, or scope; do not let an earlier estimate or preliminary coverage statement control a later, better-supported analysis.

## Related guidance

- [Intake, investigation, and mitigation](../manual/intake-investigation-and-mitigation.md)
- [Fungi and bacteria](../../coverage/perils/fungi-and-bacteria.md)
- [Water backup](../../coverage/perils/water-backup.md)
- [Water damage](../../coverage/perils/water-damage.md)
