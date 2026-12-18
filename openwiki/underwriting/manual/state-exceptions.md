---
type: operational guide
title: Underwriting State Exceptions
description: Cross-state underwriting rules for state-specific appetite, policy attachments, regulatory constraints, and escalation. Use this page to decide when a risk can proceed, needs a state attachment or condition, or must be referred for authorized review.
tags: [underwriting, state-exceptions, referrals, policy-attachments, compliance]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-e727eafd0d05d9605e658315
    resource: repo://forms/HO/CA/HO-01-04/2021-06.md
  - id: openwiki-source-1a7fd187295c6f9ef57d73cb
    resource: repo://guidelines/appetite/ca-homeowners.md
  - id: openwiki-source-da67a262bebb42780999bd2a
    resource: repo://guidelines/appetite/tx-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---

# Underwriting State Exceptions

State exceptions are controlled underwriting decisions, not informal overrides. Apply the applicable state appetite and current policy form together with the Personal Lines Underwriting Manual. The manual is internal carrier direction: it governs acceptance, referral, and file handling, but it does not alter coverage. Coverage remains controlled by the issued policy terms and endorsements.

For edition and attachment mechanics, see [Editions and State Attachments](../../policy-assembly/editions-and-state-attachments.md). State context is also summarized in the [California state overlay](../../state-overlays/california.md) and [Texas state overlay](../../state-overlays/texas.md).

## Decision flow

```mermaid
flowchart TD
    A["Collect current state and risk facts"] --> B["Apply state appetite"]
    B --> C{"Within appetite and authority?"}
    C -->|"Yes"| D["Confirm required form and state attachment"]
    C -->|"No or uncertain"| E["Document facts and refer"]
    D --> F{"Coverage or regulatory conflict?"}
    F -->|"No"| G["Bind only after pre-bind review"]
    F -->|"Yes or unclear"| E
    E --> H["Obtain authorized disposition"]
    H --> G
```

*This flow shows the controlled path from state facts through attachment review, referral, and authorized disposition.*

## Controls that apply in every state

- Use current, reliable information and verify material characteristics before acceptance. Unresolved material uncertainty is a referral condition.
- Apply the manual within delegated authority. Refer risks outside authority, and do not split a risk to avoid a binding limit.
- Do not bind a risk that requires referral. Record the underwriting action, facts relied on, authority used, referral reason, and disposition in the account record.
- Do not use internal appetite guidance to grant, restrict, or interpret coverage. A state appetite guide supports risk selection; the policy, endorsements, and applicable law control coverage.
- Do not waive a required underwriting condition or promise an exception before authorized review. Approval conditions must be applied exactly as authorized; an unmet condition returns to referral.
- Escalate conflicting applicant, inspection, public-record, or loss information rather than resolving it by assumption. Suspected concealment or misrepresentation requires referral without making an unsupported finding about intent.

