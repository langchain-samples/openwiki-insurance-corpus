---
type: state overlay
title: New York State Overlay
description: New York homeowners implementation reference covering the HO 01 31 amendatory form, cancellation and nonrenewal notices, Department data-call controls, and underwriting appetite boundaries.
tags: [New York, homeowners, state requirements, notices, underwriting]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-68a2db0cd9edccc70901d481
    resource: repo://bulletins/NY/dfs-2016-02-nonrenewal.md
  - id: openwiki-source-f07c86e7ef3bb8c30e79f8ee
    resource: repo://bulletins/NY/dfs-2018-11-data-call.md
  - id: openwiki-source-0d6a76164fce2d196a0998b8
    resource: repo://forms/HO/NY/HO-01-31/2016-04.md
  - id: openwiki-source-ff8a10adb5aaa9d147aa506d
    resource: repo://guidelines/appetite/ny-homeowners.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---
# New York State Overlay

This overlay connects New York homeowners underwriting guidance with the New York amendatory endorsement and operational bulletin requirements. The endorsement applies when New York law governs and controls over a conflicting policy provision; provisions not changed by the endorsement remain applicable. Internal appetite guidance is not a contract and cannot change coverage or claim duties.

## Policy form and coverage implementation

The **HO 01 31 New York Amendatory Endorsement (Edition 2016-04)** applies to the HO-3 policy for New York risks effective April 1, 2016. It changes the policy only where its language says so, and New York law controls where required. A coverage, condition, exclusion, or limitation should therefore be implemented from the endorsement and governing policy language rather than from an underwriting note.

For windstorm and hail losses, the endorsement sets the selected deductible at no less than 1% and no more than 5%. It applies to covered direct physical loss caused by windstorm or hail, including covered resulting damage from the same occurrence; a single deductible applies to related damage from that occurrence, while separate occurrences may receive separate deductibles. The deductible does not create coverage for excluded causes such as wear and tear, maintenance failure, flood, surface water, or earth movement.

The endorsement also preserves operational claim duties: the insured must cooperate, provide reasonably requested information, protect property from further damage, and allow reasonable inspection. A coverage determination applies only to the claim under consideration, and investigation or payment does not waive a policy provision.

## Underwriting appetite and referrals

New York homeowners appetite guidance supports owner-occupied principal residences with Coverage A from $200,000 through $1,500,000, ordinary residential construction, reliable valuation, maintained major systems and exterior components, and complete occupancy and loss information. It permits protection class 8 and customary residential property when the risk remains residential in character. Risks outside appetite may be declined, restricted, or referred; the file should record the basis for an exception or adverse decision.

The New York-specific review should address roof age and condition, wind and hail exposure, water backup, prior losses, and authority limits. A roof must be serviceable and weather-tight; obtain clear exterior images when condition is not otherwise confirmed, and refer active leaks, material deterioration, missing or displaced surfacing, unresolved storm damage, or unsupported repair claims. For Coverage A above $1,000,000, obtain and retain a qualified wind-mitigation inspection before relying on protective construction features. Refer a risk with three paid property claims in the preceding three years, or when prior-loss cause, repairs, or current conditions cannot be verified. Known roof leakage or deterioration, structural movement, water intrusion, system defects, unusual features, or unresolved repairs require disclosure and informed underwriting action rather than being hidden by an internal notation. The appetite guide also sets an individual Coverage A authority of $750,000: amounts above that authority require referral and should not be reduced merely to fit authority. The guide specifically calls for referral of unusual ALE requests, unusual loss-assessment-limit circumstances, sworn-statement-deadline issues, and sump-overflow-deductible questions. For a reported loss, begin reasonable mitigation within 7 days after discovery and document the claim handling. Underwriting guidance cannot alter contractual coverage, conditions, or claim obligations.

## Cancellation and nonrenewal notices

New York distinguishes the actions by timing: cancellation terminates coverage before the current term expires; nonrenewal means coverage will not continue at the term’s end. The 2010 bulletin described a 45-day nonrenewal mailing or delivery baseline; the later 2016 bulletin states the current schedule summarized below and should be used for notices subject to it. Confirm the applicable bulletin, effective date, and policy requirements during implementation rather than mixing schedules.

