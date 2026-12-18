---
type: underwriting-guidance
title: Renewal, Cancellation, and Adverse Action
description: Internal workflow for renewal reassessment, loss and property-condition review, adverse-action classification, notice controls, and catastrophe binding suspension. State-specific notice requirements and policy terms control over this manual procedure.
tags: [underwriting, renewal, nonrenewal, cancellation, adverse-action, catastrophe-control]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-3e56fc05a722b22e22786e30
    resource: repo://bulletins/FL/oir-2023-04-roof-age-nonrenewal.md
  - id: openwiki-source-68a2db0cd9edccc70901d481
    resource: repo://bulletins/NY/dfs-2016-02-nonrenewal.md
  - id: openwiki-source-0d6a76164fce2d196a0998b8
    resource: repo://forms/HO/NY/HO-01-31/2016-04.md
  - id: openwiki-source-ff8a10adb5aaa9d147aa506d
    resource: repo://guidelines/appetite/ny-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Renewal, Cancellation, and Adverse Action

## Scope and authority

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
This page describes the carrier’s **internal underwriting workflow**. Rules 700 and 800 in the [underwriting manual](../../manuals/underwriting/manual.md) are operational controls: they are not regulatory requirements and do not amend an insurance contract. The applicable policy, filed forms, law, and state requirements control the customer-facing action. For state context, see the [Florida state overlay](../../state-overlays/florida.md), [New York state overlay](../../state-overlays/new-york.md), and [New York appetite guide](../guidelines/new-york-appetite.md).

The workflow has two purposes:

- reassess whether the expiring risk still fits appetite and whether prior conditions or losses remain material; and
- prevent a cancellation, nonrenewal, renewal offer, or binding suspension from being issued with the wrong action type, unsupported reason, missing approval, or unreliable notice record.

```mermaid
flowchart TD
    A["Start renewal or adverse-action review"] --> B["Verify policy status, parties, address, and location"]
    B --> C["Review losses, open claims, conditions, occupancy, and exposure changes"]
    C --> D{"Material issue or missing information?"}
    D -->|"No"| E["Confirm terms and authority"]
    D -->|"Yes"| F["Obtain evidence and refer for underwriting judgment"]
    F --> G{"Risk remains acceptable?"}
    G -->|"Yes"| E
    G -->|"No"| H["Select action type"]
    E --> I["Release renewal terms and document disposition"]
    H --> J{"Cancellation, nonrenewal, or binding suspension?"}
    J -->|"Cancellation or nonrenewal"| K["Validate reason, effective event, notice, and approval"]
    J -->|"Binding suspension"| L["Confirm territory, forecast trigger, and authorized release path"]
    K --> M["Issue through approved channel and retain evidence"]
    L --> N["Hold affected transactions until authorized release"]
```

*This flow shows the internal decision path from fact review through renewal, adverse action, or catastrophe binding control.*

## Renewal review: reassess the current risk

Rule 700 requires a review of every renewal file for changes affecting eligibility, exposure, valuation, occupancy, or loss potential. The reviewer should document the outcome and the basis for any referral rather than treating renewal as an automatic continuation.

### First establish a reliable file

Before releasing renewal terms, verify the named insured, mailing address, risk address, contact information, mortgagee or other interested-party information, and any ownership or legal-interest change. Resolve conflicting sources before correspondence or terms are released. Returned or undeliverable underwriting correspondence is itself a reason to research the address and document the result.

Check the policy record for unresolved underwriting conditions, prior exceptions, pending cancellation or nonrenewal activity, open claims, and known loss circumstances. Do not allow a routine renewal transaction or endorsement to override a pending adverse action; Rule 800 requires the renewal output to be blocked until that action is resolved.

### Reassess losses and repairs

Review current-term loss activity and refer a renewal with **two paid property claims** for underwriting review. Do not stop at the claim count: evaluate cause, severity, recurrence, corrective action, repair completion, and whether the loss pattern indicates an unresolved hazard. Review open claims, subrogation or litigation developments, and any new loss circumstance that prevents a reliable assessment.

