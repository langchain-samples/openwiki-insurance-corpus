---
type: underwriting-guidance
title: Binding Authority and Exceptions
description: Internal underwriting thresholds, eligibility gates, referral and exception controls, and file documentation requirements for binding personal-lines property risks. Separates delegated underwriting authority from the policy wording that determines contract coverage.
tags: [underwriting, binding-authority, eligibility, exceptions, documentation, coverage-boundary]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-add01ee6690ea277c5253419
    resource: repo://manuals/rating/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-a6e7a7f52df2ed58605a3898
    resource: repo://training/guidance-versus-contract.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Binding Authority and Exceptions

## Purpose and status

<!-- openwiki: broken internal link [../../guidelines/authority/binding-authority.md] file "../../guidelines/authority/binding-authority.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
This page describes **internal underwriting guidance**. It tells an authorized underwriter when a risk may be bound, when it must be held for referral, and what approval and file support are required. It is not a policy term and cannot create, remove, broaden, or restrict coverage. The source [Binding Authority guideline](../../guidelines/authority/binding-authority.md) says this directly in H.0.1–H.0.6 and H.1.47; the [Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md) likewise treats the Manual as internal direction in Rules 100.B–100.D.

The practical boundary is:

- **Underwriting authority** decides whether the carrier may accept the presented risk, at the delegated level and on approved terms.
<!-- openwiki: broken internal link [../../forms/HO/MS/HO-3/2024-03.md] file "../../forms/HO/MS/HO-3/2024-03.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **The issued policy** decides what coverage exists. For the 2024-03 HO-3 form, AGR.3 limits payment to covered property, covered peril, applicable terms, and the applicable limit; AGR.8 ties coverage to the policy period; AGR.9 requires coverage analysis from facts, policy terms, and applicable law; and AGR.12 permits policy changes only by authorized written action ([HO-3 2024-03](../../forms/HO/MS/HO-3/2024-03.md)).

An approval or exception therefore **constrains underwriting action**; it does not amend the contract. Where a rule below depends on a form provision, the form provision remains controlling.

## Binding decision flow

```mermaid
flowchart TD
  Start["Collect current risk facts"] --> Gate["Check eligibility and delegated authority"]
  Gate --> Complete{"Material facts complete?"}
  Complete -- "No" --> Hold["Hold and refer"]
  Complete -- "Yes" --> Limit{"Within applicable authority?"}
  Limit -- "No" --> Approval["Obtain recorded referral approval"]
  Limit -- "Yes" --> Terms["Check terms, deductible, form, and effective date"]
  Approval --> Approved{"Approved terms match request?"}
  Approved -- "No" --> Decline["Do not bind"]
  Approved -- "Yes" --> Terms
  Terms --> Final{"Final authority and risk review passes?"}
  Final -- "No" --> Hold
  Final -- "Yes" --> Bind["Bind and record authority"]
```

*This flow shows the internal hold, referral, approval, and final-review sequence; it does not determine contract coverage.*

## Thresholds and gates

The thresholds in this section are **internal guidance** unless identified as a contract provision. A threshold is not permission to bind if another eligibility gate, state rule, product rule, or active delegation is more restrictive.

### Authority levels and Coverage A

- **Line-underwriter authority — internal guidance:** Rule 300.A permits binding Coverage A only up to **$800,000**; a request above that amount must be referred. Rule 300.C separately requires that the underwriter’s delegation be active and cover the risk.
- **Senior-underwriter authority — internal guidance:** Rule 300.B permits a senior underwriter to bind Coverage A up to **$1,500,000**; a request above that amount must be referred. Rule 300.D prohibits approval beyond the approving underwriter’s delegation.
- **HO-3 eligibility — internal guidance:** Rule 110.A requires Coverage A of at least **$150,000**, while Rule 110.B refers amounts above **$1,500,000**. These are eligibility and referral controls, not contract limits. Valuation support is still required under Rule 300.Q.
- **No circumvention — internal guidance:** Do not divide, sequence, or restructure a transaction to avoid an authority limit (Rule 300.BC). A prior exception is risk-specific; it is not authority for an unrelated risk (Rule 300.BN).