The notice must identify the action accurately and state the affected policy, effective date, and a clear, sufficiently specific reason supported by available information. Internal codes or vague labels are not enough. A property-related reason should identify the condition, and a claim-related reason should identify the relevant claims circumstance without unnecessary personal information.

For the 2016 bulletin’s notice schedule:

- nonrenewal: written notice at least **60 days before policy expiration**;
- cancellation other than nonpayment: at least **20 days before cancellation becomes effective**;
- cancellation for nonpayment: at least **15 days before cancellation becomes effective**.

Send the notice to the named insured at the recorded address and to any other person entitled to notice. Use a delivery method that provides reliable evidence of mailing or transmission. Electronic delivery requires permitted use and any required insured consent, with evidence of both consent and delivery retained. Oral communication does not replace the required written notice.

The insurer remains responsible when a producer, managing general agent, administrator, or service provider prepares or delivers the notice. Controls should confirm authorization, policy identity, reason, effective date, recipient, delivery evidence, and the absence of duplicate or conflicting notices. Retain the issued notice, delivery evidence, supporting underwriting or claims records, and any electronic-delivery consent. If later information materially undermines the stated basis, review and correct or withdraw the action and communicate the change clearly.

```mermaid
flowchart TD
    A["Proposed policy action"] --> B{"Before term expiration?"}
    B -->|Yes| C["Cancellation notice"]
    B -->|No| D["Nonrenewal notice"]
    C --> E{"Reason is nonpayment?"}
    E -->|Yes| F["Send at least 15 days before effective date"]
    E -->|No| G["Send at least 20 days before effective date"]
    D --> H["Send at least 60 days before expiration"]
    F --> I["State action, policy, date, reason, recipient, and delivery evidence"]
    G --> I
    H --> I
```
*This flow summarizes the New York bulletin’s action classification and minimum notice timing.*

## Department homeowners data call

An admitted insurer that writes, renews, services, administers, or otherwise maintains New York homeowners business must respond when directed by the Department. Reporting is generally on a legal-entity basis, with affiliates kept identifiable unless the Department permits another basis. Delegating preparation, administration, claims, or data handling does not transfer responsibility.

Prepare the submission from books, records, systems, and files; reconcile it internally; use Department classifications and definitions; report by insured-risk location; and distinguish required policy, premium, exposure, claims, deductible, coverage, endorsement, exclusion, geographic, and catastrophe categories. The insurer must certify completeness and accuracy through an authorized person, identify a responsible contact, retain source and reconciliation records, preserve preparation methodology, and disclose material estimates, limitations, restatements, system changes, external data, or reconciliation differences. Material errors or omissions must be corrected promptly in the Department-directed manner.

The data call does not itself establish coverage terms, a minimum deductible, an 80% condition, or an ALE limit. It is a reporting and oversight obligation, not a substitute for the policy form or underwriting rules.

## Implementation checklist

1. Select the New York form and endorsement applicable to the policy and resolve conflicts in favor of HO 01 31 where it governs.
2. Apply the New York wind/hail deductible bounds and retain the selected deductible with the policy record.
3. Screen the submission against the New York appetite, documenting disclosures, referrals, exceptions, and authority.
4. Classify cancellation versus nonrenewal before generating a notice; calculate the applicable 15-, 20-, or 60-day deadline.
5. Validate notice content, recipient, delivery method, consent where electronic delivery is used, and retained evidence.
6. Reconcile homeowners data-call fields to legal-entity records and preserve certification, methodology, source data, and corrections.

## Sources

- [HO 01 31 New York Amendatory Endorsement](../../forms/HO/NY/HO-01-31/2016-04.md)
- [New York cancellation and nonrenewal bulletin](../../bulletins/NY/dfs-2016-02-nonrenewal.md)
- [New York homeowners data-call bulletin](../../bulletins/NY/dfs-2018-11-data-call.md)
- [New York homeowners appetite guide](../../guidelines/appetite/ny-homeowners.md)
