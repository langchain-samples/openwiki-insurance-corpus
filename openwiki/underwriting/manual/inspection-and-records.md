---
type: underwriting-guidance
title: Inspection and Underwriting Records
description: Guidance for deciding when underwriting inspections are required, assessing roof, water, drainage, and structural evidence, resolving discrepancies, and maintaining a defensible underwriting file. Separates underwriting inspections from claim investigation and policy coverage interpretation.
tags: [underwriting, inspections, property-risk, documentation, roof-risk, evidence]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-1a7fd187295c6f9ef57d73cb
    resource: repo://guidelines/appetite/ca-homeowners.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Inspection and Underwriting Records

This chapter turns inspection information into a documented underwriting decision. It covers inspection triggers, evidence quality, report currency, discrepancy resolution, and file records under **Rule 600 — Inspections** and **Rule 610 — Documentation Standards**. It applies to risk selection and review; it does **not** grant, remove, or interpret policy coverage.

## Operating boundary

An underwriting inspection evaluates the risk presented for binding, renewal, restriction, referral, or other underwriting action. It is not a claim investigation and does not establish coverage, causation, indemnity, repair scope, or claim value. For loss handling, use [Intake, investigation, and mitigation](../../claims/manual/intake-investigation-and-mitigation.md). Rule 600.AW expressly says to use inspection findings as underwriting evidence rather than as professional repair advice, and Rule 610.AY limits coverage-related material in the record to underwriting instructions rather than coverage interpretation.

A favorable inspection is evidence supporting an underwriting decision, not a representation that the property is free of defects or that a future loss will be covered. Keep eligibility findings, inspection observations, and any later claim investigation separate in the file.

## The inspection decision flow

```mermaid
flowchart TD
    Start["Review underwriting information"] --> Trigger{"Incomplete, inconsistent, unreliable, or adverse condition?"}
    Trigger -->|No| Record["Record facts, sources, and decision"]
    Trigger -->|Yes| Order["Order or obtain reliable inspection evidence"]
    Order --> Quality{"Usable, current, property-specific evidence?"}
    Quality -->|No| Hold["Hold, request clarification, or refer"]
    Quality -->|Yes| Findings["Evaluate material findings"]
    Findings --> Conflict{"Material discrepancy remains?"}
    Conflict -->|Yes| Resolve["Resolve and document the discrepancy"]
    Resolve --> Authority{"Resolved within authority?"}
    Authority -->|No| Refer["Refer or record authorized exception"]
    Authority -->|Yes| Record
    Conflict -->|No| Action{"Acceptable after review?"}
    Action -->|Yes| Record
    Action -->|No| Refer
    Hold --> Record
    Refer --> Record
```

*This flow shows the Rule 600 inspection and Rule 610 documentation lifecycle from trigger through disposition.*

The operational sequence is:

1. Identify the trigger and the specific fact that is missing, inconsistent, unreliable, or adverse.
2. Obtain evidence that is current enough, property-specific, legible, complete, and from a reliable source.
3. Review the material condition and compare it with the application, loss information, photographs, property data, and prior underwriting records.
4. Resolve material discrepancies before completing the underwriting action, or refer the matter or record an authorized exception.
5. Record the evidence, decision, authority, conditions, follow-up, and closure status. Do not treat an unresolved issue as cleared merely because a report was received.

Rule 600.A requires an inspection when underwriting information is incomplete, inconsistent, or unreliable and prohibits binding until the issue is resolved or an authorized exception is recorded. Rule 600.AQ requires prompt review and a disposition within authority; Rule 600.AX closes the process only after material findings are resolved, referred, or accepted within authority.

## When to inspect

### General triggers

Order or require inspection evidence when any of these conditions prevents a reliable underwriting decision:

