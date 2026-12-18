---
type: underwriting-guidance
title: Endorsement Attachment and Deductible Options
description: Manual workflow for deciding whether an endorsement may be attached, whether the risk and selected deductible are eligible, when authority referral is required, and what the underwriting record must retain. Separates internal underwriting controls from the attached endorsement’s contractual effect.
tags: [underwriting, endorsements, deductibles, eligibility, referrals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-a831e6cf8f75394917fb0dc8
    resource: repo://forms/HO/MS/HO-23-77/2022-07.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---

# Endorsement Attachment and Deductible Options

This page turns Rules 400 and 410 into a practical underwriting workflow. It applies before binding, renewal, issuance, or a material midterm change. The rules govern our internal decision to attach an endorsement or accept a deductible option; they do **not** rewrite the insurance contract. The attached form, the policy, the declarations, and the applicable edition determine the contractual coverage and deductible after issuance.

## Decision flow

```mermaid
flowchart TD
    A["Receive endorsement or deductible request"] --> B["Review current risk facts and requested intent"]
    B --> C{"Information complete and consistent?"}
    C -- "No" --> R["Clarify, suspend, or refer"]
    C -- "Yes" --> D{"Eligible risk and available option?"}
    D -- "No" --> R
    D -- "Yes" --> E{"Within normal authority and wording clear?"}
    E -- "No" --> R
    E -- "Yes" --> F["Attach or select with authorized effective date"]
    F --> G["Verify issued terms and preserve record"]
```

*This flow summarizes the Rule 400 attachment checks and Rule 410 deductible checks; any unresolved branch stops ordinary processing until clarified or authorized.*

## 1. What the underwriter decides

An endorsement is an intended policy change, not a shortcut around eligibility review. Under Rule 400, attach it only when the risk facts support the requested coverage and the attachment is consistent with the underwriting decision. Review every request before binding or renewal, confirm that the risk is eligible for the applicable coverage, and match the form to the named insured, location, and insured property. Current risk facts and required underwriting information must be available; material unresolved, incomplete, or conflicting facts require suspension or referral.

Read the operative wording, not just the title. Confirm that the form addresses the requested coverage intent, does not duplicate existing coverage, and does not create an unintended grant or restriction. Review the complete endorsement set for interaction, overlap, or conflict. Endorsements that restrict or expand expected coverage require support in the underwriting rationale; a coverage expansion outside normal authority must be referred. Do not use an endorsement to cure an ineligible risk or to avoid evaluating a material concern.

Before attachment, also check the facts that can change eligibility: ownership, occupancy, use, location, prior losses, protection features, property condition, and any relevant inspection or claim information. Rule 400 calls for issue-specific review where applicable, including water and drainage conditions for water-related endorsements, roof condition for weather-related property damage, and earthquake location and construction characteristics for earthquake-related attachments. A stale inspection report is not a current basis: Rule 400.AN treats an inspection report as valid for six months.

### Attachment controls

- Confirm the request source, named insured, policy term, location, property, coverage intent, and effective date.
- Resolve a blank or unclear schedule, missing selection, conflicting instruction, duplicate form, or mismatch before issue.
- Do not attach before the underwriting decision is complete, and do not make a known-loss change retroactive.
- Use approved processing and servicing controls; do not bypass required review or approval.
- After processing, compare the final endorsement set with the approved disposition and correct discrepancies promptly.
- For renewal, reassess current facts rather than automatically carrying an attachment forward. For removal, confirm that the resulting coverage position is appropriate.

## 2. Deductible selection under Rule 410

Rule 410 requires the Section I all-other-perils deductible to be at least **$500**. It also requires the selected deductible to be an available option supported by the risk, clear and unambiguous in the submission, consistent across submission materials and rating information, and assigned to the correct coverage part and location. Do not infer a missing deductible, substitute one without an authorized selection, combine terms from separate proposals, or change a deductible merely to resolve an unrelated underwriting concern.

The deductible review is a risk-selection decision, not a way to repair an unacceptable property. Consider the exposure, occupancy, construction, protection, property use and condition, prior losses, vacancy or unoccupancy, renovation or repair activity, and material changes since the earlier review. A deductible exception must have underwriting support and authority; it is limited to the risk and scope approved and cannot be transferred to another risk. Premium preference alone is not an adequate basis for an exception.

Complete the deductible review before releasing a risk for issuance. Review it again when coverage or a location is added or removed, when material exposure information changes, or when a late change is requested. Refer a request that is outside normal authority, uses a no-longer-available option, contains conflicting or ambiguous information, relies on an unverified feature, omits the selection from issuance instructions, or seeks retroactive treatment. A bound risk with an unresolved deductible discrepancy requires prompt referral and correction.

### Baseline and special deductible checks

- **AOP floor:** Section I all-other-perils deductible must be no less than $500.
- **Named storm:** Apply the named storm deductible minimum when a named storm deductible is requested or required; the manual does not permit an unsupported selection.
- **Wind:** Apply the wind deductible ceiling when reviewing a wind deductible request; requests outside the available parameter require referral.
- **Cause-specific treatment:** Confirm whether a deductible applies separately to the covered cause of loss and use the deductible for the coverage part being underwritten. Do not assume that a label such as “wind,” “named storm,” or “water backup” tells you how the contract will apply it.
- **State and edition:** Identify the governing state rules, policy edition, declarations, and attached endorsement before applying a state threshold or special deductible. The internal floor or referral rule is not itself the contractual deductible.

## 3. Internal decision versus contractual effect

The underwriting file records why the company accepted, declined, referred, or changed a request. It does not replace the policy or endorsement. Once properly attached, the endorsement forms part of the policy and operates according to its own wording and the applicable policy provisions. A summary, note, rating entry, or endorsement schedule cannot substitute for the operative form language.

The current seed forms illustrate why this distinction matters:

### Water backup: HO-04-90, Edition 2027-01

The form says it is effective only when attached, forms part of the policy, and controls over conflicting policy language for the provisions it modifies; unmodified policy provisions remain in force. It does not create coverage for an otherwise uncovered loss. Under its deductible section, the water-backup endorsement deductible is **$1,000** for each covered water-backup loss. It applies only to the covered portion after other policy provisions and coverage determinations, is not reduced because only part of the property is damaged, and is not allocated among dwelling, other structures, and personal property when the same covered water backup damages those categories.

That $1,000 is the form’s contractual effect for the cited edition. Rule 400.BD still requires the underwriter to select deductible treatment only when supported by underwriting requirements and to refer a request outside normal authority. Rule 410’s internal AOP floor does not turn every loss into a water-backup loss or change the form’s wording.

See [water-backup coverage](../../coverage/perils/water-backup.md) and [HO-04-90 Edition 2027-01](../../../forms/HO/MS/HO-04-90/2027-01.md).

### Roof surfacing settlement: HO-23-74, Edition 2025-05

HO-23-74 changes roof-surfacing loss settlement to actual cash value and expressly says it does not change an applicable exclusion, condition, limit, or deductible. Its deductible section applies the policy deductible to covered roof-surfacing damage, after determining covered damage and excluding excluded amounts; it does not reduce the deductible because separate items are damaged and treats same-cause damage together. Thus the underwriting decision to attach the form and the form’s contractual valuation effect are separate questions: attachment does not authorize an unsupported deductible selection, and the form does not silently replace the policy deductible.

See [wind and hail deductibles](../../coverage/perils/wind-hail-deductibles.md) for related peril analysis and [HO-23-74 Edition 2025-05](../../../forms/HO/MS/HO-23-74/2025-05.md).

### Windstorm or hail percentage deductible: HO-23-77, Edition 2022-07

HO-23-77 changes the policy for windstorm or hail loss and controls over conflicting policy language for that loss. In the cited edition, the minimum percentage is **2%** and the maximum is **10%**; the percentage is calculated from the Coverage A limit shown in the declarations, not the amount of damaged property. It applies to the covered windstorm-or-hail portion after coverage and cause-of-loss analysis, and the form says the deductible is applied to the covered loss before payment. Related damage from one event may be treated together, while a separate non-wind or non-hail portion receives the treatment required by its own terms.

Those percentages are contractual terms of this cited 2022-07 form, not a general internal approval rule. Verify the governing edition and state requirements before quoting or applying them. A request beyond the available option, a conflict between declarations and submission, or an exception to standard handling remains a Rule 410 referral.

See [HO-23-77 Edition 2022-07](../../../forms/HO/MS/HO-23-77/2022-07.md).

## 4. State thresholds, approvals, and referral triggers

State-specific thresholds and form editions control what may be offered and how a special deductible is worded. Before binding or changing a deductible, identify the insured location and governing edition, then compare the declarations, application or submission, rating information, policy wording, and endorsement. If a state threshold is not clearly supported by those materials, do not fill the gap from a familiar label or a training example; clarify or refer it. Use [editions and state attachments](../../policy-assembly/editions-and-state-attachments.md) when selecting the governing edition.

The manual gives concrete state triggers without establishing one universal numeric threshold for every state: Florida Rule 500.AC requires the maximum named-storm deductible when the accepted risk profile calls for it and refers a request that conflicts with approved handling. Louisiana Rule 540.BA refers a risk when the maximum windstorm-and-hail deductible percentage is unavailable for selection, and Rule 540.BB refers a submission outside the named-storm window. Apply those state controls together with the governing form and edition; do not generalize one state’s threshold or timing rule to another state.

Referral is required when any of the following is unresolved or outside authority:

- the risk is not clearly eligible, or facts about ownership, occupancy, use, location, condition, protection, losses, or insurable interest conflict;
- the requested endorsement is incomplete, mismatched, duplicative, unclear, manuscript, outside normal practice, or intended to overcome an ineligible risk;
- the deductible is missing, ambiguous, unavailable, inconsistent across documents or rating, outside the AOP floor or applicable special parameter, tied to an unverified feature, or different from the authorized selection;
- the request involves a retroactive effective date, a known or pending claim, a material change, an exception, or removal of a prior restriction without documented support; or
- the applicable state threshold, event trigger, cause-of-loss treatment, or governing edition cannot be established.

An approval is not a contractual amendment by itself. Approval authorizes the internal transaction; the issued and properly attached form supplies the contractual effect. For escalation mechanics, see [authority referrals and clearance](authority-referrals-and-clearance.md).

## 5. Required underwriting record

For every endorsement attachment, revision, removal, or deductible decision, retain enough information for another reviewer to reconstruct the decision:

1. **Request and scope:** request source, requested coverage or deductible, named insured, policy term, location, property, and intended effective date.
2. **Eligibility facts:** current risk facts reviewed, including any issue-specific condition, inspection source and six-month validity status where relevant, and the facts supporting the selected option.
3. **Contract review:** form number and edition, applicable policy edition, declarations or rating entry, operative selection or schedule, and any interaction with other endorsements.
4. **Decision and authority:** accepted, declined, suspended, corrected, or referred disposition; rationale; approving authority or referral response; and the scope of any exception.
5. **Communication and verification:** clarification from producer or applicant, material underwriting communications, issuance instructions, post-processing verification, and correction of any discrepancy.

The record supports internal accountability and later servicing or claim review. It does not expand coverage. At claim time, the reviewer must still confirm the attached form, applicable edition, declarations, loss facts, exclusions, limits, and deductible wording before deciding coverage or payment.

## Source notes

- [Rule 400 and Rule 410](../../../manuals/underwriting/manual.md) — internal attachment, eligibility, deductible, authority, and recordkeeping controls.
- [Attaching endorsements](../../../training/attaching-endorsements.md) — operational review of attachment, schedules, effective dates, complete packages, and the difference between notes and contract wording.
- [State wind and hail deductibles explained](../../../training/state-deductibles-explained.md) — cause-of-loss, state/location, percentage-base, edition, and claims documentation cautions.
- [Guidance versus contract](../../../training/guidance-versus-contract.md) — training guidance does not establish a deductible for a particular loss; inspect declarations, deductible wording, and endorsements.
