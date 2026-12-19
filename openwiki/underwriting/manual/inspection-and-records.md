---
type: underwriting-guidance
title: Inspections and Underwriting Records
description: Operational guidance for ordering, reviewing, resolving, and retaining property inspections and underwriting evidence. Defines the Rule 600 inspection triggers and Rule 610 documentation fields, timing, authority, and closure controls while keeping internal underwriting records distinct from policy duties.
tags: [underwriting, inspections, records, evidence, audit]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Inspections and Underwriting Records

## Scope and governing distinction

This page is an operational underwriting guide. It explains how to obtain and preserve evidence used to select, refer, condition, or decline a risk; it is not policy wording and does not create, expand, restrict, or waive coverage. The [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md) is internal carrier direction: coverage remains controlled by the carrier-issued policy terms, while this page controls the quality and traceability of the underwriting decision.

The file must show what was known, when it was known, who supplied it, what was verified, and how the decision followed. Do not treat an applicant statement, an inspection recommendation, an internal requirement, or an approval as a policy duty. Policyholder duties belong to the applicable policy and are handled separately from underwriting evidence requirements. The [Binding Authority and Exceptions](../../../guidelines/authority/binding-authority.md) and [Underwriting Referral and Authority Matrix](../../../guidelines/authority/referral-matrix.md) provide the related authority and escalation controls.

## Rule 600 inspection workflow

Rule 600 requires an inspection when available information cannot reliably establish the risk, and it prevents binding on an unresolved inspection issue unless an authorized exception is recorded. The inspection is evidence for underwriting—not repair advice—and technical questions must be referred to qualified review.

```mermaid
flowchart TD
    A["Receive application and available evidence"] --> B["Check Rule 600 trigger and evidence quality"]
    B --> C{"Inspection required or evidence unreliable?"}
    C -->|"No"| D["Document facts and proceed within authority"]
    C -->|"Yes"| E["Order inspection or obtain reliable evidence"]
    E --> F["Record request, source, dates, findings, and limitations"]
    F --> G{"Material finding or discrepancy remains?"}
    G -->|"Yes"| H["Resolve, impose objective corrective requirement, or refer"]
    G -->|"No"| I["Accept, condition, or otherwise decide within authority"]
    H --> J{"Resolved, referred, or authorized exception recorded?"}
    J -->|"No"| K["Hold binding or continuing action"]
    J -->|"Yes"| I
    I --> L["Close inspection status and retain complete file"]
```

*This flow shows the Rule 600 evidence, resolution, authority, and closure sequence.*

### Exact Rule 600 triggers

Order or require inspection evidence for each applicable trigger below. The trigger is not cleared by an unsupported statement; obtain usable evidence and record the resulting decision.

