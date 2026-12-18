---
type: state-overlay
title: New York State Overlay
description: New York requirements for homeowners cancellation, nonrenewal, claim-based adverse action, and the annual homeowners data call. Maps the 2010 legacy and 2016 notice bulletins to HO 01 31, including notice timing and delivery, policy and claim status, data fields, filings, and regulatory records.
tags: [New York, state overlay, homeowners, cancellation, nonrenewal, data call, HO 01 31]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-beb58abd88785f1cb2d087d1
    resource: repo://bulletins/NY/dfs-2010-09-nonrenewal.md
  - id: openwiki-source-68a2db0cd9edccc70901d481
    resource: repo://bulletins/NY/dfs-2016-02-nonrenewal.md
  - id: openwiki-source-f07c86e7ef3bb8c30e79f8ee
    resource: repo://bulletins/NY/dfs-2018-11-data-call.md
  - id: openwiki-source-0d6a76164fce2d196a0998b8
    resource: repo://forms/HO/NY/HO-01-31/2016-04.md
  - id: openwiki-source-ff8a10adb5aaa9d147aa506d
    resource: repo://guidelines/appetite/ny-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# New York State Overlay

This overlay applies to New York homeowners business using [HO 01 31 (2016-04)](../../forms/HO/NY/HO-01-31/2016-04.md). It is an operational crosswalk, not a replacement for the policy, a filed notice form, or Department instructions for a particular data call.

## Authority and versioning

The notice rules have two distinct positions:

| Source | Status | Operational effect |
| --- | --- | --- |
| [DFS-2010-09](../../bulletins/NY/dfs-2010-09-nonrenewal.md) | Superseded by DFS-2016-02 for policies effective on or after 2016-02-22; the bulletin itself says it remains in force for policies written under it. | Use for the legacy population and legacy notices still governed by that edition. Its notice and claim-information standards should not be silently substituted for the current 2016 rules. |
| [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md) | Current notice position in the supplied source set, effective 2016-02-22. | Governs the current cancellation and nonrenewal workflow, including 60-, 20-, and 15-day minimums, notice content, delivery evidence, claim-based decisions, and notice-form filing. |
| [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md) | Separate annual data-call bulletin, effective 2018-11-19; it does not supersede either notice bulletin. | Adds regulatory reporting, certification, reconciliation, correction, and record-retention duties. It does not create coverage terms or change a cancellation or nonrenewal period. |
| HO 01 31 (2016-04) | Policy endorsement, effective 2016-04-01. | Makes the New York periods and policy-status rules contractual for policies to which the endorsement applies, subject to applicable law. |

DFS-2016-02 requires the insurer to use the more protective requirement when requirements differ. HO 01 31 likewise says applicable New York law controls and that the endorsement controls over a conflicting policy provision. Therefore, implementation should select the longer or otherwise more protective notice protection rather than treating the bulletin and endorsement as interchangeable text.

## Lifecycle and decision flow

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> CancellationNotice: cancellation decision
    Active --> NonrenewalNotice: nonrenewal decision
    Active --> ClaimReported: loss reported
    CancellationNotice --> Active: notice withdrawn
    CancellationNotice --> Cancelled: effective date reached
    NonrenewalNotice --> Active: renewal offered or action withdrawn
    NonrenewalNotice --> Expired: policy period ends
    ClaimReported --> ClaimRecorded: claim file and status recorded
    ClaimRecorded --> DataCall: annual data call reporting
    Cancelled --> [*]
    Expired --> [*]
    DataCall --> [*]
