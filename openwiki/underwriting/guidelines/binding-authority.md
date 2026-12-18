---
type: underwriting-guidance
title: Binding Authority Guidance
description: Internal carrier guidance for deciding when a personal-lines risk may be bound within delegated authority. Covers authority thresholds, required facts, referral and hold triggers, effective-date controls, endorsement constraints, prohibited commitments, and underwriting-file documentation.
tags: [underwriting-guidance, binding-authority, referrals, delegated-authority, effective-dates]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

> **Status and scope.** This page is **carrier guidance** for internal underwriting operations. It is not policy language, a coverage grant, or a regulation. The Personal Lines Underwriting Manual is also internal carrier direction and must not be used to alter coverage (Manual 100.B, 100.D). A control that limits whether a risk, endorsement, or form may be bound **constrains underwriting**; it does not change coverage or amend the policy.

## Binding gate

A binding decision is permitted only after the underwriter has applied current Manual direction, confirmed active delegated authority, resolved material facts, and recorded the final disposition. Do not bind a risk that requires referral (Manual 100.C, 100.E, 100.F; Guideline H.0.3, H.0.4, H.0.12, H.0.16).

```mermaid
flowchart TD
    Receive["Receive binding request"] --> Facts["Confirm required facts and effective date"]
    Facts --> Authority["Check active delegated authority and limits"]
    Authority --> Concern{"Material concern or referral trigger"}
    Concern -->|"Yes"| Hold["Hold binding and refer"]
    Concern -->|"No"| Terms["Confirm approved terms and deductible"]
    Terms --> Changed{"Terms or facts changed before issuance"}
    Changed -->|"Yes"| Recheck["Reassess authority and underwriting"]
    Recheck --> Concern
    Changed -->|"No"| Record["Record final review and bind"]
    Hold --> Approval{"Approval recorded"}
    Approval -->|"No"| Decline["Do not bind"]
    Approval -->|"Yes"| ApprovedTerms["Bind only within approved terms"]
    ApprovedTerms --> Record
```

*This flow shows the carrier-guidance sequence from request intake through fact review, referral, approval, and final binding.*

## Authority levels and binding thresholds

The applicable limit is the authority of the person acting on the particular submission, not a limit that can be assembled by splitting, sequencing, or restructuring the transaction.

| Control | Carrier guidance | Citation |
|---|---|---|
| Line underwriting Coverage A authority | A line underwriter may bind Coverage A only when the requested limit does not exceed **$800,000**. | Manual 300.A; Guideline H.7.1 |
| Senior underwriting Coverage A authority | A senior underwriter may bind Coverage A only when the requested limit does not exceed **$1,500,000**. | Manual 300.B; Guideline H.7.2 |
| Above delegated authority | Refer before issuing a binder or accepting the risk. Do not divide the limit among related locations, schedules, or submissions. | Manual 100.F, 300.C, 300.D; Guideline H.7.3, H.7.4 |
| Coverage A change after binding | Obtain appropriate approval before increasing Coverage A or changing the approved limit. | Guideline H.7.6, H.7.7, H.7.19 |
| Wind mitigation evidence | Obtain a wind mitigation inspection before binding Coverage A **above $1,000,000** and review whether it identifies the insured location and relevant construction findings. | Guideline H.3.2, H.3.3, H.3.4; Manual 300.F, 300.AS |
| Reported loss referral | Refer an account with a reported loss **at or above $100,000** and hold binding authority pending disposition. | Manual 310.A |
| Florida roof review | For a Florida risk, require a roof inspection when roof age is **at or above 15 years**. Decline when roof age is **at or above 20 years**; discretionary pricing does not override that appetite limit. | Manual 500.C, 500.D |

The $800,000 and $1,500,000 figures are delegated binding thresholds, not a promise that a risk is eligible up to those amounts. Eligibility, valuation, territory, occupancy, construction, condition, and all mandatory referrals still apply (Manual 300.C, 300.K, 300.P, 300.Q, 300.R; Guideline H.7.5, H.7.20, H.7.39).