Verify that repairs after prior losses are complete when repair status affects acceptability. Incomplete roof, exterior, water, or other material repairs require referral and evidence of the outstanding exposure. A prior catastrophe loss is not automatically disqualifying; reassess current damage, repair quality, mitigation, and recurrence concerns.

<!-- openwiki: broken internal link [../../forms/HO/FL/HO-01-09/2023-07.md] file "../../forms/HO/FL/HO-01-09/2023-07.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The renewal decision is an underwriting decision, not a claim coverage determination. The Florida HO-01-09 form states that a request for information, inspection, estimate, or proof of loss does not constitute a claim denial, and that payment or investigation does not admit coverage ([form provisions](../../forms/HO/FL/HO-01-09/2023-07.md)). Keep claim records and underwriting records accurate and separate. Do not use anticipated claim payment treatment to override a present roof-eligibility decision; the New York appetite guidance expressly separates roof condition from valuation and loss settlement ([roof guidance](../guidelines/new-york-appetite.md)).

### Reassess condition, occupancy, and exposure

Review, as applicable:

- occupancy, vacancy, unoccupancy, short-term or room rental, business activity, and restricted access;
- construction, additions, renovation, demolition, replacement cost, protection class, and other valuation inputs;
- plumbing, heating, electrical, mechanical systems, maintenance, water intrusion, drainage, grading, mold, contamination, and environmental conditions;
- roof condition, exterior deterioration, prior inspection findings, photographs, protective devices, and loss-control requirements; and
- geographic and catastrophe exposure, including surrounding conditions that affect access, protection, drainage, or accumulation.

A Rule 700 inspection report remains valid for 12 months. Obtain updated information when it is stale or conditions may have changed. Resolve conflicts between inspection, application, policy, claim, and other reliable information before finalizing terms. When material information remains unavailable after reasonable follow-up, document the missing information and refer the file rather than assuming favorable facts.

<!-- openwiki: broken internal link [../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md] file "../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Roof age is not a substitute for roof condition. Florida’s roof-age bulletin requires reliable, relevant roof information, consideration of credible replacement or repair evidence, and review of timely information before a roof-age-based nonrenewal. New York guidance similarly requires consistent review of roof condition for renewals and new business. Use the [Florida roof-age bulletin](../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md) and [New York appetite roof guidance](../guidelines/new-york-appetite.md) for those state-specific controls.

### Resolve authority and document the disposition

Apply the appetite and authority limits before offering terms outside ordinary handling. Continue an exception only when its original basis remains valid and the required approval is recorded. Rule 700 requires the renewal file to contain the material facts, sources, contacts, exceptions, approvals, and final disposition. The final renewal offer must match the approved eligibility, coverage, rating, restrictions, and deductible action.

## Classify the action before communicating it

Rule 800 requires the reviewer to identify whether the proposed transaction is a **renewal, cancellation, nonrenewal, withdrawal, or binding suspension** and to use the matching procedure. These actions are not interchangeable:

- **Renewal** continues coverage at expiration, potentially on different premium, coverage, condition, or deductible terms when permitted by the policy and applicable requirements.
- **Nonrenewal** declines continuation at the policy expiration. It does not end the current term early.
- **Cancellation** ends the policy before expiration and requires a cancellation basis and effective date permitted by the policy and applicable law.
- **Binding suspension** is a temporary internal control on accepting new exposure or changing exposure in an affected catastrophe area; it is not a customer notice of cancellation or nonrenewal.

