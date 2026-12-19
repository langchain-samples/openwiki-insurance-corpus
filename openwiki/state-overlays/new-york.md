---
type: state-overlay
title: New York State Overlay
description: New York requirements for cancellation and nonrenewal notices, including the 2016 replacement of the 2010 notice bulletin, notice deadlines, claims-based explanations, filing controls, data-call obligations, thresholds, and the approved HO-01-31 amendatory form.
tags: [New York, state overlay, cancellation, nonrenewal, notice deadlines, homeowners]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-beb58abd88785f1cb2d087d1
    resource: repo://bulletins/NY/dfs-2010-09-nonrenewal.md
  - id: openwiki-source-68a2db0cd9edccc70901d481
    resource: repo://bulletins/NY/dfs-2016-02-nonrenewal.md
  - id: openwiki-source-f07c86e7ef3bb8c30e79f8ee
    resource: repo://bulletins/NY/dfs-2018-11-data-call.md
  - id: openwiki-source-0d6a76164fce2d196a0998b8
    resource: repo://forms/HO/NY/HO-01-31/2016-04.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# New York State Overlay

This overlay is the New York implementation reference for cancellation and nonrenewal workflows. It connects the Department’s notice rules with the data-call requirement, policy thresholds, and the New York amendatory form. It is intended to be read with [New York appetite guidance](../underwriting/guidelines/new-york-appetite.md), the [renewal and adverse-action manual](../underwriting/manual/renewal-and-adverse-action.md), and [state exceptions](../underwriting/manual/state-exceptions.md).

## Governing notice rule

[DFS-2016-02 — Nonrenewal and Cancellation Notice Requirements](../../bulletins/NY/dfs-2016-02-nonrenewal.md) is the operative notice bulletin for New York actions initiated on or after February 22, 2016. It applies to coverage issued or delivered for risks located in New York, and the insurer remains responsible even when a producer, managing general agent, administrator, or other service provider prepares or sends the notice. The bulletin also says that a more protective applicable requirement controls when requirements differ.

The earlier [DFS-2010-09 — Nonrenewal Notice Requirements](../../bulletins/NY/dfs-2010-09-nonrenewal.md) is superseded by DFS-2016-02 for policies effective on or after February 22, 2016. It remains relevant to policies written under the earlier edition and provides the comparison below; do not use its 45-day nonrenewal period as the current default for post-2016 actions.

```mermaid
flowchart TD
    A["Identify the New York policy action"] --> B{"Cancellation or nonrenewal?"}
    B -->|Nonrenewal| C["Send written notice at least 60 days before expiration"]
    B -->|Cancellation for nonpayment| D["Send written notice at least 15 days before effective date"]
    B -->|Other cancellation| E["Send written notice at least 20 days before effective date"]
    C --> F["State action, policy, reason, insurer, and effective date"]
    D --> F
    E --> F
    F --> G["Use authorized delivery and retain verifiable records"]
```

*This flow shows the current New York notice-deadline branches and the common content and recordkeeping controls.*

## Current deadlines and notice content

For a notice issued on or after the 2016 bulletin’s effective date:

| Action | Minimum advance notice | Required date anchor |
| --- | ---: | --- |
| Nonrenewal | **60 days** | Before the policy expires |
| Cancellation for nonpayment of premium | **15 days** | Before cancellation becomes effective |
| Cancellation for any other reason | **20 days** | Before cancellation becomes effective |

The notice must be written and reasonably calculated to inform the policyholder. It must clearly identify whether it is a cancellation or nonrenewal, identify the policy number and insurer, state the effective date, and explain the reason with enough specificity to be understood. A nonpayment cancellation must identify the unpaid premium and, when cure is available, explain how payment may prevent cancellation. A cancellation must not be represented as effective before its stated date; a nonrenewal must not be represented as having ended the current term before expiration. See [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md).

Delivery must use an authorized method and the address required by the policy or applicable law. Electronic delivery is permitted only through an authorized method and with the required policyholder consent; the insurer must preserve that consent and ensure the notice remains retainable. Retain the issued notice, policy and reason data, delivery method, transmission evidence, and the date sent so the Department can verify content, timing, and delivery.

The insurer owns the outcome even if notice generation or delivery is delegated. Automated notice systems must be tested and monitored, and material errors require correction. An oral conversation may supplement but cannot replace the required written notice.

## Claims-based actions

When claims information supports a cancellation or nonrenewal, the insurer must use written standards consistently and rely only on relevant, accurate information. The notice must state the specific claims circumstance and may not substitute a generic reference to loss history, claims experience, or underwriting standards. An inquiry, report, or request for information is not itself a claim unless the insurer’s records establish that a claim was opened and evaluated. The insurer must verify the supporting information, correct errors, and avoid relying on a claim reported in error, withdrawn, or attributed to the wrong insured.

The insurer must retain the claims information reviewed, the underwriting reason, and the notice. If the insured disputes the claims basis, the insurer must investigate and correct the notice or underwriting record when appropriate; inaccurate claims information can require withdrawal of the notice, reinstatement, or other corrective action. These controls apply regardless of whether the claims information came from an affiliate, vendor, producer, or another source. See [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md).

## 2010-to-2016 transition