The result is a tiered decision: first establish that the HO-3 risk is eligible, then apply the active underwriter’s authority, then refer any amount or feature outside that authority. A referred risk remains unbound until approval is recorded (Rules 300.X–300.Y).

### Roof and wind controls

- **Roof age — internal guidance:** At **15 years or older**, Rule 210.A requires inspection findings before binding and holds authority until acceptable condition is supported. At **25 years or older**, Rule 210.B requires declination and says not to override that appetite limit through discretionary authority. Rule 210.C requires reliable evidence of age; an unsupported replacement statement is not enough.
- **Roof condition — internal guidance:** Visible deterioration, damaged or missing covering, active leakage, and incomplete or temporary repairs require referral or correction before binding (Rules 210.E–210.H and 210.BK). The binding guideline also requires referral where roof condition may require a limitation, modified settlement treatment, or exception (H.2.41–H.2.45), and prohibits binding known active leakage without an authorized exception (H.2.45).
- **Wind inspection — internal guidance:** The binding guideline H.3.2 requires a wind mitigation inspection before binding Coverage A above **$1,000,000**. The Underwriting Manual Rule 200.F requires one when Coverage A exceeds **$750,000**. These source-specific triggers must not be averaged or silently reconciled: apply the applicable product, state, and current operational rule, and escalate the conflict under Rule 100.P before binding. In either case, the inspection must be legible, property-specific, and consistent with the submission (H.3.3–H.3.5).

The internal roof review does not change the form’s settlement language. HO-3 A.13 addresses roof-surfacing settlement and any attached roof schedule endorsement; it constrains the coverage analysis and does not turn an underwriting exception into a contract modification.

### Deductibles and coverage selections

- **Internal guidance:** Apply the applicable AOP deductible floor and refer a request that does not meet carrier direction (Rules 100.G and 410.P). Do not use a deductible option to cure unacceptable property condition (Rule 410.Q).
- **Contract constraint:** HO-3 S.29–S.30 says the deductible applies to covered loss and that the Section I deductible must not be less than **$1,000**, subject to the policy terms and applicable endorsement. That is a contract provision, not an internal exception threshold. HO-3 S.31 separately controls when a maximum windstorm and hail deductible percentage applies.
- **Endorsements:** An internal approval for optional coverage or a limitation does not attach an endorsement. The binding guideline requires approved coverage grants and special conditions to be documented (H.1.23–H.1.26). For example, the form excludes sewer, drain, or sump backup unless the applicable endorsement is attached (HO-3 X.8); underwriting approval constrains whether the risk may be accepted, while the attached wording controls the resulting coverage.

## Eligibility gates before binding

The underwriter must evaluate the risk as presented and use current, reliable information. The following gates are internal controls drawn from H.1.1–H.1.21 and Rules 300.F–300.R:

1. **Complete and credible facts:** obtain sufficient information, resolve material conflicts, and do not assume that missing facts will later establish eligibility (H.0.5, H.0.14–H.0.15; Rules 100.H–100.J and 300.F, 300.BE–300.BF).
2. **Correct party and interest:** confirm named-insured identity, insurable interest, ownership or occupancy rights, and the insured location (H.1.2–H.1.5, H.1.38; Rules 300.G–300.K).
3. **Eligible use and condition:** confirm occupancy, lawful residential use, construction, protective features, property condition, and catastrophe exposure. Refer unusual, vacant, business, renovation, or materially hazardous conditions rather than assuming they fit the product (H.1.7–H.1.13, H.1.39–H.1.42; Rules 300.I, 300.P, 300.AL, 300.AM, and 300.AP).
4. **Loss and change review:** review prior losses, known incidents, open or disputed claims, prior adverse coverage actions, and material changes before issuance (H.1.14–H.1.16; Rules 300.M–300.O and 300.BG).
5. **Available terms:** verify valuation, premium basis, effective date, deductible, requested coverage, and endorsement treatment. Do not bind an unavailable or uncertain coverage combination (H.1.20–H.1.25; Rules 300.E, 300.Q–300.V).
6. **Active authority and channel:** confirm the delegation is active and the transaction is processed through an approved system and access channel (Rules 300.AA–300.AB). A producer request or verbal assurance does not replace these controls.

