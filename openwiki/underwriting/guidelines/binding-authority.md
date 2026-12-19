---
type: underwriting-guidance
title: Binding Authority Guideline
description: Carrier controls for deciding when an underwriter may bind, must refer, or must decline a risk. Covers delegated limits, required facts, referral holds, approval records, special property controls, and timing safeguards without treating underwriting approval as coverage.
tags: [underwriting, binding-authority, referrals, risk-selection, records]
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
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Binding Authority Guideline

## Purpose and governing boundary

This is an internal underwriting guide, not a policy term or a grant of coverage. Binding authority permits an authorized underwriter to accept a risk only within the carrier’s approved appetite, delegated authority, and approved terms. The applicable policy language and issued coverage documents control coverage; an indication, referral, approval, or discussion of terms is not coverage by itself. See [Binding Authority and Exceptions](../../../guidelines/authority/binding-authority.md#h0--purpose-and-status), [Underwriting Referral and Authority Matrix](../../../guidelines/authority/referral-matrix.md#h0--purpose-and-status), and the [underwriting manual](../../../manuals/underwriting/manual.md#rule-300--binding-authority).

The operating rule is simple: bind only after the risk, authority, terms, timing, and record are complete. If a material fact is outside appetite, unresolved, inconsistent, or beyond the assigned delegation, stop the binding action and refer it. Do not use an exception, a producer assurance, a temporary description, or a split transaction to expand authority.

```mermaid
flowchart TD
    Start["Receive binding request"] --> Facts["Verify material facts and active delegation"]
    Facts --> Complete["Facts and terms are complete"]
    Facts --> Incomplete["Material fact or authority uncertainty"]
    Incomplete --> Referral["Hold and refer"]
    Complete --> Screen["Screen referral and decline conditions"]
    Screen --> ReferCondition["Mandatory referral condition"]
    Screen --> DeclineCondition["Condition cannot be cleared"]
    Screen --> Eligible["No blocking condition"]
    ReferCondition --> Referral
    DeclineCondition --> Decline["Decline and document"]
    Eligible --> Final["Final authority and risk review"]
    Final --> Bind["Bind approved terms and record action"]
    Final --> Referral
```

*This flow shows the pre-bind decision path; a referral decision or approval is not itself a coverage commitment.*

## What must be true before binding

The underwriter must establish all of the following from reliable information available at the time of binding:

- The risk is in the approved class, territory, and classification, and the producer and jurisdiction are authorized for the transaction.
- The legal identity of the named insured, insurable interest, ownership or tenancy position, property location, occupancy, operations, use, construction, and physical condition are known and consistent.
- Prior losses, known circumstances, claims, prior cancellation or nonrenewal, and corrective action have been reviewed. A paid or closed loss is not automatically immaterial; the cause and whether the underlying condition was corrected matter.
- The requested coverage, limits, deductible, premium basis, endorsements, exclusions, and conditions are available and match the accepted risk. Do not add an unapproved grant, special condition, or wording change.
- Valuation information supports the requested property limit, and protective features relied on for underwriting are present and operational or otherwise verified.
- The requested effective date and expiration are clear, payment handling is available, required acknowledgments and notices are complete, and the transaction can be processed through an approved carrier system.
- The file contains enough information for a confident decision. Do not bind on the expectation that missing information will later confirm eligibility.

These requirements synthesize the [in-appetite controls](../../../guidelines/authority/binding-authority.md#h1--in-appetite) and Manual Rules 300.E–300.T. The authority guideline also requires accurate binding confirmation and reporting of material changes discovered after binding; a later change must go through the applicable underwriting process rather than being silently absorbed into the original decision.

## Delegation and limits

### Coverage A authority

- A line underwriter may bind Coverage A up to and including **$800,000**.
- A senior underwriter may bind Coverage A up to and including **$1,500,000**.
- A request above the applicable limit must be referred before a binder is issued. Do not reduce, divide, sequence, or distribute related limits, locations, schedules, or submissions to evade the limit.
- Apply the limit to the exposure actually requested and reviewed. A later increase, changed classification, unusual valuation method, or changed property description requires a new authority determination.
- Record the requested Coverage A limit, valuation basis, delegation or approval used, and the final disposition. A producer statement, informal practice, prior approval on another account, or verbal assurance cannot extend authority.

The same principle applies beyond Coverage A: the underwriter may act only within active delegation and approved terms. A referred risk may be bound only within the documented approved terms, by an authorized underwriter, after express approval is recorded. Pending referral, silence, delay, or an incomplete response is not approval.

### Special wind and hail control

For Coverage A above **$1,000,000**, obtain a wind mitigation inspection before binding. The inspection must be legible, identify the insured location and building, and contain relevant construction findings. Resolve conflicts with the application, photographs, or other reliable information. Also confirm the selected wind and named-storm deductibles meet the approved terms; document any exception and do not bind while required wind information remains outstanding. These controls come from [H.3 — Wind and Hail](../../../guidelines/authority/binding-authority.md#h3--wind-and-hail).

### Conditions and coverage boundary

Use only available provisions that match the accepted risk. Material endorsements, requests to broaden coverage, changes to exclusions or limitations, manuscript wording, and special conditions require the authority specified for that action. An approved underwriting exception authorizes only the risk and terms reviewed; it is not authority for unrelated risks and does not amend the policy.

For water-backup-related underwriting, gather the drainage, sewer, sump, pump, valve, and prior-loss facts needed to distinguish a backup exposure from other water sources. Preserve the basis for any exception or referral and avoid representing internal underwriting handling as flood protection or as a coverage determination. The applicable endorsement and policy terms control. See [H.4 — Water Backup](../../../guidelines/authority/binding-authority.md#h4--water-backup).

## Mandatory referral triggers

A referral is required when the risk cannot be confidently evaluated within ordinary authority. Rule 310 makes the following categories mandatory referral conditions:

- A reported loss of **$100,000 or more**, an open or disputed claim, litigation, a demand for damages, bodily-injury or property-damage allegations, or intentional-conduct or negligent-supervision allegations.
- Prior underwriting cancellation or nonrenewal, a hazard-related decline by another carrier, suspected misrepresentation or fraud, identity or ownership uncertainty, a trust, estate, or similar ownership arrangement, or materially inconsistent application information.
- Business, commercial storage, manufacturing, repair, processing, rental, short-term lodging, regular public access, organized events, undisclosed shared occupancy, or other use outside ordinary personal-lines assumptions.
- Vacant or unoccupied property, ongoing renovation or major repair, unrepaired structural or foundation concerns, roof damage or leakage, recurring water intrusion, unresolved plumbing leakage, sewer or drain backup, mold, fungi, rot, electrical or heating hazards, fuel concerns, solid-fuel heating, pools or spas, recreational apparatus, aggressive or unusual animals, commercial vehicle use, or unusual construction.
- Any material hazard not addressed by routine guidance, any protective feature that cannot be verified, any adverse inspection finding, any concentration or related-risk concern, or any disagreement about authority, eligibility, or binding terms.

Rule 300 supplies overlapping pre-bind referral controls, including unresolved material facts, inaccurate or conflicting information, adverse property condition, unsupported valuation, unavailable coverage treatment, material rating inconsistency, retroactive coverage requests, uncertain premium or payment handling, and unusual catastrophe or liability exposure. When a trigger applies, hold binding, renewal, issuance, or coverage broadening as the applicable rule directs; do not treat the referral as a coverage approval.

The [referral matrix](../../../guidelines/authority/referral-matrix.md#h5--prior-losses-and-referral) adds a specific prior-loss review rule: refer when available history shows **2 paid property claims**, review the preceding **3 years** of loss history, and document date, cause, payment status, repair status, and the referral decision. This supplements—not replaces—the Manual’s broader loss and claim triggers.

## Conditions that cannot be cleared

Referral is not a substitute for a decline where Rule 320 says the condition cannot be cleared before binding. Decline and document risks with materially increased expected loss that cannot be corrected, including:

- Unrepaired structural, foundation, roof, water-intrusion, plumbing, electrical, heating, fire, mold, rot, building-envelope, deck, stair, or other unsafe premises conditions.
- Unsafe pools, spas, ponds, trampolines, climbing structures, animals, abandoned vehicles, hazardous debris, restricted access, blocked fire access, or impaired protective systems.
- Ongoing construction, demolition, major renovation, vacancy or neglect, unlawful occupancy, disputed possession, unresolved ownership conflict, unrepaired prior-loss or weather damage, recurring loss causes, or material neglect.
- Misrepresentation, altered records, material inconsistencies, refusal of access needed to verify conditions, or material information that cannot be obtained or verified.
- Hazardous materials, contamination, fuel release, earth movement, flood or drainage failure, unsafe slopes or grading, immediate exterior threats, commercial activity outside the accepted class, or another condition that remains unacceptable.

A storm-exposed risk is subject to a distinct timing hold: **suspend binding when forecast landfall is within 48 hours**. Record the forecast information and the suspension action. Do not treat the hold as a coverage decision; reassess only when the applicable underwriting requirements can be reliably evaluated. See [Rule 320 — Conditions That Cannot Be Cleared](../../../manuals/underwriting/manual.md#rule-320--conditions-that-cannot-be-cleared).

## Timing and transaction controls

Before confirming a binding action:

1. Confirm the requested effective date and expiration. Do not backdate coverage without required authority, and never backdate to address a known loss or known circumstance.
2. Confirm that the authority is active, the risk information is current, the premium indication and payment handling are available, and all material rating information supports the proposed transaction.
3. Reassess authority if material information changes before issuance. A changed risk that moves outside authority must be referred; do not rely on an earlier quote or indication.
4. Complete the final authority and risk review. If a material issue is found, refer it before confirming the binding action.
5. Communicate only the authorized terms to authorized parties. Record the communicated terms and any later request to change them.

After binding, report material changes through the underwriting process. Escalate a bound risk that may require cancellation, restriction, or other corrective action rather than making an unsupported coverage change. A binding record is not permission to alter coverage.

## Records and audit trail

The account or underwriting record must allow another reviewer to understand the decision without unsupported assumptions. Retain, as applicable:

- Material facts and their sources; identity, ownership, location, occupancy, operations, construction, condition, losses, claims, valuation, rating, premium, deductible, and payment information.
- The active delegation or authority level, Coverage A limit, valuation basis, approval authority, effective and expiration dates, system action, communicated terms, and final disposition.
- Referral reasons, submitted facts, outstanding items, approval terms, approving authority, corrective action, decline basis, and any disagreement or transfer to another authorized underwriter.
- Inspection reports, photographs, weather or forecast information, repair evidence, protective-feature verification, and material communications with the producer or applicant.

Record the completion of the pre-bind review and any referral decision before binding. Do not rely on verbal approval without a clear account record. Preserve the original material information and document corrections or changes. The record requirement comes from [H.0 — Purpose and Status](../../../guidelines/authority/binding-authority.md#h0--purpose-and-status), [H.5 — Prior Losses and Referral](../../../guidelines/authority/binding-authority.md#h5--prior-losses-and-referral), Manual Rule 300, and the [referral matrix handling procedures](../../../guidelines/authority/referral-matrix.md#h6--handling-procedures).

## Practical decision standard

Bind only when the risk is in appetite, facts are complete and supportable, the requested terms are available, the authority is active and sufficient, no mandatory referral or uncleared decline condition applies, and the final record is complete. Otherwise, hold and refer or decline as the applicable rule requires. Internal approval or binding authority does not create, expand, waive, or interpret coverage; the policy and issued documents remain controlling.