<!-- openwiki: broken internal link [../../forms/HO/NY/HO-01-31/2016-04.md] file "../../forms/HO/NY/HO-01-31/2016-04.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/NY/HO-01-31/2016-04.md] file "../../forms/HO/NY/HO-01-31/2016-04.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The New York HO-01-31 form makes the contractual distinction explicit: cancellation terminates before expiration, while nonrenewal is the decision not to continue at expiration ([T.1–T.6](../../forms/HO/NY/HO-01-31/2016-04.md)). It also states that cancellation does not determine the coverage of a loss occurring before the cancellation effective date ([T.23–T.24](../../forms/HO/NY/HO-01-31/2016-04.md)). Do not use an adverse-action workflow to decide a claim, and do not use a cancellation notice as a substitute for a nonrenewal notice.

Before notice preparation, verify that the policy is active, no prior action controls the outcome, the proposed reason is supported by verified policy, billing, inspection, claim, and applicant information, and any material dispute or inaccurate-information allegation has been reviewed. Stop automated adverse-action processing while material policy information is under review. Hold the action when required information, jurisdictional review, or approval is missing.

## Notice preparation and approval controls

The internal control sequence is:

1. **Confirm the action and effective event.** Reconcile the policy, underwriting, billing, and claims records so the action type and effective date agree.
2. **Verify the basis.** Use a completed underwriting or policy-administration determination. A generic “does not meet guidelines” reason is not a substitute for the factual basis required by the applicable jurisdiction.
3. **Check the recipient and identifier.** Use the correct named insured, policy number, risk, mailing address, and any additionally entitled recipient required by law or the policy.
4. **Use approved language.** Rule 800 requires the carrier-approved reason description and prohibits changing approved wording without underwriting authorization. Keep the communication clear, neutral, factual, and limited to the approved reason.
5. **Apply the jurisdictional notice rule.** Confirm the state, action type, policy form, required timing, delivery method, and any state-specific explanation or reconsideration process before release.
6. **Obtain approval.** Record the approving person or unit, approval scope, reason, evidence reviewed, and any authorized exception. A producer or service provider may assist but does not replace carrier decision authority.
7. **Issue and retain evidence.** Use an approved delivery channel, validate the address, preserve the notice image and correspondence, and retain mailing, transmission, and processing evidence. Review returned mail, duplicate queues, system exceptions, and reconciliation failures promptly.
8. **Correct or withdraw under control.** Do not rescind or replace an issued action without authorization. A replacement or withdrawal must state the controlling policy status and be delivered with its own evidence; a material change in reason requires underwriting and compliance review.

Customer questions should go to an authorized servicing channel. Disputed reasons, inaccurate inspection or claim information, threatened complaints, legal demands, and regulatory inquiries must be escalated rather than resolved through informal service handling.

## State notice controls

The following timing and content are state-specific controls, not replacements for a current legal or form review. When a policy, law, bulletin, or approved form provides greater protection or a different requirement, use the controlling requirement and escalate uncertainty.

### Florida

<!-- openwiki: broken internal link [../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md] file "../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md" does not exist. Fix the href or restore the target, then delete this comment. -->
For a Florida roof-age or roof-condition nonrenewal, OIR-2023-04 requires a written nonrenewal notice delivered in the required manner at least **120 days before policy expiration**. The notice must clearly identify itself as a nonrenewal, state the effective date, give the principal reason in specific terms, identify the roof condition or information relied upon when applicable, explain whether updated roof information may be submitted and how, provide accessible contact information, and preserve the notice, delivery evidence, and supporting underwriting materials ([B.3.16–B.3.29](../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md)).

<!-- openwiki: broken internal link [../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md] file "../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The same bulletin requires review of credible replacement, repair, or improvement evidence before a roof-age-based nonrenewal and consideration of timely information before finalization. Correct or withdraw the action when submitted information shows that the stated basis is inaccurate. Do not label the action as roof-age-only when other underwriting reasons actually support it, and do not overstate an inspection finding ([B.2.5–B.2.7, B.2.12–B.2.14, B.2.20–B.2.26](../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md)).

