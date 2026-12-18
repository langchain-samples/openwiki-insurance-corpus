---
type: claims-guidance
title: Claims Intake, Investigation, and Mitigation
description: A workflow for receiving, acknowledging, investigating, evaluating, communicating, and closing property claims. It separates reported facts, observed evidence, internal guidance, and controlling policy language while identifying key deadlines, mitigation rules, and authority thresholds.
tags: [claims, intake, investigation, mitigation, coverage, valuation, claim-closure]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
  - id: openwiki-source-fe5cf28f9b15285dd496cba1
    resource: repo://guidelines/claims/water-loss-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-8460fe3c58470ce6ec8d9b51
    resource: repo://training/choosing-the-governing-edition.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Claims Intake, Investigation, and Mitigation

This page describes the common property-claim lifecycle. It is organized by work sequence rather than by manual chapter. Use the [Property Claims Handling Manual](../../../manuals/claims/manual.md) for internal handling controls, the [HO-3 2024-03 form](../../../forms/HO/MS/HO-3/2024-03.md) for an example of controlling policy language, and the related [roof](../guidelines/roof-claim-handling.md) and [water-loss](../guidelines/water-loss-handling.md) guidance for peril-specific handling.

## How to read this page

Four kinds of information are deliberately separated:

- **Reported facts** are what the insured, claimant, representative, contractor, or other source says happened. Record the source and do not silently convert an allegation into a finding.
- **Observed facts** are what the handler or qualified resource documents through inspection, photographs, records, measurements, or other evidence. Record what was inspected and what could not be inspected.
- **Guidance** is an internal handling aid. The roof and water guides expressly say they do not create, expand, restrict, or replace coverage.
- **Controlling policy language** is the issued policy, declarations, endorsements, and applicable law. The policy controls the coverage decision. For edition-selection practice, see [Choosing the Governing Edition](../../../training/choosing-the-governing-edition.md).

A contractor estimate, inspection report, or claim note can be important evidence, but it is not by itself a coverage decision. Coverage, damage scope, valuation, and authority must remain distinct file questions.

## Lifecycle at a glance

```mermaid
stateDiagram-v2
    [*] --> Reported
    Reported --> IntakeComplete: open record and acknowledge
    IntakeComplete --> Investigating: assign and preserve
    Investigating --> CoverageReview: establish cause and scope
    CoverageReview --> ReadyForDecision: policy and facts support position
    ReadyForDecision --> Disposition: communicate and pay within authority
    Disposition --> Closed: resolve material issues
    Investigating --> Reopened: material new evidence
    Disposition --> Reopened: supported supplemental issue
    Closed --> Reopened: handling error or new material information
    Reopened --> Investigating
```

*This lifecycle shows the ordinary progression from notice through investigation, disposition, closure, and evidence-based reopening.*

## 1. Receive and triage the notice

### Open the record on the allegation, not on formal wording

Treat any communication that asserts property damage, loss, or a request for benefits as a claim notice. Open the claim record when the information is received; capture the source, substance, claim identifier, assigned handler, reported location, date of loss, and circumstances. Formal claim language is not required. This is an intake rule, not a finding that coverage exists.

At first contact, collect and preserve:

- the reporting party, relationship to the property, contact method, communication preference, language or accommodation need, and any representative authority;
- the location, reported date, discovery date, alleged cause, affected property, and immediate consequences;
- whether emergency services, restoration vendors, contractors, public authorities, or another insurer or responsible party is involved;
- whether the property is occupied, vacant, inaccessible, or unsafe;
- whether cleanup, demolition, disposal, temporary repairs, or permanent repairs have started; and
- immediate hazards, ongoing water entry, structural instability, fire-origin concerns, suspected criminal activity, contamination, or other facts requiring specialist escalation.

Use neutral questions. Preserve the claimant's account as a **reported fact** and label unverified items. Do not classify the cause as covered, excluded, sudden, gradual, or otherwise resolved during intake merely because the first description sounds plausible.

### Acknowledge and set expectations

Acknowledge receipt without promising coverage, payment, repair approval, or a result. The manual's prompt-payment control requires acknowledgment within **15 days** of receipt; retain the acknowledgment and delivery record. Open the prompt-payment diary immediately and identify the governing state standard at intake.

