---
type: underwriting-guidance
title: Underwriting Authority, Referrals, and Clearance
description: Practical underwriting controls for deciding when a personal-lines risk may bind, must be referred, or cannot be cleared before binding. Covers delegated authority, mandatory referrals, non-clearable conditions, the referral matrix, and the evidence required in the underwriting file.
tags: [underwriting, binding-authority, referrals, clearance, documentation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Underwriting Authority, Referrals, and Clearance

This page is an operational guide to the personal-lines manual’s Rule 300, Rule 310, Rule 320, and Rule 900 controls. It is **underwriting guidance**, not policy authority: it constrains underwriting decisions and the timing of attachment, but it does not create, remove, broaden, or interpret coverage. The manual expressly limits its use to internal risk handling and requires referral outside delegated authority ([Rule 100.C–100.E](../../../manuals/underwriting/manual.md#L25-L39); [Rule 100.M–100.N](../../../manuals/underwriting/manual.md#L103-L119)). For policy-language questions, use the applicable policy terms and the [binding-authority guideline](../guidelines/binding-authority.md) rather than treating a manual instruction as a coverage term.

Use this page with [Eligibility and Product Lines](eligibility-and-product-lines.md) for product eligibility and [Inspection and Records](inspection-and-records.md) for inspection/file mechanics. The related [referral-authority guideline](../guidelines/referral-authority.md) provides broader escalation context.

## The binding decision in one view

```mermaid
flowchart TD
    Start["Receive submission"] --> Facts["Verify material facts and effective date"]
    Facts --> Authority{"Within active delegation and limit?"}
    Authority -->|"No"| Refer["Refer and hold binding"]
    Authority -->|"Yes"| Mandatory{"Rule 310 trigger?"}
    Mandatory -->|"Yes"| Refer
    Mandatory -->|"No"| Clearance{"Rule 320 condition cannot be cleared?"}
    Clearance -->|"Yes"| Decline["Decline or suspend as required"]
    Clearance -->|"No"| Matrix{"Rule 900 matrix trigger?"}
    Matrix -->|"Yes"| Refer
    Matrix -->|"No"| Record["Record evidence, authority, and terms"]
    Record --> Bind["Bind only approved terms"]
```

*This flow shows the underwriting gate: authority and facts are checked before referral, clearance, documentation, and binding.*

### Core rule

Bind only when all of the following are true:

1. The risk is within the underwriter’s active delegation. A line underwriter may bind Coverage A up to **$800,000**; a senior underwriter may bind up to **$1,500,000**. A request above the applicable authority must be referred; related locations or submissions may not be divided to avoid the limit ([Rule 300.A–300.D](../../../manuals/underwriting/manual.md#L3993-L4023); [Rule 300.BC](../../../manuals/underwriting/manual.md#L4317-L4323)).
2. The effective date, named insured, insurable interest, occupancy, location, and territory are confirmed. Unclear or conflicting information is a referral condition, not a reason to assume the most favorable fact ([Rule 300.E–300.K](../../../manuals/underwriting/manual.md#L4025-L4087)).
3. Material risk information is sufficient and reliable, including prior losses, claims, property condition, valuation, requested coverage, and deductible. A material hazard, unresolved loss pattern, open claim, inadequate valuation, or mismatched coverage must be resolved or referred before binding ([Rule 300.L–300.T](../../../manuals/underwriting/manual.md#L4089-L4167)).
4. Any material endorsement, limitation, exclusion change, or other nonstandard treatment has the required approval. The manual does not permit an underwriter to broaden terms merely because the requested coverage is commercially desirable ([Rule 300.U–300.Z](../../../manuals/underwriting/manual.md#L4169-L4207)).
5. Authority is active, the transaction uses approved systems and access, material rating information is consistent, the effective/expiration dates are clear, premium is available, and payment handling is complete ([Rule 300.AA–300.AG](../../../manuals/underwriting/manual.md#L4209-L4263)).

A pending referral is not approval. A referred risk may bind only after the approval is recorded and only on the approved terms; verbal or informal approval is insufficient ([Rule 300.X–300.Z](../../../manuals/underwriting/manual.md#L4185-L4207)).

## Rule 300 — delegated binding authority

Rule 300 is the positive binding gate. It does not say that being below a dollar limit makes a risk acceptable. It requires both authority and acceptable, supportable facts.

### Authority thresholds and anti-circumvention

| Decision point | Required action |
|---|---|
| Coverage A at or below $800,000 | A line underwriter may bind only within active delegation ([Rule 300.A](../../../manuals/underwriting/manual.md#L3993-L3999)). |
| Coverage A above $800,000 but at or below $1,500,000 | Refer unless the acting underwriter has the senior-underwriter delegation ([Rule 300.B](../../../manuals/underwriting/manual.md#L4001-L4007)). |
| Coverage A above the applicable delegation | Refer before binding; do not approve the risk yourself ([Rule 300.C–300.D](../../../manuals/underwriting/manual.md#L4009-L4023)). |
| Related locations, schedules, or transactions | Do not split, sequence, or structure the transaction to evade authority review ([Rule 300.BC](../../../manuals/underwriting/manual.md#L4317-L4323)). |

The last control is also reflected in the authority guidance: the actual insured exposure governs, and a lower limit on one part of a package does not authorize a higher limit elsewhere ([binding-authority guideline, H.7.3–H.7.8](../guidelines/binding-authority.md#L603-L618)).

### Information and terms that must be settled before binding

The underwriter must confirm the requested effective date, identity, insurable interest, occupancy, property location, and territory. The manual requires a referral when any of those facts is unclear or conflicting ([Rule 300.E–300.K](../../../manuals/underwriting/manual.md#L4025-L4087)). The account must also contain enough reliable information to assess material hazards, prior losses, prior underwriting action, claims, property condition, valuation, coverage fit, and deductible ([Rule 300.L–300.T](../../../manuals/underwriting/manual.md#L4089-L4167)).

Do not bind when:

- the submission contains a material hazard not addressed by the available information ([Rule 300.L](../../../manuals/underwriting/manual.md#L4081-L4087));
- prior loss or prior cancellation/nonrenewal information raises an unresolved concern, or an open/disputed claim remains unevaluated ([Rule 300.M–300.O](../../../manuals/underwriting/manual.md#L4089-L4111));
- property condition, valuation, requested coverage, or deductible is not acceptable or supportable ([Rule 300.P–300.T](../../../manuals/underwriting/manual.md#L4113-L4167));
- the request needs a material endorsement, a changed exclusion/limitation, or another treatment outside standard authority ([Rule 300.U–300.W](../../../manuals/underwriting/manual.md#L4169-L4183)); or
- the approval, authority status, system transaction, rating information, effective term, premium, or payment handling is incomplete ([Rule 300.X–300.AG](../../../manuals/underwriting/manual.md#L4185-L4263)).

The underwriter must also refer suspected misrepresentation, concealment, fraud, legal/regulatory concerns, vacancy, renovation, unusual construction, material liability hazards, commercial use, water-related concerns, roof/electrical/plumbing/heating hazards, and catastrophe accumulation concerns. These are distinct Rule 300 referral controls, even where another rule independently requires referral or decline ([Rule 300.AH–300.BI](../../../manuals/underwriting/manual.md#L4265-L4435)).

## Rule 310 — mandatory referrals

Rule 310 is a hold control. When a trigger exists, stop binding, renewal, broadening, or other specified issuance activity until the referral disposition is recorded. Do not convert a mandatory referral into a condition that the line underwriter informally clears.

### Loss, claim, legal, and disclosure triggers

- A reported loss of **$100,000 or more** requires referral and binding authority is held pending disposition ([Rule 310.A](../../../manuals/underwriting/manual.md#L4413-L4421)). This is an underwriting referral threshold.
- Any open claim requires referral before binding, renewal, or broadening; a disputed claim suspends underwriting until resolved or directed otherwise ([Rule 310.B–310.C](../../../manuals/underwriting/manual.md#L4421-L4443)).
- Bodily-injury or property-damage liability allegations, negligent-supervision or intentional-conduct allegations, pending litigation, and demands for damages require referral. Informal demands count when the facts indicate a potential claim ([Rule 310.D–310.I](../../../manuals/underwriting/manual.md#L4445-L4489)).
- Prior underwriting cancellation, nonrenewal, or a hazard-related decline by another carrier requires review; do not accept an applicant’s explanation without evaluating the underlying reason ([Rule 310.J–310.L](../../../manuals/underwriting/manual.md#L4491-L4515)).
- Materially inconsistent application information, suspected material misrepresentation, unverified ownership, and trust/estate/similar ownership require referral before completing underwriting ([Rule 310.M–310.P](../../../manuals/underwriting/manual.md#L4517-L4541)).

### Occupancy, operations, property, and systems triggers

Referral is mandatory for business activity, commercial storage, manufacturing/repair/processing, regular public access, vacancy or unoccupancy, renovation/major repair, unrepaired structural damage, foundation concerns, roof damage/leakage/unresolved repair, recurring water intrusion, unresolved plumbing leakage, sewer/drain backup, suspected mold/fungi/rot, electrical or heating concerns, fuel concerns, and solid-fuel heating ([Rule 310.Q–310.AG](../../../manuals/underwriting/manual.md#L4543-L4611)).

It is also mandatory for pools or similar water features, trampolines or climbing structures, aggressive or exotic animals, nonpersonal firearms activity, commercial vehicle use, delivery/transport/passenger carriage, invalid or restricted driving privileges, serious moving violations, alcohol-related driving conduct, vehicle modifications, and unusual vehicles ([Rule 310.AH–310.AT](../../../manuals/underwriting/manual.md#L4613-L4691)). Rental use, short-term lodging, undisclosed shared occupancy, organized events, fraud indicators, identity concerns, adverse credit information used in underwriting, prior carrier investigations, adverse inspection findings, unverified protective features, and unusual construction also require referral ([Rule 310.AU–310.BF](../../../manuals/underwriting/manual.md#L4693-L4772)).

## Rule 320 — conditions that cannot be cleared

A Rule 320 condition is not an ordinary referral to be cleared by a note, an applicant promise, or an unverified future repair. The rule requires decline when the condition remains present or cannot be corrected before binding. Rule 320.54 provides the fallback for an unlisted condition that cannot be cleared: refer it for underwriting judgment rather than binding it ([Rule 320.1 and 320.54](../../../manuals/underwriting/manual.md#L4765-L4772); [Rule 320.52–320.54](../../../manuals/underwriting/manual.md#L5083-L5102)).

### Non-clearable condition groups

| Condition group | Treatment |
|---|---|
| Structural damage, foundation movement, settlement, cracking, unresolved roof damage/leakage, missing covering, or active water intrusion | Decline while unresolved; retain the condition evidence ([Rule 320.2–320.6](../../../manuals/underwriting/manual.md#L4773-L4811)). |
| Unrepaired plumbing failure, defective wiring, recalled or unsafe electrical equipment, unsafe heating/fuel systems, solid-fuel hazards, open ignition hazards, or unsafe venting | Decline while the hazard remains in service or lacks credible correction ([Rule 320.7–320.13](../../../manuals/underwriting/manual.md#L4813-L4861)). |
| Unrepaired fire damage, active mold/fungi/rot/moisture, deteriorated exterior envelope, unsafe elevated surfaces, or uncontrolled pool/recreational/animal hazards | Decline when the condition cannot be corrected before binding ([Rule 320.14–320.21](../../../manuals/underwriting/manual.md#L4863-L4919)). |
| Abandoned or hazardous property, ongoing construction/major renovation, vacancy/neglect, disputed possession/ownership, unrepaired prior loss, or recurring unresolved loss cause | Decline; do not rely on assurances or a closed claim alone ([Rule 320.22–320.30](../../../manuals/underwriting/manual.md#L4921-L4985)). |
| Criminal activity, hazardous materials or contamination, petroleum release, sinkhole/earth movement, unresolved flood/drainage/standing water, failing slopes or retaining walls, and immediate exterior hazards | Decline while the exposure remains unresolved ([Rule 320.31–320.37](../../../manuals/underwriting/manual.md#L4987-L5041)). |
| Unrepaired storm damage, restricted emergency access, blocked fire access, inoperable or impaired protective systems, material protection gaps, unresolved replacement-cost or coinsurance concerns | Decline when the condition cannot be corrected or verified before binding; storm-exposed binding is suspended when forecast landfall is within **48 hours** ([Rule 320.38–320.46](../../../manuals/underwriting/manual.md#L5043-L5123)). |
| Material commercial activity, unverified tenant/occupancy use, material neglect, missing qualified-professional repair evidence, or an unresolved material dispute | Decline when the condition cannot be reliably resolved before binding ([Rule 320.47–320.53](../../../manuals/underwriting/manual.md#L5125-L5192)). |

The practical distinction is: **refer** a mandatory Rule 310 issue for authorized review; **decline or suspend** a Rule 320 issue that cannot be corrected, verified, or made acceptable before binding; and **refer** an unlisted non-clearable condition under Rule 320.54. None of these controls changes policy coverage. They constrain whether underwriting may attach or continue the risk.

## Rule 900 — referral matrix controls

Rule 900 is an appendix matrix and should be applied alongside, not instead of, Rules 300–320. Its thresholds can be different because they serve different control purposes:

- A reported loss **exceeding $25,000** goes to designated claims authority, with the loss evaluation attached to the claim file ([Rule 900.A](../../../manuals/underwriting/manual.md#L9865-L9873)). This is not the same threshold as the **$100,000-or-more underwriting referral** in Rule 310.A.
- New business with Coverage A **above $1,500,000** goes to senior underwriting; no binding confirmation is issued before the authority is recorded ([Rule 900.B](../../../manuals/underwriting/manual.md#L9875-L9883)).
- Obtain **three years of loss history** before completing eligibility; incomplete history is itself a referral issue ([Rule 900.C](../../../manuals/underwriting/manual.md#L9885-L9893)).
- Roof age **at or beyond 25 years** is referred for declination processing. Binding requires an authorized exception recorded in the file ([Rule 900.D](../../../manuals/underwriting/manual.md#L9895-L9903)). This is distinct from the ACV roof settlement treatment; it is an underwriting control, not a coverage interpretation.
- Requested water backup coverage **above $25,000** is referred and must not be quoted as available while review is pending ([Rule 900.E](../../../manuals/underwriting/manual.md#L9905-L9913)).

The matrix also requires referral for application/inspection discrepancies, unrepaired damage, vacancy or unoccupancy, business or rental indicators, short-term rental, valuation conflict, deferred maintenance, structural movement, unsafe water-feature safeguards, unclear animal exposure, prior cancellation/nonrenewal/decline, material omissions, identity or unverifiable prior-insurance concerns, unexplained lapse, unclear loss cause, repeated water damage, prior fire/smoke/heat damage, theft/vandalism/malicious-damage history, unrepaired system concerns, unsupported protective devices or mitigation, adverse inspection recommendations, unusual construction, unclear detached-structure use, emergency-access concerns, and any requested exception to an underwriting requirement ([Rule 900.F–900.AL](../../../manuals/underwriting/manual.md#L9915-L10093)).

## Evidence and file requirements before binding

The file must let another reviewer reconstruct the decision without relying on memory or informal messages.

1. **Record the authority basis.** Record the requested Coverage A limit, the delegation used, and the approved terms. Rule 300 requires the limit, authority, approval, and final terms to be recorded ([Rule 300.A–300.D](../../../manuals/underwriting/manual.md#L3993-L4023); [Rule 300.X–300.Z](../../../manuals/underwriting/manual.md#L4185-L4207)).
2. **Record the verified risk facts.** Preserve the source for identity, ownership/interest, occupancy, location, territory, material hazards, loss information, valuation, coverage selection, deductible, and rating information ([Rule 300.E–300.T](../../../manuals/underwriting/manual.md#L4025-L4167)).
3. **Record every referral.** State the trigger, the facts supplied, the information source, the disposition, any conditions, and the approving authority. Rule 310 expressly requires loss/claim facts and referral disposition, and the later conditions require the same discipline for property, operations, and inspection referrals ([Rule 310.A–310.C](../../../manuals/underwriting/manual.md#L4413-L4443); [Rule 310.BC–310.BF](../../../manuals/underwriting/manual.md#L4693-L4772)).
4. **Preserve clearance evidence.** For a corrected condition, retain the inspection, photographs, report, invoice, permit, contractor record, or other reliable evidence that establishes what was corrected and that it applies to the insured property. Rule 320 requires condition-specific support, including inspection findings, images/reports, contractor information, access/refusal records, and repair evidence ([Rule 320.2–320.10](../../../manuals/underwriting/manual.md#L4773-L4837); [Rule 320.26–320.30](../../../manuals/underwriting/manual.md#L4963-L4985); [Rule 320.52–320.54](../../../manuals/underwriting/manual.md#L5083-L5102)).
5. **Record matrix evidence.** Keep the three-year loss-history source, roof-age support, water-backup limit, inspection material, repair/mitigation evidence, occupancy or rental evidence, valuation support, and the authority response where Rule 900 applies ([Rule 900.C–900.E](../../../manuals/underwriting/manual.md#L9885-L9913); [Rule 900.F–900.AL](../../../manuals/underwriting/manual.md#L9915-L10093)).

Do not bind because a producer promises to obtain missing evidence later, because a pending referral is silent, or because an earlier indication was favorable. Reassess authority and eligibility when material information changes before issuance, and use the recorded approval—not an informal expectation—as the binding basis ([Rule 300.BG–300.BR](../../../manuals/underwriting/manual.md#L4369-L4420)).

## Quick operational checklist

Before releasing a binder, answer **yes** to each applicable question:

- Is the Coverage A limit within the actual underwriter’s active delegation, without splitting related exposure?
- Are effective date, insured identity, interest, occupancy, location, territory, valuation, deductible, and requested coverage confirmed?
- Has the file been checked for every Rule 310 mandatory referral trigger?
- Is there any Rule 320 condition that remains present, unverified, or not correctable before binding?
- Has every Rule 900 matrix trigger been addressed, including its distinct threshold or evidence requirement?
- Are referral approvals, conditions, authority, and final terms recorded before binding?
- Does the binder match the approved terms exactly?

If any answer is no or uncertain, hold binding and refer or decline under the applicable rule. The hold is an underwriting control; it is not a change to the policy’s coverage obligations.
