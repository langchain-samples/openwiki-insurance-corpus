---
type: coverage
title: Coverage Wiki Quickstart
description: Route a coverage, underwriting, or claims question from the issued policy record to the governing form line, coverage part, peril or subject, state overlay, workflow guidance, and final policy-assembly check. Use the linked authority pages to verify the governing edition and exact provisions before relying on an answer.
tags: [coverage, quickstart, policy-assembly, claims, underwriting, state-overlays]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---

# Coverage Wiki Quickstart

Use this page as a routing map, not as a coverage opinion. The safe path is to identify the issued policy and governing edition, choose the applicable form line, narrow the question by coverage part, then follow the relevant peril or subject and state overlay. Only after the contract question is resolved should you use claims or underwriting guidance for the operational decision.

## The short route

```mermaid
flowchart TD
    Q["Coverage question"] --> R["Identify issued policy record and effective wording"]
    R --> L["Select form line and governing edition"]
    L --> P["Select Coverage A to D or E to F"]
    P --> X["Select peril or subject"]
    X --> S["Apply effective state overlay"]
    S --> O{"Operational question remains?"}
    O -->|"Claim handling"| C["Claims workflow"]
    O -->|"Eligibility or action"| U["Underwriting workflow"]
    O -->|"No"| A["Cite assembled contract and decide"]
    C --> A
    U --> A
```

*This map routes a question through contract identification, coverage analysis, jurisdictional review, and the appropriate operational guidance without treating guidance as contract language.*

At every branch, record the policy number or equivalent record, policy term, form line, edition, declarations, effective endorsements, state, and the exact provision being applied. If the record, attachment, edition, or state is unclear, stop and resolve that uncertainty rather than substituting a current specimen or a familiar summary.

## 1. Start with authority and the issued policy

The repository has distinct source roles. The [repository README](../README.md) describes `forms/` and `bulletins/` as frozen authority, while `guidelines/` and `manuals/` are living guidance, `memoranda/` are filing interpretations, and `training/` is interpretation or education. The [coverage wiki instructions](INSTRUCTIONS.md) further distinguish contract language, regulatory requirements, internal guidance, memoranda, and training.

Use the source class that answers the question:

| If the question is about… | Start with… | Keep in mind |
| --- | --- | --- |
| What the policy covers, excludes, or requires | The issued base form and effective endorsement | The form wording and declarations control the contract. |
| A state notice, disclosure, deadline, or regulatory practice | The state bulletin and the applicable state amendatory form | A bulletin is regulatory authority; it does not silently amend an issued policy. |
| Whether a risk may be written, referred, or bound | Underwriting manual or guideline | Internal guidance constrains carrier action; it does not grant or remove policy coverage. |
| How a loss is investigated or settled operationally | Claims manual or guideline | Claims guidance directs handling; the policy and applicable law determine coverage. |
| What changed between editions | Filing memorandum plus both form editions | The memorandum explains; the form remains the authority if they differ. |
| How to understand a concept or perform a review step | Training or FAQ, then the controlling source | Training is not contract authority and cannot supply a missing limit, deductible, or obligation. |

For a particular policy, use the [policy assembly page](policy-assembly/editions-and-state-attachments.md) before relying on any comparison page. It explains how the issued base-form edition, declarations, effective endorsements, and state amendments compose the contract, and why a later edition does not automatically replace an older edition for an existing policy.

## 2. Route by form line

If the question is about product fit or the policy’s base structure, go to [Eligibility and Product-Line Selection](underwriting/manual/eligibility-and-product-lines.md) for the underwriting screen, then to the corresponding form-line page for contract terms:

- [HO-3 Form Line and Editions](coverage/forms/ho-3.md) — owner-occupied detached-dwelling line and its editions.
- [HO-4 Form Line and Editions](coverage/forms/ho-4.md) — tenant-contents line and its editions.
- [HO-5 Form Line and Editions](coverage/forms/ho-5.md) — comprehensive owner-occupied dwelling line and its editions.
- [HO-6 Form Line and Editions](coverage/forms/ho-6.md) — condominium unit-owner line and its editions.
- [DP-3 Form Line and Editions](coverage/forms/dp-3.md) — dwelling-property line and its editions.

Do not infer contract coverage from the product-selection result. The underwriting page itself separates eligibility from coverage: after selecting a line, verify the governing edition, declarations, endorsements, definitions, insuring agreements, exclusions, conditions, and applicable law.

## 3. Route by coverage part

The instructions organize coverage questions by part before peril or subject. Use the cross-line maps as the first contract destination:

