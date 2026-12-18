---
type: underwriting-guidance
title: Underwriting Authority, Referrals, and Clearance
description: Operational guide to binding authority, mandatory referral triggers, uncleared conditions, approval evidence, exceptions, and referral-matrix thresholds. Use it to decide whether a risk may be bound, must be referred, must be declined, or requires documented clearance first.
tags: [underwriting, binding-authority, referrals, clearance, approval-evidence, risk-selection]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Underwriting Authority, Referrals, and Clearance

<!-- openwiki: broken internal link [../guidelines/binding-authority.md#h0--purpose-and-status] heading anchor "h0--purpose-and-status" does not exist in "../guidelines/binding-authority.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../guidelines/referral-authority.md#h0--purpose-and-status] heading anchor "h0--purpose-and-status" does not exist in "../guidelines/referral-authority.md". Fix the href or restore the target, then delete this comment. -->
This page consolidates the operating path for a binding decision: establish authority, check mandatory referrals, resolve or escalate material conditions, obtain and record approval where required, and complete a final review. It is an internal operating guide. The manuals and guidelines constrain how staff select, refer, approve, document, and process risks; they do **not** create, expand, restrict, or otherwise change the meaning of the applicable insurance contract. See the [binding-authority guidance](../guidelines/binding-authority.md#h0--purpose-and-status) and [referral matrix](../guidelines/referral-authority.md#h0--purpose-and-status).

## Decision path

```mermaid
flowchart TD
    A["Collect material risk facts"] --> B["Confirm active delegated authority"]
    B --> C{"Within Rule 300 authority and appetite?"}
    C -->|"No or unclear"| R["Refer and hold binding"]
    C -->|"Yes"| D{"Rule 310 or Rule 900 trigger?"}
    D -->|"Yes"| R
    D -->|"No"| E{"Rule 320 condition or other uncleared material issue?"}
    E -->|"Cannot correct before binding"| N["Decline and document"]
    E -->|"Correctable or evidence missing"| F["Obtain correction or reliable evidence"]
    F --> E
    E -->|"No"| G["Record facts and authority"]
    G --> H{"Referral approval required?"}
    H -->|"Yes"| I["Obtain express approval and terms"]
    I --> J{"Terms unchanged and conditions met?"}
    J -->|"No"| R
    J -->|"Yes"| K["Final authority and risk review"]
    H -->|"No"| K
    K -->|"Material issue remains"| R
    K -->|"Clear"| L["Bind through approved system"]
```

*The flow shows the operational control path; a referral or approval does not change the contract terms.*

### The outcomes

- **Bind** only when the risk is within active delegation, the facts support the decision, no blocking referral or uncleared condition remains, and the final authority review passes.
- **Refer and hold** when authority is exceeded or uncertain, a mandatory trigger applies, material facts conflict or are missing, or required approval has not been recorded. A pending referral is not approval.
- **Clear before binding** when a condition is correctable and reliable evidence establishes that it has been corrected. A statement that work will be done, without support where support is material, is not clearance.
- **Decline** when Rule 320 makes the condition non-clearable before binding, or when the requested insurance, occupancy, or exposure cannot be brought within acceptable requirements. Rule 320.54 supplies a referral path for a material unlisted condition that cannot be cleared; it is not permission to bind by judgment alone.

## 1. Establish binding authority first — Rule 300

Rule 300 defines the outer boundary of ordinary binding action:

- A non-senior underwriter may bind Coverage A only through **$800,000**; a senior underwriter may bind through **$1,500,000**. Requests above the applicable limit must be referred. The underwriter must also be acting within active delegation, and must not approve a risk requiring authority beyond that delegation. See [Rule 300.A–D](../../../manuals/underwriting/manual.md#L3991-L4041).
- Before binding, confirm the effective date, material risk information, named insured, insurable interest, occupancy, property location, and territorial eligibility. An unclear or conflicting item is a referral trigger, not a fact to be assumed away. See [Rule 300.E–K](../../../manuals/underwriting/manual.md#L4047-L4077).
- The authority check continues through the risk description and transaction: material hazards, loss patterns, adverse prior underwriting action, open or unresolved claims, property condition, valuation, coverage fit, deductible, material endorsements, exclusions, and limitations require the handling specified by Rule 300. See [Rule 300.L–V](../../../manuals/underwriting/manual.md#L4083-L4150).
- Do not split or sequence related business to evade a limit, and reassess authority if material facts change before issuance. A transaction must be referred when it appears structured to bypass review or when the changed risk leaves the original authority basis. See [Rule 300.BA–BG](../../../manuals/underwriting/manual.md#L4149-L4341).

Authority is not merely a dollar-limit check. The account record must show the material facts reviewed, the authority level used, and the disposition. Before confirmation, complete the final authority and risk review; refer any material issue found at that stage. See [Rule 300.BL–BR](../../../manuals/underwriting/manual.md#L4365-L4410).

## 2. Mandatory referrals — Rule 310

Rule 310 is a hold-the-action rule. When a trigger applies, do not bind, renew, broaden, or otherwise complete the affected underwriting action until the referral authority provides direction. Important triggers include:

- **Loss and claim posture:** a reported loss at or above **$100,000**; any open claim; any disputed claim; bodily-injury or property-damage allegations; negligent-supervision or intentional-conduct allegations; pending litigation; or a demand for damages that indicates a potential claim. See [Rule 310.A–I](../../../manuals/underwriting/manual.md#L4413-L4469).
- **Adverse history and information integrity:** prior underwriting cancellation or nonrenewal, another carrier’s hazard-related decline, materially inconsistent application information, suspected material misrepresentation, unverifiable ownership, or a trust, estate, or similar ownership arrangement. See [Rule 310.J–P](../../../manuals/underwriting/manual.md#L4469-L4511).
- **Use and occupancy:** business or commercial activity, commercial storage or processing, regular public access, vacancy or unoccupancy, rental or short-term lodging exposure, undisclosed shared occupancy, or organized events. See [Rule 310.Q–AX](../../../manuals/underwriting/manual.md#L4511-L4715).
- **Condition, safeguards, and unusual exposure:** prior fraud indicators, identity-verification concerns, materially adverse credit information used in underwriting, a prior carrier investigation, adverse inspection findings, unsupported protective features, unusual construction, or any material hazard not addressed by routine underwriting. See [Rule 310.AY–BF](../../../manuals/underwriting/manual.md#L4715-L4763).

A referral must identify the facts and source, the question requiring direction, and the resulting disposition. Referral does not transfer responsibility for an accurate file: preserve the supporting material and record imposed conditions or restrictions.

## 3. Conditions that cannot be cleared — Rule 320

Rule 320 separates a correctable referral from a condition that cannot be accepted. Rule 320.1 requires decline when a known condition materially increases expected loss and cannot be corrected before binding. The specific non-clearable examples include unrepaired structural or foundation damage, unresolved roof damage or leakage, active water intrusion, unrepaired plumbing failure, unsafe electrical or heating conditions, unresolved mold or rot, unsafe elevated structures or water features, unacceptable animal or premises hazards, ongoing construction, materially vacant or neglected premises, unresolved ownership or occupancy conflict, unrepaired prior loss damage, unresolved recurring loss causes, and material information that cannot be obtained or verified. See [Rule 320.1–30](../../../manuals/underwriting/manual.md#L4763-L4939).

The same decline treatment applies to unlawful or hazardous use, contamination, unstable ground or drainage, unsafe access, failed protective systems, unresolved replacement-cost or coinsurance concerns, unapproved commercial or tenant use, material neglect, missing professional-repair evidence, and a material condition that remains disputed. See [Rule 320.31–53](../../../manuals/underwriting/manual.md#L4945-L5077).

Two controls require special care:

- **Rule 320.39:** suspend binding for a storm-exposed risk when forecast landfall is within **48 hours**; record the forecast relied upon and the suspension. This is a temporary binding suspension, not an automatic decline. See [Rule 320.39](../../../manuals/underwriting/manual.md#L4991-L4999).
- **Rule 320.54:** refer a material condition not addressed by Rule 320 when it cannot be cleared before binding. Record the condition, referral basis, and final decision; do not treat the absence of a named example as clearance. See [Rule 320.54](../../../manuals/underwriting/manual.md#L5071-L5095).

## 4. Operating the referral matrix — Rule 900

Rule 900 is an appendix matrix with its own thresholds and handling instructions. Apply it in addition to the broader Rule 300 and Rule 310 controls; the lower or more specific hold applies when more than one rule is triggered.

| Rule 900 trigger | Required handling |
| --- | --- |
| Reported loss **exceeding $25,000** | Refer to the designated claims authority; do not approve settlement activity outside delegated authority. **900.A** |
| New-business Coverage A **above $1,500,000** | Refer to senior underwriting; do not issue binding confirmation until authority is recorded. **900.B** |
| Incomplete loss history | Obtain **3 years** of loss history before the eligibility decision; refer if incomplete. **900.C** |
| Roof age at or beyond **25 years** | Refer for declination processing; bind only with an authorized exception recorded. **900.D** |
| Water-backup request **above $25,000** | Refer to underwriting authority; do not quote the requested limit as available pending review. **900.E** |
| Material application/inspection discrepancy or unrepaired damage | Refer; do not resolve the discrepancy or bind until the status is acceptable or an authorized exception is recorded. **900.F–G** |

These thresholds are not interchangeable. For example, Rule 900.A sends a loss over $25,000 to claims authority, while Rule 310.A separately requires underwriting referral at $100,000 or more; an open or disputed claim is independently a Rule 310 hold. Use the [claims referral rule](../../../manuals/claims/manual.md#L6287-L6301) for the claims-side authority status and preserve both dispositions when both functions are involved.

Other Rule 900 triggers include vacancy or unoccupancy, business or rental activity, short-term rental, valuation conflict, deferred maintenance, structural movement, inadequately safeguarded pools or spas, unclear animal exposure, prior cancellation or nonrenewal, material omissions, identity conflict, unverifiable prior insurance, unexplained lapse, unclear loss cause, repeated water damage, prior fire or malicious damage, unsupported protective devices, adverse inspection recommendations, unusual construction, access concerns, unverifiable mitigation, a requested exception, a post-binding material change, or an eligibility decision unsupported by the available facts. See [Rule 900.H–AL](../../../manuals/underwriting/manual.md#L9909-L10093).

## 5. Approval evidence and exception scope

<!-- openwiki: broken internal link [../guidelines/referral-authority.md#h0--purpose-and-status] heading anchor "h0--purpose-and-status" does not exist in "../guidelines/referral-authority.md". Fix the href or restore the target, then delete this comment. -->
Approval must be express, attributable, and tied to the current risk and terms. The matrix says not to infer approval from silence, delay, informal discussion, or an incomplete response. The binding rules likewise require recorded approval before binding a referred risk, prohibit reliance on unrecorded verbal approval, and require binding only within the approved terms. See [referral-matrix purpose controls](../guidelines/referral-authority.md#h0--purpose-and-status) and [Rule 300.X–AA](../../../manuals/underwriting/manual.md#L4125-L4155).

For every referral or exception, record at least:

1. the trigger and material facts;
2. information sources and supporting inspection, loss, valuation, repair, or identity evidence;
3. the requested action and the authority level involved;
4. the approving person or authority, response date, decision, and any conditions; and
5. the final disposition and the terms actually bound.

<!-- openwiki: broken internal link [../guidelines/referral-authority.md#h7--authority-limits] heading anchor "h7--authority-limits" does not exist in "../guidelines/referral-authority.md". Fix the href or restore the target, then delete this comment. -->
An exception is risk-specific. It is not authority for an unrelated risk, a later submission, a changed limit, or changed terms. A material change before issuance requires renewed review; a post-bind material change must enter the applicable underwriting process. See [Rule 300.BN–BR](../../../manuals/underwriting/manual.md#L4383-L4410) and the matrix controls on revised submissions and approval records ([H.7.12–H.7.25](../guidelines/referral-authority.md#h7--authority-limits)).

## 6. Practical clearance checklist

Before binding, the underwriter should be able to answer **yes** to each applicable question:

- Is the Coverage A limit within the active delegation, without splitting related exposure or relying on an inactive authority?
- Are effective date, insured identity, interest, occupancy, location, territory, valuation, deductible, coverage selection, and payment handling known and supported?
- Has every Rule 310 and Rule 900 referral been made, and is the required direction recorded rather than merely pending?
- Has each material property or liability condition been corrected before binding, with reliable evidence where required?
- If Rule 320 applies, is the condition genuinely cleared before binding, or has the risk been declined? If the condition is unlisted and cannot be cleared, has it been referred under Rule 320.54?
- If an exception or referral approval exists, are the approved terms unchanged and all conditions satisfied?
- Is the account record complete enough for another reviewer to understand the facts, authority, approval, and final disposition without unsupported assumptions?
- Has the final authority and risk review been completed, with the binding confirmation sent only through an approved carrier system and access channel?

If any answer is **no** or cannot be supported, stop the binding action and refer or decline as the applicable rule requires. These controls govern operational handling; they do not replace the contract, policy forms, notices, or other controlling coverage language.

## Related pages

- [Inspection and records](inspection-and-records.md) — evidence collection and file support.
- [Renewal and adverse action](renewal-and-adverse-action.md) — later-life-cycle actions when risk facts change.
- [Binding Authority and Exceptions](../guidelines/binding-authority.md) — internal authority and exception guidance.
- [Underwriting Referral and Authority Matrix](../guidelines/referral-authority.md) — detailed referral-matrix principles and authority-limit controls.
