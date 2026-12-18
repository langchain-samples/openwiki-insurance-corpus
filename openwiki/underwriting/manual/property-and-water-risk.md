---
type: underwriting-guidance
title: Property Condition, Roof, and Water Risk
description: Underwriting guidance for evaluating construction, protection class, roof age and condition, water sources, plumbing, drainage, and property-condition controls. It identifies when evidence supports acceptance, when binding must be held or referred, and which controls constrain carrier appetite without changing policy coverage.
tags: [underwriting, property-condition, construction, roof-risk, water-risk, plumbing]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-1a7fd187295c6f9ef57d73cb
    resource: repo://guidelines/appetite/ca-homeowners.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Property Condition, Roof, and Water Risk

## Purpose and authority boundary

This page consolidates the manual controls for three connected risk groups:

- **Construction and protection**: construction classification, fire protection information, access, foundations, below-grade construction, alterations, and site conditions.
- **Roof**: age, material, installation, drainage, visible condition, repairs, and inspection evidence.
- **Water and plumbing**: water sources, prior losses, grading and drainage, plumbing components, appliances, backup exposure, mitigation, and vacancy controls.

These are **internal underwriting constraints**. They constrain acceptance, attachment, rating support, or binding authority; they do not grant, remove, or interpret contractual coverage, and they do not replace applicable state regulation. The manual requires a referral, binding hold, correction, or decline where stated. Policy terms remain controlling for a loss. For example, the 2027-01 HO-04-90 form defines Water Backup and Sump Discharge or Overflow and grants only the direct physical loss described by that endorsement ([HO-04-90 W.1–W.9](../../../forms/HO/MS/HO-04-90/2027-01.md#L64-L105)); it separately excludes or limits several other water sources and defective equipment conditions ([W.15–W.22](../../../forms/HO/MS/HO-04-90/2027-01.md#L113-L164), [W.29–W.31](../../../forms/HO/MS/HO-04-90/2027-01.md#L175-L204)).

Use the [inspection and records guidance](inspection-and-records.md) for broader evidence-handling requirements. For state-specific instructions, use the applicable [Florida appetite guide](../guidelines/florida-appetite.md) or other approved state guide rather than treating the national manual thresholds as universal.

## Decision path

The underwriting sequence is evidence first, then condition and exposure analysis, then authority action. A referral or hold is not a coverage determination.

```mermaid
flowchart TD
    A["Collect construction, protection, roof, water, plumbing, and site evidence"] --> B{"Is material information complete and consistent?"}
    B -->|"No"| C["Request evidence and refer unresolved discrepancies"]
    B -->|"Yes"| D["Evaluate Rule 200 construction and protection"]
    D --> E["Evaluate Rule 210 roof age, material, condition, and drainage"]
    E --> F["Evaluate Rule 220 water sources, plumbing, and site drainage"]
    F --> G{"Is an active defect, unresolved exposure, or threshold triggered?"}
    G -->|"Yes"| H["Hold binding or require correction and referral"]
    G -->|"Roof age at or above 25 years"| I["Decline under manual appetite limit"]
    G -->|"No"| J["Document evidence and authority basis"]
    H --> K{"Is authorized exception or corrective evidence available?"}
    K -->|"No"| L["Do not bind"]
    K -->|"Yes"| J
```

*This flow shows the manual’s evidence, referral, hold, correction, and decline path; it is not a policy-coverage flow.*

## Rule 200 — Construction and protection

### Establish the dwelling and its protection profile

Do not assign an underwriting position when construction information is incomplete. Classify the dwelling by predominant exterior wall construction, using inspection material over listing language when they conflict. Record the source and any discrepancy ([Rules 200.A–200.B](../../../manuals/underwriting/manual.md#L1965-L1978)).

Construction is material to fire, wind, water, liability, repair, and catastrophe behavior. Refer combustible exterior walls near heavy vegetation, atypical wall construction, unsupported or nonstandard construction, and alterations or conversions that are incomplete or unsuitable for occupancy ([Rules 200.C, 200.O, 200.P, 200.R](../../../manuals/underwriting/manual.md#L1980-L1987), [L2040-L2061](../../../manuals/underwriting/manual.md#L2040-L2061)). Active reconstruction, unfinished renovation, or exposed structural components are not ordinary maintenance and require referral ([Rule 200.N](../../../manuals/underwriting/manual.md#L2031-L2039)).

Evaluate foundation type, settlement, raised-foundation supports, basements, and below-grade areas. Refer visible structural movement, decay, inadequate enclosure, recurring water entry, or unresolved moisture ([Rules 200.K–200.M](../../../manuals/underwriting/manual.md#L2011-L2029)). Review masonry veneer, stucco, and similar finishes for cracking, separation, or moisture damage because a failed exterior finish can permit concealed water intrusion ([Rule 200.Q](../../../manuals/underwriting/manual.md#L2053-L2059)).

### Validate protection and access

Verify protection class from reliable location and protection information. Refer an unsupported protection class, limited or obstructed fire-department access, uncertain emergency routes, or uncertain fire-department capability. Evaluate hydrant availability and dependable water supply where relevant ([Rules 200.AA–200.AD](../../../manuals/underwriting/manual.md#L2081-L2121)). Do not infer protection quality from a department name alone, and document the evidence supporting the final classification.

For material wind exposure, review roof shape, attachment, and opening protection. A wind mitigation inspection is required before final underwriting action when Coverage A exceeds **$750,000** ([Rules 200.F–200.I](../../../manuals/underwriting/manual.md#L1979-L2009)). Do not apply a hurricane mitigation discount from an applicant statement alone; the file must support the qualifying construction features ([Rule 200.H](../../../manuals/underwriting/manual.md#L1991-L1997)).

### Treat drainage and property condition as structural risk signals

Refer retaining walls, steep slopes, erosion, or drainage conditions that may affect structural stability ([Rule 200.AL](../../../manuals/underwriting/manual.md#L2187-L2191)). Evaluate ponding, poor grading, blocked gutters, and discharge toward the foundation; refer conditions suggesting recurring water accumulation ([Rule 200.AM](../../../manuals/underwriting/manual.md#L2193-L2197)). These are property-condition controls, not a finding that any later water loss is covered.

Refer plumbing leaks, corroded piping, prior water loss, or visible moisture damage until the file establishes whether the condition is active or corrected ([Rule 200.X](../../../manuals/underwriting/manual.md#L2099-L2107)). Refer long-term vacancy, neglect, or deferred maintenance when broader roof, plumbing, electrical, or structural defects may be concealed ([Rule 200.Z](../../../manuals/underwriting/manual.md#L2073-L2079)).

## Rule 210 — Roof age, condition, and material

### Age and binding thresholds

The national manual uses two distinct roof-age constraints:

1. At **15 years or older**, obtain roof inspection findings before binding and hold binding authority until the findings support acceptable condition ([Rule 210.A](../../../manuals/underwriting/manual.md#L2213-L2218)).
2. At **25 years or older**, decline the risk. This is an appetite limit and may not be overridden through discretionary authority ([Rule 210.B](../../../manuals/underwriting/manual.md#L2219-L2224)).

Verify age from reliable evidence. Refer uncertain age, require clear evidence of claimed replacement, and do not treat cosmetic appearance as proof of full replacement. Repairs, overlays, and partial work remain existing roof age unless the evidence establishes a full replacement ([Rules 210.C–210.D](../../../manuals/underwriting/manual.md#L2225-L2240), [Rules 210.AM–210.AO](../../../manuals/underwriting/manual.md#L2439-L2457)).

State appetite guides may be stricter or use different triggers. For example, the California guide requires an acceptable inspection at **20 years or greater** and declines an actively leaking roof unless documented repairs are complete before binding ([California H.2.1–H.2.4](../../../guidelines/appetite/ca-homeowners.md#L306-L325)); the Florida guide requires inspection at **15 years or greater** and does not bind at **20 years or greater** ([Florida H.2.3–H.2.4](../../../guidelines/appetite/fl-homeowners.md#L414-L425)). These are carrier appetite rules, not contractual settlement terms or state-law conclusions. Apply the approved rule for the risk’s state and product.

### Condition, material, and water-shedding controls

Refer visible deterioration, missing, lifted, curled, cracked, or damaged covering, active leakage, temporary or incomplete repairs, and weather-related damage until current condition is established ([Rules 210.E–210.I](../../../manuals/underwriting/manual.md#L2241-L2271)). Review roof drainage and refer standing water, blocked drainage paths, drainage damage, damaged flashing, damaged penetrations, vents, or seals ([Rules 210.K–210.M](../../../manuals/underwriting/manual.md#L2273-L2291)). Refer sagging, uneven planes, soft or deteriorated decking, mold, rot, or moisture damage associated with the roof ([Rules 210.N–210.P](../../../manuals/underwriting/manual.md#L2293-L2311)).

Identify the roof material and evaluate each material area. Refer unknown, mixed, or conflicting materials, and apply material-specific review to wood, slate, tile, metal, or other elevated-maintenance materials ([Rules 210.S–210.Z](../../../manuals/underwriting/manual.md#L2331-L2371)). Mixed materials, overlays, and inconsistent installation patterns can prevent reliable age and condition treatment.

Review roof-mounted equipment, solar equipment, skylights, chimneys, valleys, edges, eaves, low-slope areas, flat roofs, and complex drainage paths. Refer unverified penetrations, damaged interfaces, exposed substrate, loose or failed fasteners, obscured areas, and any condition that cannot be determined from available evidence ([Rules 210.AF–210.BD](../../../manuals/underwriting/manual.md#L2401-L2547)). Do not infer acceptable condition from absence of a reported defect; where condition cannot be determined, do not bind until adequate evidence or authorized direction is obtained ([Rules 210.BE–210.BG](../../../manuals/underwriting/manual.md#L2549-L2581)).

Interior staining, ceiling or wall marks, and attic moisture near roof lines are roof-condition evidence even when the exterior appears serviceable. Resolve conflicts between interior and exterior observations before acceptance ([Rules 210.AK–210.AL](../../../manuals/underwriting/manual.md#L2395-L2437)).

### Repairs, exceptions, and records

A roof estimate is not proof that replacement is complete. Require evidence identifying the work performed and verify completed corrective action before binding when the defect is material ([Rules 210.AM–210.AN, 210.BK](../../../manuals/underwriting/manual.md#L2439-L2457), [L2575-L2585](../../../manuals/underwriting/manual.md#L2575-L2585)). Refer exceptions involving roof age, condition, or material; do not grant an exception without documented underwriting rationale ([Rule 210.BJ](../../../manuals/underwriting/manual.md#L2567-L2573)). Record roof age source, material, condition, inspection findings, referrals, corrections, acceptance, and declination ([Rule 210.BM](../../../manuals/underwriting/manual.md#L2591-L2597)).

Do not turn roof settlement treatment into an eligibility rule. A state guide expressly distinguishes underwriting from coverage and settlement handling, and the manual says minimum roof payment treatment does not cure unacceptable condition ([Florida H.2.24–H.2.28](../../../guidelines/appetite/fl-homeowners.md#L461-L491), [Rules 210.BI–210.BJ](../../../manuals/underwriting/manual.md#L2561-L2573)). For contractual settlement questions, use the [roof settlement page](../../coverage/settlement/roof-settlement.md).

## Rule 220 — Water exposure and plumbing

### Identify the source before deciding

Identify every material source of water entering or leaving the location. Refer unresolved water entry, unexplained prior water damage, active leakage, moisture staining, mold evidence, or wet building materials; do not bind while the condition remains unresolved ([Rules 220.A–220.C](../../../manuals/underwriting/manual.md#L2607-L2621)). Obtain cause, location, affected areas, repairs, and supporting information for prior losses; refer a pattern that is not fully explained ([Rule 220.B](../../../manuals/underwriting/manual.md#L2611-L2615)).

Distinguish site drainage, plumbing discharge, appliance discharge, sewer or drain backup, sump discharge, seepage, groundwater, and surface water. A water endorsement’s definitions and exclusions control coverage, not this appetite rule. The HO-04-90 form, for example, covers direct physical loss caused by defined Water Backup or Sump Discharge or Overflow ([W.1–W.10](../../../forms/HO/MS/HO-04-90/2027-01.md#L64-L105)) but excludes flood, unbacked-up surface water, below-ground seepage, ordinary fixture or appliance overflow, and certain roof or exterior drainage discharges ([W.15–W.20](../../../forms/HO/MS/HO-04-90/2027-01.md#L113-L151)). Do not promise coverage based on an underwriting referral or on the presence of water alone.

### Site, foundation, and drainage controls

Verify whether the dwelling has a basement, crawlspace, slab, or other below-grade area. Refer a below-grade area with water-entry history, ongoing crawlspace moisture, or accumulation ([Rule 220.D](../../../manuals/underwriting/manual.md#L2623-L2627), [Rule 220.AE](../../../manuals/underwriting/manual.md#L2783-L2789)). Evaluate sump discharge and require reliable discharge arrangements that do not return water toward the dwelling ([Rule 220.E](../../../manuals/underwriting/manual.md#L2629-L2633)).

Evaluate grading and drainage when water exposure is reported or visible. Refer surface water draining toward the dwelling, roof runoff discharged near the foundation, recurring window-well or below-grade entry, and unresolved openings, covers, seals, or related conditions ([Rules 220.F–220.G](../../../manuals/underwriting/manual.md#L2635-L2645), [Rules 220.AG–220.AH](../../../manuals/underwriting/manual.md#L2799-L2807)). Review prior mitigation such as drainage work, foundation waterproofing, sump equipment, or plumbing replacement; refer temporary or undocumented work ([Rule 220.AY](../../../manuals/underwriting/manual.md#L2901-L2909)).

### Plumbing, appliances, and controls

When repairs or prior losses are reported, obtain plumbing-material information and refer deteriorated, recalled, or incompatible components. Refer visible corrosion or deterioration at connections and do not accept unsupported assurances that it was corrected ([Rules 220.H–220.I](../../../manuals/underwriting/manual.md#L2647-L2657)). Review water heaters for leakage, corrosion, unsafe installation, location above finished living space, containment, and drainage ([Rules 220.J–220.K](../../../manuals/underwriting/manual.md#L2659-L2669)).

Review water-using appliances after reported leakage. Refer repeated appliance leakage, unresolved supply-line concerns, and flexible lines showing wear, bulging, corrosion, or leakage ([Rules 220.L–220.M](../../../manuals/underwriting/manual.md#L2671-L2681)). Evaluate shutoff accessibility after prior leakage or for vacant exposures; refer when water cannot be shut off promptly ([Rule 220.N](../../../manuals/underwriting/manual.md#L2683-L2687)).

For freeze, seasonal, vacant, or intermittently occupied risks, obtain the cause of prior freeze or burst-pipe loss and confirm reliable temperature control and water-management practices. Refer inadequate controls or uncertain management ([Rules 220.O–220.P](../../../manuals/underwriting/manual.md#L2689-L2701)). Refer unidentified or unqualified repairs, ongoing plumbing renovation, incomplete restoration, concealed leakage, vulnerable plumbing placement with loss history, pressure-related leakage, repeated fixture overflow, and unauthorized or improvised plumbing ([Rules 220.Q–220.R](../../../manuals/underwriting/manual.md#L2703-L2711), [Rules 220.AN–220.AP](../../../manuals/underwriting/manual.md#L2837-L2855), [Rules 220.AQ–220.AR](../../../manuals/underwriting/manual.md#L2857-L2867), [Rule 220.BB](../../../manuals/underwriting/manual.md#L2919-L2927)).

Leak detection can reduce the duration of some losses but is not a substitute for correcting defective plumbing, drainage, or maintenance conditions ([Rule 220.AK](../../../manuals/underwriting/manual.md#L2821-L2827)). For unoccupied dwellings, active water service without leak detection requires evaluation of protective water-management measures ([Rule 220.AJ](../../../manuals/underwriting/manual.md#L2813-L2821)); vacant structures also require review of drained plumbing, secured service, and protection from water entry ([Rule 220.BC](../../../manuals/underwriting/manual.md#L2929-L2935)).

### Backup, limits, and authority

Refer reported sewer backup, drain backup, or sump overflow for source and mitigation details ([Rule 220.U](../../../manuals/underwriting/manual.md#L2721-L2729)). Apply the available water-backup and sump-overflow sublimit and approved deductible only when the risk is otherwise eligible. A request for water-backup limits above **$25,000** requires referral and authorized approval; do not issue the requested limit without that approval ([Rules 220.V–220.X](../../../manuals/underwriting/manual.md#L2731-L2753)). Evaluate required check valves and private sewer, septic, lateral, and drainage systems; refer absent, damaged, obstructed, unresolved, or repeatedly overflowing systems ([Rules 220.Y–220.AD](../../../manuals/underwriting/manual.md#L2745-L2781)).

The $25,000 figure is an internal authority limit, not a statement of the policy’s available coverage. The endorsement’s limit, deductible, conditions, exclusions, and direct-cause requirements control the contract. For coverage-dependent water-source analysis, see [water backup](../../coverage/perils/water-backup.md) and [water damage](../../coverage/perils/water-damage.md).

### Water-loss repairs and evidence

Do not accept cosmetic repair alone as proof that a water source or concealed damage was corrected. Refer damaged drywall, insulation, flooring, cabinetry, or structural materials when remediation status is unclear, and refer partial repairs or repairs that did not address the source ([Rules 220.AZ and 220.BG](../../../manuals/underwriting/manual.md#L2909-L2917), [L2945-L2953](../../../manuals/underwriting/manual.md#L2945-L2953)). Review invoices, inspection reports, photographs, and repair records; refer conflicting, incomplete, or unreliable evidence ([Rule 220.AM](../../../manuals/underwriting/manual.md#L2831-L2837)). Resolve discrepancies among inspection, appraisal, claim, and applicant information before acceptance ([Rule 220.BA](../../../manuals/underwriting/manual.md#L2909-L2917)).

## Inspection freshness and file controls

The manual treats an inspection report as current for **12 months after receipt**. Refer when it cannot support the underwriting decision, review material findings rather than disregarding them, resolve material concerns before final action, and preserve the original inspection information in the account record ([Rules 100.AJ–100.AM](../../../manuals/underwriting/manual.md#L225-L249)). When information does not establish condition, occupancy, or use, require an inspection; refer conflicts between inspection findings and application information ([Rule 150.AX](../../../manuals/underwriting/manual.md#L1915-L1919)).

For each material decision, retain the evidence used and record:

- the construction, protection class, roof age source, roof material, roof condition, and inspection date;
- water sources, prior loss cause and location, plumbing material and condition, drainage, sump or backup controls, and repair status;
- each referral, binding hold, corrective requirement, exception approval, authority limit, acceptance, or decline; and
- unresolved discrepancies and the information requested to resolve them.

This record is the basis for the carrier’s acceptance decision. It is not a policy interpretation. Claim handlers must still determine the actual source, path, direct cause, and applicable coverage terms when a loss is reported; the [water-loss handling guidance](../../../guidelines/claims/water-loss-handling.md) directs that source and causation be established from the developed facts rather than from the label “backup” alone.

## Related guidance

- [Inspection and records](inspection-and-records.md) — evidence freshness and underwriting-file controls.
- [Florida appetite](../guidelines/florida-appetite.md) — state-specific roof and property appetite overlay.
- [Water backup](../../coverage/perils/water-backup.md) — contractual water-backup coverage.
- [Water damage](../../coverage/perils/water-damage.md) — contractual water-damage treatment.
- [Roof settlement](../../coverage/settlement/roof-settlement.md) — contractual roof settlement treatment.
