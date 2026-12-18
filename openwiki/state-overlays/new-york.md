---
type: state-overlay
title: New York State Overlay
description: New York requirements for nonrenewal and cancellation notices, homeowners data-call submissions, disclosures, deductibles, claim deadlines, and policy administration. Separates bulletin obligations and attached-form contract terms from internal renewal and underwriting guidance.
tags: [New York, state-overlay, nonrenewal, data-call, deductibles, homeowners]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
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
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# New York State Overlay

## Scope and authority

This page is the supplied New York **state-overlay**. It covers three New York Department of Financial Services (DFS) bulletins and one HO-3 amendatory-form edition. The source materials have different authority:

- A **bulletin** establishes regulatory notice, reporting, disclosure, or filing expectations for the population and effective dates it describes.
- The **HO 01 31 endorsement** is contract language when attached to the policy. It applies where New York law governs and controls over a conflicting policy provision (**T.1–T.3**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L7-L14)).
- The **appetite guide and underwriting manual** are internal operating controls. They guide acceptance, renewal review, approval, and recordkeeping; they do not amend coverage, create a notice right, or replace a bulletin or attached form (**H.0.2**, **H.0.18**, **H.0.22**, [guide](../../guidelines/appetite/ny-homeowners.md#L9-L19); [manual](../../manuals/underwriting/manual.md#L1-L20)).

When a manual timer conflicts with the applicable New York bulletin or attached form, use the applicable legal/contract requirement and escalate the configuration conflict. Do not expose an internal rule as New York law.

## New York materials in scope

| Material | Effective date and status | Function |
| --- | --- | --- |
| [DFS-2010-09 — Nonrenewal Notice Requirements](../../bulletins/NY/dfs-2010-09-nonrenewal.md#L1-L10) | 2010-09-01. Superseded by DFS-2016-02 for policies written under the later regime; the source says this edition remains in force for policies written under it. | Legacy nonrenewal/cancellation notice content, delivery, reason specificity, records, claims-based reasons, and filing controls. |
| [DFS-2016-02 — Nonrenewal and Cancellation Notice Requirements](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L1-L10) | 2016-02-22. Current later notice regime in the supplied set; applies prospectively to notices issued on or after its effective date (**B.5.15**). | Current nonrenewal and cancellation periods, notice content, claims-based adverse action, delivery evidence, and form filing. |
| [DFS-2018-11 — Annual Homeowners Data Call](../../bulletins/NY/dfs-2018-11-data-call.md#L1-L10) | 2018-11-19. Applies upon issuance to requested annual homeowners data-call filings. | Scope, data fields, certifications, disclosures, corrections, supporting records, and Department-directed filing dates. |
| [HO 01 31 New York Amendatory Endorsement, edition 2016-04](../../forms/HO/NY/HO-01-31/2016-04.md#L1-L14) | 2016-04-01. HO-3 contract endorsement when attached to a New York policy. | Contractual deductible, deductible-change notice, cancellation/nonrenewal, claims, suit, and other policy-administration terms. |

### Supersession and effective-date rule

The legacy bulletin states that DFS-2010-09 is superseded by DFS-2016-02 for policies effective on or after **2016-02-22**, while remaining in force for policies written under the earlier edition ([DFS-2010-09](../../bulletins/NY/dfs-2010-09-nonrenewal.md#L1-L10)). DFS-2016-02 separately says its requirements apply prospectively and that a notice issued before its effective date remains subject to the requirements applicable when issued (**B.2.2**, **B.3.37**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L25-L28)). Determine the governing edition from the policy/action population and notice date; do not blend the 45-day legacy period with the later 60-day period.

## Nonrenewal and cancellation notices

### Periods and action type

| Action and governing population | Minimum period | Required handling |
| --- | ---: | --- |
| Legacy nonrenewal under DFS-2010-09 | **45 days before the policy stated end date** | Mail or deliver the written notice and retain evidence of the date and method (**B.3.2–B.3.6**, [DFS-2010-09](../../bulletins/NY/dfs-2010-09-nonrenewal.md#L175-L185)). |
| Current nonrenewal under DFS-2016-02 | **60 days before policy expiration** | Identify the policy and state that coverage will not continue (**B.3.1–B.3.2**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L145-L153)). |
| Cancellation other than nonpayment under DFS-2016-02 | **20 days before cancellation becomes effective** | State the effective date and reason (**B.3.3**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L149-L153)). |
| Cancellation for nonpayment under DFS-2016-02 | **15 days before cancellation becomes effective** | Identify the unpaid premium obligation (**B.3.4**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L149-L155)). |

Cancellation terminates coverage before the current term expires; nonrenewal declines continuation at expiration. The notice must use the correct action type and must not call a cancellation a nonrenewal or vice versa (**B.1.4–B.1.5**, **B.2.3–B.2.4**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L7-L16); [form](../../forms/HO/NY/HO-01-31/2016-04.md#L331-L345)).

### Required notice content and delivery

For the current regime, the written notice must be reasonably calculated to inform the policyholder and must include, at minimum:

- the action—nonrenewal or cancellation—and the affected policy;
- the insurer name, policy number, contact or mailing information, and effective date;
- a reason stated clearly and specifically enough for the policyholder to understand the basis;
- for a curable cancellation, the action required to avoid cancellation; and
- for nonpayment, the premium amount claimed to be unpaid and how payment may prevent cancellation.

These are disclosure requirements, not optional template fields (**B.3.1–B.3.18**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L145-L170)). A claims-based action requires a specific claims circumstance; “claims experience,” “loss history,” or “underwriting standards” alone is insufficient. The insurer must verify the information, distinguish a claim from an inquiry that did not become a claim, and correct inaccurate claims information (**B.4.1–B.4.8**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L187-L210)).

Address the notice to the named insured at the address in the insurer’s records and use any additional address required by law or the policy. Use an authorized delivery method and retain evidence of the notice content, recipient, date sent, method, and any required electronic-delivery consent (**B.3.5**, **B.3.19–B.3.24**, **B.3.33–B.3.37**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L153-L155); [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L169-L185)). Oral communications may supplement but cannot replace the required written notice. Corrected or replacement notices must not reduce notice protection (**B.3.17–B.3.18**, **B.3.36**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L161-L185)).

The insurer remains responsible when a producer, managing general agent, administrator, vendor, or automated system prepares or delivers the notice. Templates and systems must be reviewed and monitored for duplicate, premature, misdirected, conflicting, or materially inaccurate notices (**B.2.6–B.2.7**, **B.2.18–B.2.21**, **B.2.32–B.2.40**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L25-L55); [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L129-L143)).

## Homeowners data call: DFS-2018-11

The data call applies to an admitted insurer authorized to write New York homeowners insurance that writes, renews, services, administers, or otherwise maintains in-scope homeowners business. Delegating work to an affiliate, managing agent, administrator, or vendor does not remove the insurer’s responsibility. Reporting is generally on a legal-entity basis, with affiliated business separately identifiable unless DFS permits another basis (**B.1.1–B.1.8**, [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L7-L22)).

### Data and reconciliation rules

Use the insurer’s books, records, systems, and files; reconcile the submission to internal records; and do not substitute estimates unless DFS authorizes them. Report the risk at the insured-property location, not merely the office or producer location. Apply DFS classifications consistently and separate affiliates or categories when DFS requires separate reporting (**B.2.1–B.2.14**, **B.2.38–B.2.46**, [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L59-L86); [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L129-L145)).

The required data can include policy status and termination type, underwriting action, property and mitigation characteristics, deductibles, governing forms and endorsements, proof-of-loss and special-assessment provisions, exclusions, geographic information, premium, exposures, claims, paid losses, reserves, expenses, recoveries, closures, denials, and catastrophe information. Report policy administration terminology consistently and do not omit an endorsement merely because it is separate from the base policy (**B.2.15–B.2.37**, [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L86-L129)).

Maintain the source data, reconciliation materials, preparation methodology, assumptions, allocations, transformations, validation results, and records supporting each reported item. Correct material errors promptly, identify a corrected submission as a correction, and answer Department clarification requests with supporting records (**B.2.41–B.2.60**, [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L129-L183)).

### Data-call disclosures and deadline

Each submission must identify the responsible officer or employee and current contact information, disclose whether the submission was prepared by the insurer or a third party, and disclose material limitations, practice changes, estimates or allocations, unavailable values, restatements, affiliate or excluded business, treatment of policy transactions and endorsements, claim-basis and recovery treatment, location/classification methods, material external data or system changes, and material reconciliation differences (**B.3.1–B.3.23**, [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L185-L245)). The insurer must certify completeness and accuracy after reasonable inquiry through an authorized officer or representative, preserve supporting records, and correct material errors or omissions discovered after submission (**B.3.24–B.3.38**, [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L243-L281)).

DFS-2018-11 does **not** state one universal calendar due date in the supplied text. The filing is timely only when DFS receives it by the filing date and in the manner specified by the Department (**B.5.1–B.5.5**, [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L301-L317)). Treat the Department’s request and prescribed format as the controlling deadline configuration, including for a no-data filing (**B.5.7–B.5.10**, [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L313-L325)).

## HO 01 31, edition 2016-04: contract terms

### Cancellation, nonrenewal, and deductible-change notices

The attached endorsement repeats the current New York periods: at least **15 days** for nonpayment cancellation, **20 days** for other cancellation, and **60 days** for nonrenewal. The nonpayment notice states the amount due and action needed to avoid cancellation; other cancellation states the reason; nonrenewal states that the insurer does not intend to renew (**T.4–T.6**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L331-L345)). These clauses **implement DFS-2016-02 B.3.2–B.3.4** at the contract level; they do not make the 2010 45-day period applicable to the later population.

The form’s deductible-change provision requires written notice identifying the post-change deductible, affected coverage, circumstances, and effective date. A change applies only to a loss after the stated effective date; the form permits notice with a renewal offer or offer to continue coverage, subject to applicable law (**T.1–T.6**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L210-L225)). It also says a notice changes the prior deductible only when it says so, and oral statements do not change a deductible (**T.14–T.21**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L225-L240)). This provision does not specify a numeric advance-notice period; use any applicable law, filed form, or approved operational requirement that supplies one.

