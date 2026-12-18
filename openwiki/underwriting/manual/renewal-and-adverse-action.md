---
type: underwriting-guidance
title: Renewal, Cancellation, and Nonrenewal
description: Operational guidance for manual renewal review, cancellation and nonrenewal decisions, adverse-action controls, documented reasons, notice timing, and Florida and New York escalation. Separates internal underwriting direction and regulatory bulletin duties from contractual policy coverage.
tags: [underwriting, renewal, cancellation, nonrenewal, adverse action, Florida, New York]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-3e56fc05a722b22e22786e30
    resource: repo://bulletins/FL/oir-2023-04-roof-age-nonrenewal.md
  - id: openwiki-source-beb58abd88785f1cb2d087d1
    resource: repo://bulletins/NY/dfs-2010-09-nonrenewal.md
  - id: openwiki-source-68a2db0cd9edccc70901d481
    resource: repo://bulletins/NY/dfs-2016-02-nonrenewal.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-ff8a10adb5aaa9d147aa506d
    resource: repo://guidelines/appetite/ny-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---

# Renewal, Cancellation, and Nonrenewal

## Scope and boundaries

This page describes the internal manual workflow for deciding whether a homeowners risk may continue and for routing a cancellation or nonrenewal through controlled review. It is not a policy coverage provision. The [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md) supplies internal underwriting guidance; state bulletins supply separate regulatory notice and recordkeeping duties; the issued policy, declarations, endorsements, and applicable law control coverage and contractual rights.

Keep the instruments separate:

- **Internal guidance**: Rules 700 and 800 direct review, authority, referrals, reasons, approvals, and file controls. The [Florida Homeowners Appetite Guide](../../../guidelines/appetite/fl-homeowners.md) and [New York Homeowners Appetite Guide](../../../guidelines/appetite/ny-homeowners.md) support selection and referral decisions. Neither guide promises renewal, changes a policy, or creates coverage.
- **State bulletins**: the [Florida OIR-2023-04 bulletin](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md) and [New York DFS-2016-02 bulletin](../../../bulletins/NY/dfs-2016-02-nonrenewal.md) impose state-specific underwriting, notice, delivery, and recordkeeping expectations. A bulletin does not amend an issued policy or supply a coverage grant.
- **Contract**: Apply the policy and attached forms for coverage, settlement, deductibles, and the policyholder’s contractual rights. Do not use an internal adverse-action reason or a bulletin as if it were policy language.

## Renewal decision workflow