The two bulletins must not be blended:

- **2010 edition:** at least **45 days** before the stated policy end date for nonrenewal, and at least **20 days** before the effective date for cancellation for a reason other than nonpayment. It required written, specific, policy-identifying notice and Department filing before use of a notice form.
- **2016 edition:** at least **60 days** before expiration for nonrenewal; **15 days** for cancellation for nonpayment; and **20 days** for other cancellation. It applies prospectively to notices issued on or after February 22, 2016, while earlier notices remain subject to the requirements applicable when issued.

The 2016 bulletin also expressly says it does not establish or revise the all-other-perils deductible minimum, coinsurance threshold, or ALE percentage. Those values therefore belong to the applicable policy and form requirements, not to the notice-deadline rule. The threshold and form implementation sections below must be applied separately.

## Filing and form control

Before using a New York cancellation or nonrenewal notice subject to filing, file the complete policyholder-facing form with the Department, including variable fields and the permitted delivery method. A revised notice must be filed before use; differences at issuance must be limited to policyholder- or policy-specific information consistent with the filed form. Department review does not transfer responsibility for the accuracy or legal sufficiency of the issued notice to the Department. See [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md).

## Annual homeowners data call

[DFS-2018-11 — Annual Homeowners Data Call](../../bulletins/NY/dfs-2018-11-data-call.md) applies to each admitted insurer authorized to write homeowners insurance in New York that writes, renews, services, administers, or otherwise maintains homeowners business subject to Department oversight. Applicability follows the activity, not the insurer’s label or the identity of the servicing entity. The insurer remains responsible when an affiliate, managing general agent, vendor, administrator, or other third party prepares the response, and reporting is on a legal-entity basis unless the Department permits another basis.

The submission must use the Department-designated method and format and must be complete, accurate, internally consistent, and reconciled to the insurer’s books, records, systems, and files. The insurer must identify the admitted legal entity and any assumed name, provide an authorized data-call contact, certify the submission through an authorized officer or representative, and retain supporting records. No estimates may replace required data unless the Department authorizes them.

At a minimum, the responsive data categories described by the bulletin include New York homeowners policies issued, renewed, or maintained; exposure; written and, when required, earned premium; claims, paid losses, reserves, loss-adjustment expense, recoveries, closures, denials, and catastrophe information; cancellations and termination classifications; underwriting actions; property, mitigation, deductible, coverage, proof-of-loss, special-assessment, endorsement, exclusion, cause-of-loss, and geographic information. The submission must distinguish categories and affiliated insurers when the Department requires separate reporting, and must not omit data merely because it is held outside the primary reporting system.

The insurer must maintain controls for missing, duplicate, inconsistent, or materially varying data; preserve preparation methodology, assumptions, allocations, transformations, source data, and reconciliation materials; and correct material errors promptly. A correction must be identified and submitted in the manner directed by the Department. The insurer must also protect nonpublic information and use a secure method when directed.

The filing deadline is **the filing date specified by the Department**; receipt in the prescribed manner is required for timeliness. The bulletin does not state a universal calendar deadline. An insurer with no reportable data must still file and clearly state that condition. Department acceptance is not approval of the reported information, and the Department may request clarification, corrections, or supporting records. See [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md).

## HO-01-31 (2016-04) amendatory form

The [HO-01-31 New York Amendatory Endorsement (Edition 2016-04)](../../forms/HO/NY/HO-01-31/2016-04.md) is effective **April 1, 2016** and applies where New York law governs. It becomes part of the policy and controls over a conflicting policy provision; unchanged policy provisions remain in force, and applicable New York law controls where the form says a different result is required.

The endorsement’s cancellation and nonrenewal provision repeats the current operational periods: nonpayment cancellation requires at least **15 days’** notice before the effective date; other cancellation requires at least **20 days’** notice; and nonrenewal requires at least **60 days’** notice before policy expiration. The cancellation notice must state the amount due or reason as applicable, identify the policy and insured premises, and state the effective date. A nonrenewal notice identifies the policy and premises and states when coverage will end. A renewal offer that continues coverage under applicable law is not itself a cancellation or nonrenewal.

For windstorm or hail, the endorsement sets the selected deductible at no less than **1%** and no more than **5%**. The deductible applies to covered direct physical loss caused by windstorm or hail, is separate from other deductibles unless the policy expressly provides otherwise, and is applied only after determining the covered loss. A deductible above 5% is adjusted to the maximum permitted deductible. A deductible change requires written notice identifying the deductible, coverage, and circumstances; it may apply only to a loss occurring after the notice’s stated effective date and does not change earlier losses.

Do not infer other threshold values from this endorsement. It says the **base deductible minimum** and **eighty percent condition** apply only where and as provided by the applicable policy language. The 2018 data-call bulletin likewise says it does not establish a minimum Section I deductible, an eighty percent condition, or an additional living expense limit. This overlay therefore treats those values as policy/form-dependent; the exact threshold documented by HO-01-31 here is the 1%–5% windstorm and hail deductible range.

## Source boundary

This page summarizes the New York-specific control points rather than reproducing every bulletin paragraph. For an operational decision, follow the current 2016 rule and the applicable policy/form language; use the 2010 bulletin only for the supersession and transition distinction.