## Referral and exception process

An exception is a request to accept, price, condition, or structure a risk outside ordinary eligibility or the assigned authority. It is **internal guidance**, not a promise to the applicant or an alteration of the policy.

1. **Hold the action.** Refer a material deviation, unresolved material fact, or condition requiring authority beyond the assigned delegation before binding (H.0.4, H.0.16, H.1.44; Rules 100.C–100.F and 300.L, 300.W). Do not bind while a required referral is pending.
2. **Describe the issue and gather support.** State the observed facts, source, exposure, requested exception, proposed terms, and any corrective action. The reviewer must be able to distinguish fact from conclusion (H.0.12–H.0.15, H.2.55–H.2.56; Rules 300.BL–300.BM).
3. **Refer to the authorized reviewer.** Send exception requests to underwriting management or the authority designated for the product. Do not represent that approval will be granted (Rules 100.M–100.N). Escalate unclear or conflicting direction before acting (Rules 100.P and 100.AX).
4. **Obtain recorded approval.** A pending referral is not approval (Rule 300.X), and verbal approval without a clear account record is insufficient (Rule 300.Z). The record must identify the approving authority, approved terms, scope, conditions, and effective period.
5. **Bind only the approved result.** Bind a referred risk only within the approved terms (Rule 300.Y). If facts or requested terms change before issuance, reassess authority (Rule 300.BG) and obtain a new or amended disposition. Do not transfer an exception to another risk or treat it as general authority (Rule 300.BN).
6. **Complete the final review.** Before confirming binding, recheck risk facts, limits, deductible, form and endorsement selection, effective date, payment handling, and authority status. Refer any material issue found in that review (Rules 300.BR and 300.BM).

### Non-negotiable exception boundaries

Some matters are not routine discretionary exceptions. The roof age threshold at or above 25 years is an internal appetite declination point (Rule 210.B); a deductible exception requires authority and file support (Rule 410.P); and a mandatory policy or endorsement provision cannot be waived by an informal underwriting note (H.4.12; Rule 100.D). When a proposed result would broaden, remove, or rewrite issued coverage, stop the underwriting transaction and obtain the authorized written policy action required by the form. Do not describe internal approval as coverage confirmation.

## Documentation standard

The underwriting file must allow another reviewer to reconstruct the decision without unsupported assumptions. At minimum, record:

- material application and inspection facts, their sources, and unresolved conflicts;
- the eligibility and threshold tests applied, including Coverage A, roof, wind, deductible, occupancy, loss, and location findings where relevant;
- the authority level used, the referral reason, and the name or level of the approving authority;
- the exception request, rationale, approved terms, limitations, conditions, and any required corrective evidence;
- material communications to the producer or authorized party, without promising an outcome; and
- the final approval, declination, binding confirmation, or hold and the final authority-and-risk review.

<!-- openwiki: broken internal link [../../manuals/rating/manual.md] file "../../manuals/rating/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
This is required internal documentation, not contract language. H.0.12–H.0.17 requires facts, a clear exception description, and verifiable communication; Rules 300.BL–300.BR require material facts, authority, disposition, completeness review, and final review in the account record. The rating file must also preserve material rating inputs and approved exceptions under Rating Manual Rules 1.A, 1.L, and 1.T ([Homeowners and Dwelling Rating Manual](../../manuals/rating/manual.md)).

## Related procedures and references

- [Referral Authority](./referral-authority.md) — referral roles and escalation context.
- [Authority Referrals and Clearance](../manual/authority-referrals-and-clearance.md) — operational clearance handling.
- [Eligibility and Product Lines](../manual/eligibility-and-product-lines.md) — product and eligibility context.
- [Editions and State Attachments](../../policy-assembly/editions-and-state-attachments.md) — governing form edition and state attachment context.
<!-- openwiki: broken internal link [../../training/guidance-versus-contract.md] file "../../training/guidance-versus-contract.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Guidance Versus Contract Language](../../training/guidance-versus-contract.md) — explains why internal guidance cannot replace the issued contract.
