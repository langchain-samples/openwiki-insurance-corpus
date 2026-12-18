---
type: operational guide
title: Referral Authority
description: Underwriting referral matrix for delegated authority, escalation triggers, approval boundaries, and pre-bind clearance. Use it to decide when a risk may be handled routinely, when documented approval is required, and when binding must stop.
tags: [underwriting, referral, authority, clearance, escalation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---
# Referral Authority

Referral is a control point, not a hand-off of accountability. The underwriter remains responsible for the accuracy and completeness of the file, while an authorized reviewer supplies direction when the risk, requested action, or uncertainty exceeds routine authority.

This page summarizes the internal decision path. It does not create, expand, restrict, or waive coverage; applicable policy terms and authorized carrier direction remain controlling. Do not describe a referral outcome as a guarantee of coverage, payment, renewal, or claim resolution.

## Decision path

```mermaid
flowchart TD
    A["Gather current risk facts"] --> B["Check appetite and mandatory conditions"]
    B --> C{"Information complete and consistent?"}
    C -- "No" --> R["Refer for clarification or review"]
    C -- "Yes" --> D{"Within delegated authority?"}
    D -- "No" --> R
    D -- "Yes" --> E{"Mandatory referral or unusual complexity?"}
    E -- "Yes" --> R
    E -- "No" --> F["Document authority and clearance"]
    F --> G["Bind or take the approved action"]
    R --> H{"Authorized direction recorded?"}
    H -- "No" --> I["Do not bind or proceed"]
    H -- "Yes" --> J{"Conditions satisfied?"}
    J -- "No" --> I
    J -- "Yes" --> K["Record approval and take only approved action"]
```

*The flow shows the required progression from facts and eligibility through authority, referral, and documented clearance.*

## When referral is mandatory

Refer before binding or taking the affected action when any of these conditions applies:

- The requested exposure exceeds the authority assigned to the role. Do not split limits among related locations, schedules, or submissions to avoid referral.
- The requested Coverage A limit is unclear, inconsistent across the application, quote, and binder, or unsupported by reliable valuation information.
- A material fact is missing, conflicting, unverifiable, or inconsistent with the property, occupancy, operations, ownership, loss history, or requested coverage.
- A required underwriting condition cannot be satisfied, or someone requests that a mandatory condition be waived, removed, or replaced with special wording.
- The matter presents unusual complexity or a concern not addressed by standard underwriting practice, even if the stated limit appears within authority.
- A material change occurs after the original review, including a changed limit, classification, property characteristic, or other fact that could affect eligibility, pricing, terms, or authority.
- The file suggests misrepresentation, concealment, altered records, or an unresolved discrepancy. Record the facts without speculating about intent.
- The requested action involves a coverage interpretation, settlement, dispute, or other claim issue beyond the assigned authority; obtain the appropriate business-function review when underwriting and claims considerations overlap.

Referral does not cure an unacceptable risk. For example, the manual directs decline where material information cannot be obtained or verified, where prior damage remains unrepaired, where recurring loss causes remain unresolved, or where a material protection gap prevents acceptable evaluation. Document the basis and disposition rather than treating referral as permission to proceed.

## Authority boundaries

Delegated authority attaches to the exposure and facts actually reviewed—not to a later or informally described version of the risk. Under the authority matrix, a routine underwriter may bind Coverage A up to **$800,000**; a senior underwriter may bind up to **$1,500,000**. A request above the applicable limit requires approval before a binder is issued.

The limit must be evaluated with available valuation information. Do not bind an estimated or insufficient limit without resolution, use a decrease in another coverage to justify exceeding Coverage A authority, or treat a producer’s statement as company approval. A post-quote or post-bind increase requires a new authority determination and appropriate approval.

Authority also requires that the named insured and covered property match the reviewed submission, that standard approved terms are used, and that required conditions can be satisfied. Authority to bind a limit does not authorize ignoring unrelated underwriting concerns.

## Clearance requirements

A complete referral should state:

1. **The requested action:** what should be bound, changed, approved, waived, or otherwise decided.
2. **The material facts:** current information, valuation, inspection, loss, ownership, occupancy, and other facts relevant to the decision.
3. **The trigger:** the authority limit, uncertainty, condition, discrepancy, unusual feature, or change requiring review.
4. **The specific direction requested:** identify the decision the reviewer must make rather than sending a vague request.
5. **Supporting records:** retain the application, quote, inspection material, communications, valuation support, and other evidence used.

Use authorized channels and retain the response and approval basis in the account record. Silence, delay, informal discussion, or an incomplete response is not approval. Apply every approval condition exactly as authorized; if a condition cannot be satisfied, refer again and do not proceed under an assumed exception.

Before binding, confirm that the approved limit and conditions are entered accurately, the authority basis is documented, and the file contains the clearance. Do not represent that the risk is bound until the required review is complete.

## Practical file standard

Record decisions clearly and contemporaneously. Identify the person taking the action, the authority used, the facts relied on, the referral reason when applicable, the direction received, and confirmation that conditions were met. Preserve material communications and supporting information. A referral changes who supplies direction; it does not transfer responsibility for maintaining an accurate underwriting file.

For related binding exceptions and limit controls, see [Binding Authority and Exceptions](binding-authority.md). For the broader operating rules and referral handling, see [Underwriting Manual: authority, referrals, and clearance](../manual/authority-referrals-and-clearance.md).
