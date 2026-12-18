---
type: underwriting-guidance
title: Florida Homeowners Appetite
description: Internal Florida underwriting criteria for homeowners risks, including roof age and condition, wind and hail, water backup, occupancy, prior losses, referral, handling, and delegated authority. Use this page to distinguish routine binding from conditions requiring evidence or escalation.
tags: [Florida, homeowners, underwriting, roof, wind-hail, water-backup, authority]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-bd188977e852f2ea442dcec3
    resource: repo://bulletins/FL/oir-2019-11-roof-age.md
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Florida Homeowners Appetite

## Status and scope

This page summarizes **internal carrier underwriting criteria** for Florida homeowners risks. It is not a policy term, binder, endorsement, coverage grant, claim position, or regulatory bulletin. The Florida appetite guide itself says that it is internal guidance and does not alter the policy, while the manual describes its Florida rule as internal carrier guidance rather than part of a policy contract (`repo://guidelines/appetite/fl-homeowners.md#L7-L22`; `repo://manuals/underwriting/manual.md#L6215-L6223`).

The policy form controls coverage, exclusions, deductibles, and settlement. The internal criteria **constrain application** of those terms during selection, quoting, binding, and referral; they do not expand coverage or authorize a different contract. For policy-facing interpretation, use the [wind and hail deductible page](../../coverage/perils/wind-hail-deductibles.md), [roof settlement page](../../coverage/settlement/roof-settlement.md), and [Florida state overlay](../../state-overlays/florida.md).

## Decision path

Use current, property-specific evidence. A missing, conflicting, or material change in the information below is a hold or referral—not a reason to assume eligibility.

```mermaid
flowchart TD
    Start["Collect location, occupancy, condition, value, and loss information"] --> Eligibility{"All material information complete and consistent?"}
    Eligibility -->|"No"| Refer["Hold and refer with discrepancy documented"]
    Eligibility -->|"Yes"| Roof{"Roof age and condition within Florida appetite?"}
    Roof -->|"No or unclear"| Refer
    Roof -->|"Yes"| Occupancy{"Occupancy and use fit the product?"}
    Occupancy -->|"No or nonroutine"| Refer
    Occupancy -->|"Yes"| Water{"Water backup request and history acceptable?"}
    Water -->|"No or above internal limit"| Refer
    Water -->|"Yes"| Losses{"Prior losses resolved and within referral rules?"}
    Losses -->|"No or unclear"| Refer
    Losses -->|"Yes"| Authority{"Limit and action within delegated authority?"}
    Authority -->|"No"| Senior["Obtain authorized approval before action"]
    Authority -->|"Yes"| Bind["Bind only after required evidence and records are complete"]
    Senior --> Bind
```

*This flow shows the internal screening and escalation sequence; it does not determine policy coverage or claim payment.*

## Baseline eligibility and occupancy

- **Coverage A floor and ceiling.** The internal Florida floor is **$200,000**; do not bind below it. The internal appetite ceiling is **$900,000**; requests above it are outside this appetite and must be referred or declined under the applicable placement process. (`repo://guidelines/appetite/fl-homeowners.md#L107-L118`; `repo://manuals/underwriting/manual.md#L5869-L5891`)
- **Valuation.** Use a completed, supportable replacement-cost estimate. Refer unsupported assumptions, material data gaps, or a value inconsistent with the property. Coverage A authority is determined from the completed estimate, not an informal limit or split structure. (`repo://guidelines/appetite/fl-homeowners.md#L1390-L1401`; `repo://manuals/underwriting/manual.md#L5877-L5888`)
- **Owner and seasonal use.** Owner occupancy is eligible when the named insured resides at the location. A seasonal residence may be considered only with regular personal use and responsible care. However, the Florida state-exception rule requires referral for vacant, seasonal, unoccupied, or irregularly occupied characteristics so care and loss-prevention controls can be confirmed; seasonal use is therefore a referral condition, not automatic routine authority. (`repo://guidelines/appetite/fl-homeowners.md#L119-L143`; `repo://manuals/underwriting/manual.md#L5953-L5965`)
- **Nonroutine use.** Refer rental, short-term lodging, income-producing activity, undisclosed business use, or any occupancy classification inconsistent across records. Do not classify income-producing occupancy as owner occupancy. (`repo://guidelines/appetite/fl-homeowners.md#L327-L340`; `repo://manuals/underwriting/manual.md#L5963-L5981`)
- **Core property condition.** Do not bind with an active leak, unresolved water damage, unsafe system condition, active construction, substantial renovation, or incomplete repair that prevents a reliable condition assessment. Florida’s state rule requires referral for active construction, substantial renovation, and incomplete repairs. (`repo://guidelines/appetite/fl-homeowners.md#L238-L252`; `repo://manuals/underwriting/manual.md#L5859-L5867`)

## Roof age and condition

### Internal Florida thresholds

