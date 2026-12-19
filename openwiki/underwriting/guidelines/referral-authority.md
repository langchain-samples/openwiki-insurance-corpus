---
type: underwriting-guidance
title: Referral and Authority Guideline
description: Cross-functional guidance for recognizing underwriting and claims referrals, routing them to the appropriate authority, preserving the decision record, and controlling action while review is pending. It distinguishes internal direction from policy terms and sets evidence and timing expectations without promising coverage or payment.
tags: [underwriting, claims, referral, authority, escalation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Referral and Authority Guideline

## Purpose and boundary

Use this page as an internal operating guide for underwriting and claims referrals. The [Binding Authority and Exceptions](../../../guidelines/authority/binding-authority.md) guidance, [Underwriting Referral and Authority Matrix](../../../guidelines/authority/referral-matrix.md), [underwriting manual](../../../manuals/underwriting/manual.md#L11-L55), and [claims manual](../../../manuals/claims/manual.md#L36-L54) are internal direction, not insurance contracts: policy language and approved terms control, and an internal referral outcome must not be presented as a guarantee of coverage, payment, renewal, or claim resolution (binding-authority H.0.2, H.0.6; referral-matrix H.0.1–H.0.6; underwriting manual 100.B, 100.D; claims manual 1.F–1.G).

A referral is a request for direction, not a transfer of responsibility. The person handling the file remains responsible for an accurate record, for identifying material inconsistencies, and for acting only within assigned authority (referral-matrix H.0.8–H.0.11; underwriting manual 100.C, 100.V–100.X). Do not infer approval from silence, delay, informal discussion, or an incomplete response. Obtain express direction when the proposed action could materially affect acceptance, pricing, terms, handling, or settlement (referral-matrix H.0.16–H.0.19).

## Operating rule

Bind, decline, endorse, settle, or otherwise act only within the authority assigned to the role. Refer before action when a material fact falls outside the expected underwriting profile, the facts do not support a confident authority determination, the requested action exceeds delegated authority, or the applicable authority level is unclear (binding-authority H.0.3–H.0.5, H.0.16; referral-matrix H.0.4–H.0.5).

Do not use a condition removal, manuscript wording, informal limit reduction, split transaction, producer assurance, or other workaround to avoid referral. The exposure actually requested and the terms ultimately proposed control the authority question (binding-authority H.7.3–H.7.4, H.7.26–H.7.30; referral-matrix H.7.6, H.7.27–H.7.30).

```mermaid
flowchart TD
    Start["Receive underwriting or claims matter"] --> Facts["Collect and preserve material facts"]
    Facts --> Check["Can assigned authority be determined confidently"]
    Check -->|Yes| Scope["Is proposed action within assigned authority"]
    Check -->|No| Refer["Refer to designated authority or specialist"]
    Scope -->|Yes| Act["Act within approved terms"]
    Scope -->|No| Refer
    Refer --> Record["Record request evidence and response"]
    Record --> Pending["Keep status pending until express direction"]
    Pending -->|Approved with conditions| Act
    Pending -->|Not approved or unresolved| Hold["Do not take unauthorized action"]
```

This flow shows the common control path for underwriting and claims referrals.

## What triggers a referral

### Underwriting

Refer before binding or changing terms when:

- the risk or a material deviation falls outside approved appetite or ordinary expectations, or missing information prevents a reliable decision (binding-authority H.0.4–H.0.5, H.0.14–H.0.16; referral-matrix H.1.1, H.1.45; underwriting manual 100.H–100.S, 150.BB);
- the requested Coverage A limit exceeds the handler’s delegated authority, is unclear or inconsistent across the application, quote, and binder, or changed materially after approval. Do not split related locations, schedules, or transactions to remain within a limit (binding-authority H.7.1–H.7.4, H.7.6–H.7.15, H.7.33–H.7.38; referral-matrix H.7.1–H.7.7, H.7.13–H.7.14, H.7.27–H.7.29; underwriting manual 100.F, 300.A–300.G, 300.BO–300.BR);
- the risk presents unusual construction, occupancy, protection, roof condition, valuation, or wind and hail exposure requiring an exception, limitation, or specialist judgment (binding-authority H.2.43–H.2.44, H.3.34–H.3.37, H.7.17, H.7.38–H.7.40; referral-matrix H.2.55–H.2.58, H.3.35, H.7.19);
- prior-loss information indicates a recurring or unresolved hazard, incomplete or unverified repairs, liability allegations, suspected misrepresentation, or a material inconsistency. Evaluate loss cause and current condition; do not alter, minimize, omit, or recategorize loss information to bring a risk within authority (binding-authority H.5.3–H.5.6, H.5.13–H.5.15, H.5.22, H.5.24–H.5.25, H.5.28; referral-matrix H.5.1–H.5.9, H.5.21–H.5.24, H.5.37–H.5.41; underwriting manual 150.BA–150.BB, 240.D);
- a mandatory manual trigger applies, such as an open claim, a reported loss at or above $100,000, or another condition in the applicable product or jurisdiction rule. Hold binding, renewal, or broadened coverage when the applicable rule requires it (underwriting manual 310.A–310.B). The manuals also contain context-specific Coverage A limits: the general Rule 300 controls allow up to $800,000 for a line underwriter and $1,500,000 for a senior underwriter, while Rule 150.F separately requires referral approval above $750,000. Apply the current rule set rather than combining thresholds, and record the authority used (underwriting manual 150.F, 300.A–300.D).

A stated limit alone does not settle authority. Evaluate the requested exposure with valuation and supporting records, and refer when the description, valuation, ownership, or current property information is incomplete or inconsistent (binding-authority H.7.5, H.7.9–H.7.13, H.7.20–H.7.25; referral-matrix H.7.9–H.7.11, H.7.22; underwriting manual 300.F–300.G).

### Claims

Open a handling file when a reported matter may involve covered property, liability, or a referral condition. Refer when the issue exceeds assigned handling authority or needs specialist review, including:

- uncertainty about policy status, cancellation, reinstatement, or lapse before making a coverage representation;
- suspected fraud, material misrepresentation, organized activity, or suspicious circumstances to the appropriate specialist channel;
- legal threats, attorney communications, regulatory inquiries, or service of process for authorized review;
- disputes about scope, causation, valuation, or coverage interpretation that cannot be resolved within assigned authority;
- payment, settlement, release, reservation, denial, or compromise decisions requiring authority not held by the handler.

These referrals do not replace investigation. Continue fact gathering while a referral is pending unless the matter is placed on a handling hold, and do not deny, reserve, settle, compromise, issue payment, or accept a release outside assigned authority (binding-authority H.6.9–H.6.12, H.6.27, H.6.36, H.6.38; referral-matrix H.6.9–H.6.16, H.6.27, H.6.33, H.6.40, H.6.43; claims manual 1.N–1.V, 12.23).

Apply the claims manual’s explicit financial and coverage triggers in addition to role-specific limits: refer an evaluated loss above $25,000 before settlement or payment and do not split claim activity to avoid review; refer any loss with an incurred amount above $25,000 and suspend settlement authority pending direction; refer disputed coverage without communicating a final position; and refer a reservation-of-rights matter, issuing the reservation letter within 10 days when coverage remains unresolved (claims manual 1.V–1.W, 19.A–19.C). Catastrophe leadership review is required above $50,000 incurred exposure before committing funds beyond delegated authority, while ordinary claim handling may continue unless further direction is issued (claims manual 13.D). A condominium loss estimated at or above $100,000 requires large-loss reporting while local handling continues unless further direction is issued (claims manual 14.F).

## Routing and timing

| Matter | Destination | Required timing and control |
| --- | --- | --- |
| Underwriting exception, uncertain appetite, unusual property or loss facts | Designated underwriting authority, underwriting management, central review, or senior underwriter under the applicable rule | Refer before binding, offering terms outside authority, or changing approved terms. Do not bind while required review is pending. |
| Coverage A above delegated authority or a context-specific manual threshold | Appropriate authorized decision maker | Refer before a binder or acceptance; renewed approval is required if a referred submission changes materially before binding. Record the rule set and authority used. |
| Claims issue outside assigned handling authority, including a material payment or settlement | Authorized claims reviewer, claim leadership, catastrophe leadership, or designated specialist channel | Refer as soon as the authority or specialist issue is identified; continue fact gathering unless a handling hold applies, but suspend the action the rule places on hold. |
| Legal, regulatory, attorney, fraud, or organized-activity issue | Authorized legal or specialist review channel | Route promptly and restrict sensitive material to authorized personnel; do not make a premature coverage or fraud representation. |
| Emergency condition threatening persons, property, or evidence | Handler may take reasonable emergency measures within authority; escalate the underlying decision as required | Identify the emergency immediately, preserve evidence, and separate emergency mitigation from permanent repair. |

Referral status must be communicated accurately. A pending referral is not approved, bound, or final; options may be discussed without representing that coverage is bound (referral-matrix H.7.8, H.7.22–H.7.24). If authority cannot be confirmed or obtained, the risk may be declined rather than accepted without a valid authority basis (binding-authority H.7.43–H.7.48).

For claims, calendar the acknowledgment deadline when notice is received, identify emergency conditions, and confirm mitigation begins within 7 days after discovery when protective action is required (referral-matrix H.6.5, H.6.19–H.6.23). For a reservation-of-rights matter, the claims manual requires the letter within 10 days when coverage remains unresolved (claims manual 19.C). Do not close a matter while a material coverage, payment, recovery, or customer-communication issue remains unresolved (referral-matrix H.6.50–H.6.54).

## Referral evidence and file record

Before requesting direction, obtain sufficient facts and identify the requested action. The submission should make the decision question explicit rather than asking the reviewer to infer it. At minimum, preserve:

- the parties, location, transaction or claim identity, and source, date, and substance of the report;
- the facts that exceed authority or require specialist review, including material inconsistencies and unresolved questions;
- the applicable policy or underwriting information, loss facts, damage information, correspondence, and requested analysis available in the file;
- the proposed action and any relevant limit, condition, exception, valuation, repair, or settlement detail;
- the referral request, supporting evidence, authorized approver, response, approval terms, and any conditions imposed.

Underwriting files must show the facts supporting an acceptance, referral, modification, or decline; preserve the submission used to determine authority; and record approval before issuing a binder (binding-authority H.0.12–H.0.13, H.7.15, H.7.41–H.7.42; referral-matrix H.7.9–H.7.16, H.7.25, H.7.32).

Claims files must preserve the source and substance of notice, communications, photographs, estimates, recordings, documents, and decision records. Record the basis for referrals, payment recommendations, approvals, denials, reservations, and settlement discussions. Preserve the complete file when litigation, appraisal, arbitration, complaint activity, or regulatory review is reasonably anticipated (binding-authority H.6.1, H.6.14, H.6.33, H.6.35, H.6.38, H.6.40; referral-matrix H.6.1–H.6.2, H.6.7, H.6.12, H.6.42, H.6.51–H.6.54).

Use neutral, factual language. Do not characterize coverage before review, accuse a person of fraud in routine correspondence, or promise a referral outcome. Internal guidance cannot create, expand, restrict, or waive coverage obligations (binding-authority H.0.2, H.0.6, H.0.20; referral-matrix H.0.1, H.0.3, H.0.6, H.5.36, H.6.6, H.6.18, H.6.41).

## Source guidance

- [Binding Authority and Exceptions](../../../guidelines/authority/binding-authority.md)
- [Underwriting Referral and Authority Matrix](../../../guidelines/authority/referral-matrix.md)
- [Underwriting Manual](../../../manuals/underwriting/manual.md)
- [Property Claims Handling Manual](../../../manuals/claims/manual.md)