- **Information quality and discrepancies:** underwriting information is incomplete, inconsistent, or unreliable (**600.A**); application descriptions conflict with the apparent structure (**600.X**); apparent additions, converted areas, detached structures, or unreported improvements have unclear use, construction, or condition (**600.Y**); aerial imagery, third-party data, or underwriting reports conflict with applicant information (**600.AM**); or inspection photographs are unclear, outdated, incomplete, or inconsistent with reported conditions (**600.AO**).
- **Roof and exterior envelope:** roof age reaches 15 years and a roof survey is required before binding (**600.B**); siding, trim, soffit, fascia, or exterior finishes show material damage (**600.F**); roofing accessories, gutters, downspouts, or flashing appear damaged or poorly maintained (**600.AF**); or damaged windows, doors, shutters, screens, or exterior openings may affect security, weather resistance, or maintenance (**600.AE**).
- **Condition, occupancy, and access:** exterior condition suggests deferred maintenance (**600.C**); the dwelling appears vacant, unoccupied, or inadequately secured (**600.D**); the dwelling is seasonal, intermittently occupied, or not regularly monitored (**600.Z**); access is limited, obstructed, or unsafe (**600.AL**); or a prior inspection has unresolved recommendations (**600.AN**).
- **Structural and site conditions:** visible structural movement, foundation distress, or material cracking (**600.E**); retaining walls, steep slopes, unstable soil, or visible ground movement (**600.M**); visible drainage concerns, ponding, erosion, or water flow toward the structure (**600.L**); or trees, limbs, or vegetation appear likely to damage an insured structure, including substantial overhang, decay, or visible instability (**600.N**).
- **Water and moisture:** signs of water intrusion, staining, rot, mold, or moisture damage where source, extent, or remediation is not established (**600.G**); plumbing leaks, damaged piping, corroded fixtures, or water-supply concerns (**600.K**); recurring property conditions indicated by claim information (**600.AB**); or prior damage appears unrepaired, improperly repaired, or inconsistent with reported loss history (**600.AA**).
- **Fire, electrical, and fuel hazards:** electrical equipment appears obsolete, damaged, altered, or improperly installed (**600.H**); heating equipment appears damaged, improperly vented, or inadequately maintained (**600.I**); solid-fuel heating equipment is present or reported (**600.J**); visible fire damage, smoke staining, charring, or heat effects is present (**600.AC**); fuel storage, tanks, cylinders, or related equipment is present or apparent (**600.AH**); utility service lines, meters, poles, or connections appear damaged or improvised (**600.AJ**); or code-enforcement activity, posted notices, or government warnings are apparent (**600.AK**).
- **Housekeeping, structures, and liability hazards:** debris, stored materials, abandoned property, or poor housekeeping may increase fire or liability exposure (**600.O**); exterior stairs, handrails, walkways, decks, or porches appear damaged or unsafe (**600.P**); decks, balconies, elevated platforms, or attached structures show deterioration or questionable support (**600.Q**); swimming pools, spas, ponds, or similar water features are present (**600.R**); trampolines, playground equipment, recreational structures, or other apparent attractive hazards are present (**600.S**); fencing, gates, or access barriers appear damaged, incomplete, or ineffective (**600.T**); or animals present an apparent liability concern or animal information is incomplete (**600.U**).
- **Use, work, and equipment:** business activity, commercial storage, or unusual traffic is apparent (**600.V**); construction, renovation, demolition, or incomplete repairs are present (**600.W**); detached garages, sheds, workshops, or similar structures appear deteriorated or unusually used (**600.AG**); generators, solar equipment, wind equipment, or other exterior utility installations are present (**600.AI**); or another material condition requires inspection because it cannot be reliably evaluated from the available file.

The last category is not a new discretionary trigger: it restates the controlling general rule in **600.A**. Do not manufacture a technical repair standard from an inspection. Under **600.AW**, use the inspection as underwriting evidence and refer specialized technical questions for qualified evaluation.

### Inspection evidence and decision timing

Use a reliable source with sufficient authority and relevant expertise; do not rely on altered, incomplete, or unverifiable material (**600.AP**). Record the request and the information requiring verification. At minimum, preserve the inspection report and relevant photographs, source and verification information, scope or access limitations, receipt or completion timing, findings, recommendations, communications, and any corrective-action evidence.

Review findings promptly (**600.AQ**). Resolve every material finding before final underwriting action, refer it when it exceeds authority, or record an authorized exception. A material requirement must be objective: state the condition, required outcome, due status, and verification method (**600.AR**). Confirm completion through reliable evidence rather than an unsupported verbal statement (**600.AS**).

Do not bind while an unresolved inspection issue remains. Rule 600 permits closure only after all material findings are resolved, referred, or accepted within authority; the file must state the final inspection status, outstanding conditions, authority applied, and final underwriting action (**600.AX**). If inspection access, requested evidence, or material information is withheld, document the request and attempts to obtain it and apply any decline or cancellation consideration only as permitted by applicable underwriting procedures (**600.AU**).

## Rule 610 documentation standard

Rule 610 makes the case record an evidence trail, not a narrative substitute for source material. Record facts when received and identify their source (**610.A**); use approved terminology (**610.B**); capture receipt and verification dates when timing matters (**610.C**); and identify the person or source providing material information (**610.D**). Preserve the related record material rather than rewriting it.

For every material inspection or underwriting issue, the record should connect:

1. **Trigger and evidence:** the condition that required review, the source, the request or contact, the inspection scope, and any limitation.
2. **Timing:** receipt date, inspection completion date when available, verification date, review date, and any material gap or delay.
3. **Finding and conflict:** neutral description of what was observed or reported, photographs or other visual evidence, discrepancies among sources, and the basis used to resolve them.
4. **Decision and authority:** acceptable, declined, referred, restricted, held, or conditioned status; underwriting effect; authority used; referral reason and direction; and any exception approval.
5. **Follow-up and closure:** condition owner, due status, correction evidence, reviewer determination, remaining limitations, and final disposition.

Rule 610 specifically requires material discrepancies to be recorded and resolved before action when they affect eligibility, classification, or terms (**610.E**); the decision and basis to be stated in clear operational language (**610.F**); referral triggers and resulting direction to be recorded (**610.G**); and every material condition, eligibility finding, occupancy fact, maintenance concern, hazard, assumption, exception, adverse fact, and material communication to be captured when relevant (**610.H–V**).

Do not turn a recommendation into a requirement silently. Record recommendations separately from required action (**610.AH**). Distinguish observed, reported, and inferred conditions (**610.AE**), and do not present unverified information as established fact (**610.Y**, **610.AN**). Record actions promptly and explain material delays (**610.AV**). Do not alter received inspection information; clarify it in a separate record with its source.

### Inspection currency and timing caveat

The manual contains two inspection-age instructions that must be applied as written and reconciled before reliance:

- **100.AJ** says to treat an inspection report as current for **12 months after receipt** and to refer when it cannot support the underwriting decision.
- **610.AA** says to treat an inspection report as valid for **“18 from its completion”** and requires the completion date and underwriting action to be recorded. The rule text does not state a unit for “18,” so do not silently convert it into months or another period. Escalate the conflict or ambiguity through authorized underwriting direction and record the direction used.

These timing controls are distinct from the Rule 600 trigger requiring a current inspection for a particular risk. The **15-year roof survey** under **600.B** and the **wind mitigation inspection before final underwriting action when Coverage A exceeds $750,000** under **200.F** are event/threshold triggers, not generic report-expiration rules. The separate roof rule also requires inspection findings before binding at or above 15 years and declines at or above 25 years (**210.A–B**).

## Retention, access, and auditability

Retain inspection requests, reports, photographs, source material, correspondence, review notes, corrections, repair or completion evidence, referral and approval records, and the final disposition in the underwriting file. Rule 600 requires the retained inspection material, source, review status, and access limitation to be documented (**600.AV**); Rule 610 requires related record material to be preserved and material corrections to retain their history (**610.A**, **610.AS**).

Protect the file: inspection material may contain sensitive property and occupancy information, so restrict access to legitimate underwriting purposes (**600.AV**). Preserve the final rationale, including unusual characteristics and authority, so another reviewer can understand the decision without unsupported assumptions (**610.AW**, **610.AG**). A referral does not transfer responsibility for file accuracy: retain the material facts, requested action, reason, response, and approval basis.

## Internal underwriting control versus policy duty

An inspection request, a corrective requirement, a report-validity period, a binding hold, or a record-retention instruction is an internal underwriting control. It does not itself tell an insured what the policy requires after a loss, create a condition of coverage, or determine claim payment. The [Attaching Endorsements Correctly](../../../training/attaching-endorsements.md) training material reinforces the boundary: underwriting notes document the decision, while the endorsement changes the contract; preserve the issued wording and keep the policy package complete.

For claims or policyholder communications, use the applicable policy language and the separate [Intake, Investigation, and Mitigation](../../claims/manual/intake-investigation-and-mitigation.md) guidance. For underwriting escalation, use [Referral Authority](../guidelines/referral-authority.md) and [Authority Referrals and Clearance](authority-referrals-and-clearance.md); do not treat silence, informal discussion, or an incomplete response as approval.

## Minimum pre-close checklist

- Identify the Rule 600 trigger or document why no inspection trigger applies.
- Preserve the source, request, receipt/completion and verification dates, scope, limitations, photographs, and report.
- Record material findings neutrally and reconcile conflicts before final action.
- State the underwriting status, rationale, authority, referral direction, and every material condition.
- Verify corrective action with reliable evidence; do not close on an unsupported verbal statement.
- Resolve, refer, or authorize every material finding before binding or continuing the risk.
- Record final inspection status and retain the complete, access-controlled file.
