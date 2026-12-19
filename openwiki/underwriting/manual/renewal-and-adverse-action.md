---
type: underwriting-guidance
title: Renewal and Adverse Action
description: Internal guidance for renewal review, cancellation, nonrenewal, adverse-action notices, documentation, and escalation. Separates Rules 700 and 800 controls from state-specific regulatory requirements and policy language.
tags: [underwriting, renewal, adverse-action, nonrenewal, notices, compliance]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-bd188977e852f2ea442dcec3
    resource: repo://bulletins/FL/oir-2019-11-roof-age.md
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
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---
# Renewal and Adverse Action

## Scope and governing boundary

This page describes internal underwriting guidance for reviewing an existing risk and processing a cancellation, nonrenewal, withdrawal, or other adverse action. It does **not** amend a policy, create a coverage right, or replace the applicable policy form, filed underwriting rules, law, or state overlay. The [Florida Homeowners Appetite Guide](../../../guidelines/appetite/fl-homeowners.md) expressly treats appetite material as internal guidance rather than policy language, and the [New York Homeowners Appetite Guide](../../../guidelines/appetite/ny-homeowners.md) likewise says it is not part of an insurance contract.

Use the applicable [Florida state overlay](../../state-overlays/florida.md), [New York state overlay](../../state-overlays/new-york.md), and [state exceptions](state-exceptions.md) for jurisdiction-specific requirements. Where a state requirement is more protective or more specific than an internal control, follow the state requirement and escalate uncertainty rather than treating the internal rule as a legal minimum.

## Operating model

Rule 700 is the internal renewal-underwriting control. It requires review of every renewal for changes affecting eligibility, exposure, valuation, occupancy, and loss potential, with material changes referred for underwriting judgment. It also requires unresolved material conditions to be addressed before renewal. The review should be documented with the facts, sources, referral, and disposition.

Rule 800 is the internal control for selecting and executing the action. First classify the proposed action as cancellation, nonrenewal, withdrawal, or binding suspension. Then verify policy status, confirm a supported underwriting basis, and use verified policy, billing, inspection, claim, and applicant information. A disputed reason, allegation of inaccurate information, missing review, or uncertain authority pauses notice activity and goes to the designated underwriting or compliance escalation path.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Parse error on line 8: ...Action{"Action type"] Action ->|Ren Expecting 'DIAMOND_STOP', 'TAGEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'SQE' -->
```text
flowchart TD
    Start["Open renewal file"] --> Review["Apply Rule 700 review"]
    Review --> Facts["Verify material facts and unresolved conditions"]
    Facts --> Referral{"Material issue or unresolved conflict?"}
    Referral -->|Yes| Escalate["Refer for underwriting judgment"]
    Referral -->|No| Decision["Select renewal disposition"]
    Escalate --> Decision
    Decision --> Action{"Action type"]
    Action -->|Renew| Offer["Release approved renewal terms"]
    Action -->|Cancel or nonrenew| Validate["Apply Rule 800 status, basis, authority, and jurisdiction checks"]
    Validate --> Hold{"Information or approval missing?"}
    Hold -->|Yes| Pause["Hold notice and resolve or escalate"]
    Hold -->|No| Notice["Prepare and deliver approved notice"]
    Notice --> Record["Retain notice, delivery evidence, basis, approval, and outcome"]
    Offer --> Record
    Pause --> Validate
```

*This flow shows the internal renewal-to-action control path; the applicable state overlay determines the legally required notice and timing.*

## Rule 700: renewal review

Review the current policy record and compare it with current, reliable risk information. At minimum, address:

- **Eligibility and exposure:** changes in occupancy, use, household activity, construction, renovation, additions, demolition, business activity, short-term rental, vacancy, restricted access, animals, attractive nuisances, fire protection, geographic hazards, and surrounding conditions.
- **Condition and loss potential:** unresolved underwriting conditions, current-term loss activity, loss cause and recurrence, incomplete repairs, roof or exterior deterioration, water intrusion, repeated moisture or leakage, unsafe or obsolete systems, and prior inspection findings.
- **Valuation and protection:** replacement-cost support, protective devices and credits, mortgagee and additional-interest data, ownership or insurable-interest changes, and approved restrictions or conditions.
- **Information quality:** conflicting application, policy, claim, inspection, third-party, or insured information; returned correspondence; incomplete material information; and consumer-report information used only for permissible underwriting purposes.