Review every renewal as a current eligibility decision, not as an automatic continuation. Rule 700 requires review of changes affecting eligibility, exposure, valuation, occupancy, and loss potential, followed by a documented outcome and referral basis ([Rule 700](../../../manuals/underwriting/manual.md#rule-700--renewal-underwriting)).

```mermaid
flowchart TD
    A["Open renewal file"] --> B["Verify parties location policy status and current facts"]
    B --> C["Review losses occupancy condition valuation inspections and prior actions"]
    C --> D{"Material concern or missing information?"}
    D -->|"No"| E["Confirm terms match approved decision"]
    D -->|"Yes"| F["Refer and hold renewal output"]
    F --> G{"Resolved and authorized?"}
    G -->|"Yes"| E
    G -->|"No"| H["Select supported adverse action or other disposition"]
    E --> I["Issue renewal and required disclosures"]
    H --> J["Classify action and prepare controlled notice"]
    J --> K["Verify timing delivery approval and file record"]
```

*This flow summarizes the internal renewal-to-disposition controls; state notice rules below determine the applicable jurisdictional notice duties.*

### Minimum renewal review

Record the facts reviewed, sources, contacts, decisions, and any referral contemporaneously. At minimum:

1. Confirm the named insured, mailing address, risk address, contact information, policy status, ownership or legal interest, mortgagee and other interested-party information.
2. Review unresolved underwriting conditions, prior exceptions, prior cancellation/nonrenewal/rescission history, payment history where available, and any conflicting system, third-party, inspection, claim, or insured information.
3. Reassess occupancy and use: owner occupancy where required, vacancy or restricted access, business or short-term-rental activity, household or animal exposure, and other changes that may move the risk outside appetite.
4. Reassess physical and financial exposure: construction or renovation, replacement cost, protection, maintenance, roof and water intrusion, plumbing/heating/electrical systems, catastrophe damage, environmental conditions, foundation or earth movement, and known loss circumstances.
5. Review loss activity for cause, severity, recurrence, repairs, mitigation, open claims, and relevant recovery or litigation information. **Refer a renewal risk with 2 paid property claims** for underwriting review under internal Rule 700.D. Do not treat the count as an automatic nonrenewal reason; evaluate the facts and document the disposition.
6. Confirm inspection currency. An inspection report remains valid for **12 months** under Rule 700.R; obtain updated information when it is older or conditions may have changed. Resolve conflicts before finalizing terms.
7. Confirm that approved restrictions, conditions, endorsements, eligibility, and rating actions appear accurately in the renewal transaction. Do not continue an exception without confirming its basis, and obtain approval for any renewal outside assigned authority.

If material information remains unavailable after reasonable follow-up, or sources cannot be reconciled, hold the decision and refer it. Do not assume favorable facts or release renewal terms while a material nonrenewal is pending; Rule 800.O requires the renewal output to be blocked until that decision is resolved.

## Classify and control adverse action

Rule 800 requires the file to identify whether the proposed action is **cancellation**, **nonrenewal**, **withdrawal**, or **binding suspension**. Cancellation ends coverage before the current term expires; nonrenewal declines continuation at expiration. Do not substitute a cancellation process or notice for a nonrenewal process ([Rule 800](../../../manuals/underwriting/manual.md#rule-800--cancellation-and-nonrenewal-procedures)).

Before preparing a notice:

- verify that the policy is active and that no prior action controls the result;
- confirm a valid, supportable carrier basis using verified policy, billing, inspection, claim, and applicant information;
- pause when a material fact, inaccurate-information allegation, disputed inspection, payment, claim, or system status is under review;
- apply authority limits and obtain the required approval before releasing an outside-authority renewal or adverse action;
- review jurisdictional requirements and use the approved reason description and delivery channel;
- state the correct policy identifier, insured name, action, effective event, and factual reason;
- prevent duplicate or conflicting notices; and
- retain the notice image, form/version, mailing or transmission evidence, approval, supporting records, and any correction, withdrawal, complaint, or escalation.

Use neutral, factual language. Do not issue adverse action merely because a customer asked coverage or billing questions, to resolve service dissatisfaction, or on unsupported or irrelevant claim information. Direct questions to authorized servicing; refer disputed reasons, threatened complaints, legal demands, regulatory inquiries, unusual facts, and uncertain authority to underwriting leadership or designated compliance support. Do not backdate, rescind, withdraw, or materially change an issued action without authorized underwriting/compliance approval. If later information changes the stated basis, stop processing and correct or withdraw the action as authorized.

### Internal timing and thresholds

These are internal manual controls, not policy terms and not universal state-law deadlines:

| Control | Internal requirement | Handling |
| --- | --- | --- |
| Paid property losses | Refer renewal risk with **2 paid property claims** | Review cause, severity, recurrence, repairs, and mitigation; document the final disposition. |
| Inspection currency | Report valid for **12 months** | Obtain updated information when expired or conditions may have changed. |
| General nonrenewal workflow | Issue intent-not-to-renew notice at least **45 days** before expiration under Rule 800.G | Use approved reason language, but apply the longer applicable state or policy requirement. |
| Premium default | Provide **10 days** before cancellation for nonpayment under Rule 800.E | State amount due and available cure method; verify posted payments and arrangements before cancellation. |
| Roof-age referral matrix | Refer a risk with roof age **25 years or more** for declination processing under Rule 900.D | This is an internal referral threshold, not an automatic nonrenewal and not a policy settlement rule; record any authorized exception. |

The manual’s 45-day general nonrenewal control is a floor for internal processing, not a safe substitute for state-specific requirements. Florida’s current roof-related bulletin can require 120 days, and New York’s current bulletin requires 60 days; use the applicable state rule below and escalate uncertainty before notice issuance.

## State-specific escalation and notice duties

### Florida

For Florida risks, review the [Florida state overlay](../../state-overlays/florida.md), the [Florida appetite guide](../guidelines/florida-appetite.md), and the applicable policy period. The internal Florida appetite guidance is selection guidance: it treats a roof at **15 years or greater** as requiring inspection before binding and does not support binding at **20 years or greater** without the applicable authorized handling. These are internal appetite controls, not contractual coverage terms and not an automatic renewal or nonrenewal decision. Refer mixed materials, extensive repairs, inconsistent records, unverified condition, active leakage, or unresolved damage.

The separate [**OIR-2023-04 bulletin**](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md) applies to Florida residential property written by an admitted insurer when roof age is used in underwriting, renewal, or nonrenewal. It requires reliable, relevant roof-age information; identification of material and configuration; distinction between roof age and condition; consistent standards; consideration of credible replacement, repair, inspection, permit, invoice, photograph, affidavit, or alternative evidence; and a meaningful opportunity to submit information. Before finalizing a roof-age-based nonrenewal, review timely information received before the proposed effective date and correct or withdraw the action if the stated basis is inaccurate. A roof-related notice must state the specific supported reason rather than a generic underwriting label. Preserve the evidence, rule version, notice, delivery record, and review disposition.

For OIR-2023-04 actions, provide the written nonrenewal notice at least **120 days before policy expiration**. For property with a roof **15 years old**, the bulletin requires an inspection before binding and disclosure before premium payment or acceptance that the inspection may affect eligibility, terms, premium, or whether coverage is offered. These are bulletin underwriting and notice duties; they do not themselves alter the policy’s coverage or settlement provisions. Escalate roof-age disputes, incomplete or conflicting evidence, vendor errors, and any timing uncertainty before issuing notice.

Florida’s bulletin duties are separate from Florida deductible disclosures and from the policy’s contractual roof settlement language. If a renewal changes a deductible, use the applicable approved disclosure and confirm delivery; do not describe an internal threshold or bulletin as a deductible or settlement term.

### New York

For New York risks, review the [New York state overlay](../../state-overlays/new-york.md) and the current policy/form scope. The New York appetite guide applies to new and renewal business and requires consistent treatment of roof condition and documented evidence; it is internal selection guidance, not a policy provision. Escalate incomplete roof information, unusual construction or surfacing, conflicting records, or a condition outside ordinary review. Rule 530.B adds a New York internal referral at **3 paid property claims**; it supplements, rather than replaces, the general Rule 700.D referral at 2 paid property claims. Rule 530.A also refers a Coverage A request above **$750,000** before binding, so route a renewal that requires such a binding or authority decision to the designated reviewer. Rule 530.BC requires recorded underwriting direction before issuing a New York notice of intent not to renew.

The governing notice source for current actions is [**DFS-2016-02**](../../../bulletins/NY/dfs-2016-02-nonrenewal.md), effective 2016-02-22. It applies to cancellation and nonrenewal notices for New York risks, including notices issued through a producer or other representative; the insurer remains responsible. Classify the action correctly, identify the policy and coverage, named insured, insurer and contact information, effective date, and specific supported reason, and use a delivery method with reliable evidence of mailing or transmission. Preserve the notice, form/version, delivery and consent evidence where electronic delivery is used, supporting decision records, and any correction or withdrawal.

Current DFS-2016-02 minimum lead times are:

- **Nonrenewal: 60 days before policy expiration.**
- **Cancellation for a reason other than nonpayment: 20 days before the cancellation effective date.**
- **Cancellation for nonpayment: 15 days before the cancellation effective date.**

Do not use the superseded [**DFS-2010-09**](../../../bulletins/NY/dfs-2010-09-nonrenewal.md) 45-day nonrenewal period for a current DFS-2016-02 action. The 2010 edition remains relevant only to policies written under its earlier scope; identify the applicable policy and notice regime before using an older template. A notice must not rely solely on an internal code, vague label, or unsupported reason. Review material information received after issuance and correct or withdraw the action when required.

## File closure and escalation checklist

Before closing a renewal or adverse-action file, confirm:

- the action type and policy status are correct;
- the risk facts, sources, thresholds, inspection status, losses, and referral disposition are recorded;
- the reason is factual, approved, consistent with the file, and not presented as policy coverage language;
- the applicable state deadline and recipient/delivery requirements were calculated and met;
- the notice image, form/version, mailing or transmission evidence, approval, and supporting records are retained;
- renewal output and servicing transactions do not conflict with a pending adverse action;
- later information, returned mail, disputes, complaints, or regulatory inquiries have been routed and documented; and
- required notice, approval, reconciliation, and retention work is complete before the file is closed.

When jurisdiction, authority, policy status, reason support, or notice timing is uncertain, place the action on hold and escalate. Do not create local handling outside approved controls.

## Related guidance

- [Florida State Overlay](../../state-overlays/florida.md)
- [New York State Overlay](../../state-overlays/new-york.md)
- [Florida Appetite Guide](../guidelines/florida-appetite.md)
<!-- openwiki: broken internal link [../guidelines/ny-homeowners.md] file "../guidelines/ny-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [New York Appetite Guide](../guidelines/ny-homeowners.md)
- [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md)
