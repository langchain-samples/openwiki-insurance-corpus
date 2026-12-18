---
type: underwriting-guidance
title: Renewal, Cancellation, and Adverse Action
description: Underwriting guidance for renewal review, loss and condition changes, adverse-action decisions, cancellation and nonrenewal notices, documentation, and state-specific escalation. Separates internal appetite and authority controls from legal and regulatory notice obligations.
tags: [underwriting, renewal, adverse-action, cancellation, nonrenewal, notice-controls, state-escalation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-bd188977e852f2ea442dcec3
    resource: repo://bulletins/FL/oir-2019-11-roof-age.md
  - id: openwiki-source-3e56fc05a722b22e22786e30
    resource: repo://bulletins/FL/oir-2023-04-roof-age-nonrenewal.md
  - id: openwiki-source-beb58abd88785f1cb2d087d1
    resource: repo://bulletins/NY/dfs-2010-09-nonrenewal.md
  - id: openwiki-source-68a2db0cd9edccc70901d481
    resource: repo://bulletins/NY/dfs-2016-02-nonrenewal.md
  - id: openwiki-source-ff8a10adb5aaa9d147aa506d
    resource: repo://guidelines/appetite/ny-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Renewal, Cancellation, and Adverse Action

This page operationalizes **Rule 700 — Renewal Underwriting** and **Rule 800 — Cancellation and Nonrenewal Procedures** in the Personal Lines Underwriting Manual. It is internal underwriting guidance: it constrains underwriting decisions, referrals, approvals, and form use, but it does **not** amend policy language or create coverage terms. The applicable policy, filed forms, law, and jurisdiction-specific requirements control customer rights.

Use this page with [authority and clearance](./authority-referrals-and-clearance.md), [inspection and records](./inspection-and-records.md), [state exceptions](./state-exceptions.md), [Florida operations](../../state-overlays/florida.md), [New York operations](../../state-overlays/new-york.md), and the [New York appetite guide](../guidelines/new-york-appetite.md). Claims and underwriting must remain separate; see [conditions, authority, and state operations](../../claims/manual/conditions-authority-and-state-operations.md) when a claim, coverage question, or state-handling issue is involved.

## Operating model

A renewal is a new underwriting decision about continued exposure, not an automatic continuation of the prior acceptance. A nonrenewal is an end-of-term decision; a cancellation terminates coverage before the end of the current term. A withdrawal, binding suspension, reinstatement, or policy change may have a different procedure. Select the action type before preparing a notice.

```mermaid
flowchart TD
  A["Open renewal or adverse-action file"] --> B["Verify policy status and action type"]
  B --> C["Review current risk, losses, conditions, and records"]
  C --> D{"Material concern or unresolved conflict?"}
  D -->|"No"| E["Release terms consistent with approved decision"]
  D -->|"Yes"| F["Hold and refer for underwriting review"]
  F --> G{"Approved continuation or adverse action?"}
  G -->|"Continue"| E
  G -->|"Adverse action"| H["Select jurisdictional notice control"]
  H --> I["Approve reason, notice, delivery, and timing"]
  I --> J["Issue notice and retain evidence"]
  J --> K["Reconcile policy, billing, underwriting, and claims records"]
```

*This flow shows the controlled path from renewal review through referral, notice approval, issuance, and record reconciliation.*

## Rule 700 — renewal review

Review every renewal for changes affecting **eligibility, exposure, valuation, occupancy, or loss potential**, and document the outcome and any referral basis. Confirm the named insured, mailing and risk addresses, contact information, and unresolved policy conditions before releasing terms. Prior acceptance does not waive current review.

At minimum, review and document:

- **Losses and claims.** Review current-term loss activity; **two paid property claims** require underwriting review under Rule 700.D. Evaluate cause, severity, recurrence, repairs, mitigation, open-claim status, and whether a reported circumstance may lead to a claim. Do not treat an open claim or known loss circumstance as routine renewal information when it prevents a reliable assessment.
- **Property and condition.** Check occupancy and use, vacancy or restricted access, construction or renovation, replacement-cost support, protective devices, maintenance, roof and building-envelope condition, plumbing/heating/electrical/mechanical systems, water intrusion, inspections, photographs, catastrophe damage, environmental conditions, and geographic hazards. Unrepaired roof damage, repeated moisture, material inspection findings, and unresolved prior loss-control requirements require referral or satisfactory mitigation as applicable.
- **Information quality.** An inspection report is valid for **12 months** under Rule 700.R. Obtain updated information when it expires or conditions may have changed. Reconcile conflicts among application, policy, claim, inspection, third-party, and insured information; do not assume favorable facts when material information is missing.
- **Eligibility and exceptions.** Review prior cancellation, nonrenewal, or rescission history, ownership and insurable interest, rental or business activity, attractive nuisances, fire protection, and prior underwriting exceptions. Do not continue an exception without confirming its basis and required approval.
- **Terms and authority.** Ensure approved restrictions, conditions, endorsements, deductibles, eligibility, and rating action appear in the renewal transaction. Apply decisions consistently to similarly situated risks and obtain approval before releasing a renewal outside assigned authority.

### Roof and other condition changes

Internal condition criteria are not notice rules. A roof age or condition indicator can trigger review, a request for evidence, mitigation, referral, or an adverse decision; it cannot by itself change the policy’s settlement language. In Florida, OIR-2023-04 specifically requires reliable, relevant roof information, consideration of credible replacement or repair evidence, and a documented evaluation before a roof-age-based nonrenewal. It also distinguishes roof eligibility from policy loss-settlement provisions and says the bulletin does not amend the policy.

Accordingly, record the source and date of roof information, material or configuration, inspection findings, replacement or repair evidence, disputed information, reviewer, and final disposition. Do not make roof replacement a condition without an identified underwriting basis, and do not use claim-settlement language to explain an eligibility decision. Escalate conflicting or disputed information before finalizing terms or notice.

## Rule 800 — cancellation, nonrenewal, and adverse-action controls

Rule 800 requires the reviewer to identify whether the proposed action is **cancellation, nonrenewal, withdrawal, or binding suspension**, verify that the policy is active, and confirm that the basis is supported by verified policy, billing, inspection, claim, and applicant information. Hold automated processing when material information is under review. A pending nonrenewal blocks renewal output until resolved.

### Internal manual thresholds and controls

These are manual controls, not a complete statement of state-law notice periods:

- For premium default, Rule 800.E requires a notice providing **10 days before cancellation**, stating the amount due and available cure method.
- For nonpayment-independent cancellation, use the cancellation notice and specific supporting reason required by Rule 800.F; do not substitute a nonrenewal form.
- For nonrenewal, Rule 800.G requires issuing the notice of intent not to renew **at least 45 days before the expiration event** and using approved reason language.
- A renewal deductible change requiring notice must use the approved renewal deductible communication under Rule 800.H.
- Use carrier-approved reason descriptions; identify the policy and insured; use the approved delivery channel; validate the address; review returned mail; and do not rescind, replace, or backdate a notice without the required authorization.
- Pause for a disputed reason, allegation of inaccurate information, unclear inspection, pending payment, open claim, or material correction. Escalate unusual facts, uncertain authority, jurisdictional uncertainty, threatened complaints, legal demands, and regulatory inquiries rather than inventing local handling.

### Notice content and issuance checklist

Before release, confirm the notice:

1. names the correct insurer, named insured, policy, affected coverage, and effective event;
2. accurately identifies **cancellation** versus **nonrenewal**;
3. states the actual, verified, specific reason in clear and neutral language;
4. uses the jurisdictionally approved form and reason wording without unsupported edits;
5. states any cure, correction, reconsideration, or information-submission process that is actually available;
6. uses the required delivery method and current address; and
7. produces an issuance, mailing or transmission, consent where relevant, and delivery record.

A notice is not a substitute for the underwriting file. Retain the facts considered, source and verification date, loss and inspection material, policy status, authority and approval, reason code and wording, notice image, delivery evidence, correspondence, disputes, corrections, withdrawal or replacement decision, and final policy-system disposition. Preserve original records; add corrective documentation rather than overwriting them. Rule 800.BI requires completion of notice, approval, and retention activity before closing the adverse-action file.

## State-specific escalation

State rules and bulletins may impose more protective or different requirements than the internal 45-day control. Never calculate a customer-facing deadline from Rule 800 alone. Identify the risk state, action type, policy form, effective event, current bulletin or filing, delivery method, and any applicable state exception; then escalate uncertainty to compliance or designated state operations before notice issuance.

### Florida

For Florida residential property risks involving roof age or condition, OIR-2023-04 requires written nonrenewal notice **at least 120 days before the policy expiration date**, a clear nonrenewal label and effective date, a specific principal reason, identification of the roof information relied upon, contact information, and retention of the notice, delivery evidence, and supporting underwriting materials. It also requires consideration of timely roof information before finalizing the decision and withdrawal or correction when the stated basis is inaccurate.

The seed materials also contain OIR-2019-11, which states **90 days** for a roof-related nonrenewal. Because the Florida source set contains different period statements, do not select between them by intuition or use the manual’s 45-day minimum as a Florida override. Escalate to current compliance/state operations for the controlling requirement and filed form before issuing the notice. In either case, do not describe an information request as a final nonrenewal, and do not state roof age as the reason when the actual basis includes other considerations.

### New York

New York materials require clear separation of cancellation and nonrenewal, a policy-specific and effective-date notice, a reason specific enough to explain the action, approved/current form handling, and records showing content, delivery, and supporting underwriting facts. Claim-based action requires verified, relevant claim information; an inquiry or unverified allegation is not automatically a claim; and a material correction before effectiveness requires reevaluation and appropriate corrective action.

The supplied New York bulletins state different timing controls. DFS-2010-09 states at least **45 days** before the policy end date for nonrenewal and **20 days** before cancellation for reasons other than nonpayment. DFS-2016-02 states at least **60 days** before expiration for nonrenewal, **20 days** for cancellation other than nonpayment, and **15 days** for cancellation for nonpayment. Treat this as a mandatory escalation point: confirm which current requirement, form, effective-date rule, and policy-specific state exception applies before mailing. The 2016 bulletin also requires review of later information that materially affects the stated basis and clear written communication of a withdrawal.

For New York renewals, the appetite guide reinforces that this internal guide applies to renewal business, that roof-condition requirements apply consistently to renewals and new business, and that renewal deductible notices requiring notice must be provided and documented. Those are internal underwriting controls; they do not replace the applicable New York notice obligation or change the policy.

## Escalation and failure handling

Stop processing and refer when the file contains a material information conflict, unsupported reason, missing approval, wrong or stale address, returned mail, pending payment, open or misclassified claim, disputed inspection, roof evidence that could change the decision, duplicate or conflicting notice, policy-system discrepancy, or a complaint or regulatory contact. Coordinate with claims when cancellation or nonrenewal could affect claim handling, but do not allow claim handling language to become an underwriting notice reason without a supported underwriting basis.

If a notice is materially wrong, preserve the original, correct the record, obtain required authority, and determine whether withdrawal, corrected notice, reinstatement, or another corrective action is required. Reconcile underwriting, billing, policy, and claims systems after the final disposition. Close only when the approved action, required notice, delivery evidence, corrections, and retention record are complete.

## Source boundaries

- Internal controls: `manuals/underwriting/manual.md`, Rules 700 and 800.
- Florida: `bulletins/FL/oir-2023-04-roof-age-nonrenewal.md` and `bulletins/FL/oir-2019-11-roof-age.md`.
- New York: `bulletins/NY/dfs-2010-09-nonrenewal.md`, `bulletins/NY/dfs-2016-02-nonrenewal.md`, and `guidelines/appetite/ny-homeowners.md`.

When a source changes or sources conflict, preserve the internal/manual distinction and escalate the customer-facing requirement before issuing or revising a notice.