### Deductible rules

The endorsement’s windstorm-and-hail deductible applies to covered direct physical loss caused by windstorm or hail. The selected deductible is **not less than 1% and not more than 5%** under this form (**T.1–T.4**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L55-L75)). The form applies one deductible to covered loss from the same occurrence and permits separate deductibles for separate occurrences. It determines the covered amount first, subtracts the deductible before payment, and does not apply the deductible to an amount that is not covered (**T.26–T.35**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L85-L171)). The deductible does not create coverage or override exclusions (**T.45–T.55**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L137-L161)).

Do not describe the 1%–5% range as a New York bulletin minimum or maximum. DFS-2016-02 expressly says it does not establish or revise the all-other-perils deductible minimum, coinsurance threshold, or ALE percentage (**B.1.14**, [DFS-2016-02](../../bulletins/NY/dfs-2016-02-nonrenewal.md#L17-L23)); DFS-2018-11 likewise says the data call does not establish a Section I deductible minimum, an 80% condition, or an ALE limit (**B.1.10**, [DFS-2018-11](../../bulletins/NY/dfs-2018-11-data-call.md#L17-L22)). The form’s scope also leaves the “base deductible minimum,” “days to submit a signed, sworn proof of loss,” and “eighty percent condition” to the applicable policy language (**T.11–T.13**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L33-L40)).

### Claim and litigation deadlines

For a claim under the endorsement, the insurer acknowledges receipt within **15 days**; after receiving the requested information and documents, it accepts or rejects within **15 business days** and pays an accepted claim within **5 business days** (**T.5**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L450-L460)). The form permits a proof of loss to be requested but does not supply a standalone numeric proof-of-loss period in the cited provisions (**T.12**, **T.18–T.19**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L33-L40); [form](../../forms/HO/NY/HO-01-31/2016-04.md#L479-L487)). An action against the insurer must be brought within **two years after the date of loss**, subject to the form’s conditions and applicable law (**T.3**, [form](../../forms/HO/NY/HO-01-31/2016-04.md#L659-L667)).

## Internal New York underwriting and renewal controls

These controls are not New York regulatory requirements and do not change the policy. The New York appetite guide says it supports internal risk selection for new business, renewals, and existing-risk changes, and expressly says it is not part of the contract (**H.0.1–H.0.3**, [guide](../../guidelines/appetite/ny-homeowners.md#L7-L25)).

- **Authority and referrals:** Manual Rule 530 allows binding Coverage A up to **$750,000** and refers requests above that authority; it also refers risks with **3 paid property claims**, unresolved damage, or vacancy (**530.A–530.E**, [manual](../../manuals/underwriting/manual.md#L6855-L6891)). The appetite guide’s **$1,500,000** maximum is an appetite ceiling, not delegated bind authority (**H.1.1–H.1.2**, [guide](../../guidelines/appetite/ny-homeowners.md#L45-L53)). A risk above $750,000 therefore needs the manual’s referral even though it may remain within the guide’s broad appetite.
- **Renewal review:** Rule 700 requires review of changes affecting eligibility, exposure, valuation, occupancy, and loss potential; review of current-term losses and repairs; and referral of a renewal with **2 paid property claims**, vacancy, unresolved conditions, or material inspection conflicts (**700.A–700.S**, [manual](../../manuals/underwriting/manual.md#L9131-L9301)). The guide separately directs consistent roof-condition treatment for renewals and new business and requires a renewal deductible notice when a deductible change requires notice, with delivery documented in the file (**H.2.59**, **H.3.37–H.3.38**, [guide](../../guidelines/appetite/ny-homeowners.md#L575-L581); [guide](../../guidelines/appetite/ny-homeowners.md#L770-L778)).
- **Adverse-action workflow:** Rule 700 requires completed underwriting review, approval, factual support, and a mailing record before a notice of intent not to renew (**700.AT**, [manual](../../manuals/underwriting/manual.md#L9399-L9405)). Rule 800 requires correct action classification, verified policy/billing/claim/inspection information, approved language, policy identification, approved delivery, retained notice evidence, and reconciliation of final policy records (**800.A–800.H**, **800.Q–800.S**, **800.AM–800.BI**, [manual](../../manuals/underwriting/manual.md#L9497-L9563); [manual](../../manuals/underwriting/manual.md#L9569-L9585); [manual](../../manuals/underwriting/manual.md#L9777-L9865)).

Two internal timers require special care: Rule 800.E says **10 days** for a premium-default notice and Rule 800.G says **45 days** for notice of intent not to renew (**800.E**, **800.G**, [manual](../../manuals/underwriting/manual.md#L9510-L9539)). Those are internal workflow values and conflict with the supplied current NY bulletin/form values of **15 days** for nonpayment cancellation and **60 days** for current nonrenewal. Do not use the internal values as the final New York notice periods; route the configuration discrepancy for compliance and form governance.

## Operational checklist

1. Identify the policy, attached endorsement edition, action type, and applicable bulletin population before calculating a deadline.
2. Apply **60/20/15** for the current DFS-2016-02/form regime, or the documented **45-day** legacy nonrenewal rule only where DFS-2010-09 still governs.
3. Generate a written, policy-specific notice with the required action, reason, date, identity, recipient, delivery evidence, and any cure or payment disclosure.
4. Keep renewal underwriting and internal appetite decisions separate from the regulatory notice analysis; complete and document review before issuing adverse action.
5. For the homeowners data call, reconcile legal-entity data to source systems, disclose material limitations and methodology, certify through an authorized person, and use the Department’s requested filing date and format.
6. Apply the HO 01 31 deductible only as a contract term for a policy to which the endorsement attaches. Do not convert its 1%–5% wind/hail range into a statewide AOP rule.
7. Preserve notice images, mailing/transmission records, policy and form versions, approvals, underwriting support, data-call source/reconciliation records, and corrections for Department or internal review.

## Related pages

- [Editions and state attachments](../policy-assembly/editions-and-state-attachments.md)
- [New York appetite](../underwriting/guidelines/new-york-appetite.md)
- [Renewal and adverse action](../underwriting/manual/renewal-and-adverse-action.md)
- [State exceptions](../underwriting/manual/state-exceptions.md)