The Manual contains a separate Florida state-appetite control: a Florida roof at or above 20 years is declined under Manual 500.D, while the general authority table does not replace state-specific eligibility controls. Link state and edition questions to [editions and state attachments](../../policy-assembly/editions-and-state-attachments.md).

## Required facts before binding

The underwriter must evaluate the risk as presented and use current, reliable, supportable information. Do not assume favorable conditions or rely on an expectation that missing information will later confirm eligibility (Manual 100.H, 100.I, 100.J, 100.S; Guideline H.0.5, H.0.14, H.0.15).

At minimum, the account record and submission must support the following:

- **Party and interest:** Confirm the named insured’s identity, ownership or other insurable interest, and the authority to insure the property. Refer conflicting identity, unclear ownership, or uncertain occupancy rights (Manual 300.G, 300.H, 310.O, 310.P; Guideline H.1.2, H.1.3, H.1.5).
- **Location and territory:** Confirm the property location and that it is within accepted territory. Refer incomplete or conflicting location information (Manual 300.J, 300.K; Guideline H.1.4, H.1.28).
- **Occupancy and use:** Confirm actual occupancy, use, operations, and any vacancy, intermittent occupancy, business, rental, or public-access exposure. Refer vacant or unoccupied property, business or commercial use, and regular public access under the applicable referral rules (Manual 300.I, 300.AK, 300.AP, 310.Q, 310.T, 310.U; Guideline H.1.7, H.1.9, H.1.10, H.1.39).
- **Physical condition:** Confirm acceptable property condition, construction, protective features, utilities, and material hazards. Refer deferred maintenance, damage, unsafe conditions, unusual construction, or unsupported protective features (Manual 300.L, 300.P, 300.AL, 300.AN, 300.AT, 300.AV; Guideline H.1.11, H.1.12, H.1.13, H.1.40).
- **Valuation and limits:** Confirm a supportable valuation and that the Coverage A limit is consistent across the application, quote, supporting records, and binder. Do not bind an estimated or conflicting limit, or a limit that appears insufficient for the described property (Manual 300.Q, 300.R; Guideline H.7.9, H.7.10, H.7.11, H.7.13, H.7.33, H.7.35).
- **Loss and claim history:** Review prior losses, prior cancellation or nonrenewal, open or disputed claims, known circumstances, and corrective action. A paid or resolved loss is not automatically acceptable; recurring, unexplained, incomplete, or unresolved conditions require referral (Manual 300.M, 300.N, 300.O, 310.A, 310.B, 310.C; Guideline H.5.1, H.5.6, H.5.7, H.5.12, H.5.19, H.5.24, H.5.27).
- **Coverage and deductible selection:** Confirm that requested coverage is available for the accepted risk and that the selected deductible is clear, available, consistent, and acceptable. Apply the AOP deductible floor, named-storm minimum, and wind deductible ceiling as directed; refer exceptions rather than inferring or altering a deductible (Manual 100.G, 300.S, 300.T, 410.C, 410.D, 410.F, 410.G, 410.M, 410.N, 410.P; Guideline H.0.8, H.1.22, H.3.9, H.3.10, H.3.11, H.6.30).
- **Premium and payment handling:** Confirm an available premium indication and resolve required payment handling before binding (Manual 300.AF, 300.AG; Guideline H.1.20, H.1.33, H.1.34).

## Referral, hold, and escalation triggers

Referral is required when a condition exceeds the actor’s authority, is materially unresolved, or is expressly identified by the Manual or guidance. A pending referral is not approval. Do not bind until approval is recorded, and then bind only within the approved terms (Manual 300.W, 300.X, 300.Y, 300.Z; Guideline H.0.16, H.0.17).

### Always hold binding pending disposition

The following are material examples of mandatory referral controls:

- An open or disputed claim, a reported loss at or above $100,000, bodily-injury or property-damage allegations, pending litigation, or a demand for damages (Manual 310.A–310.I).
- Prior cancellation or nonrenewal for underwriting reasons, a hazard-related decline by another carrier, materially inconsistent application information, suspected material misrepresentation, or unverifiable ownership (Manual 310.J–310.O).
- A trust, estate, or similar ownership arrangement, business or commercial activity, commercial storage, manufacturing, repair or processing, regular public access, or vacancy or unoccupancy (Manual 310.P–310.U).
- Unrepaired structural damage, foundation movement, roof damage or leakage, recurring water intrusion, unresolved plumbing leakage, sewer or drain backup, suspected mold, fungi, or rot (Manual 310.W–310.AC; Guideline H.2.4, H.2.6, H.2.9, H.2.18, H.2.19, H.2.31, H.2.32, H.4.6, H.5.19).
- A material concern not addressed by standard guidance, a material conflict between source documents, suspected concealment or fraud, a legal, regulatory, or compliance concern, or a disagreement about authority, eligibility, or terms (Manual 300.W, 300.AI, 300.AJ, 300.BE, 300.BO; Guideline H.0.4, H.0.20, H.0.21).

These triggers are carrier controls, not coverage determinations. For referral ownership and the approval path, see [Referral Authority](referral-authority.md) and [Authority Referrals and Clearance](../manual/authority-referrals-and-clearance.md).

### Roof, catastrophe, and condition controls

Roof evidence must be current and sufficient. Under the general guidance, refer unclear, obstructed, inconsistent, actively damaged, leaking, structurally irregular, or materially deteriorated roof conditions; do not treat a stated repair or cosmetic appearance as proof that the roof is sound (Guideline H.2.1–H.2.10, H.2.18–H.2.22, H.2.28–H.2.40, H.2.45, H.2.52–H.2.60). For Florida, apply the more specific inspection and age controls in Manual 500.C–500.G.

Refer catastrophe accumulation, unusual construction or occupancy, wind-driven-rain exposure, or a request to remove wind or hail coverage from an otherwise eligible package risk (Guideline H.3.21, H.3.30, H.3.35; Manual 300.AL, 300.BA, 310.Y). Do not use a deductible or a form restriction to cure an unacceptable physical condition (Manual 410.Q; Guideline H.3.1, H.6.30).

## Effective dates and prohibited commitments

### Effective-date controls

- Confirm the requested effective date before binding. Refer an unclear effective date and record both the date and its confirmation source (Manual 300.E; Guideline H.1.31).
- Confirm that the requested expiration or coverage term can be handled by the carrier transaction. Refer an unclear term and record the requested expiration (Manual 300.AE).
- Do not backdate coverage or provide retroactive treatment without required authority. Refer the request and record the requested treatment and approval authority (Manual 300.AD; Guideline H.1.32).
- Do not use an endorsement to retroactively address a known loss circumstance. Confirm that the endorsement effective date aligns with the underwriting transaction and record the transaction facts and disposition of the known circumstance (Manual 400.AB; Training L.2.12, L.4.67–L.4.68).
- Reassess authority when material information changes before issuance. If the change moves the risk outside authority, refer it; do not rely on the earlier indication or quote (Manual 300.BG; Guideline H.0.18, H.5.30).

An indication, quote, or tentative communication is not approval to bind. Do not promise acceptance before review is complete, and withdraw or revise a tentative indication when later information changes the assessment (Manual 100.AV; Guideline H.0.15, H.0.18).

### Prohibited commitments and circumvention

The underwriter must not:

- Bind outside the active delegation, split or sequence a transaction to avoid referral, or treat an exception for one risk as authority for another risk (Manual 100.C, 100.F; Guideline H.7.4, H.7.46, H.7.48).
- Bind a referred risk while approval is pending, rely on unrecorded or verbal approval, or change the approved terms without renewed review (Manual 300.X, 300.Y, 300.Z; Guideline H.7.42, H.7.43).
- Add an unapproved coverage grant, exception, or special condition, revise required wording, alter an exclusion or limitation, or make a representation that conflicts with policy language or approved terms (Manual 300.S, 300.V; Guideline H.1.24, H.1.26, H.0.20).
- Treat incomplete information, applicant assurances, producer requests, urgency, or favorable account history as a substitute for required facts or authority (Manual 100.J, 100.N, 100.AV; Guideline H.0.5, H.0.15, H.5.38, H.5.39).