Explain the next steps in plain language: who is handling the claim, what information is needed, whether inspection is expected, and how to communicate. Confirm identity and representative authority before disclosing material claim information. Record material verbal contacts, electronic communications, requests, responses, and follow-up dates in chronological order.

If known facts create a potential coverage defense or condition issue, refer it for review. The manual requires an approved reservation-of-rights letter within **10 days** when a reservation is needed. A reservation preserves the investigation; it is not an acceptance, denial, or payment commitment. Continue necessary mitigation and fact gathering unless authorized direction says otherwise.

### Triage safety and specialist needs

Safety and emergency response take priority over inspection speed. Escalate structural instability, unsafe roof access, electrical exposure, active fire or weather conditions, suspected fraud or altered evidence, contamination, environmental concerns, and technically disputed causation. Do not provide an engineering, legal, construction, environmental, or medical opinion unless qualified and authorized.

Close intake activity only after the record contains the reported facts, acknowledgment status, assigned handler, outstanding actions, and required referrals. If responsibility transfers, give the receiving handler a summary of material facts, reservations, communications, and pending work and preserve the transfer acknowledgment.

## 2. Verify the policy, edition, and authority to act

Before stating a coverage position or authorizing payment, verify the policy in force for the reported loss, the insured location and property interest, declarations, limits, deductibles, endorsements, and the issued wording that governs. Do not rely on a familiar form title, quote, specimen, system summary, or a different renewal edition. Read an endorsement with the base wording it changes, and escalate conflicting or incomplete policy records rather than guessing.

The [2024-03 HO-3 form](../../../forms/HO/MS/HO-3/2024-03.md) illustrates the controlling-policy boundary: it says coverage is for direct physical loss to covered property caused by a covered peril, subject to policy terms and limits; it also says coverage is determined from facts, policy terms, and applicable law, and that investigation or payment does not waive a policy term. The form is an example, not a substitute for verifying the actual issued policy and edition.

The policy's post-loss duties are operationally important. In the example form, the insured must give prompt notice, protect the dwelling from further damage, preserve damaged property for inspection, provide access, cooperate, and provide requested records. Permanent repairs that may affect coverage or amount require consent, while reasonably necessary emergency measures may proceed. A sworn proof of loss may be required within the period stated by the policy. These duties do not turn internal guidance into contract language; apply the actual governing form and endorsements.

Use the [authority and state operations page](./conditions-authority-and-state-operations.md) when a state-specific requirement, role restriction, or approval path controls. Internal authority does not amend coverage or permit an unsupported representation.

## 3. Preserve evidence and arrange a safe investigation

### Preserve before conditions change

Tell the claimant to take reasonable protective action when safe, but do not direct unnecessary permanent work. Request preservation of damaged components, failed pipes, hoses, valves, appliance parts, roof materials, removed materials, photographs, estimates, invoices, statements, reports, and relevant communications. If safety or lawful disposal requires removal, preserve photographs, records, samples, and custody information where practical.

The [HO-3 policy duties](../../../forms/HO/MS/HO-3/2024-03.md) distinguish emergency protection from permanent repairs: protect against further damage, keep receipts, preserve property for inspection, and obtain consent before permanent work that could affect coverage or amount. The internal manual likewise says not to authorize disposal or release of material evidence before the inspection need concludes.

### Inspect what can establish cause, scope, and condition

Arrange inspection promptly when it is necessary. Verify the loss location first, coordinate authorized access, and never direct unsafe entry. Give the inspector reported facts and access information, not a desired coverage conclusion. Use a qualified field resource or expert when ordinary adjustment cannot resolve cause, structural condition, repairability, valuation, or code impact.

The inspection plan should address the reported damage and connected areas, not only the first visible symptom:

- **Water:** identify source and entry path; inspect before demolition when possible; inspect adjacent rooms and connected assemblies for migration; distinguish the failed component from resulting damage; verify drying before reconstruction or closure.
- **Roof:** inspect surfacing, decking, framing, flashings, vents, gutters, roof-mounted features, attic, ceilings, walls, insulation, and interior water paths as relevant; compare damaged and undamaged areas; obtain weather, repair, age, and prior-loss information when material.
- **All property claims:** record what was inspected, what was inaccessible, when it was inspected, who supplied each material fact, and whether a finding is reported, observed, or expert opinion.