These controls follow the manual’s requirements to document decisions, work within delegated authority, verify material facts, and complete pre-bind review before binding ([manual](repo://manuals/underwriting/manual.md#L10-L69)).

## California

California’s appetite is comparatively broad in some characteristics but still requires documented, fact-based review. The baseline binding range is Coverage A of **$300,000 to $2,000,000**, with protection class no higher than 7. Owner-occupied and primary-residence risks are contemplated; seasonal, trust, estate, and other nonstandard arrangements require complete disclosure and confirmation of the relevant interest and occupancy ([California appetite guide](repo://guidelines/appetite/ca-homeowners.md#L44-L116)).

The most material California exception patterns are:

- **Roof and property condition:** obtain and evaluate roof material, age, condition, repairs, and visible defects. Refer active leakage, structural deflection, materially deteriorated or uncertain roof conditions, and evidence that does not permit a reasonable condition determination ([California appetite guide](repo://guidelines/appetite/ca-homeowners.md#L329-L445)).
- **Wildfire and access:** evaluate brush, defensible space, vegetation, emergency access, and protection characteristics. Escalate unresolved wildfire-related conditions or losses rather than treating a prior event as isolated.
- **Prior property losses:** review the preceding **five years**. Refer when paid property claims reach **two**; count paid dwelling, other structures, personal property, and loss-of-use claims, while distinguishing inquiries or unpaid reports from paid claims. Review cause, repair completion, and recurring conditions; refer unclear cause, incomplete repairs, inconsistent reporting, and repeated water or wildfire concerns ([California appetite guide](repo://guidelines/appetite/ca-homeowners.md#L928-L1009)).

### California policy and regulatory constraint

The HO 01 04 California Amendatory Endorsement applies only to property and interests located in California. Where it conflicts with otherwise applicable insurance, the endorsement controls; otherwise the provisions apply together. Its provisions are applied only to the extent permitted by California law, and unchanged policy conditions remain applicable ([California endorsement](repo://forms/HO/CA/HO-01-04/2021-06.md#L11-L24)).

Do not infer coverage from an underwriting exception. In particular, the endorsement states that it does not broaden coverage unless it expressly does so, and that claim duties, investigation, cooperation, inspection, fraud, and other limitations remain subject to the policy and California law ([California endorsement](repo://forms/HO/CA/HO-01-04/2021-06.md#L25-L57)). Confirm that the California endorsement edition and any required notices or attachments match the policy being issued; escalate an edition, effective-date, or legal-application conflict to underwriting and compliance before binding.

## Texas

Texas binding appetite requires Coverage A of **$150,000 to $1,200,000**, protection class no higher than 8, principally private-residence occupancy, an insurable interest, reliable replacement-cost valuation, sound condition, and no vacancy or abandonment. Commercial, transient lodging, materially agricultural, severe brush or wildfire-interface, recurring flood, and other nonresidential or materially heightened exposures are outside ordinary appetite or require referral ([Texas appetite guide](repo://guidelines/appetite/tx-homeowners.md#L44-L112)).

Texas-specific exception handling should focus on evidence and disposition:

- Verify roof age and condition before terms; an age or condition that cannot be established, active leakage, unrepaired damage, or material inspection concern requires referral.
- Obtain reliable prior-loss information for the preceding **three years**. Refer at **two paid property claims**, include paid dwelling, other-structure, personal-property, and loss-of-use claims, and investigate cause and repair status rather than accepting a closed claim at face value ([Texas appetite guide](repo://guidelines/appetite/tx-homeowners.md#L471-L510)).
- Escalate recurring water, drainage, plumbing, roof, fire, theft, or liability patterns when the facts suggest an unresolved condition. Preserve the source, cause, location, repair evidence, and disposition in the file.
- Treat water-backup and similar sublimits, deductibles, and coverage limitations as policy matters. Underwriting guidance may require identifying or escalating the exposure, but cannot promise that a loss is covered.

## Attachments, exceptions, and escalation record

Before binding a state exception or nonstandard risk, the file should show:

1. State, policy line, edition, effective date, and insured location.
2. The appetite rule considered and the facts supporting compliance or the exception request.
3. Required state endorsement, notice, deductible, limitation, or attachment, with confirmation that the issued package contains the correct version.
4. Material evidence reviewed: inspection, photographs, loss history, repairs, occupancy, ownership, and hazard information as applicable.
5. Authority used, referral reason, approver, approval conditions, and evidence that every condition was satisfied.
6. Any unresolved legal, coverage, edition, or regulatory question routed to underwriting management, compliance, claims, or counsel as appropriate.

An exception is not complete merely because an approver says yes: the approval must be recorded and its conditions satisfied before binding. If the facts change after approval, reassess the risk and refer the material change rather than relying on the earlier decision.

## Quick comparison

| Control | California | Texas |
|---|---|---|
| Coverage A binding range | $300,000–$2,000,000 | $150,000–$1,200,000 |
| Protection class ceiling | 7 | 8 |
| Prior-loss review window | 5 years | 3 years |
| Paid-property-claim referral | 2 claims | 2 claims |
| State contract constraint | HO 01 04 amendatory endorsement; California law governs application | Use the applicable Texas policy and state attachments; escalate edition or legal conflicts |

This table is an underwriting triage aid, not a coverage summary. When a current state guide, issued policy, endorsement, or law conflicts with this page, stop and obtain authorized clarification; do not create a local exception.