- **Incomplete or conflicting information:** Rule 600.A covers incomplete, inconsistent, or unreliable underwriting information. Rule 600.AM adds conflicts between aerial imagery, third-party data, or reports and applicant information.
- **Exterior or maintenance concerns:** Rule 600.C covers deferred maintenance; Rule 600.F covers materially damaged siding, trim, soffit, fascia, or finishes; and Rule 600.O covers debris, stored materials, abandoned property, or poor housekeeping that may impair hazard control.
- **Water and plumbing:** Rule 600.G covers water intrusion, staining, rot, mold, and moisture damage; Rule 600.K covers leaks, damaged or corroded plumbing, and water-supply concerns; and Rule 600.L covers ponding, erosion, or drainage toward the structure.
- **Structural or site concerns:** Rule 600.E covers structural movement, foundation distress, and material cracking. Rule 600.M covers retaining walls, steep slopes, unstable soil, and ground movement.
- **Occupancy and access:** Rule 600.D covers apparent vacancy, unoccupancy, or inadequate security; Rule 600.Z covers seasonal or intermittently monitored dwellings; and Rule 600.AL requires inspection when access is limited, obstructed, or unsafe.
- **Safety and systems:** Rules 600.H–600.J cover unsafe electrical and heating conditions, including solid-fuel equipment. Rules 600.P–600.T cover unsafe stairs, decks, elevated structures, water features, recreational hazards, and ineffective barriers.
- **Use and construction changes:** Rules 600.V–600.Y cover apparent business or commercial storage, construction or renovation, structures that differ from the application, additions, converted areas, detached structures, and unreported improvements.
- **Prior damage and prior recommendations:** Rules 600.AA–600.AC cover unrepaired or improperly repaired prior damage, recurring property conditions, and fire or smoke evidence. Rule 600.AN requires follow-up when a prior inspection recommendation remains unresolved.
- **Visual and source reliability problems:** Rule 600.AO covers unclear, outdated, incomplete, or inconsistent inspection photographs. Rule 600.AP requires a reliable source with sufficient authority and relevant expertise and rejects altered, incomplete, or unverifiable inspection material.

An inspection trigger is not itself a coverage decision. It identifies an underwriting information gap or risk characteristic that must be evaluated before the permitted underwriting action.

### Roof triggers and threshold overlays

The manual's general roof-survey trigger is **15 years**: Rule 600.B requires a roof survey before binding when roof age reaches 15 years and requires information about condition, materials, installation quality, and visible deterioration. Rule 210.A likewise requires roof inspection findings at 15 years or older, while Rule 210.B sets a separate manual appetite limit that declines a risk at 25 years or older. Rule 210.C requires reliable evidence for roof age and referral when age remains uncertain.

Do not collapse jurisdiction-specific appetite into the manual baseline. For example:

- The California guide requires an acceptable roof inspection before binding at **20 years or greater** (CA H.2.1), requires the inspection to identify covering, visible condition, and material defects (CA H.2.2), and requires clear images when the available evidence cannot establish condition (CA H.2.16).
- The Florida guide requires a roof inspection before binding at **15 years or greater** and says not to bind at **20 years or greater** (FL H.2.3–H.2.4). It also requires a qualified inspector when credible documentation cannot verify condition (FL H.2.6).

Apply the controlling state, product, and authority rules for the risk. Where a stricter overlay applies, use it; where the sources appear to conflict, do not invent a reconciliation—hold or refer the risk and document the rule applied.

## What acceptable evidence must establish

### Roof evidence

A roof report or survey is useful only when it is specific enough to support the decision. At minimum, the evidence should identify:

- the inspected dwelling and all roof structures serving it;
- roof age and the source used to establish it;
- roof covering material, installation quality, and visible deterioration;
- the primary roof surface and attached roof areas;
- covering integrity, flashing, drainage, vents, penetrations, seals, mounted equipment, and signs of water entry; and
- repairs, replacement, or storm damage, including whether the work is complete and supported.

These requirements follow Rule 600.B; Rule 210.C–210.D; and Florida H.2.7–H.2.8. The condition review must look beyond cosmetic appearance. California H.2.4–H.2.8 and H.2.17–H.2.21 call for referral of active leakage, incomplete or damaged surfacing, sagging, defective flashing or penetrations, damaged roof-mounted features, ponding, or blocked drainage. Florida H.2.10, H.2.13–H.2.15, and H.2.34–H.2.36 similarly identify patching, staining, mixed or inconsistent materials, temporary coverings, roof drainage components, vegetation, sagging, and apparent structural movement as conditions requiring review or referral.

Do not rely on a general property observation, an applicant's statement, an estimate, or unclear aerial imagery as a substitute for roof-specific evidence. California H.2.9–H.2.10 allows a meaningful contractor statement to support review but requires referral when it recommends replacement, substantial repair, or further investigation; H.2.22 says a replacement estimate is not evidence that replacement is complete. Florida H.2.20 rejects aerial imagery alone when it is unclear or inconsistent, and H.2.17–H.2.18 calls for repair records and confirmation of completed work where available.