```

*The lifecycle separates an early-termination cancellation from an end-of-term nonrenewal and carries claim and policy status into the annual data call.*

A **cancellation** ends the policy before expiration; a **nonrenewal** ends continuation at expiration. HO 01 31 makes cancellation effective only after the required notice, and says a renewal offer that provides continuation is neither a cancellation nor a nonrenewal. A routine billing or claim communication cannot stand in for the required written notice.

## Notice periods and delivery

For the current HO 01 31 workflow, calculate the minimum from the applicable event and preserve the longer protection if another applicable requirement is more protective:

| Action | Minimum notice | Required implementation |
| --- | ---: | --- |
| Cancellation for nonpayment of premium | **15 days** before the cancellation effective date | The notice states the unpaid amount and the action required to avoid cancellation. DFS-2016-02 also requires the unpaid premium obligation and payment instructions. |
| Cancellation for a reason other than nonpayment | **20 days** before the cancellation effective date | The notice states the reason and effective date. |
| Nonrenewal | **60 days** before policy expiration | The notice states that the insurer does not intend to renew. |
| Legacy DFS-2010-09 nonrenewal | **45 days** before the stated end date under the legacy bulletin | This is a legacy rule only where the 2010 edition still governs; DFS-2016-02 changed the current nonrenewal period to 60 days. |

DFS-2010-09 separately states 20 days for cancellation other than nonpayment, but does not supply the current 15-day nonpayment rule in its nonrenewal notice section. Do not use that legacy table to infer a current nonpayment period.

The notice must be written and identify the insurer, policy number or other unique identifier, affected coverage or premises, action type, effective date, and sufficiently specific reason. For nonpayment, include the amount claimed unpaid and how payment may prevent cancellation. A notice must not call an early termination a nonrenewal, or describe a policy as already cancelled before its stated effective date.

Delivery controls are part of compliance, not an afterthought:

- Address the notice to the named insured at the address in the insurer’s records and send it to any other person entitled to notice under law, the policy, or a protected interest. HO 01 31 addresses mortgagee and other protected-interest rights separately; ending coverage for the insured does not automatically terminate those rights.
- Mail or deliver using a permitted method and retain evidence of the date, method, recipient, consent where electronic delivery is used, and the actual notice content. HO 01 31 treats proof of mailing as sufficient proof when mailing is authorized by law, and a returned notice remains effective if it was properly mailed or delivered.
- Electronic delivery is allowed only when permitted by law and authorized by the insured. It does not replace a notice that must be mailed or delivered by law.
- A producer, managing general agent, administrator, vendor, or other service provider may assist, but the insurer remains responsible. Oral explanations may supplement but never replace the written notice.
- If a notice is corrected, withdrawn, or replaced, retain both the original and the corrective action. A corrected notice cannot reduce protection otherwise available to the policyholder.

## Underwriting and claim-based adverse action

The 2016 bulletin requires written standards and consistent treatment for decisions based wholly or partly on claims information. Before issuing a notice, the insurer must use relevant, accurate, reasonably related claims information; distinguish a claim from an inquiry or report that did not become a claim; verify the record; and correct information reported in error, withdrawn, or attributed to the wrong insured. A claim denial alone is not enough—the underwriting reason must be based on the underlying facts.

The notice must explain the specific claims circumstance in clear language without unnecessary personal information. “Loss history,” “claims experience,” or “underwriting standards” alone is too general. If the insured disputes the information, the insurer must investigate and correct the notice or underwriting record when appropriate. If a material correction removes the basis before the action takes effect, corrective action can include withdrawal or reinstatement.

DFS-2010-09 contains materially similar claim standards for its legacy population: current and accurate claim data, separation of inquiries from claims, specific claim-related reasons, correction before effectiveness where practicable, and records showing the information and authorization relied upon. The legacy section therefore remains relevant to old notices, but does not displace DFS-2016-02 for the current workflow.

HO 01 31 adds policy-facing obligations while a notice is pending. The insured must continue complying with policy conditions and protect the premises from further loss until cancellation takes effect or the policy expires. A pre-effective cancellation does not affect a claim occurring before the effective date; a post-effective loss is not covered merely because a prior claim existed. A cancellation or nonrenewal notice also does not itself waive other policy conditions.

## Claim handling obligations in HO 01 31

The endorsement’s Claims Handling provision requires prompt claim notice, cooperation, truthful and complete information, preservation of property for inspection, and reasonable measures to prevent further damage. It states these processing targets:

- acknowledge receipt within **15 days**;
- after receiving the information and documents reasonably requested, accept or reject within **15 business days**; and
- pay an accepted claim within **5 business days**.

Acknowledgment is not an admission of coverage, and investigation or payment does not waive a policy provision or defense. HO 01 31 also permits a requested proof of loss and requires it to be truthful, signed or sworn when required, and supported by reasonably requested information. The endorsement does **not** state a new numeric proof-of-loss deadline: its “days to submit a signed, sworn proof of loss” language defers to the policy and endorsement provisions that apply to the loss.

## Annual homeowners data call

DFS-2018-11 applies to each admitted insurer that writes, renews, services, administers, or otherwise maintains New York homeowners business. The insurer remains responsible even when an affiliate, managing general agent, administrator, vendor, or third-party claim handler supplies the data. Reporting is generally by legal entity, with affiliates separately identifiable when required, and by the location of the insured risk rather than the location of an office or producer.

The submission must use Department-required definitions, classifications, format, and filing date. The bulletin does not set a universal calendar due date; the Department specifies the filing date and submission method. An insurer with no reportable data must still file a clear no-data response when the Department requires a filing.

At minimum, prepare and reconcile the following categories when responsive to the Department’s instructions:

- insurer identity, assumed name, responsible contact, preparer or service provider, and authorized certification;
- policies written, issued, renewed, maintained, cancelled, nonrenewed, rescinded, or otherwise terminated, including policy-form and endorsement information when requested;
- exposure, location, classifications, written and earned premium, deductibles, coverage features, exclusions, mitigation, and other required policy characteristics;
- cancellation and termination classifications, including whether the forms address a cancellation notice period or nonrenewal notice;
- claim identifier, claim-received date, closure date, policy status when the loss occurred, loss location, cause, coverage component, paid loss, allocated loss-adjustment expense, outstanding loss and expense reserves, disposition, reopened status, and catastrophe designation when applicable; and
- required explanations for estimates, allocations, unavailable values, restatements, methodology changes, reconciliation differences, and external or vendor data.

A claim must not be reported under a policy that was not in force when the loss occurred. Claims handled by a service provider remain reportable and the insurer must reconcile status, payment, reserve, and disposition to the underlying claim file. Actual data is required when available; estimates are allowed only when the Department’s instructions authorize them and the insurer documents the basis.

Before filing, retain the source data, reconciliation materials, preparation methodology, assumptions, transformations, and certification. Correct material errors or omissions promptly in the manner directed by the Department and identify what was corrected. The Department may request clarification, supporting records, knowledgeable personnel, or a revised submission; acceptance does not approve the reported information or limit further review.

## Regulatory records and operational ownership

For notice actions, retain the decision authority, underwriting and claim information relied upon, filed notice-form version, completed notice, recipient and delivery evidence, effective-date calculation, corrections or withdrawal, and communications that explain the action. DFS-2016-02 requires filing each notice form before use and filing material revisions before use; DFS-2010-09 imposes the same filing/version discipline for its legacy forms. Department approval or review does not transfer responsibility from the insurer.

For the data call, retain the source records and reconciliation that support each field, the reporting methodology and material transformations, certifications, corrections, and Department correspondence. Preserve nonpublic policyholder and claimant information while making responsive records available for regulatory review.

The [New York Homeowners Appetite Guide](../../guidelines/appetite/ny-homeowners.md) is internal underwriting guidance, not a contract and not a notice form. It supports evaluation of new and renewal risks and requires the basis for referrals and adverse underwriting decisions to be recorded. The [underwriting manual’s Rule 530 New York State Exceptions](../../manuals/underwriting/manual.md) separately requires referral for requests above $750,000 Coverage A and for risks with three paid property claims, among other state exceptions. Thus, an appetite ceiling or underwriting referral is not itself a lawful cancellation or nonrenewal reason: the policy action still needs the applicable notice period, specific supported reason, approved form, and delivery record.

## Related implementation pages

- [Conditions, authority, and state operations](../claims/manual/conditions-authority-and-state-operations.md)
- [Policy editions and state attachments](../policy-assembly/editions-and-state-attachments.md)
- [New York appetite](../underwriting/guidelines/new-york-appetite.md)
- [Renewal and adverse action](../underwriting/manual/renewal-and-adverse-action.md)