An estimate or contractor recommendation is evidence to evaluate, not an instruction to accept scope or causation. Reinspect when new evidence, completed mitigation or tear-off, a disputed condition, or supplemental damage may materially change the decision. Do not reinspect merely to repeat a completed review without a claim-related reason.

### Analyze causation without collapsing competing causes

Determine what happened, when it happened, how the damage developed, and which property was physically affected. Compare reported facts with observed facts, photographs, weather or service records, prior repairs, prior claims, expert opinions, and physical pathways. Identify competing explanations and explain why one is supported or why further review is necessary.

For water losses, the manual requires the source and entry path to be established before a coverage position. Separate plumbing discharge, drain or sewer backup, sump or overflow, surface water, seepage, roof entry, and other external water movement. Sudden discovery is not by itself proof of a sudden event; repeated leakage and progressive deterioration require duration analysis.

For roof losses, distinguish a covered event-created opening or physical damage from wear, deterioration, installation defects, faulty workmanship, prior damage, and maintenance conditions. Interior staining alone does not establish the timing or cause of roof damage. The roof and water guidance both require the file to connect the interior consequence to the supported source and policy terms.

If evidence is materially conflicting, technically complex, altered, concealed, or unavailable, refer for specialist or supervisory review. Continue reasonable property protection while the issue is reviewed. Do not accuse a party of fraud based only on an inconsistency; document the factual indicator and use the designated process.

## 4. Mitigate without converting mitigation into a coverage promise

Mitigation protects property and preserves a fair investigation; it does not decide coverage. Separate emergency stabilization, drying, extraction, temporary covering, access, and debris handling from permanent repair, replacement, renovation, betterment, and code upgrade work. Review invoices and work records for relation to the reported loss, reasonable quantities, equipment use, affected areas, and authorized scope.

### Water-loss control

For covered water intrusion affecting insured property, the manual requires mitigation to begin within **3 days after discovery**. Communicate the expectation promptly, document the discovery and start dates, and record any safety, access, or other reason for delay. Authorize reasonable emergency drying, extraction, stabilization, and protection when necessary, while referring contaminated water, sewage, mold, unsafe occupancy, or uncertain source conditions for qualified handling.

Inspect before demolition when conditions permit. If emergency work precedes inspection, preserve representative evidence and evaluate whether the work was reasonable under the circumstances. Separate the cost to repair a failed or deteriorated component from resulting damage, and separate emergency charges from reconstruction. Do not approve elective upgrades, generalized renovation, or unsupported full-system replacement.

### Roof-loss control

For a roof claim, the insured may incur emergency repair expense up to **$5,000 without prior approval** when immediate action is needed to protect covered property. Document the emergency condition, work performed, invoice or receipt, and whether the work was temporary protection or permanent repair. Require advance review when work exceeds available authority or appears unrelated to mitigation. Do not treat the $5,000 rule as coverage confirmation or as authority for permanent replacement.

Do not require permanent roof repairs before necessary inspection unless delay would cause greater damage. Temporary protection may be appropriate; permanent repair remains subject to the governing policy, supported scope, and applicable authority.

## 5. Evaluate coverage, scope, and valuation separately

Use a three-part decision record:

1. **Coverage:** Does the verified property and cause fall within the issued policy, subject to exclusions, limitations, conditions, endorsements, and applicable law?
2. **Scope:** What physical damage was caused by that event, and what is reported but unverified, preexisting, maintenance-related, betterment, or unrelated?
3. **Valuation:** Given the covered scope, is repair, restoration, or replacement reasonable under the applicable loss-settlement terms? What deductible, limit, sublimit, depreciation, condition adjustment, code treatment, or other restriction applies?

The example HO-3 form provides the controlling concepts: replacement cost is limited to like kind and quality and does not include increased value or undamaged property; the policy may pay repair or replacement cost subject to the limit; ordinance-or-law costs and improvements are limited unless separately covered; and faulty workmanship or maintenance is excluded while an otherwise covered ensuing loss may remain covered. Apply the actual form and endorsements, not these examples by analogy.