- [Coverage Parts A through D](coverage/parts/property-a-d.md) — dwelling, other structures, personal property, and loss of use. Use this for a property item, contents, additional living expense, fair rental value, or a limit/settlement question.
- [Coverage Parts E and F](coverage/parts/liability-e-f.md) — personal liability and medical payments. Use this for bodily injury, property damage liability, defense, medical payments, or Section II limits and exclusions. Confirm the line first: the seeded DP-3 edition has no Coverage E/F insuring agreements.

Then open the form-line page and exact form provision for the governing edition. The cross-line pages are maps, not substitutes for the policy record, declarations, endorsements, state wording, or applicable law. When a concept page compares lines or editions, check every variant that could apply; the instructions treat line and state as organizing axes and require coverage concepts to account for the corpus’s form, edition, and state variations rather than silently generalizing from one HO-3 edition.

## 4. Route by peril or subject

After selecting the coverage part, use the subject page that matches the reported cause, property, limit, or condition. These pages compare form and edition differences and point back to the operative provisions:

### Common peril and exclusion questions

- [Water Damage Exclusions and Limited Write-Backs](coverage/perils/water-damage.md)
- [Water Backup and Sump Discharge or Overflow](coverage/perils/water-backup.md)
- [Fungi, Wet or Dry Rot, and Bacteria](coverage/perils/fungi-and-bacteria.md)
- [Earthquake Coverage and Mandatory Offers](coverage/perils/earthquake.md)
- [Wind, Hail, Hurricane, and Named-Storm Deductibles](coverage/perils/wind-hail-deductibles.md)

Use the applicable base-form exclusion and endorsement together. The subject-page summary cannot decide whether an endorsement was actually attached or whether a state amendment changes the result.

### Property, interest, limit, and settlement questions

- [Other Structures, Additional Interests, and Rental Property](coverage/property/additional-structures-and-insured-interests.md) — Coverage B classification, additional interests, rental structures, and related endorsements.
- [Personal Property Limits, Increased Limits, and Scheduling](coverage/property/personal-property-limits-and-scheduling.md) — Coverage C special limits, increased limits, and scheduled property.
- [Loss Assessment Coverage](coverage/property/loss-assessment.md) — association or unit-owner assessments and endorsement editions.
- [Ordinance or Law Coverage](coverage/conditions/ordinance-law.md) — increased repair or replacement costs required by ordinance or law.
- [Roof Surfacing Settlement](coverage/settlement/roof-settlement.md) — actual-cash-value schedules, roof age and condition, repair or replacement, and deductible interaction.
- [Incidental Business, Farmers Liability, and Personal Injury](coverage/liability/incidental-business-and-personal-injury.md) — Section II business pursuits, farmers liability, personal injury, and endorsement changes.

If more than one peril or subject is implicated, follow each relevant page and reconcile the provisions in the assembled policy. Do not let a write-back for one exclusion imply that neighboring exclusions were also removed; the instructions require documenting those relationships separately.

## 5. Apply the state overlay

Once the form line, edition, coverage part, and subject are known, open the overlay for the state in which the policy or insured property is situated. State pages reconcile bulletins, amendatory forms, effective dates, supersession, disclosures, and operational boundaries:

- [California](state-overlays/california.md)
- [Colorado](state-overlays/colorado.md)
- [Florida](state-overlays/florida.md)
- [Illinois](state-overlays/illinois.md)
- [Louisiana](state-overlays/louisiana.md)
- [New York](state-overlays/new-york.md)
- [North Carolina](state-overlays/north-carolina.md)
- [Texas](state-overlays/texas.md)

A state overlay does not make every policy in that state identical. Confirm the attached amendatory edition and its effective date. Read a bulletin for the regulatory duty it imposes, and read the attached amendatory form for the contractual change it actually makes. Keep state underwriting guidance separate from both.

## 6. Route the operational question

### Claims

For a reported loss, begin with [Claims Intake, Investigation, and Mitigation](claims/manual/intake-investigation-and-mitigation.md). It provides the handling sequence from first notice and acknowledgment through causation, evidence preservation, mitigation, coverage review, valuation, communication, payment, and closure, while directing the handler back to the policy terms and endorsements.

Use the claims area for the operational subject after the contract route is clear:

- [Liability Claim Handling](claims/guidelines/liability-claim-handling.md) for bodily injury, property damage, defense, settlement, authority, and recovery.
- [Mold Claim Handling](claims/guidelines/mold-claim-handling.md) for fungi, wet or dry rot, bacteria, mitigation, valuation, and escalation.
- [Roof Claim Handling](claims/guidelines/roof-claim-handling.md) for cause, age, condition, actual-cash-value scheduling, documentation, and escalation.
- [Water Loss Handling](claims/guidelines/water-loss-handling.md) for source, path, mitigation, coverage, valuation, payment, and referral.
- [Claims Conditions, Authority, and State Operations](claims/manual/conditions-authority-and-state-operations.md) for claim duties, adjuster authority, proof, appraisal, suit, prompt payment, catastrophe operations, and state constraints.
- [Liability, Specialty Claims, and Recovery](claims/manual/liability-specialty-and-recovery.md) for liability, condominium and dwelling-property claims, scheduled property, subrogation, salvage, and complex referrals.
- [Property Perils and Loss Types in Claims](claims/manual/property-perils-and-loss-types.md) for fire, smoke, theft, weather, water, mold, loss of use, condominium, dwelling-property, ordinance-or-law, and scheduled-property handling.

