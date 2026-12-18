---
type: underwriting-guidance
title: Referral and Authority Matrix
description: Internal, noncontractual guidance for deciding when underwriting or claims matters may be bound, declined, endorsed, paid, or settled within delegated authority. Summarizes approval thresholds, referral triggers, uncertainty handling, required facts, timing, and file documentation.
tags: [underwriting, authority, referrals, claims, approvals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---

# Referral and Authority Matrix

## Status and scope

<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L10-L45] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/authority/binding-authority.md#L9-L22] file "../../guidelines/authority/binding-authority.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L9-L45] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
This is an internal underwriting and claims operating aid, not an insurance contract. It must not create, expand, restrict, or waive coverage; applicable policy terms and approved carrier processes control. A person may bind, decline, endorse, settle, or otherwise act only within the authority assigned to that role. The matrix is therefore a control for escalation and approval, not a customer-facing promise. ([Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L10-L45); [Binding Authority and Exceptions](../../guidelines/authority/binding-authority.md#L9-L22); [Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md#L9-L45))

<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L16-L55] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L65-L155] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Use the matrix when a matter exceeds ordinary delegated judgment, when material facts fall outside appetite, or when the facts do not support a confident authority decision. Obtain sufficient facts first where practicable, raise material inconsistencies rather than choosing the favorable interpretation, and communicate the referral promptly. Silence, delay, informal discussion, an automated indication, or an incomplete response is not approval. ([Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L16-L55); [Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md#L65-L155))

```mermaid
flowchart TD
    A["Receive underwriting or claims matter"] --> B["Collect material facts and check role authority"]
    B --> C{"Within assigned authority and facts are reliable?"}
    C -->|Yes| D["Take only the authorized action"]
    C -->|No| E["Document reason and refer to designated authority"]
    E --> F{"Express approval received?"}
    F -->|No| G["Hold action and communicate pending status"]
    F -->|Yes| H["Verify scope and conditions"]
    H --> I{"Terms or facts changed materially?"}
    I -->|Yes| E
    I -->|No| J["Record approver, terms, and action in file"]
```

*This flow shows the shared escalation path; the thresholds and decision owner differ between underwriting and claims.*

## Underwriting authority

### Authority levels and binding limits

| Decision point | Authority or required action |
| --- | --- |
| General line underwriting | The general authority provisions permit binding Coverage A at or below **$800,000**, provided the risk otherwise fits appetite, required conditions, valuation, terms, and delegated authority. |
| DP-3 personal-lines rule | The personal-lines underwriting manual requires referral approval for Coverage A **above $750,000**. Apply this more specific rule where the DP-3 rule governs; do not assume the general $800,000 figure overrides it. |
| Senior underwriting | A senior underwriter may bind Coverage A when the requested limit does not exceed **$1,500,000**, subject to the applicable product or program rule. |
| Above the applicable senior authority | Refer the Coverage A request to the appropriate authorized decision maker before offering terms or accepting an instruction to bind. |
| Unclear or inconsistent exposure | Hold and refer when the requested limit, property description, valuation, ownership, classification, or other material information is incomplete or conflicting. |
| Endorsement or post-bind change | Reassess authority for Coverage A increases and material changes; obtain approval before binding a changed limit. Endorsement authority follows the same delegated-limit discipline as new business. |

<!-- openwiki: broken internal link [../../guidelines/authority/binding-authority.md#L599-L629] file "../../guidelines/authority/binding-authority.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L695-L725] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L3989-L4013] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L1625-L1655] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L746-L782] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Do not split related locations, schedules, coverage requests, or transactions to remain within a limit. Apply the authority to the actual exposure being accepted, not to a temporary reduced figure or to one transaction viewed in isolation. A producer statement, customer urgency, automated indication, informal assurance, or prior approval on another account cannot expand authority. Because the sources state both a general $800,000 line limit and a DP-3-specific $750,000 referral rule, confirm the governing product, program, and current delegation before acting; when the more specific rule applies, use $750,000 as the referral trigger. ([Binding Authority and Exceptions](../../guidelines/authority/binding-authority.md#L599-L629); [Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L695-L725); [Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md#L3989-L4013); [Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md#L1625-L1655); [Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L746-L782))

### Underwriting referral triggers

Refer before binding when any of the following is material to acceptance, pricing, terms, valuation, or authority:

- the risk deviates materially from approved appetite or has unusual complexity, occupancy, condition, protection, or loss characteristics;
- a mandatory underwriting condition, required wording, deductible, coverage grant, special condition, or policy wording change would need to be waived or altered;
- required facts are missing, unreliable, conflicting, or materially changed after an indication, quote, or earlier decision;
- Coverage A is above the applicable authority, unclear across the application, quote, and binder, unsupported by valuation, apparently insufficient for the property, or affected by unusual valuation assumptions;
- prior-loss information suggests an unresolved hazard, recurring condition, incomplete repair, questionable maintenance, suspected misrepresentation, or an undisclosed loss; or
- the authority level or approval path itself is disputed or cannot be confirmed.

<!-- openwiki: broken internal link [../../guidelines/authority/binding-authority.md#L431-L515] file "../../guidelines/authority/binding-authority.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/authority/binding-authority.md#L599-L679] file "../../guidelines/authority/binding-authority.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L29-L55] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Prior-loss review is not a claims decision. Underwriting should identify the loss cause, current status, corrective action, recurrence concern, and source of conflicting information, but must not make a coverage interpretation, claim determination, or fraud finding merely while evaluating loss history for binding. Do not bind while a required referral is pending. ([Binding Authority and Exceptions](../../guidelines/authority/binding-authority.md#L431-L515); [Binding Authority and Exceptions](../../guidelines/authority/binding-authority.md#L599-L679); [Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L29-L55))

### Approval and issuance controls

<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L713-L749] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L752-L790] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Before seeking expanded authority, document the requested Coverage A limit and provide the complete available underwriting information, including material facts that could affect suitability. The referral response must identify the authorized approver, approved coverage and terms, and any conditions. Follow every condition exactly; if the submission changes materially or the limit changes before issuance, obtain renewed approval and refer the revised file. Bind only the coverage and terms expressly approved, verify that the proposed policy terms match the approval, and do not characterize a pending referral as approved, bound, or final. Do not backdate approval or binding to cure an authority problem. ([Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L713-L749); [Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L752-L790))

<!-- openwiki: broken internal link [../../guidelines/authority/binding-authority.md#L9-L22] file "../../guidelines/authority/binding-authority.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L721-L790] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L25-L45] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L113-L165] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The underwriting file must preserve the referral request, relevant submission and valuation material, supporting facts, approval response, approver’s name, approval terms and conditions, material communications, and the final action. The underwriting manual separately requires the account record to state the authority used, referral reason and outcome, pre-bind review completion, decision rationale, person taking the action, and confirmation that approval conditions were satisfied. ([Binding Authority and Exceptions](../../guidelines/authority/binding-authority.md#L9-L22); [Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L721-L790); [Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md#L25-L45); [Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md#L113-L165))

## Claims authority: separate from underwriting

<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L9-L75] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Claims referrals are not underwriting referrals. Claims personnel exercise authority only within the assigned claim role; claim authority covers investigation, evaluation, negotiation, and payment activity within delegation, while policy modification requires separate carrier approval. A claim estimate is not a coverage decision, and claim investigation is not acceptance of coverage. ([Property Claims Handling Manual](../../manuals/claims/manual.md#L9-L75))

| Claims situation | Required escalation or approval |
| --- | --- |
| Evaluated loss above **$25,000** | Refer to the designated authority before committing the carrier to settlement or payment; suspend settlement authority pending direction. |
| Catastrophe loss with incurred exposure above **$50,000** | Refer to catastrophe leadership before committing carrier funds beyond delegated authority; suspend settlement authority pending direction. |
| Settlement offer or payment above assigned authority | Obtain required approval first; do not divide claim activity to avoid referral. |
| Disputed coverage or reservation of rights | Refer before communicating a final coverage position; a reservation of rights letter is due within 10 days when coverage remains unresolved. |
| Denial, reservation, release, settlement, or payment outside assigned authority | Do not issue or accept it; escalate through the designated claim channel. |
| Serious injury, fatality, or complex liability facts | Refer for supervisory direction before a material disposition; do not admit liability without authority. |
| Governmental entity, public authority, employment, professional-services, pollution, intentional/criminal conduct, or structural failure/collapse allegation | Refer to the appropriate specialized claim resource and confirm the handling path before substantive communication or irreversible work. |
| Policy change, waiver of policy condition, or creation of coverage through claim correspondence | Refer to authorized carrier personnel; these are not ordinary adjuster powers. |

<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L15-L29] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L127-L151] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L649-L663] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L6278-L6298] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L2957-L2971] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
For claims, the file must identify the assigned role and authority status, reported parties and loss, policy terms and facts considered, inspection and valuation evidence, evaluated amount, referral date, approval request, authority response, payment or settlement scope, and material communications. Before a settlement offer or demand acceptance, obtain settlement authority and document its scope. Do not authorize repairs, demolition, disposal, payment, denial, settlement, or release without the required claim authority. For disputed coverage, refer before a final coverage position; when coverage remains unresolved, the claims manual requires a reservation of rights letter within 10 days. ([Property Claims Handling Manual](../../manuals/claims/manual.md#L15-L29); [Property Claims Handling Manual](../../manuals/claims/manual.md#L127-L151); [Property Claims Handling Manual](../../manuals/claims/manual.md#L649-L663); [Property Claims Handling Manual](../../manuals/claims/manual.md#L6278-L6298); [Property Claims Handling Manual](../../manuals/claims/manual.md#L2957-L2971))

<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L2579-L2675] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L2781-L2815] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L2957-L2983] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Liability and other specialized claims require their own escalation path. Refer serious-injury, fatality, complex-liability, governmental-entity or public-authority, employment, professional-services, pollution or contamination, intentional/criminal-conduct, and structural-failure or collapse allegations. Obtain supervisory direction before a material disposition, do not admit liability or provide legal advice, and do not authorize irreversible activity without appropriate authority. Confirm representatives and their authority before disclosing information or communicating acceptance. See [liability claim handling](../../claims/guidelines/liability-claim-handling.md) and [conditions, authority, and state operations](../../claims/manual/conditions-authority-and-state-operations.md) for claims-specific procedures. ([Property Claims Handling Manual](../../manuals/claims/manual.md#L2579-L2675); [Property Claims Handling Manual](../../manuals/claims/manual.md#L2781-L2815); [Property Claims Handling Manual](../../manuals/claims/manual.md#L2957-L2983))

## Required referral packet

A usable referral is a documented request for a specific decision, not a vague escalation. Include, as applicable:

1. **Decision requested:** bind, decline, endorse, waive, pay, reserve, deny, settle, accept a release, or obtain specialist direction; state what action is being requested and by when.
2. **Authority issue:** the assigned role and limit, the threshold or condition that is exceeded, and why routine authority does not apply.
3. **Material facts:** the risk or loss location, parties and interests, Coverage A or evaluated loss amount, cause and current status, relevant occupancy or operations, condition, valuation, prior loss or claim history, and any disputed or missing fact.
4. **Evidence and uncertainty:** source documents, inspections, photographs, estimates, policy terms, corrective action, competing accounts, and the precise uncertainty or inconsistency that remains.
5. **Proposed action and constraints:** requested terms, payment or settlement scope, conditions to be satisfied, and any timing or legal/operational restriction.
6. **File record:** referral date and channel, all material communications, reviewer or approver, response, conditions, and final action.

<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L16-L55] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L137-L157] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L135-L151] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The referrer remains responsible for maintaining an accurate, complete file. Approval must be express and recorded through an authorized channel; it is not inferred from silence or informal conversation. ([Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L16-L55); [Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md#L137-L157); [Property Claims Handling Manual](../../manuals/claims/manual.md#L135-L151))

## Timing and uncertainty rules

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L37-L49] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Complete the pre-bind underwriting review before binding; do not bind a risk that requires referral. ([Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md#L37-L49))
<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L695-L713] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Refer before offering terms or accepting an instruction to bind when the request exceeds line authority; above senior authority requires the appropriate authorized decision maker. ([Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L695-L713))
<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L727-L742] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Re-refer before issuance when a referred submission or Coverage A limit changes materially. ([Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L727-L742))
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L135-L151] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L4336-L4348] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- For claims, refer a loss above $25,000 before committing to payment or settlement, and obtain approval before any offer or payment above assigned authority. For catastrophe losses above $50,000 incurred exposure, refer to catastrophe leadership and suspend settlement authority. ([Property Claims Handling Manual](../../manuals/claims/manual.md#L135-L151); [Property Claims Handling Manual](../../manuals/claims/manual.md#L4336-L4348))
<!-- openwiki: broken internal link [../../manuals/claims/manual.md#L6284-L6298] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- For disputed coverage, refer before a final coverage position; when coverage remains unresolved, issue the approved reservation of rights letter within 10 days. ([Property Claims Handling Manual](../../manuals/claims/manual.md#L6284-L6298))
<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L37-L55] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../guidelines/authority/referral-matrix.md#L758-L797] file "../../guidelines/authority/referral-matrix.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- If facts, instructions, or authority are incomplete, inconsistent, or uncertain, hold the consequential action, seek clarification or supervisory guidance, and accurately communicate that the matter is pending. ([Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L37-L55); [Underwriting Referral and Authority Matrix](../../guidelines/authority/referral-matrix.md#L758-L797))

## Related internal guidance

- [Binding Authority and Exceptions](./binding-authority.md)
- [Authority referrals and clearance](../manual/authority-referrals-and-clearance.md)
- [Liability claim handling](../../claims/guidelines/liability-claim-handling.md)
- [Conditions, authority, and state operations](../../claims/manual/conditions-authority-and-state-operations.md)

This page summarizes internal controls and does not replace the source guidance, assigned authority schedule, applicable policy terms, or claims procedures.
