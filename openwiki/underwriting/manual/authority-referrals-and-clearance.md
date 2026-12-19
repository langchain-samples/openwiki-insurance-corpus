---
type: underwriting-guidance
title: Underwriting Authority, Referrals, and Clearance
description: Internal underwriting controls for delegated authority, mandatory referral timing, uncleared conditions, referral-matrix thresholds, and auditable decisions under Rules 300, 310, 320, and 900. Distinguishes underwriting workflow controls from policy coverage and regulatory requirements.
tags: [underwriting, delegated authority, referrals, clearance, records]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Underwriting Authority, Referrals, and Clearance

## Purpose and boundaries

This page consolidates the operating controls in Rules 300, 310, 320, and 900 for deciding whether a risk may be bound, must be referred, or must be declined. It is internal underwriting guidance: it allocates decision authority and defines evidence and file practices; it does not create, expand, restrict, or waive insurance coverage. The policy language controls coverage, and this guidance must not be presented as a coverage promise or as a substitute for applicable legal or regulatory requirements ([Binding Authority and Exceptions](../../../guidelines/authority/binding-authority.md#L2-L21); [Underwriting Referral and Authority Matrix](../../../guidelines/authority/referral-matrix.md#L2-L22)).

A referral is a request for direction, not an approval and not a transfer of responsibility for an accurate file. Obtain enough facts to let the recipient decide, raise material inconsistencies rather than selecting the favorable interpretation, communicate the need promptly, and preserve the supporting information and material communications ([Underwriting Referral and Authority Matrix](../../../guidelines/authority/referral-matrix.md#L7-L22)).

## Decision path

```mermaid
flowchart TD
    Start["Start underwriting review"] --> Facts["Gather and verify material facts"]
    Facts --> Authority{"Within active authority?"}
    Authority -->|No| Referral["Refer before offering or binding"]
    Authority -->|Yes| Trigger{"Rule 310 or 900 trigger?"}
    Trigger -->|Yes| Referral
    Trigger -->|No| Clearable{"Condition can be corrected before binding?"}
    Clearable -->|No| Decline["Decline under Rule 320"]
    Clearable -->|Yes| Evidence["Obtain and record evidence"]
    Evidence --> NeedApproval{"Referral required?"}
    NeedApproval -->|Yes| Approved{"Approval and terms recorded?"}
    Approved -->|No| Referral
    Approved -->|Yes| Bind["Bind only approved terms"]
    NeedApproval -->|No| Bind
```

*This flow shows the source rules' order: establish facts and authority, stop for a mandatory referral, decline an uncleared Rule 320 condition, or bind only after the required evidence and approval are recorded.*

## Rule 300 — delegated binding authority

### Limits and ownership

- A line underwriter may bind Coverage A up to and including **$800,000**. A request above $800,000 is referred ([manual Rule 300.A](../../../manuals/underwriting/manual.md#L3991-L3997); [authority matrix H.7.1-H.7.2](../../../guidelines/authority/referral-matrix.md#L697-L704)).
- A senior underwriter may bind Coverage A up to and including **$1,500,000**. A request above that limit is referred to the appropriate authorized decision maker ([manual Rule 300.B](../../../manuals/underwriting/manual.md#L3998-L4004); [authority matrix H.7.3-H.7.4](../../../guidelines/authority/referral-matrix.md#L701-L708)).
- The dollar limit is not the only test. Bind only within the underwriter's active delegation, and do not approve a risk requiring authority beyond that delegation. The assigned authority level, referral reason, and approving authority belong in the account record ([manual Rule 300.C-300.D](../../../manuals/underwriting/manual.md#L4005-L4012)).
- Apply the limit to the Coverage A amount actually requested at binding. Do not split related transactions, reduce the stated limit informally, or use a producer statement, special wording, or another coverage decrease to evade referral ([authority matrix H.7.5-H.7.8](../../../guidelines/authority/referral-matrix.md#L705-L716); [authority matrix H.7.27-H.7.30](../../../guidelines/authority/referral-matrix.md#L749-L758)).

### Preconditions to binding

Before binding, confirm the effective date, identity, insurable interest, occupancy, location and territory, material risk information, property condition, valuation, requested coverage, deductible, and any material rating information. The manual requires referral when these facts are unclear, conflicting, unsupported, or outside accepted risk; examples include unusual occupancy, vacant premises, unresolved claims, material hazards, mismatched coverage, and requests to change exclusions or limitations ([manual Rule 300.E-300.V](../../../manuals/underwriting/manual.md#L4013-L4101)). The dedicated authority guidance likewise requires clear information, prohibits binding on an expectation that missing facts will later support eligibility, and requires the facts supporting an exception to be documented ([Binding Authority and Exceptions](../../../guidelines/authority/binding-authority.md#L8-L21)).

A pending referral is not approval. Do not bind until required approval is obtained and recorded; bind a referred risk only within the approved terms. Verbal approval alone is insufficient without a clear account record, and a material change before binding requires renewed review ([manual Rule 300.X-300.Z](../../../manuals/underwriting/manual.md#L4112-L4123); [authority matrix H.7.13-H.7.18](../../../guidelines/authority/referral-matrix.md#L725-L739)).

## Rule 310 — mandatory referral conditions

Rule 310 is a stop-and-refer rule. Unless the rule expressly permits another direction, hold binding, renewal, issuance, or coverage-broadening activity until the referral disposition is received. The exact monetary trigger is a **reported loss at or above $100,000**; record the loss facts, source, and disposition ([manual Rule 310.A](../../../manuals/underwriting/manual.md#L4413-L4421)).

The enumerated triggers cover these groups:

- **Claims and liability:** open or disputed claims; bodily-injury or property-damage allegations; negligent supervision or intentional-conduct allegations; pending litigation; and demands for damages. Criminal-conduct indicators require immediate escalation ([manual Rule 310.B-310.I](../../../manuals/underwriting/manual.md#L4422-L4473)).
- **Adverse insurance and information:** prior underwriting cancellation or nonrenewal, a hazard-related decline by another carrier, materially inconsistent application information, suspected material misrepresentation, unverifiable ownership, and trust, estate, or similar ownership arrangements ([manual Rule 310.J-310.P](../../../manuals/underwriting/manual.md#L4474-L4530)).
- **Use, occupancy, and operations:** business activity, commercial storage, manufacturing/repair/processing, regular public access, vacant or unoccupied locations, renovation or major repair, rental or short-term lodging use, undisclosed shared occupancy, and organized events or gatherings ([manual Rule 310.Q-310.V](../../../manuals/underwriting/manual.md#L4531-L4572); [manual Rule 310.AU-310.AX](../../../manuals/underwriting/manual.md#L4660-L4691)).
- **Property condition and hazards:** unrepaired structural or foundation problems, roof damage or leakage, recurring water intrusion, unresolved plumbing or sewer issues, mold/fungi/rot, electrical or heating hazards, fuel leakage, solid-fuel heating, unsafe water features or recreational apparatus, and aggressive, exotic, wild, or restricted animals ([manual Rule 310.W-310.AK](../../../manuals/underwriting/manual.md#L4573-L4642)).
- **Vehicle and integrity concerns:** nonpersonal firearm activity, commercial recreational-vehicle use, delivery or passenger carriage, invalid or restricted driving privileges, serious or alcohol-related driving conduct, material vehicle modifications, unusual vehicles, fraud indicators, identity concerns, adverse credit-related information, prior investigations, adverse inspections, unverifiable protective features, unusual construction, and any material hazard not handled by routine underwriting ([manual Rule 310.AL-310.BF](../../../manuals/underwriting/manual.md#L4643-L4770)).

Referral timing is part of the control, not an administrative afterthought. For example, Rule 310.B bars binding, renewal, or broader coverage while an open claim is pending; Rule 310.U bars issuing or continuing coverage for a vacant or unoccupied location without approval; and Rule 310.Y bars binding with roof damage, leakage, or unresolved roof repairs pending disposition ([manual Rule 310.B](../../../manuals/underwriting/manual.md#L4422-L4429); [manual Rule 310.U](../../../manuals/underwriting/manual.md#L4566-L4572); [manual Rule 310.Y](../../../manuals/underwriting/manual.md#L4609-L4615)). Do not infer approval from silence, delay, informal discussion, or an incomplete response ([Underwriting Referral and Authority Matrix](../../../guidelines/authority/referral-matrix.md#L15-L22)).

## Rule 320 — conditions that cannot be cleared

Rule 320 produces a decline when a known condition materially increases expected loss and cannot be corrected before binding. The rule requires the file to state the condition, information source, and decline action; it is not satisfied by an underwriting note that merely acknowledges the problem ([manual Rule 320.1](../../../manuals/underwriting/manual.md#L4770-L4778)).

The 54 numbered provisions address, among other things:

- structural damage, foundation movement or cracking, roof damage or openings, active water intrusion, plumbing failure, electrical defects, unsafe heating or fuel conditions, fire hazards, fireplaces and venting, unrepaired fire or weather damage, mold, rot, and deteriorated building envelopes;
- unsafe decks, stairs, pools, trampolines, animals, premises conditions, abandoned property, construction or demolition, vacancy, unlawful occupancy, ownership disputes, recurring losses, misrepresentation, unavailable verification, criminal activity, hazardous materials, contamination, fuel release, sinkholes, earth movement, drainage, standing water, retaining walls, slopes, and immediate exterior hazards; and
- restricted emergency access, blocked fire access, inoperable or impaired protective systems, unresolved valuation or coinsurance adequacy, commercial activity, unapproved or short-term occupancy, material neglect, unverified professional repairs, and unresolved disputes ([manual Rule 320.2-320.54](../../../manuals/underwriting/manual.md#L4779-L5180)).

Two distinctions matter:

1. **The source gives a specific time threshold only for the storm hold:** suspend binding for a storm-exposed risk when forecast landfall is within **48 hours** ([manual Rule 320.39](../../../manuals/underwriting/manual.md#L4960-L4968)). It does not state a numeric value for the “applicable coinsurance threshold” in Rule 320.46; apply the applicable underwriting requirement and record the determination rather than inventing a number ([manual Rule 320.46](../../../manuals/underwriting/manual.md#L5017-L5025)).
2. **Not every unresolved condition is an automatic Rule 320 decline:** Rule 320.54 sends an unlisted condition that cannot be cleared before binding to referral. A decline is required where the condition falls within a numbered non-clearable condition or otherwise meets Rule 320.1; referral is the path for an unlisted condition requiring judgment ([manual Rule 320.1](../../../manuals/underwriting/manual.md#L4770-L4778); [manual Rule 320.54](../../../manuals/underwriting/manual.md#L5171-L5180)).

Evidence must be proportionate to the condition. Retain inspection findings, photographs, professional evaluations, repair or contractor records, valuation support, occupancy evidence, and other source material where the rule calls for them. The file should make clear what was observed or reported, what could or could not be corrected, and why the decision followed ([manual Rule 320.2-320.10](../../../manuals/underwriting/manual.md#L4779-L4849); [manual Rule 320.42-320.53](../../../manuals/underwriting/manual.md#L4997-L5170)).

## Rule 900 — referral matrix thresholds and interfaces

Rule 900 is an appendix matrix. It adds precise referral thresholds and recurring evidence requirements; it does not replace the authority limits or turn internal handling into coverage terms.

| Matrix item | Required control | Evidence and record |
|---|---|---|
| **900.A** | Refer a reported loss **exceeding $25,000** to the designated claims authority; do not approve settlement activity outside delegated authority. | Claim-file referral and available loss evaluation. This is a claims-authority threshold, distinct from Rule 310.A’s underwriting referral at or above $100,000. |
| **900.B** | Refer new business with Coverage A **above $1,500,000** to senior underwriting; do not issue binding confirmation before authority is recorded. | Requested Coverage A amount and senior-underwriting disposition. |
| **900.C** | Obtain loss history covering **3 years** before completing an eligibility decision; refer incomplete history. | Loss-history source, unavailable information, and disposition. |
| **900.D** | Refer roof age **at or beyond 25 years** for declination processing; bind only with an authorized exception recorded. | Roof-age support and declination or exception. |
| **900.E** | Refer water-backup coverage **above $25,000**; do not quote the requested limit as available while review is pending. | Requested limit and referral response. |

These exact controls are in the matrix ([manual Rule 900.A-900.E](../../../manuals/underwriting/manual.md#L9865-L9915)). The remaining matrix entries reinforce the same evidence-led pattern: refer discrepancies between application and inspection, unrepaired damage, vacancy or unoccupancy, business or rental activity, valuation conflicts, deferred maintenance, structural movement, unsafe water features, unclear animal exposure, adverse insurance history, omissions, identity or prior-coverage verification problems, repeated water or prior fire damage, unsupported protective devices or mitigation, adverse inspection recommendations, unusual construction, access concerns, and material changes after binding ([manual Rule 900.F-900.AL](../../../manuals/underwriting/manual.md#L9916-L10093)).

## Evidence and records checklist

For every bind, referral, exception, or decline, the underwriting record should allow another reviewer to reconstruct the decision without unsupported assumptions:

1. **Facts and source:** record the material risk facts, requested action, source of each important item, and any conflicting or missing information.
2. **Authority:** record the requested Coverage A limit, authority level used, active delegation, and—when referred—the authorized approver, approval terms, conditions, and date or source of confirmation.
3. **Referral control:** record the trigger, reason for referral, information sent, requested decision, status, disposition, and imposed conditions. Keep the referral request, supporting information, approval response, and material communications in the underwriting record ([authority matrix H.7.9-H.7.25](../../../guidelines/authority/referral-matrix.md#L719-L749); [Binding Authority and Exceptions](../../../guidelines/authority/binding-authority.md#L31-L39)).
4. **Clearance or decline:** identify the condition, corrective action, evidence of completion or verification, and why it was accepted, referred, or declined. Do not treat applicant assurances, silence, an old approval, or an unrelated exception as clearance.
5. **Final consistency check:** before binding, confirm the final effective date, Coverage A amount, named insured, property, terms, conditions, and approval match the reviewed risk. If a material fact or requested limit changes, reassess authority and obtain renewed approval before binding ([authority matrix H.7.13-H.7.21](../../../guidelines/authority/referral-matrix.md#L725-L746)).

The dedicated [Binding Authority and Exceptions](../../../guidelines/authority/binding-authority.md) and [Underwriting Referral and Authority Matrix](../../../guidelines/authority/referral-matrix.md) pages provide the detailed controls; the related [binding authority guide](../guidelines/binding-authority.md), [referral authority guide](../guidelines/referral-authority.md), and [state exceptions](state-exceptions.md) pages provide the surrounding underwriting context. When an internal rule and a policy or jurisdictional requirement appear to conflict, stop and refer to the appropriate underwriting, compliance, or legal authority rather than treating this page as controlling coverage or law.
