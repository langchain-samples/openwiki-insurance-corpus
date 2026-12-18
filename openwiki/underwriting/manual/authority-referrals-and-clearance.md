---
type: underwriting-guidance
title: "Underwriting Authority, Referrals, and Clearance"
description: "Decision workflow for personal-lines binding authority, mandatory referrals, uncleared conditions, and the file evidence required before underwriting action. Distinguishes delegated binding, escalation, and decline outcomes while keeping internal guidance separate from contract coverage."
tags: [underwriting, binding-authority, referrals, clearance, documentation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-a6e7a7f52df2ed58605a3898
    resource: repo://training/guidance-versus-contract.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---
# Underwriting Authority, Referrals, and Clearance

## Purpose and governing boundary

This page consolidates the internal workflow for deciding whether a personal-lines risk may be bound, must be referred, or must be declined. The [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md) is internal carrier direction: use it for acceptance, referral, and file handling, but do not use it to alter coverage or interpret a coverage grant. The training distinction is decisive: guidance helps organize facts and identify issues; the applicable policy language creates the coverage rights, duties, limits, conditions, and exclusions ([Guidance Versus Contract Language](../../../training/guidance-versus-contract.md)).

The [Binding Authority and Exceptions](../../../guidelines/authority/binding-authority.md) guide likewise requires complete information, referral of conditions outside authority, and documentation of the facts supporting an exception. The [Referral Authority](../guidelines/referral-authority.md) page provides the companion matrix view. In every case, contract terms and approved wording control coverage; this manual cannot broaden, restrict, waive, or replace them.

## Decision workflow

```mermaid
flowchart TD
    A["Collect current risk facts"] --> B["Check identity, interest, occupancy, location, condition, loss and requested terms"]
    B --> C{"Within active delegation and authority limit?"}
    C -- "No" --> R["Refer before binding"]
    C -- "Yes" --> D{"Mandatory referral trigger?"}
    D -- "Yes" --> R
    D -- "No" --> E{"Known condition cannot be cleared before binding?"}
    E -- "Yes" --> X["Decline and document"]
    E -- "No" --> F{"Required facts and records complete?"}
    F -- "No" --> R
    F -- "Yes" --> Y["Bind only approved terms and record final review"]
    R --> G{"Recorded approval or direction received?"}
    G -- "No" --> H["Hold action; no implied approval"]
    G -- "Yes" --> I{"Conditions satisfied and terms unchanged?"}
    I -- "No" --> R
    I -- "Yes" --> Y
```

*This flow separates ordinary delegated binding, mandatory escalation, and non-clearable decline outcomes.*

Use the workflow in this order:

1. **Establish the facts.** Confirm the named insured, insurable interest, occupancy, location and territory; obtain sufficient current information; resolve material conflicts; and assess condition, losses, valuation, coverage fit, deductible, and effective date. Rule 300 requires referral rather than assumption when material information is unresolved (**300.E–300.R**, **300.AC**, **300.BE–300.BF**).
2. **Test authority before terms are committed.** Confirm that the delegation is active, that the risk is within the underwriter’s assigned delegation, and that the requested Coverage A limit is within the applicable ceiling. Authority is not a conclusion that the risk is otherwise eligible.
3. **Apply mandatory referrals.** A trigger pauses binding, renewal, issuance, or broadening as the applicable rule states. Send a fact-supported referral through the authorized channel and wait for recorded direction; silence, delay, informal discussion, or a pending request is not approval.
4. **Classify clearance.** If an issue can be resolved by reliable information, completed corrective work, or authorized direction, obtain and record that resolution. If Rule 320 says the condition cannot be cleared before binding, decline rather than trying to cure it with a note or an informal exception.
5. **Complete the final review.** Bind only within the recorded approved terms, after approval conditions are satisfied and any change has been re-referred. Record the final authority and risk review before confirming binding.

## 1. Authority limits before binding — Rule 300

Rule 300 sets the ordinary delegated ceilings and the controls surrounding them:

- A non-senior underwriter may bind **Coverage A up to and including $800,000**; a request above that amount must be referred (**300.A**).
- A senior underwriter may bind **Coverage A up to and including $1,500,000**; a request above that amount must be referred (**300.B**). The Rule 900 appendix independently sends new-business Coverage A above **$1,500,000** to senior underwriting and prohibits binding confirmation before authority is recorded (**900.B**).
- The applicable limit is not enough by itself: the underwriter must have active, assigned delegation (**300.C–300.D**, **300.AA**). Do not split, sequence, or structure a transaction to evade the limit (**300.BC**).
- A referred risk remains on hold until approval is obtained and recorded. Bind only the approved terms; a change from those terms requires further review (**300.X–300.Z**, **300.BN**).

The limit check is therefore both quantitative and role-based. A risk at or below a dollar ceiling still requires referral if a mandatory condition, unresolved material fact, or other authority concern applies.

## 2. Mandatory referral conditions — Rule 310 and Rule 900

### Rule 310 underwriting referrals

Rule 310 requires an underwriting referral and holds action while the referral is pending. The important triggers are:

- **Loss and claims:** a reported loss **at or above $100,000** (**310.A**); any open or disputed claim (**310.B–310.C**); bodily-injury or property-damage liability allegations; negligent-supervision or intentional-conduct allegations; pending litigation; or a demand for damages (**310.D–310.I**).
- **Adverse history or unreliable information:** prior underwriting cancellation or nonrenewal, another carrier’s hazard-related declination, material application inconsistency, suspected material misrepresentation, unverified ownership, or trust/estate/similar ownership (**310.J–310.P**).
- **Nonstandard use or occupancy:** business activity, commercial storage, manufacturing/repair/processing, regular public access, vacancy or unoccupancy, or ongoing renovation/major repair (**310.Q–310.V**).
- **Material property conditions:** unrepaired structural damage, foundation movement or cracking, roof damage/leakage/unresolved repairs, recurring water intrusion, unresolved plumbing leakage, sewer or drain backup, mold/fungi/rot, electrical or heating hazards, fuel leakage, and solid-fuel heating (**310.W–310.AG**).
- **Premises and liability hazards:** pools or spas, trampolines or climbing structures, aggressive or restricted animals, commercial firearm activity, commercial recreational-vehicle or transportation use, rental or short-term lodging, undisclosed shared occupancy, organized events, and comparable unusual exposure (**310.AH–310.AX**).
- **Integrity and protection concerns:** fraud indicators, identity concerns, adverse credit information used in underwriting, prior investigations, adverse inspections, unverifiable protective features, unusual construction, or any material hazard outside routine handling (**310.AY–310.BF**).

These categories are examples of mandatory escalation, not an exhaustive permission to bind other risks. Rule 310 repeatedly requires the underwriting file to state the facts, information source, referral disposition, and any imposed conditions.

### Rule 900 appendix: separate referral lanes and thresholds

Rule 900 adds a referral matrix that must be applied alongside Rule 310. Its thresholds have different owners or purposes and should not be conflated:

- A reported loss **exceeding $25,000** goes to the designated **claims authority**; settlement activity outside delegated authority is not approved (**900.A**). This is distinct from Rule 310’s underwriting referral at **$100,000 or more**; a loss may therefore require claims and underwriting handling under their respective rules.
- Obtain **three years of loss history** before completing an eligibility decision; incomplete history is referred (**900.C**).
- Refer roof age **at or beyond 25 years** for declination processing; do not bind unless an authorized exception is recorded (**900.D**). This is a specific matrix instruction, not a general claim-settlement rule.
- Refer requested water-backup coverage **above $25,000** to underwriting authority and do not quote that limit as available while review is pending (**900.E**).
- Refer material application/inspection discrepancies, unrepaired damage, vacancy or unoccupancy indicators, business or rental activity, short-term rental, conflicting valuation, deferred maintenance, structural movement, unsafe water-feature controls, unclear animal exposure, adverse prior insurance, material omissions, identity or coverage-history problems, unclear or recurring loss causes, prior fire/smoke/heat or theft/vandalism damage, unrepaired systems, inactive protective devices, adverse inspection recommendations, unusual construction, unclear detached-structure use, emergency-access concerns, unverifiable mitigation, requested exceptions, and material post-bind changes (**900.F–900.AL**).

Rule 900’s instruction to refer does not authorize an underwriter to waive Rule 310 or accept a Rule 320 condition. Apply the strictest applicable control and preserve the separate disposition in the file.

## 3. Conditions that cannot be cleared — Rule 320

A referral is appropriate when an issue can still be evaluated or corrected under authorized direction. Rule 320 is different: **decline** a known condition that materially increases expected loss and cannot be corrected before binding (**320.1**). The manual expressly says such a condition cannot be cured through underwriting notes.

The non-clearable examples include:

- unrepaired structural or foundation damage, active movement or material cracking (**320.2–320.3**);
- unresolved roof damage, deterioration, leakage, missing covering, unsecured materials, or openings (**320.4–320.5**);
- active water intrusion, unrepaired plumbing failure, unsafe electrical or heating/fuel conditions, unsafe solid-fuel appliances, fire hazards, and unsafe fireplace/chimney/venting (**320.6–320.13**);
- unrepaired fire, mold, fungal, rot, moisture, exterior-envelope, deck, porch, balcony, stair, or railing damage (**320.14–320.17**);
- unsafe water features or recreational hazards, unacceptable animal exposure, and other foreseeable bodily-injury hazards (**320.18–320.21**);
- ongoing construction, demolition, major renovation, vacancy/neglect, unlawful occupancy, disputed possession, unresolved ownership, or unrepaired prior-loss damage (**320.23–320.27**);
- misrepresentation, altered records, material inconsistencies, refused access, or material information that cannot be obtained or verified (**320.28–320.30**);
- criminal activity, hazardous materials or contamination, fuel contamination, unstable ground, unresolved flood/drainage, failing slopes, immediate exterior threats, unrepaired weather damage, or restricted emergency access (**320.31–320.41**);
- inoperable or impaired protective systems, material protection gaps, unresolved replacement-cost or coinsurance concerns, commercial activity, unacceptable short-term occupancy, unapproved unverifiable occupancy, material neglect, unsupported professional repairs, or an unresolved material dispute (**320.42–320.53**).

For an unlisted condition that cannot be cleared before binding, Rule 320.54 requires referral rather than an unsupported acceptance. The resulting record should show the condition, source, evidence reviewed, why it could not be cleared, and the decline or referral disposition. A forecast landfall within **48 hours** is handled as a binding suspension for storm-exposed risks under **320.39**; it should not be mislabeled as a permanent decline without the separate underwriting basis.

## 4. What must be in the file before action

The account record or underwriting file must allow another reviewer to understand the decision without relying on memory, undocumented assumptions, or verbal approval. Before binding or completing a referred action, record at least:

- **Authority and transaction:** requested Coverage A limit, role/delegation used, active authority status, effective date, expiration/term where material, premium indication, payment status, selected deductible, and the final authority/risk review (**300.A–300.B**, **300.E**, **300.T**, **300.AA**, **300.AE–300.AG**, **300.BR**).
- **Material facts and sources:** identity, ownership/insurable interest, occupancy, location/territory, property condition, construction, valuation, protective features, loss and claim information, requested coverage, and the source or verification of each material fact (**300.F–300.R**, **300.AL–300.AS**, **300.AH**). Treat an inspection report as current for **12 months after receipt**, but refer when it is stale, incomplete, or cannot support the decision; review and document material findings and their resolution (**100.AJ–100.AL**).
- **Referral package:** the triggering condition, relevant facts and allegations, source documents, verification efforts, requested action, reason for referral, referral channel, disposition, approving authority, and any imposed conditions (**310.A–310.BF**, **900.A–900.AL**).
- **Approval and clearance:** express recorded approval—not silence or informal discussion—through an authorized channel, plus the approved terms, every condition, evidence that each condition was satisfied, and any re-referral when the terms or facts changed (**100.V–100.Z**, **300.X–300.Z**, **300.BN**, **300.BG–300.BI**).
- **Decline or suspension basis:** for Rule 320, the condition, source, inspection/images/reports or other evidence, why it could not be corrected before binding, and the decline action; for a temporary suspension, the event or information relied upon and the next controlled action (**320.1–320.54**).

The file should preserve material communications and supporting information. A referral transfers the decision for direction, not the responsibility to maintain an accurate record. Never bind a referred risk on an expectation that missing information, an intended repair, or later approval will make it acceptable.

## Quick distinctions

| Situation | Required treatment |
|---|---|
| Coverage A within the role’s limit, active delegation, complete facts, no trigger | Bind only after the final review and record the authority used. |
| Coverage A above the role’s limit or delegation unclear | Refer before binding; record the approving authority. |
| Rule 310 or Rule 900 referral trigger | Hold the applicable action pending recorded disposition; do not infer approval. |
| Condition can be resolved with reliable evidence or authorized corrective action | Obtain the evidence or direction, document clearance, and recheck terms. |
| Rule 320 condition cannot be corrected before binding | Decline and document; do not cure it with a note. |
| Guidance appears broader or narrower than the policy | Apply the contract and approved terms; escalate the discrepancy rather than treating the manual as coverage language. |

This page is operational guidance for disciplined underwriting action. It is not a policy form, does not promise coverage or payment, and cannot change the contract.
