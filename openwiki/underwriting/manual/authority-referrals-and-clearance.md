---
type: underwriting authority guide
title: Authority Referrals and Clearance
description: Practical guidance for deciding when a risk fits delegated underwriting authority, when it must be referred, and what must be verified before binding. Covers referral documentation, pending approvals, prior-loss review, and risk-control clearance.
tags: [underwriting, authority, referrals, clearance, risk selection]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---

# Authority Referrals and Clearance

Underwriting authority is permission to act within defined risk parameters; it is not permission to disregard policy language or established underwriting requirements. Bind only when the risk fits the authority available to the decision maker and the facts supporting that decision are sufficiently complete. A material exception, unresolved uncertainty, or condition requiring approval beyond the assigned role belongs in referral before binding.

## The decision path

```mermaid
flowchart TD
    A["Collect and verify material facts"] --> B["Does the risk fit delegated authority?"]
    B -->|Yes| C["Check required terms and risk controls"]
    B -->|No or uncertain| D["Prepare referral with facts and requested action"]
    D --> E["Obtain express authority decision"]
    E --> C
    C --> F["Are all conditions and clearances satisfied?"]
    F -->|Yes| G["Bind within approved authority"]
    F -->|No| H["Correct, defer, or decline; document disposition"]
```

*This flow shows the required progression from fact gathering through authority review and pre-bind clearance.*

## When to refer

Refer when material facts fall outside the expected underwriting profile, when the facts do not support a confident authority determination, or when the proposed action requires approval beyond the assigned authority. Referral is a request for direction, not a transfer of responsibility for an accurate file. Silence, delay, informal discussion, or an incomplete response does not constitute approval.

Referral does not itself guarantee coverage, payment, renewal, or any other outcome. The applicable policy terms remain controlling, and internal guidance cannot create, expand, restrict, or waive coverage obligations.

Common underwriting triggers include:

- a material deviation from approved appetite;
- unusual construction, occupancy, exposure, or disputed inspection information;
- a roof condition that may require a limitation, modified settlement treatment, or an exception;
- prior-loss information indicating an unresolved hazard, recurring condition, incomplete repair, or unexplained loss;
- material inconsistencies between applicant information and other available sources; and
- a protection or risk-control gap that prevents reliable evaluation.

The referral matrix gives a specific prior-loss threshold: review three years of available loss history, and refer when available information shows two paid property claims. That threshold does not replace cause-based judgment. Repeated water intrusion, leakage, seepage, backup, fire or electrical damage with uncertain cause, recurring security-related loss, liability or unsafe-operation loss, structural concerns, and incomplete corrective action are independently important referral signals.

## What a referral must contain

Obtain sufficient facts before seeking approval. State the decision requiring approval, the facts creating the concern, and the requested action. For prior losses, identify the date, cause, affected location or interest, payment status, repair or remediation status, and any recurrence concern. Present adverse information plainly; do not minimize, omit, or reframe it to fit authority. Preserve material communications and supporting evidence in the underwriting file.

A referral remains pending until the required underwriting review is complete and the authority decision is documented. Do not bind, issue, reinstate, or amend coverage to avoid a required referral. Communicate the need for review promptly and without promising an outcome. Follow the documented referral determination even if the applicant disputes the relevance of the information.

## Clearance before binding

Clearance is the final confirmation that the facts, authority decision, required terms, and risk controls are all satisfied. It is not a substitute for referral approval. Do not bind based on an expectation that missing information will later confirm eligibility, and do not waive a mandatory underwriting condition without documented authority.

For risk controls, record the condition reviewed, evidence relied upon, required correction or mitigation, and the resulting underwriting action. A material protection gap that prevents acceptable property evaluation must be declined and documented. Where wildfire or unmanaged vegetation is a concern, referral is required and acceptable access, vegetation, defensible condition, or clearance must be established before binding. Unsupported maintenance statements are not enough.

Roof and prior-loss clearance require particular care. Do not rely solely on a seller disclosure, listing description, or verbal representation for roof condition; record the source of roof age, condition, and repair confirmation. A conflict between inspection findings and application information that cannot be resolved requires referral. Completed repairs do not by themselves establish that the cause of a prior loss has been corrected.

## Accountability and records

Document the facts supporting every exception decision and make the rationale clear enough for another reviewer to understand the concern. Record whether the risk was accepted, referred, modified, deferred, or declined, together with the authority response and any conditions to be satisfied. Apply the same standard to new business, changes in exposure, and requests to resume coverage. Favorable account relationships, production considerations, or anticipated future improvements do not override a required referral.

For detailed authority rules, see [Binding Authority](../guidelines/binding-authority.md) and [Referral Authority](../guidelines/referral-authority.md). The underlying repository guidance is [binding-authority.md](../../../guidelines/authority/binding-authority.md), [referral-matrix.md](../../../guidelines/authority/referral-matrix.md), and [manual.md](../../../manuals/underwriting/manual.md).