For roof claims, verify roof age and condition from credible records rather than relying only on a contractor statement. Apply any applicable roof schedule, settlement floor, insured-to-value requirement, matching treatment, or ordinance-or-law provision only after confirming that the governing edition and policy terms call for it. For water claims, distinguish drying and restoration from permanent reconstruction, failed-component cost, microbial or contamination treatment, and unrelated prior conditions.

Use credible estimates, pricing, photographs, invoices, repair status, completion evidence, and expert findings. Apply the deductible after the covered amount is established, not as a substitute for coverage analysis. Identify mortgagees, lienholders, additional insureds, and other verified interests before directing payment. Preserve recovery, salvage, contribution, and subrogation opportunities; do not dispose of failed parts or release responsible parties prematurely.

## 6. Communicate, decide, and pay within authority

Before communicating a position, reconcile the policy edition, reported and observed facts, causation analysis, scope, valuation, deductible, limits, payment history, and unresolved issues. Explain accepted, denied, limited, or unresolved components in claim-specific language. A partial denial must identify the observed or supported condition and the applicable policy basis; a reservation must not be described as a final decision.

The prompt-payment workflow requires:

- identify the applicable state standard at intake and maintain a prompt-payment diary;
- review and request only material information needed for coverage, valuation, or adjustment;
- treat the claim as ready when requested material information is available, rather than waiting for immaterial items; and
- **accept or reject within 30 days after receiving the requested items**, issuing a clear written disposition and retaining proof of delivery.

If the claim is partly undisputed and partly disputed, issue undisputed payment promptly when coverage and amount are established, while continuing the material investigation of the disputed portion. Do not imply that an inspection, estimate, advance, or partial payment resolves every issue.

Authority is a separate control from coverage. An evaluated amount **above $25,000** must be referred to designated authority before committing the carrier to settlement or payment. Obtain required approval for any offer, payment, denial, settlement, release, or other communication beyond assigned authority; do not split transactions to avoid a referral. Document the evaluated exposure, approval request, authority granted, payee and interest review, and payment basis.

## 7. Close deliberately, and reopen when the record changes

Before closure, confirm that the file contains:

- the reported loss, parties, policy and governing-edition review, and chronology;
- acknowledgment, reservation if applicable, material requests and responses, inspection assignments and findings, photographs, reports, and expert materials;
- the cause and coverage analysis, covered and noncovered scope, valuation, deductible, limits, payments, and payment recipients;
- mitigation and repair records, preservation or disposal decisions, recovery or subrogation review, and material communications; and
- the final written disposition, any remaining responsibility, and the basis for closure.

Close only after material coverage, causation, damage, mitigation, payment, communication, and investigation issues are resolved or explicitly transferred. A closed file must explain how the reported event was classified and resolved; closure is not a substitute for completing the investigation.

Reopen or reassess when credible new information, supported supplemental damage, a handling error, a changed causation or duration finding, or a material scope or valuation issue could affect the outcome. Compare the new evidence with the prior record, document the reason for reopening, and follow the same policy, authority, and communication controls.

## Quick control checklist

- [ ] Claim record opened from the first loss or benefit communication.
- [ ] Reported facts are labeled and separated from observations and expert opinions.
- [ ] Acknowledgment sent within **15 days**; prompt-payment diary and jurisdiction recorded.
- [ ] Reservation of rights issued within **10 days** when required and approved.
- [ ] Policy status, governing edition, declarations, endorsements, limits, and deductibles verified.
- [ ] Safety, access, preservation, inspection, and specialist needs addressed.
- [ ] Covered water mitigation tracked to the **3-day** control; roof emergency protection tracked to the **$5,000** no-prior-approval threshold.
- [ ] Coverage, causation, scope, valuation, and payment are separately supported.
- [ ] Exposure above **$25,000** referred before settlement or payment commitment.
- [ ] Accept/reject disposition issued within **30 days after requested items are received**.
- [ ] Undisputed payment, recovery rights, interested parties, and final communications reviewed.
- [ ] Closure rationale recorded, with reopening path for material new information.