The manual sets an internal referral threshold of **2 paid property claims** during the current policy term. It also says an inspection report remains valid for **12 months**; obtain updated information when it is older or conditions may have changed. These are internal underwriting controls, not statements of state law or policy coverage. Record the inspection date, loss review, sources, material facts, referral, approval, and final disposition contemporaneously.

Do not assume renewal makes a prior condition irrelevant. Prior inspection findings, exceptions, loss-control requirements, and unresolved repairs must be rechecked. Similarly, do not infer favorable facts from an incomplete file: Rule 700 requires referral when material information remains unavailable after reasonable follow-up.

## Rule 800: action selection and notice preparation

Before issuing anything, confirm the action type and the proposed effective event. A cancellation ends coverage before the current term expires; a nonrenewal declines continuation at the end of the current term. Do not use a cancellation notice as a substitute for nonrenewal, or describe a nonrenewal as cancellation. Verify that the policy is active, that no prior action controls the result, and that no pending servicing transaction conflicts with the action.

The internal control points are:

1. **Supported basis:** confirm the proposed action is supported by verified records and refer uncertain grounds to underwriting leadership before preparing a notice.
2. **Hold for disputed facts:** stop automated adverse-action processing when material information is under review; pause when the insured alleges inaccurate underwriting information or when inspection findings are incomplete or disputed.
3. **Approved reason and identity:** use the carrier-approved reason description, policy identifier, and named insured. Do not alter approved wording without authorization.
4. **Delivery controls:** validate the current mailing address, use an approved jurisdiction-appropriate delivery channel, and preserve transmission or mailing evidence. Review returned mail promptly.
5. **Change control:** do not withdraw an issued action, issue a replacement notice, or backdate an action without the required underwriting or compliance approval. Ensure a replacement notice supersedes prior content and does not create conflicting communications.
6. **Closeout:** retain the notice image, delivery evidence, source and verification dates, supporting records, approval owner, and final policy disposition. Keep the original record when correcting an error; add corrective documentation rather than deleting or obscuring history.

The internal timing controls are distinct from state requirements: Rule 800 calls for **10 days** before cancellation for premium default and at least **45 days** before the expiration event for a notice of intent not to renew. The 10-day premium-default control must not be treated as a universal legal period, and the 45-day nonrenewal control must not be used where the applicable state overlay requires more time.

## Notice content and customer communication

A notice should stand on its own. It should clearly identify the action, affected policy and insured, effective date or expiration event, specific supported reason, and applicable contact or cure/reconsideration information. Use clear, neutral language; do not include speculation, opinions, unrelated service content, or claim-settlement language that confuses coverage eligibility with loss valuation. Direct questions to an authorized servicing channel and do not give coverage opinions outside assigned authority.

An insured’s additional information or correction evidence must be routed to the assigned underwriter when it could change the decision. The reviewer must record what was considered and whether the action was maintained, corrected, withdrawn, or replaced. A request for information is not itself a final nonrenewal decision; communications must accurately distinguish a pending review from a completed action.

## State constraints and timing checkpoints

These checkpoints summarize the supplied state materials; they are not a substitute for the linked overlay or current law.

### Florida

For roof-age-based underwriting, Florida’s OIR-2023-04 bulletin requires reliable and relevant roof-age information, consideration of credible replacement or substantial-repair evidence before a roof-age nonrenewal, and documentation of that evaluation. A roof-age-based notice must state a specific, supported reason; generic “does not meet guidelines” wording is insufficient. Timely information received before finalization must be considered, and the result recorded.

For the bulletin’s residential-property notice provisions, Florida’s clock is edition-sensitive. OIR-2019-11 requires at least **90 days** before a roof-condition or inspection-based nonrenewal takes effect; OIR-2023-04 requires a written notice at least **120 days** before policy expiration. The Florida overlay says OIR-2019-11 is superseded for policies effective on or after **April 11, 2023**, while the older regime remains relevant to policies written under it. Determine the governing policy and form edition before selecting the clock.