1. Obtain roof age from credible evidence such as installation records, contractor documentation, or an inspection report. An unsupported applicant estimate is not sufficient where records conflict or the age cannot be verified. (`repo://guidelines/appetite/fl-homeowners.md#L404-L425`)
2. Obtain a roof inspection **before binding at 15 years or greater**. The inspection must identify the roof condition and remaining serviceability; unclear or conflicting findings require referral. (`repo://guidelines/appetite/fl-homeowners.md#L416-L429`; `repo://manuals/underwriting/manual.md#L5843-L5851`)
3. The internal Florida appetite does not bind a roof **at 20 years or greater**. The Florida state-exception rule states the same decline threshold and says discretionary pricing cannot override it. (`repo://guidelines/appetite/fl-homeowners.md#L421-L429`; `repo://manuals/underwriting/manual.md#L5851-L5857`)
4. Regardless of age, refer visible deterioration, missing or damaged covering, active leakage, interior staining or moisture damage, temporary or incomplete patching, impaired drainage, damaged flashing or penetrations, unresolved storm repairs, or material discrepancies among records. Do not use cosmetic appearance or an aerial image alone to establish acceptable condition. (`repo://guidelines/appetite/fl-homeowners.md#L429-L495`; `repo://manuals/underwriting/manual.md#L5853-L5861`)
5. Record the age source, inspection findings, repair or replacement evidence, and the decision. A claimed replacement must be supported by evidence that distinguishes full replacement from repair. (`repo://guidelines/appetite/fl-homeowners.md#L449-L499`; `repo://manuals/underwriting/manual.md#L2261-L2275`)

### Regulatory and form constraint

The OIR roof-age bulletin is not this carrier’s appetite rule. It requires fair and consistent standards, permits consideration of credible installation and condition information, and says an insurer must not take adverse action **solely** because a roof reached an internal guideline age when reliable evidence shows serviceable condition (`repo://bulletins/FL/oir-2019-11-roof-age.md#L15-L35`). The bulletin also requires the actual cash value roof schedule at 15 years or greater and reliable age records (`repo://bulletins/FL/oir-2019-11-roof-age.md#L49-L69`).

The 2023-07 Florida form separately says that when roof age reaches 10 years the actual cash value roof schedule applies and that settlement uses the roof’s pre-loss condition (`repo://forms/HO/FL/HO-01-09/2023-07.md#L629-L641`). The internal rule therefore **constrains application**: verify the roof age and condition for eligibility, apply the form’s settlement treatment when the policy is issued, and escalate any situation in which an age-based action would conflict with the bulletin, filed standards, or reliable serviceability evidence. Underwriting notes cannot rewrite the settlement basis.

## Wind and hail

- Obtain a wind-mitigation inspection when Coverage A exceeds **$500,000**. Accept credits only when the report is complete, legible, property-specific, and supports each credited feature; refer conflicting construction details, mixed or unsupported opening protection, prior wind damage, or incomplete repairs. (`repo://guidelines/appetite/fl-homeowners.md#L634-L679`)
- Verify roof geometry, roof-to-wall connections, opening protection, and any changed features before relying on a mitigation credit. Do not carry a credit forward when current evidence no longer reflects the dwelling. (`repo://guidelines/appetite/fl-homeowners.md#L651-L679`)
- Keep the internal deductible election consistent across the application, quote, declarations information, and underwriting file. Refer a post-loss or known-storm change request and any request inconsistent with approved deductible handling. (`repo://guidelines/appetite/fl-homeowners.md#L660-L684`)
- The 2023-07 form applies the Windstorm and Hail Deductible to covered windstorm or hail loss, sets a **2% minimum** and **15% maximum**, and says the deductible applies only where coverage otherwise exists (`repo://forms/HO/FL/HO-01-09/2023-07.md#L61-L89`). The OIR hurricane-deductible bulletin separately requires clear disclosure, policy-consistent trigger language, and a stated hurricane deductible between **2% and 10%** (`repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L61-L85`). These are not interchangeable labels or internal authority limits. The internal rule **constrains application** by requiring the correct policy/endorsement term, disclosure, and escalation when the selected deductible or storm designation is unclear.
- Do not bind known unrepaired hail or wind damage without authorized approval and a documented basis. Preserve relevant inspection, weather, photograph, and repair evidence. (`repo://guidelines/appetite/fl-homeowners.md#L678-L704`)

## Water backup

Water backup is a bounded endorsement exposure, not broad water-damage coverage. The internal criteria require a clear source and a controllable, sudden backup or overflow exposure; surface water, flood, storm surge, tidal water, longstanding seepage, and maintenance deterioration must not be presented as water backup. (`repo://guidelines/appetite/fl-homeowners.md#L745-L770`; `repo://forms/HO/FL/HO-01-09/2023-07.md#L661-L679`)

Apply these controls:

- Confirm the source is an interior backup through a sewer, drain, or sump system and that the property is otherwise acceptable. Record the requested limit and the system described. (`repo://guidelines/appetite/fl-homeowners.md#L748-L784`)
- **Florida internal trigger:** refer any requested water-backup limit **above $10,000**. Also refer recurring sump discharge, repeated sewage or drain blockage, an inoperative backwater device, neglected or damaged drainage, unresolved sanitary-system concerns, or an unclear source. (`repo://guidelines/appetite/fl-homeowners.md#L762-L814`)
- Review prior backup cause, duration, source, cleanup, repair, and mitigation. An isolated event can be considered only after completed corrective work is supported; incomplete, temporary, cosmetic, or unsupported repairs require referral. (`repo://guidelines/appetite/fl-homeowners.md#L810-L870`)
- For water-backup loss history, obtain private sewer, septic, drainage-connection, check-valve, and sewer-lateral information when relevant. Refer unresolved defects, septic backup or discharge near the structure, or damaged, collapsed, obstructed, or root-intruded laterals. (`repo://manuals/underwriting/manual.md#L2731-L2779`)