For wind-mitigation evidence, keep the separate distinction between condition evidence and credited construction features. Florida H.3.1–H.3.3 requires a wind mitigation inspection above $500,000 Coverage A, requires a complete and legible report supporting each credited feature, and requires referral of conflicting descriptions, photographs, or construction details. Do not carry a credit forward when the evidence no longer reflects the dwelling (FL H.3.8), and obtain updated evidence after work that may change credited features (FL H.3.9).

### Water, drainage, and structural evidence

Treat moisture and structural observations as underwriting evidence requiring scope and source, not as a conclusion about a claim. For water conditions, document what was observed or reported, the apparent source, affected areas, whether the condition is active, and remediation or repair evidence. Rule 600.G requires inspection for intrusion, staining, rot, mold, or moisture damage and referral when source, extent, or remediation is not established. Rule 600.K addresses plumbing leaks and deterioration; Rule 600.L addresses ponding, erosion, and flow toward the structure.

For structural or site conditions, document location, appearance, proximity to insured structures, and the evidence supporting stability or correction. Rule 600.E requires inspection for movement, foundation distress, or material cracking and referral when stability or habitability may be affected. Rule 600.M covers retaining walls, slopes, unstable soil, and ground movement. Rule 200.AL–200.AM additionally requires evaluation of retaining walls, steep slopes, erosion, drainage, ponding, grading, blocked gutters, and discharge toward the foundation when structural stability or recurring accumulation may be affected.

Do not prescribe construction methods from an underwriting inspection. If the issue requires engineering, specialist repair advice, or another technical determination, request the appropriate professional evidence and refer within authority under Rule 600.AW.

## Report currency and validity

Record both **when the report was received** and **when the inspection was completed**. Rule 610.C requires receipt dates when timing affects the action and requires receipt information to be distinguished from later verification.

The source contains more than one timing instruction, which must not be silently merged:

- Rule **100.AJ** says to treat an inspection report as current for **12 months after receipt** and to refer when it cannot support the decision.
- Rule **610.AA** says to record inspection status and to treat a report as valid for **“18 from its completion.”** The rule, as written, does not state the unit and does not align expressly with the 12-month-after-receipt instruction.
- For renewal, Rule **700.R** states that an inspection report remains valid for **12 months** and requires updated information when it is no longer valid or conditions may have changed.

Because the Rule 610.AA wording is incomplete and the timing anchors differ, do not infer a unit, substitute completion for receipt, or extend a report based on habit. Record the report's receipt date, completion date, age calculation used, and controlling authority. If the applicable direction cannot be established, place the matter on hold or refer it under Rule 600.A and Rule 610.AL rather than treating the report as current by assumption. An otherwise recent report is still unusable when it is incomplete, stale relative to changed conditions, property-mismatched, or unable to support the underwriting question.

## Discrepancy resolution

A discrepancy is material when it can affect eligibility, classification, valuation, terms, conditions, authority, or the credibility of the underwriting basis. Common examples include:

- application roof age or repair history versus inspection findings;
- inspection photographs versus the written report;
- roof or structural evidence versus prior loss history;
- aerial or third-party data versus the applicant's description;
- a report that identifies a different property, structure, or roof area; and
- an applicant or representative statement presented as verified fact.

Use this resolution sequence:

1. Preserve both sides of the conflict; do not overwrite, edit, or normalize the original inspection information. Rule 100.AM requires clarification to be documented separately with its source.
2. Identify the specific conflicting facts, sources, dates, and limitation. Rule 610.D requires the provider or source to be identified; Rule 610.E requires the conflict, resolution, basis, and responsible reviewer to be recorded.
3. Obtain property-specific clarification, a corrected or supplemental inspection, clear photographs, repair records, contractor or specialist evidence, or other reliable information appropriate to the issue. Do not resolve a material conflict with an unsupported assurance.
4. Reassess the underwriting decision. Rule 600.X requires resolution of material differences between the structures and the application; Rule 600.AM requires reliable inspection evidence for conflicts with aerial, third-party, or underwriting data.
5. Before final action, accept, restrict, refer, decline, or hold only within authority. Rule 610.F requires clear operational disposition; Rule 610.G requires the referral reason; Rule 610.S requires authority for exceptions.

California H.2.30–H.2.31 and Florida H.2.31–H.2.32 reinforce this approach for roof evidence: refer conflicting findings, resolve differences before binding, clarify whether records belong to the covered structure, and retain the support used for the decision.

## Documentation and retention standard

The underwriting file should allow a later reviewer to reconstruct what was known, when it was known, how it was verified, and why the final action followed. At a minimum, retain or record:

- **Trigger and scope:** the condition or information gap that caused the inspection, the questions the inspection was meant to answer, the requested scope, and any access limitation (Rules 600.A, 600.AL, 610.AP, and 610.AM).
- **Source and timing:** report provider or source, relevant expertise or authority, receipt date, inspection completion date, verification date, property identity, and any source limitation (Rules 600.AP and 610.C–610.D, 610.AC).
- **Evidence reviewed:** the complete report or survey, photographs and visual evidence, roof or structural records, repair or replacement support, loss information, and clarifications. Rule 600.AV requires protection of inspection records, photographs, reports, and related communications; Rule 610.A and 610.AD require preservation and neutral description of source material. California H.2.31 specifically requires retaining the inspection, photographs, and repair evidence supporting a roof bind decision.
- **Findings and evidentiary status:** material observations, whether each fact is observed, reported, inferred, or verified, and any unresolved limitation (Rules 610.AB, 610.AE, 610.Y, and 610.AN). Applicant statements must remain attributed statements, not silently converted into verified facts (Rule 610.AN).
- **Discrepancy and follow-up trail:** conflicting information, requests, contact attempts, responses, correction or completion evidence, remaining concerns, and reviewer determination (Rules 610.E, 610.W–610.X, 610.AI, and 610.AQ).
- **Decision and authority:** eligibility findings, adverse and favorable facts, decision status, conditions, restrictions, referral reason, exception approval, authority level, and final rationale (Rules 610.F–610.I, 610.S, 610.T–610.U, 610.AG, 610.AJ, and 610.AX).
- **Closure:** the inspection status, outstanding conditions, evidence used to verify completion, and final underwriting action. Rule 600.AS rejects closure based only on an unsupported verbal statement; Rule 600.AX requires all material findings to be resolved, referred, or accepted within authority.

Protect access to inspection material and use it only for legitimate underwriting purposes (Rule 600.AV). Record material actions promptly and keep notes factual and professional (Rules 610.AU and 610.AV). The cited rules require preservation and audit-ready records but do not provide a single general retention period in this chapter; follow the applicable records-retention schedule and any jurisdictional or product requirement rather than inventing one.

## Practical review checklist

Before finalizing an underwriting action, confirm:

- [ ] The trigger and inspection question are recorded.
- [ ] The report identifies the correct dwelling and all relevant structures or roof areas.
- [ ] Receipt and completion dates are recorded and report currency is addressed under the applicable rule.
- [ ] The source is reliable, qualified where required, and the evidence is complete, legible, current, and unaltered.
- [ ] Roof evidence covers material, condition, installation, drainage, flashing, penetrations, attached components, repairs, and visible water-entry or structural indicators.
- [ ] Water, drainage, foundation, slope, retaining-wall, and structural concerns have a stated scope and disposition.
- [ ] Photographs and supporting records match the written findings and property.
- [ ] Material discrepancies are preserved, investigated, resolved, referred, or held; none is silently disregarded.
- [ ] Applicant statements, observations, inferences, and verified facts are distinguished.
- [ ] The file states the operational decision, conditions, referral or exception authority, follow-up, and closure evidence.
- [ ] Inspection records and related communications are protected and retained under the applicable schedule.

## Source rule map

Primary source: `manuals/underwriting/manual.md`.

- **Rule 600 — Inspections:** inspection triggers and holds (600.A); roof surveys (600.B); property, water, structural, occupancy, safety, use, access, source-quality, corrective-action, referral, record-protection, and closure controls (600.C–600.AX).
- **Rule 610 — Documentation Standards:** sourcing and dates (610.A–610.D); discrepancies and decisions (610.E–610.H); eligibility and risk facts (610.I–610.U); requests, verification, inspection status, photographs, and completion evidence (610.V–610.AI); authority, holds, corrections, professional notes, and final rationale (610.AJ–610.BB).
- **Related manual controls:** Rule 100.AJ–100.AM (report currency and inspection findings), Rule 200.AL–200.AM (site drainage and stability), Rule 210.A–210.D (roof age and evidence), and Rule 700.Q–700.S (renewal inspection review and 12-month validity).
- **State appetite examples:** `guidelines/appetite/ca-homeowners.md`, CA H.2.1–H.2.3, H.2.9–H.2.31; and `guidelines/appetite/fl-homeowners.md`, FL H.2.1–H.2.38 and H.3.1–H.3.12.