Under OIR-2023-04, the notice must identify itself as nonrenewal, state the effective date and principal reason, identify the roof condition or information when relevant, explain how updated roof information may be submitted if review is available, and preserve both the notice and delivery evidence. Do not use the nonrenewal notice to impose a midterm reduction, exclusion, or cancellation. Confirm the current Florida overlay before acting because the internal 45-day Rule 800 timing is not the Florida requirement.

### New York

New York materials require clear distinction between cancellation and nonrenewal. A cancellation terminates coverage before the current term expires; a nonrenewal declines continuation after expiration. The notice must identify the affected policy, state the action and effective date, and explain the reason specifically enough for the policyholder to understand it. The insurer remains responsible even when a producer, managing general agent, administrator, or service provider prepares or delivers the notice.

For New York actions initiated on or after **February 22, 2016**, DFS-2016-02 is the operative bulletin and requires at least **60 days** before policy expiration for nonrenewal. DFS-2010-09’s **45-day** rule is historical: it remains relevant to policies written under the earlier edition but must not be used as the current default for post-2016 actions. Apply the current New York overlay and approved form, including any filing requirement, and escalate version or applicability uncertainty before issuance. New York materials also require supporting records, notice-content and delivery evidence, correction of material errors, and review of claim information for accuracy and relevance when it supports nonrenewal.

## State appetite controls that affect renewal handling

The state appetite guides are internal underwriting direction, not policy language. In Florida, a dwelling may be considered after another insurer’s nonrenewal when the reason does not indicate unacceptable property or liability exposure; a prior cancellation may be considered only when its cause has been resolved and documented. Florida also routes questions about the timing or delivery of a required renewal deductible notice to underwriting authority. In New York, roof-condition requirements apply consistently to renewals and new business, the final roof decision and supporting evidence must be recorded, and a renewal deductible notice must be provided when a deductible change requires notice with delivery documented in the policy file. These controls support consistent renewal review but do not replace the applicable state overlay, filed rule, or policy form.

## Documentation and escalation checklist

The renewal or adverse-action file should make the decision reproducible:

- policy status, action type, proposed effective event, and jurisdiction;
- material facts reviewed, source and verification date, inspection status, loss and claim information, and insured or third-party submissions;
- underwriting basis, applicable internal rule or filed guideline, referral and approval authority, and any exception rationale;
- notice version and reason description, policy and insured identifiers, address and delivery channel, issue date, and delivery evidence;
- disputed information, correction evidence, reconsideration result, withdrawal or replacement approval, and final policy status;
- complaint, legal demand, or regulatory inquiry escalation, with records preserved without alteration.

Escalate before notice when authority, jurisdiction, timing, policy status, reason accuracy, or notice wording is uncertain; when a material dispute or inaccurate-information allegation could change the result; when a threatened complaint, legal demand, or regulatory inquiry is received; or when systems produce duplicate, conflicting, premature, or undeliverable notices. Do not solve an adverse-action dispute through routine service handling, and do not allow a pending nonrenewal to be bypassed by releasing renewal terms.

## Source and related guidance

- [Underwriting Manual](../../../manuals/underwriting/manual.md#rule-700--renewal-underwriting) — Rules 700 and 800 are the internal controls summarized here.
- [Florida state overlay](../../state-overlays/florida.md) and [Florida OIR-2019-11 — Roof Age](../../../bulletins/FL/oir-2019-11-roof-age.md) — edition transition, roof-age review, and legacy notice constraints.
- [Florida OIR-2023-04 — Roof Age and Nonrenewal](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md) — current-edition roof-age review and nonrenewal notice constraints.
- [New York state overlay](../../state-overlays/new-york.md), [New York DFS 2010-09 — Nonrenewal](../../../bulletins/NY/dfs-2010-09-nonrenewal.md), and [New York DFS 2016-02 — Nonrenewal](../../../bulletins/NY/dfs-2016-02-nonrenewal.md) — operative transition, notice timing, and correction requirements.
- [Florida Homeowners Appetite Guide](../../../guidelines/appetite/fl-homeowners.md) and [New York Homeowners Appetite Guide](../../../guidelines/appetite/ny-homeowners.md) — internal appetite context; neither guide is policy language.
- [Inspection and Records](inspection-and-records.md) — related evidence and file-handling guidance.
- [Authority Referrals and Clearance](authority-referrals-and-clearance.md) — related approval and escalation guidance.