The general Water Exposure rule in the manual separately says to refer requests above **$25,000** and not issue the requested limit without authorized approval (`repo://manuals/underwriting/manual.md#L2731-L2741`). That is a broader manual authority trigger; it does not supersede the Florida appetite’s lower $10,000 referral threshold. When a product, state overlay, or system presents a conflicting limit, hold the request and obtain underwriting authority rather than quoting the higher limit as available.

## Prior losses and referral

Review available loss information before binding, generally for the preceding **five years**. Refer when there are **two paid property claims**, an unresolved cause, incomplete repair or mitigation, repeated damage to the same feature or system, unclear roof or water loss facts, or loss information that cannot be obtained or reconciled. (`repo://guidelines/appetite/fl-homeowners.md#L985-L1038`)

A closed or unpaid claim is not automatically immaterial. Obtain the cause, damaged property, repair scope, final disposition, supporting records, and applicant explanation; consider whether the underlying hazard remains. Refer cosmetic, temporary, incomplete, unrelated, suspected fraudulent, or otherwise unsupported repairs. Do not alter or omit loss information to avoid referral. (`repo://guidelines/appetite/fl-homeowners.md#L989-L1111`)

Submit a referral with the loss description, cause, repair status, evidence, and relevant explanation. Do not tell the applicant that referral guarantees approval or declination, and do not bind until underwriting communicates approval to proceed. (`repo://guidelines/appetite/fl-homeowners.md#L1111-L1178`)

## Handling limits and file controls

The handling rules below are operational limits, not coverage promises:

- Open the file on notice, preserve the report source, and confirm the insured, location, cause, and contact information before directing further handling. (`repo://guidelines/appetite/fl-homeowners.md#L1179-L1203`)
- Explain the duty to protect property from further damage, request photographs and invoices, arrange inspection when covered direct physical loss is possible, and preserve damaged evidence when practical. (`repo://guidelines/appetite/fl-homeowners.md#L1191-L1228`)
- Begin reasonable mitigation within **7 days after discovery**; distinguish emergency stabilization from permanent repair. Reasonable emergency services may be authorized only within claim-handling authority. (`repo://guidelines/appetite/fl-homeowners.md#L1199-L1237`)
- Do not promise coverage, payment, or repair scope before the required investigation. Identify competing causes, separate covered damage from excluded or pre-existing conditions, and escalate unusual coverage, valuation, fraud, or litigation concerns. (`repo://guidelines/appetite/fl-homeowners.md#L1214-L1251`; `repo://guidelines/appetite/fl-homeowners.md#L1347-L1355`)
- Retain the chronology, requests, inspections, evidence, communications, decisions, and payment support. For water backup, preserve source evidence before disposal or permanent repair when feasible; coverage remains controlled by the form and endorsement. (`repo://guidelines/appetite/fl-homeowners.md#L1230-L1265`; `repo://guidelines/appetite/fl-homeowners.md#L1337-L1355`)

## Delegated authority

- A line underwriter may bind Coverage A at or below **$600,000** only when all underwriting requirements are met. A senior underwriter may bind through **$900,000**. Above senior authority, obtain approval before quoting, binding, or changing coverage. (`repo://guidelines/appetite/fl-homeowners.md#L1358-L1378`; `repo://manuals/underwriting/manual.md#L5877-L5891`)
- Use the completed replacement-cost estimate to test authority. Do not split a risk, manipulate valuation, restructure coverage, or omit information to avoid referral. (`repo://guidelines/appetite/fl-homeowners.md#L1382-L1407`)
- Refer unresolved discrepancies, unavailable or unsupported inspection evidence, material prior-loss information, open claims, unrepaired damage, deferred maintenance, nonroutine occupancy/use, and requested exceptions. An exception requires approval from an authorized referral source; record the approving underwriter, basis, conditions, and communications. (`repo://guidelines/appetite/fl-homeowners.md#L1389-L1433`; `repo://manuals/underwriting/manual.md#L6177-L6191`)
- Approval must exist before binding; anticipated approval, silence, or another underwriter’s undocumented authority is not approval. Re-refer when material facts change or approval conditions cannot be met. Apply the authority requirement to new business, changes, reinstatements, and other actions that create or increase exposure. (`repo://guidelines/appetite/fl-homeowners.md#L1441-L1522`)

For the detailed manual controls, see the [property and water risk manual](../manual/property-and-water-risk.md) and [state exceptions manual](../manual/state-exceptions.md). If a source, policy form, bulletin, or state overlay appears inconsistent with this internal summary, stop the action and escalate; do not resolve the conflict by treating internal appetite language as contract language.