The Florida HO-01-09 form is relevant to separating underwriting from claims handling and to the policy’s roof settlement language; it is not a substitute for the state’s nonrenewal notice rule. For a Florida cancellation or a non-roof action, consult the current controlling law, policy form, and approved notice process rather than applying the roof-age bulletin by analogy.

### New York

<!-- openwiki: broken internal link [../../bulletins/NY/dfs-2016-02-nonrenewal.md] file "../../bulletins/NY/dfs-2016-02-nonrenewal.md" does not exist. Fix the href or restore the target, then delete this comment. -->
For New York policies, DFS-2016-02 requires at least **60 days before policy expiration for nonrenewal**, **20 days before the effective date for cancellation other than nonpayment**, and **15 days before the effective date for cancellation for nonpayment**. The bulletin also requires the notice to identify whether it is a cancellation or nonrenewal, identify the policy number and insurer, state the effective date and specific reason, use the required delivery method, and preserve content and delivery evidence ([B.3.1–B.3.12](../../bulletins/NY/dfs-2016-02-nonrenewal.md)).

<!-- openwiki: broken internal link [../../forms/HO/NY/HO-01-31/2016-04.md] file "../../forms/HO/NY/HO-01-31/2016-04.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/NY/dfs-2016-02-nonrenewal.md] file "../../bulletins/NY/dfs-2016-02-nonrenewal.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The New York HO-01-31 policy form states the same policy-level timing distinctions: 15 days for nonpayment cancellation, 20 days for other cancellation, and 60 days for nonrenewal ([T.1–T.6](../../forms/HO/NY/HO-01-31/2016-04.md)). Treat the form as contractual language and the bulletin as a regulatory notice requirement; do not present either as permission to skip the other. The bulletin additionally requires the stated reason to be specific and supported, prohibits confusing cancellation with nonrenewal, and requires correction of material errors ([B.3.9–B.3.18](../../bulletins/NY/dfs-2016-02-nonrenewal.md)).

<!-- openwiki: broken internal link [../../bulletins/NY/dfs-2016-02-nonrenewal.md] file "../../bulletins/NY/dfs-2016-02-nonrenewal.md" does not exist. Fix the href or restore the target, then delete this comment. -->
When claims information supports a New York cancellation or nonrenewal, verify that the information is relevant, accurate, and related to the underwriting decision. Distinguish an actual claim from an inquiry or report that did not become a claim, and state the specific claims circumstance without unnecessary personal information ([B.4.1–B.4.11](../../bulletins/NY/dfs-2016-02-nonrenewal.md)).

## Catastrophe binding suspension

Rule 800 requires suspension of **new binding when forecast landfall is within 72 hours**, with affected submissions referred for catastrophe review. The control applies not only to new business but also to coverage increases and location additions in the affected area. Confirm the affected territory from reliable location information, document the forecast source and suspension decision, and escalate uncertain territory. Release the suspension only after authorized underwriting confirmation; do not rely on informal reports that conditions improved.

A binding suspension controls acceptance of new or increased exposure. It does not itself cancel an existing policy, nonrenew an expiring policy, or change claim coverage. Keep the suspension record, referral, disposition, and authorized release together with the affected transaction.

## File-completion checklist

Close the renewal or adverse-action file only when the record contains, as applicable:

- verified policy status, named insured, address, risk location, and interested parties;
- the losses, open claims, repairs, inspections, conditions, occupancy, valuation, and catastrophe facts reviewed;
- the evidence used to resolve conflicts or reconsider roof, loss, or condition information;
- the action type, reason, effective event, jurisdictional timing, approved language, and required approval;
- the issued notice or renewal terms, delivery channel, address validation, and mailing or transmission evidence;
- any hold, dispute, correction, withdrawal, returned-mail, duplicate, system-exception, or escalation record; and
- the final policy-system disposition reconciled with underwriting, billing, and claims records.

This record supports internal quality review and later complaint or audit response. It does not convert the manual into regulatory or contractual authority.
