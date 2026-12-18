---
type: underwriting-guidance
title: Referral Authority Matrix
description: Internal underwriting guidance for deciding when a risk must be referred, declined, or escalated to senior authority. Defines approval limits, non-clearable conditions, referral documentation, and the boundary between underwriting direction and claims authority.
tags: [underwriting, referral, authority, escalation, documentation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Referral Authority Matrix

## Scope and governing principle

This page is an internal underwriting aid. It **constrains underwriting and attachment decisions** by identifying when the person handling a risk may act, must obtain approval, or must stop and decline; it does not create, expand, restrict, or waive insurance coverage. The controlling contract remains the policy language, while the underwriting record must show the internal authority used. See [Binding Authority and Exceptions, H.0.1–H.0.6](../../../guidelines/authority/binding-authority.md) and [Underwriting Referral and Authority Matrix, H.0.1–H.0.11](../../../guidelines/authority/referral-matrix.md).

The baseline rule is simple: bind or attach only when the risk fits delegated authority and the available facts support a confident decision. Refer when authority, eligibility, or material facts remain uncertain. Do not treat silence, an informal conversation, an automated indication, a producer statement, or favorable account considerations as approval.

## Decision path

```mermaid
flowchart TD
    Start["Receive or update underwriting submission"] --> Facts["Obtain and verify material risk facts"]
    Facts --> Clear{"Can eligibility and authority be determined confidently?"}
    Clear -->|"No"| ReferFacts["Refer with facts, requested action, and reason"]
    Clear -->|"Yes"| Clearable{"Can every required condition be cleared before binding?"}
    Clearable -->|"No and Rule 320 applies"| Decline["Decline and document the non-clearable condition"]
    Clearable -->|"No and not listed"| ReferCondition["Refer under Rule 320.54"]
    Clearable -->|"Yes"| Limit{"Is the requested Coverage A limit within delegated authority?"}
    Limit -->|"Up to 800000"| Bind["Bind only approved coverage and terms"]
    Limit -->|"Above line authority"| Senior["Refer before terms or binding"]
    Senior -->|"Up to 1500000"| SeniorReview["Senior underwriter reviews and records approval"]
    Senior -->|"Above senior authority"| Higher["Refer to the appropriate authorized decision maker"]
    SeniorReview --> Conditions["Satisfy every approval condition"]
    Higher --> Conditions
    Conditions --> Bind
    ReferFacts --> Pending["Hold binding; pending is not approval"]
    ReferCondition --> Pending
    Pending --> Review["Receive recorded authorized direction"]
    Review --> Conditions
```

*The flow shows the underwriting control path from fact gathering through binding, decline, or documented escalation; it does not determine contract coverage or claim payment.*

## When referral is mandatory

### Authority and material uncertainty

- Refer any material deviation from approved appetite before binding. A risk must not be bound on the expectation that missing information will later establish eligibility ([Binding Authority H.0.4–H.0.16 and H.1.44](../../../guidelines/authority/binding-authority.md)).
- Refer when the facts do not support a confident authority determination, when material information is incomplete or conflicting, or when Manual direction is unclear. Do not create a local practice to fill the gap ([Referral Matrix H.0.5, H.0.9, H.0.19](../../../guidelines/authority/referral-matrix.md); [Manual 100.H–100.S and 100.P](../../../manuals/underwriting/manual.md)).
- Refer a condition or exception that requires approval beyond the handler’s authority. A favorable characteristic cannot override a mandatory referral, and a required condition cannot be removed merely to keep the account within authority ([Binding Authority H.0.16](../../../guidelines/authority/binding-authority.md); [Manual 100.K–100.N and 100.Y–100.Z](../../../manuals/underwriting/manual.md)).
- Hold binding while a referral is pending. The handler may discuss options without representing that coverage is bound, but may bind only the coverage and terms expressly approved ([Referral Matrix H.7.8, H.7.16, H.7.18, H.7.22–H.7.25](../../../guidelines/authority/referral-matrix.md)).

### Coverage A authority levels

The Coverage A limit is measured as the requested exposure at the time of binding. Related locations, schedules, coverage requests, or transactions must not be split to avoid escalation.

| Requested Coverage A limit | Required path |
|---|---|
| $800,000 or less | A line underwriter may bind if all other underwriting requirements are satisfied. |
| More than $800,000 and up to $1,500,000 | Refer above line authority; a senior underwriter may bind within the senior limit after review and recorded approval. |
| More than $1,500,000 | Refer to the appropriate authorized decision maker; no lower limit, informal assurance, or prior-account approval substitutes for that review. |

These thresholds and controls are [Binding Authority H.7.1–H.7.4](../../../guidelines/authority/binding-authority.md) and [Referral Matrix H.7.1–H.7.7](../../../guidelines/authority/referral-matrix.md). A changed limit, material change in the risk, or changed approval condition requires renewed review before issuance ([Referral Matrix H.7.13–H.7.18](../../../guidelines/authority/referral-matrix.md)).

### Prior-loss referrals

The baseline prior-loss rule is to review three years of available loss history and refer when it shows **two paid property claims**. Do not bind until the review is complete and authority is documented. A paid claim remains referral information even if repairs are said to be complete; the cause, location, payment status, repair status, and current condition must be evaluated ([Referral Matrix H.5.1–H.5.10](../../../guidelines/authority/referral-matrix.md)).

Refer rather than selecting the most favorable interpretation when losses are incomplete, inconsistent, recurring, water-, fire-, weather-, theft-, or deterioration-related, when repairs are unfinished or unverified, or when the history suggests misrepresentation or nondisclosure. Do not alter, omit, or recategorize loss information to avoid referral ([Referral Matrix H.5.11–H.5.42](../../../guidelines/authority/referral-matrix.md); [Binding Authority H.5.3–H.5.7 and H.5.28](../../../guidelines/authority/binding-authority.md)).

State-specific rules can change the trigger. For example, the New York exception requires referral at **three paid property claims** and prohibits clearing that referral without underwriting direction ([Manual 530.A–530.B](../../../manuals/underwriting/manual.md)). Apply the applicable state section rather than assuming that the baseline matrix is the only threshold.

### Property and eligibility conditions

The guidelines require referral for conditions outside ordinary appetite or where the evidence cannot support a confident eligibility decision. Common mandatory referral patterns include:

- roof evidence that is unavailable, unclear, obstructed, inconsistent, actively damaged, or potentially requires a limitation or underwriting exception ([Binding Authority H.2.1–H.2.10 and H.2.43–H.2.60](../../../guidelines/authority/binding-authority.md));
- unusual construction, occupancy, exposure, protection, or material changes that affect the underwriting decision ([Referral Matrix H.7.19 and H.7.28](../../../guidelines/authority/referral-matrix.md));
- unclear ownership, insurable interest, occupancy, or property description ([Manual 150.A–150.B](../../../manuals/underwriting/manual.md)); and
- an unlisted condition that cannot be cleared before binding, which must be referred under Manual Rule 320.54 ([Manual 320.50–320.54](../../../manuals/underwriting/manual.md)).

Some state overlays impose both inspection and non-negotiable age controls. In Florida, a roof at or above 15 years requires an inspection before binding, while a roof at or above 20 years must be declined; pricing cannot override the latter requirement ([Manual 500.C–500.D](../../../manuals/underwriting/manual.md)).

## Conditions that cannot be cleared

Referral is not a cure for a known condition that the Manual says cannot be corrected before binding. Rule 320 requires declination for a known material condition that cannot be corrected before binding, including the listed structural, foundation, roof, active water, electrical, heating, fire, mold, unsafe premises, occupancy, unresolved-loss, information-integrity, valuation, access, protection, and similar conditions ([Manual 320.1–320.48](../../../manuals/underwriting/manual.md)).

The operating distinction is:

1. **Decline:** Rule 320 expressly identifies the condition and it remains unresolved or cannot be repaired, verified, or corrected before binding. Examples include unrepaired structural or roof damage, active water intrusion, unsafe electrical or heating systems, unresolved recurring loss, material misrepresentation, refusal of material verification, and unavailable or unverifiable material underwriting information ([Manual 320.1–320.30](../../../manuals/underwriting/manual.md)).
2. **Refer:** The condition is material, cannot be cleared before binding, and is not addressed by a specific Rule 320 decline item. Manual Rule 320.54 requires referral with the condition, referral basis, and underwriting decision documented.
3. **Do not workaround:** Notes, a temporary description, a manuscript statement, special wording, a premium adjustment, or an informal condition cannot be used to avoid a required referral or accept a non-clearable condition ([Binding Authority H.7.26–H.7.30](../../../guidelines/authority/binding-authority.md)).

A storm-exposed risk with forecast landfall within 48 hours is a separate binding suspension control, not permission to bind while facts are uncertain ([Manual 320.39](../../../manuals/underwriting/manual.md)).

## Escalation and approval handling

A referral is a request for direction, not a transfer of file ownership. The submitting underwriter remains responsible for an accurate, current file and must provide the material facts, evidence, requested action, and specific reason approval is needed. The reviewer’s response must come through an authorized channel and must be retained in the account record ([Manual 100.V–100.Z](../../../manuals/underwriting/manual.md); [Referral Matrix H.0.7–H.0.21](../../../guidelines/authority/referral-matrix.md)).

Before binding after approval:

- identify the authorized approver and the exact approved terms;
- record every condition attached to the approval and verify that each is satisfied;
- obtain renewed approval if the submission or requested limit materially changes;
- verify that the proposed policy terms match the authority granted; and
- communicate status accurately—pending is not approved, bound, or final.

The handler must decline to bind if the required authority cannot be confirmed or obtained ([Binding Authority H.7.15, H.7.41–H.7.48](../../../guidelines/authority/binding-authority.md); [Referral Matrix H.7.13–H.7.34](../../../guidelines/authority/referral-matrix.md)).

## Referral documentation standard

Every referral record should let another reviewer reconstruct the decision without relying on memory or informal communication. Include:

- the requested action, requested Coverage A limit or changed term, and the authority level sought;
- the named insured, location, occupancy/use, relevant property characteristics, and applicable state;
- the material facts that triggered referral, including dates, causes, claim or loss status, repair status, and current-condition evidence where relevant;
- the source of each material fact and any unresolved inconsistency or missing information;
- the underwriting analysis, the precise question or approval requested, and any proposed conditions;
- the referral submission, authorized response, approver identity, approval limits, and attached conditions; and
- confirmation of compliance, final acceptance, referral continuation, or decline.

The Manual requires a contemporaneous authority record, a stated referral reason supported by relevant risk facts, authorized-channel responses, and exact application of approval conditions ([Manual 100.C, 100.E–100.F, 100.V–100.Z](../../../manuals/underwriting/manual.md)). The authority guidelines separately require preservation of material communications and supporting information ([Binding Authority H.0.12–H.0.17](../../../guidelines/authority/binding-authority.md); [Referral Matrix H.0.8, H.0.18, H.5.6, H.5.38](../../../guidelines/authority/referral-matrix.md)).

## Underwriting authority is not claims authority

This page governs underwriting selection, binding, renewal, and attachment decisions. It does not authorize a coverage interpretation, reservation, denial, payment, settlement, or compromise on a reported claim. The referral matrix contains handling guidance for claims, but those rules belong to the claims function and the assigned claims authority—not to an underwriting approval.

When a matter has both underwriting and claims dimensions, keep the records and decisions distinct: underwriting may request factual clarification from the appropriate business function, while claims personnel apply the policy, investigate the loss, and act within claims authority. The claims handling rules require a handling file, accurate notice facts, referral of matters outside assigned authority, and a complete submission to the claims reviewer ([Referral Matrix H.0.10–H.0.11](../../../guidelines/authority/referral-matrix.md); [Referral Matrix H.6.1–H.6.18](../../../guidelines/authority/referral-matrix.md)). See [Conditions, Authority, and State Operations](../../claims/manual/conditions-authority-and-state-operations.md) for the claims-side process.

Do not tell an applicant or insured that an underwriting referral guarantees coverage, payment, renewal, or claim resolution. Internal approval is an operational decision about authority; it is not a policy term or a claims outcome ([Referral Matrix H.0.1–H.0.6](../../../guidelines/authority/referral-matrix.md)).

## Related guidance

- [Binding Authority and Exceptions](binding-authority.md)
- [Authority Referrals and Clearance](../manual/authority-referrals-and-clearance.md)
- [Renewal and Adverse Action](../manual/renewal-and-adverse-action.md)
- [Conditions, Authority, and State Operations](../../claims/manual/conditions-authority-and-state-operations.md)
