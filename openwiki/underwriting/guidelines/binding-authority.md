---
type: guide
title: Binding Authority
description: Internal controls for deciding when personal-lines risks may be bound, must be referred, or must be declined. Covers authority thresholds, prohibited conditions, evidence, approvals, and pre-bind recordkeeping.
tags: [underwriting, binding-authority, referrals, eligibility, risk-controls]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---
# Binding Authority

Binding authority is permission to accept an eligible risk only within the carrier’s delegated limits. It is an internal underwriting control, not a coverage grant: policy language and issued coverage terms control the insured’s rights. Apply the underwriting manual before binding, document the basis in the account record, and refer anything outside delegated authority or ordinary appetite.

## The binding decision

```mermaid
flowchart TD
    A["Collect current application and supporting information"] --> B["Verify material risk facts and authority"]
    B --> C{"Risk fits eligibility and delegated limits?"}
    C -->|"No, prohibited or uncorrectable"| D["Decline and document basis"]
    C -->|"No, reviewable exception or uncertainty"| E["Refer before binding"]
    C -->|"Yes"| F["Record conditions and approval"]
    F --> G["Issue binding confirmation only after review is complete"]
```

*This flow shows the required pre-bind path from verified facts to binding, referral, or declination.*

Before binding:

- Use current, reliable information and resolve material conflicts. Do not assume favorable facts that are not supported by the file.
- Confirm named insured, insurable interest, location, occupancy, property condition, loss history, premium treatment, deductible, requested limits, and active delegated authority.
- Do not bind a risk that requires referral. A pending referral is not approval; obtain the required approval through an authorized channel and retain its terms.
- Communicate approved conditions clearly and record how each condition will be satisfied. Do not remove or waive a mandatory condition to keep the risk within authority.
- Do not bind on a verbal assurance, informal practice, or expectation that missing information will later confirm eligibility. Unsupported, incomplete, or materially conflicting information requires verification or referral.

## Authority thresholds and required referrals

The underwriting manual establishes these explicit controls:

- **Coverage A:** refer new business above **$1,500,000** to senior underwriting. Do not issue binding confirmation until authority is recorded.
- **Roof age:** a roof at or beyond **25 years** is outside ordinary appetite and must be referred for declination processing. Do not bind unless an authorized exception is recorded. A roof at or above 15 years requires inspection findings before binding.
- **Water backup:** refer requested water backup coverage above **$25,000**. Do not quote the requested limit as available while review is pending.
- **Loss history:** obtain three years of loss history before completing eligibility review; refer incomplete history or a materially adverse pattern.
- **Property discrepancies:** refer material differences between application and inspection information, and do not resolve them without underwriting direction.
- **Unrepaired damage and occupancy:** refer unrepaired property damage, vacancy, or unoccupancy; do not continue standard handling until repair status or occupancy is confirmed.
- **Business or rental activity:** refer indications of business or unclear rental activity at the premises; do not bind personal-lines coverage until classification and exposure are reviewed.

These thresholds do not replace other product rules. A risk within a numeric limit still requires all applicable eligibility checks and may require referral for unusual complexity or unresolved uncertainty.

## Conditions that cannot be accepted routinely

Decline, rather than bind or wait for informal correction, when a known material loss-increasing condition cannot be corrected before binding. The manual specifically identifies unresolved structural damage, foundation movement or settlement, active roof leakage or missing roof covering, active water intrusion, unrepaired plumbing failure, unsafe electrical systems, unsafe heating or fuel conditions, unsafe solid-fuel appliances, and open fire hazards as unacceptable conditions. Suspected fraud, concealment, or intentional misrepresentation is also a decline concern and must be handled through carrier procedures before communicating a final adverse action.

Refer when a condition may be remediable but evidence is incomplete—for example, unclear roof condition, unresolved inspection findings, conflicting application data, unusual occupancy, catastrophe exposure, impaired protective systems, or a requested exception. Require credible correction evidence where the condition must be fixed; do not accept a promise that work will occur.

## Records and communication

The account record must state the facts reviewed, the authority used, the reason for acceptance, referral, or decline, and the person or unit taking the action. Preserve inspection material, loss history, photographs, repair evidence, correspondence, and approval terms that support the decision. Record conditions in the binder record and ensure the final Coverage A limit and other terms match the approved submission.

Do not represent that a risk is bound before authority review is complete. Do not alter required wording, add unapproved coverage, use manuscript language to avoid referral, backdate coverage to address a known loss, or make a coverage representation inconsistent with the policy. Internal guidance cannot expand coverage or override policy terms.

## Related guidance

For the mechanics of escalations and referred-risk handling, see [Referral Authority](referral-authority.md) and [Authority Referrals and Clearance](../manual/authority-referrals-and-clearance.md).

## Evidence basis

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/authority/binding-authority.md] file "../../guidelines/authority/binding-authority.md" does not exist. Fix the href or restore the target, then delete this comment. -->
This guide consolidates the general authority rules and referral matrix in the [underwriting manual](../../manuals/underwriting/manual.md) with the detailed binding-authority guidance in the [authority source](../../guidelines/authority/binding-authority.md).