Claims guidance is not a coverage grant, denial basis, or replacement for the controlling policy text. Keep the reported facts, observations, coverage analysis, and damage evaluation distinct.

### Underwriting

For a new-business, renewal, endorsement, deductible, inspection, or authority question, start with [Eligibility and Product-Line Selection](underwriting/manual/eligibility-and-product-lines.md), then use the matching manual or guideline:

- [Underwriting Authority, Referrals, and Clearance](underwriting/manual/authority-referrals-and-clearance.md)
- [Binding Authority and Exceptions](underwriting/guidelines/binding-authority.md)
- [Referral and Authority Matrix](underwriting/guidelines/referral-authority.md)
- [Endorsement Attachment and Deductible Options](underwriting/manual/endorsements-and-deductibles.md)
- [Inspections and Underwriting Records](underwriting/manual/inspection-and-records.md)
- [Liability Hazards, Prior Losses, and Occupancy](underwriting/manual/liability-losses-and-occupancy.md)
- [Construction, Roof, Water, and Property Risk](underwriting/manual/property-and-water-risk.md)
- [Renewal, Cancellation, and Nonrenewal](underwriting/manual/renewal-and-adverse-action.md)
- [Underwriting State Exceptions](underwriting/manual/state-exceptions.md)
- [Rating Inputs and Adjustments](underwriting/rating/inputs-and-adjustments.md)

Use the state-specific appetite page only after the relevant state overlay and manual rule are identified: [California](underwriting/guidelines/california-appetite.md), [Florida](underwriting/guidelines/florida-appetite.md), [Louisiana](underwriting/guidelines/louisiana-appetite.md), [New York](underwriting/guidelines/new-york-appetite.md), [North Carolina](underwriting/guidelines/north-carolina-appetite.md), and [Texas](underwriting/guidelines/texas-appetite.md). An appetite rule can constrain what the carrier writes; it cannot alter the contract or turn a noncontractual threshold into a claim-settlement term.

## 7. Finish with a defensible citation

Before answering, return to [Policy Assembly: Editions, Endorsements, and State Attachments](policy-assembly/editions-and-state-attachments.md) and verify:

1. the issued policy and effective period;
2. the base form line and edition that governed when the policy was issued;
3. the declarations, limits, deductibles, and schedules;
4. every effective endorsement and state amendatory form, including its edition and completed selections;
5. the exact form section, exclusion, condition, or endorsement provision that controls; and
6. any bulletin, manual, memorandum, or training source used for regulatory, operational, or explanatory context, clearly labeled as noncontractual where appropriate.

Cite the governing form or attached endorsement with a narrow section and line range. Use a memorandum to explain an edition change, not to replace the edition. If sources conflict, do not resolve the ambiguity by assuming the latest document wins: document the competing provisions and escalate according to the applicable workflow.

## Quick decision table

| Question | Route first | Then verify |
| --- | --- | --- |
| Which product fits this risk? | [Eligibility and Product-Line Selection](underwriting/manual/eligibility-and-product-lines.md) | Issued form line, governing edition, declarations, and effective attachments. |
| What property or benefit is involved? | [Coverage Parts A through D](coverage/parts/property-a-d.md) | Form-line provision, limit, deductible, exclusions, conditions, and settlement terms. |
| Is this liability or medical payments? | [Coverage Parts E and F](coverage/parts/liability-e-f.md) | Section II of the governing HO edition, declarations, and endorsements. |
| Is the cause water, roof, mold, earthquake, or storm? | Relevant [peril pages](coverage/perils/water-damage.md) | The exact exclusion, write-back, deductible, and state wording. |
| Does a state rule or amendment matter? | The applicable [state overlay](state-overlays/florida.md) | Bulletin scope and date, attached amendatory edition, and policy effective date. |
| What must the handler do next? | [Claims intake](claims/manual/intake-investigation-and-mitigation.md) or the applicable underwriting manual | Internal authority and workflow, without treating it as contract language. |
| How do the documents fit together? | [Policy assembly](policy-assembly/editions-and-state-attachments.md) | Issued wording, attachments, exact citations, and unresolved conflicts. |