## Endorsements and forms: constraints on underwriting

Review every requested endorsement before binding or renewal. Resolve unclear requests, confirm that the form matches the accepted risk and intended transaction, and refer material changes to risk or coverage scope (Manual 400.B, 300.U; Training L.2.3, L.2.12, L.2.21–L.2.23).

Carrier guidance **constrains underwriting** in the following ways; it does not itself change coverage:

- Attach an approved endorsement only when it matches the disclosed exposure. Do not add an unapproved coverage grant, exception, or special condition (Guideline H.1.23–H.1.25; Manual 300.S, 300.U, 300.V).
- Review an endorsement that restricts coverage for appropriateness, obtain the authority supporting the restriction, and do not remove a prior restriction without documented support (Manual 400.AA, 400.AD; Training L.2.22, L.3.54).
- Confirm the endorsement effective date aligns with the transaction and do not use it to retroactively address a known loss. Review pending claims before attaching a form that could affect related coverage (Manual 400.AB, 400.AC).
- Resolve a mismatch between the endorsement list and attached materials, duplicate or competing forms, blank schedules, or unclear wording before relying on the package (Training L.2.5–L.2.7, L.2.29–L.2.35, L.4.69–L.4.74).
- Preserve the issued wording and record why the form was attached. A file note documents the underwriting decision; it does not replace the endorsement or rewrite the contract (Training L.2.28, L.2.36–L.2.39, L.2.69–L.2.70; Guideline H.0.20).

## Documentation standard

The account record must allow another authorized reviewer to understand what was known, what authority was used, what decision was made, and why. Record the decision contemporaneously rather than relying on informal communication or memory (Manual 100.V, 100.W, 100.X, 100.AW; Guideline H.0.12, H.0.13).

Before completing the binding action, record at least:

1. **Risk facts and sources:** named insured, insurable interest, location, territory, occupancy and use, construction, condition, protective features, valuation, loss and claim information, and the source of material verification (Manual 300.F–300.Q; Guideline H.1.1–H.1.21).
2. **Authority basis:** assigned authority level, Coverage A limit, effective date, expiration or term, deductible, premium indication, system or access channel, and any authority status checked (Manual 300.A–300.AE, 300.AF–300.AH; Guideline H.7.1, H.7.2, H.7.15, H.1.31, H.1.33, H.1.34).
3. **Referral record:** the material facts creating the referral, information requested, referral response, approving authority, exact approved terms, imposed conditions, and any reason the risk was declined or held (Manual 100.W, 100.X, 100.Y, 300.X–300.Z, 300.BJ; Guideline H.0.12, H.0.16, H.5.13, H.5.16, H.5.17).
4. **Final check:** confirmation that no material facts changed before issuance, that the account record is complete, and that the final authority and risk review was completed before binding (Manual 300.BG, 300.BM, 300.BR; Guideline H.7.42–H.7.44).
5. **Endorsement record, when applicable:** the request, form and schedule reviewed, reason for attachment or restriction, effective date, authority, issued wording, and correction record for any mismatch or duplicate (Manual 400.B, 400.AA–400.AD; Training L.2.36–L.2.39, L.2.69–L.2.70).

Do not delete material rationale after action is taken. Preserve the submission, verification, communications, approvals, and final binding or referral disposition (Manual 100.AW, 300.BL, 300.BQ; Guideline H.1.30, H.5.40).

## Relationship to other guidance

- [Referral Authority](referral-authority.md) — escalation ownership and referral handling.
- [Authority Referrals and Clearance](../manual/authority-referrals-and-clearance.md) — manual workflow for referred risks.
- [Eligibility and Product Lines](../manual/eligibility-and-product-lines.md) — product and eligibility controls that apply alongside authority.
- [Editions and State Attachments](../../policy-assembly/editions-and-state-attachments.md) — governing-edition and state-specific attachment context.
