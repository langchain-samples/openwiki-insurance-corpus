---
type: operational claims standard
title: Claims Conditions, Authority, and State Operations
description: Operational rules for applying policy conditions, delegated authority, deadlines, documentation, escalation, and state-specific prompt-payment requirements during property claim handling.
tags: [claims, authority, deadlines, documentation, escalation, state-operations]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-3bd145be9dd2d256294b3e9a
    resource: repo://bulletins/NC/ncdoi-2021-06-claims-handling.md
  - id: openwiki-source-d2d0e0eee59ab93741467060
    resource: repo://bulletins/TX/b-2019-02-prompt-payment.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---

# Claims Conditions, Authority, and State Operations

This page is the operating layer between a reported loss and a defensible claim decision. The handler must keep four questions separate: what the policy requires, what facts have been established, who may decide, and when the next action is due. The claim file is the controlling record for those answers.

## Operating model

```mermaid
flowchart TD
    A["Receive loss report"] --> B["Open file and prompt-payment diary"]
    B --> C["Confirm jurisdiction and policy"]
    C --> D["Assign handler with suitable authority"]
    D --> E["Investigate cause and damage"]
    E --> F{"Material information available?"}
    F -- "No" --> G["Request only relevant information"]
    G --> H["Monitor deadline and escalate risk"]
    H --> E
    F -- "Yes" --> I["Evaluate coverage and amount"]
    I --> J{"Within authority and clear?"}
    J -- "No" --> K["Escalate for specialist or supervisory review"]
    K --> I
    J -- "Yes" --> L["Accept, deny, or partially resolve"]
    L --> M["Pay undisputed amount and explain position"]
    M --> N["Document decision and monitor remaining issues"]
```

This flow shows the required control points from intake through disposition.

### Conditions and coverage positions

A condition is not a shortcut to denial. Review the applicable policy language and determine whether the condition actually applies to the facts before relying on it. Investigation is not acceptance of coverage, and an estimate is not a coverage decision; keep coverage analysis and damage evaluation distinct. Requests for cooperation, inspections, proofs, or other materials must be reasonably necessary, tied to coverage, valuation, or adjustment, and explained when their purpose is not obvious. Do not repeatedly request information already in the file. [Claims manual](../../../manuals/claims/manual.md) §§ 1.F, 1.I–1.M, 12.6–12.16.

A coverage communication must be claim-specific and supported by the policy record and verified facts. Acceptance, denial, reservation of rights, partial payment, or limitation should identify the material policy basis and facts; do not imply coverage or denial before the record supports the position. A partial disposition must distinguish accepted damage from damage still disputed or under review. NC expressly requires policy provisions to be identified before a denial or limitation and a written explanation of the policy language and material facts; Texas likewise requires investigation before denial and an explanation for unavailable or limited coverage. [NC bulletin](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L20-L39) [TX bulletin](../../../bulletins/TX/b-2019-02-prompt-payment.md#L20-L39)

### Authority and escalation

Record the assigned role and authority restrictions in the file. Personnel must have authority, qualifications, and approvals appropriate to their duties; internal approval layers must not become an avoidable delay. The manual requires referral of evaluated losses above $25,000 before settlement or payment, approval for commitments exceeding assigned authority, and no splitting of activity to evade a referral. Escalate ambiguous coverage, unusual facts, significant disputes, specialized issues, complaints, threatened litigation, regulatory inquiries, or any deadline at risk. [Claims manual](../../../manuals/claims/manual.md#L9-L14) [Claims manual](../../../manuals/claims/manual.md#L3959-L3978) [NC bulletin](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L30-L39) [TX bulletin](../../../bulletins/TX/b-2019-02-prompt-payment.md#L28-L39)

Delegation does not transfer responsibility. North Carolina states that the insurer remains responsible for employee, adjuster, producer, administrator, vendor, or other representative activity; Texas applies the same rule to managing general agents, third-party administrators, adjusters, and representatives. Vendor work must be reviewed when it materially affects coverage, valuation, or payment. [NC bulletin](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L7-L18) [TX bulletin](../../../bulletins/TX/b-2019-02-prompt-payment.md#L7-L18)

### Deadline and payment controls

At intake, record the receipt time, identify the governing state standard, open a prompt-payment diary, and assign its owner. Acknowledge within the applicable period, track when requested material information arrives, and treat the claim as decision-ready when the material information needed for resolution is available—not when immaterial items remain outstanding. Escalate before a deadline is missed. The internal manual states a 15-day acknowledgment and a 30-day accept-or-reject target after requested items are received; use the controlling state overlay or current legal guidance when it differs. [Claims manual](../../../manuals/claims/manual.md#L3951-L3985) [Claims manual](../../../manuals/claims/manual.md#L4007-L4022)

Pay an undisputed amount when due without conditioning it on resolution of another disputed portion. Explain deductions, limitations, and the purpose of the payment. North Carolina and Texas both prohibit withholding an undisputed amount merely because another part remains under review. [NC bulletin](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L27-L35) [TX bulletin](../../../bulletins/TX/b-2019-02-prompt-payment.md#L27-L35)

## State-specific handling

| State | Operational emphasis |
|---|---|
| **North Carolina** | Apply standards across receipt, investigation, evaluation, communication, settlement, denial, payment, and documentation. Maintain written procedures, supervision, material claim records, clear written explanations for denials, limitations, and reservations, and escalation for complex coverage or material consumer impact. Preserve material oral communications and electronic communications in the file. [NC bulletin](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L4-L18) [NC bulletin](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L20-L39) |
| **Texas** | Maintain receipt records and a claim file, acknowledge claim communications, request only relevant information, investigate diligently, and issue a clear accept/reject communication. The bulletin specifies acknowledgment no later than 15 days and acceptance or rejection within 15 business days after all reasonably requested items are received; verify the controlling Texas requirement before operational use. [TX bulletin](../../../bulletins/TX/b-2019-02-prompt-payment.md#L50-L62) |

State overlays should be consulted when a state-specific deadline, notice form, policy condition, or payment rule controls. Do not use this page to infer coverage thresholds or policy limits: apply the policy and applicable law, and escalate conflicts rather than silently choosing the more convenient rule.

## File and communication standard

The file must show the receipt event, jurisdiction, policy information, parties and authority, requests and their purpose, investigation, chronology, coverage analysis, valuation, approvals, communications, payments, denials, and unresolved items. Material oral communications require contemporaneous notes; preserve delivery method and date for notices. Keep nonpublic personal information restricted to legitimate business needs.

Before closing, resolve material issues and verify that pending conditions, payment obstacles, recovery interests, complaints, and deadlines have owners. Reopen the file when material new information requires further handling, and document the reason. Transfers require a complete handoff identifying pending issues and active prompt-payment obligations. [Claims manual](../../../manuals/claims/manual.md#L4039-L4040) [NC bulletin](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L20-L39) [TX bulletin](../../../bulletins/TX/b-2019-02-prompt-payment.md#L20-L39)

When in doubt, preserve the evidence, avoid an unsupported coverage statement or unauthorized commitment, and escalate with a concise statement of the issue, deadline, authority gap, and requested direction.
