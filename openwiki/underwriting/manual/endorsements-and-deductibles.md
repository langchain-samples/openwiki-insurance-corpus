---
type: underwriting-guidance
title: Endorsement Attachment and Deductible Rules
description: Underwriting controls for selecting, attaching, documenting, and changing endorsements and fixed or percentage deductibles. Separates Rules 400–410 attachment authority from rating-factor processing and explains effective-date, eligibility, and contract-language boundaries.
tags: [underwriting, endorsements, deductibles, rating, policy-issuance]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-a831e6cf8f75394917fb0dc8
    resource: repo://forms/HO/MS/HO-23-77/2022-07.md
  - id: openwiki-source-add01ee6690ea277c5253419
    resource: repo://manuals/rating/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Endorsement Attachment and Deductible Rules

## Operating boundary

An endorsement is a contract document, not a substitute for an underwriting note or a rating entry. Internal attachment controls determine whether the request may be accepted, which approved process may issue it, and what must be documented. They do **not** rewrite, broaden, narrow, or otherwise modify the endorsement. The contract effect comes from the issued policy and the endorsement's own wording.

Read the selected endorsement together with the policy, declarations, schedules, and other attached endorsements. Do not infer a contract result from a form title, an underwriting note, a deductible factor, or a schedule entry alone. The training guidance expressly distinguishes notes, which document the decision, from the endorsement, which changes the contract ([training guidance](../../../training/attaching-endorsements.md#L165-L171)).

This page separates:

- **Rules 400–410:** underwriting eligibility, attachment, authority, effective-date, change, and documentation controls. In the supplied manual, the relevant controls are [Rule 400 — Endorsement Attachment Rules](../../../manuals/underwriting/manual.md#L5089-L5455) and [Rule 410 — Deductible Options](../../../manuals/underwriting/manual.md#L5457-L5598).
- **Rating rules:** selection of an available deductible and application or recalculation of its rating factor under [Part 6 — Deductible Factors](../../../manuals/rating/manual.md#L4189-L4578). Rating processing does not change the deductible wording in the contract.

## Attachment decision flow

```mermaid
flowchart TD
    A["Receive endorsement or deductible request"] --> B["Review request and current risk facts"]
    B --> C{"Complete and consistent information?"}
    C -- "No" --> D["Clarify or refer before processing"]
    C -- "Yes" --> E["Confirm eligibility and match insured location property"]
    E --> F{"Approved wording and authority?"}
    F -- "No" --> D
    F -- "Yes" --> G["Confirm edition effective date and deductible treatment"]
    G --> H["Issue through approved processing controls"]
    H --> I["Recheck package schedule and rating record"]
    I --> J["Document facts rationale authority and outcome"]
```

*This flow shows the controlled path from request through post-processing verification; a failed check stops issuance or sends the matter to clarification or referral.*

## Rules 400–410: underwriting attachment controls

### 1. Establish the request and risk basis

Before binding or renewal, review every requested endorsement and resolve unclear instructions. Capture the request source, clarification, review outcome, and the current facts supporting the decision. Rule 400 requires the risk facts to support the requested coverage and prohibits using an endorsement to cure an ineligible risk ([Rule 400.A–G](../../../manuals/underwriting/manual.md#L5091-L5125)).

Confirm the information needed for the particular exposure before attaching. Depending on the endorsement, that can include ownership, occupancy, use, location, property description, condition, protection features, prior losses, and pending claims. Suspend or refer the request when material facts are incomplete, conflicting, stale, or unresolved; do not turn a missing fact into an assumed coverage grant.

### 2. Test eligibility and match the attachment

Attach only to an eligible risk and match the endorsement to all of the following:

- the named insured and insured interest;
- the policy term and applicable governing edition;
- the insured location, operation, and property; and
- the approved coverage intent and existing coverage set.

Rule 400 requires matching the named insured, location, and property and requires location, ownership, occupancy, and use checks for property-related attachments ([Rule 400.C–J](../../../manuals/underwriting/manual.md#L5101-L5137)). Compare the proposed attachment with existing forms so that it does not duplicate or conflict with an existing endorsement. Review the complete package, not only the newly requested form: endorsements can overlap or stack, and a listed form that is not actually attached is a document defect ([training guidance](../../../training/attaching-endorsements.md#L77-L89)).

### 3. Read the operative wording

Read the complete selected edition before attachment. Identify its coverage grant, limits, exclusions, conditions, schedules, definitions, deductible provisions, and any precedence language. A blank or unclear schedule, an uncompleted selection, a manuscript provision, or a conflict with another form requires correction or referral before issue.

Do not promise a result that the wording does not provide. If the request says “add coverage” but the form restricts or excludes the requested situation, stop and resolve the mismatch. Rule 400 requires wording to fit the coverage intent and prohibits using an endorsement as an eligibility workaround ([Rule 400.G and 400.AS](../../../manuals/underwriting/manual.md#L5119-L5125) and [Rule 400.AS–AT](../../../manuals/underwriting/manual.md#L5399-L5411)).

### 4. Confirm authority and effective application

The attachment must be made effective through the approved underwriting transaction. Confirm the policy term, edition, requested effective date, and authority before issue. Rule 400.AB prohibits using an endorsement to retroactively address a known loss circumstance; Rules 400.AX–AZ require approved processing and a post-processing check ([Rule 400.AB](../../../manuals/underwriting/manual.md#L5271-L5277), [Rule 400.AX–AZ](../../../manuals/underwriting/manual.md#L5419-L5443)).

The same check applies to restrictions, expansions, revisions, and removals. Do not remove a prior restriction without documented support, and do not continue a renewal attachment automatically when current facts no longer support it ([Rule 400.AD and 400.BB–BC](../../../manuals/underwriting/manual.md#L5283-L5289) and [Rule 400.BB–BC](../../../manuals/underwriting/manual.md#L5409-L5423)). If the request concerns a pending claim or a known loss, refer it rather than trying to solve the claim through a backdated attachment.

### 5. Verify the issued package and retain the record

After processing, compare the issued endorsement, endorsement schedule, declarations, underwriting disposition, and rating record. Correct a mismatch promptly through the approved correction process; never edit issued wording informally. Retain the facts reviewed, eligibility basis, selected edition and wording, effective date, request source, rationale, authority, clarification or referral, and final disposition. Rule 400.BH makes this record necessary for every attachment, revision, or removal ([Rule 400.BG–BI](../../../manuals/underwriting/manual.md#L5437-L5455)).

## Rule 410: fixed and percentage deductible selection

Rule 410 treats deductible selection as a material underwriting term. Apply the option shown and authorized for the applicable coverage part; do not infer a deductible from habit, a prior policy, a free-text note, or a premium preference.

### Fixed deductibles

For a fixed-dollar deductible:

1. Verify that the submission and all issuance materials state the same clear, unambiguous amount.
2. Apply the deductible for the coverage part being underwritten; different coverage parts may have distinct treatment.
3. Confirm that the applicant affirmatively selected an available option. Do not substitute a different amount without an authorized selection.
4. Apply the Section I all-other-perils deductible floor of **$500**. A request below that floor is not an ordinary selection; correct or refer it.
5. Refer conflicting, missing, unavailable, unsuitable, or exceptional requests. A deductible does not cure an unacceptable property condition or other underwriting concern.

These controls come from Rule 410.A–P and 410.W–AB ([Rule 410.A–P](../../../manuals/underwriting/manual.md#L5459-L5541) and [Rule 410.W–AB](../../../manuals/underwriting/manual.md#L5591-L5629)). The control establishes the permitted underwriting treatment; it does not insert a dollar amount into an endorsement whose own wording says otherwise.

### Percentage deductibles

A percentage deductible requires the same eligibility, authority, effective-date, and documentation checks as a fixed deductible, plus verification of the percentage, applicable limit or deductible basis, cause of loss, covered property, and any separate-peril treatment. Do not assume that a percentage applies to every coverage, every loss, or every location merely because the form title contains “percentage deductible.” The issued endorsement controls those contract details.

For example, the supplied [Florida HO 01 09 edition 2023-07](../../../forms/HO/FL/HO-01-09/2023-07.md#L1-L7) states a two-percent minimum and fifteen-percent maximum for its Windstorm and Hail Deductible and says that deductible applies separately from other applicable deductibles ([HO 01 09 T.1–T.6](../../../forms/HO/FL/HO-01-09/2023-07.md#L55-L69)). The supplied [HO 23 77 edition 2022-07](../../../forms/HO/MS/HO-23-77/2022-07.md#L1-L7) defines the percentage deductible as applying when the policy provides one and applies it to covered windstorm or hail loss under its terms ([HO 23 77 preamble](../../../forms/HO/MS/HO-23-77/2022-07.md#L34-L52)). Those are effects of those endorsements, not universal internal rules. Use the governing edition and do not carry a percentage, range, basis, or peril treatment from one form or state into another.

### Water-related deductible example

The supplied [HO 04 90 edition 2027-01](../../../forms/HO/MS/HO-04-90/2027-01.md#L1-L7) is effective only when attached ([HO 04 90 W.1–W.6](../../../forms/HO/MS/HO-04-90/2027-01.md#L12-L33)). Its own deductible section states a **$1,000** deductible for each covered water-backup loss and applies it only to the covered portion after the loss is determined ([HO 04 90 W.1–W.4](../../../forms/HO/MS/HO-04-90/2027-01.md#L393-L414)). The underwriting manual may require eligibility review and documentation for that attachment, but it does not change the $1,000 contract provision.

For related operational context, see [Water Backup](../../coverage/perils/water-backup.md). For wind or hail treatment, see [Wind and Hail Deductibles](../../coverage/perils/wind-hail-deductibles.md). Those pages should likewise distinguish the form's contract effect from the internal decision to attach it.

## Rating rules are separate from attachment authority

After underwriting has confirmed the deductible and authorized the transaction, apply the rating rules separately:

- Use only options available in the rating system and applicable to the rated location and coverage package.
- Confirm deductible eligibility before binding. Do not apply a factor to an unconfirmed, absent, duplicate, obsolete, or conflicting selection.
- Apply a peril-specific deductible before an AOP deductible when the loss or rating treatment is subject to separate peril treatment; do not use the AOP deductible for that separate peril.
- Use the factor generated for the final selection. When a deductible changes, recalculate the premium and do not retain the prior factor.
- Revalidate eligibility after a location, occupancy, construction, protection, territory, replacement, rewrite, or coverage change.
- Preserve the existing deductible only when the transaction does not change its eligibility. If the existing option is no longer available, refer rather than silently substituting another option.

These are rating controls in Part 6, including the $500 AOP floor, system availability, transaction-effective treatment, separate-peril ordering, recalculation, and binding gate ([rating rules 6.A–6.J](../../../manuals/rating/manual.md#L4191-L4239), [6.M–6.S](../../../manuals/rating/manual.md#L4249-L4305), and [6.T–6.BL](../../../manuals/rating/manual.md#L4307-L4571)). They control how the approved selection is represented in the rate; they do not amend the endorsement's coverage grant, exclusions, limits, or deductible language.

## Changing or removing an endorsement or deductible

Treat a change as a new controlled transaction, not as an informal correction:

1. Identify whether the request changes coverage, a restriction, the deductible, the location, the insured, or the effective date.
2. Recheck current risk facts and eligibility, including any new loss, claim, occupancy, use, condition, construction, protection, or location information.
3. Read the full replacement or corrective wording and compare it with the complete existing package.
4. Obtain the required authority and a valid request or underwriting instruction. Do not use a deductible change to offset another rating characteristic or to make an unacceptable risk appear acceptable.
5. Process the change prospectively through the approved method. Refer requests to backdate, waive, or apply retroactively.
6. Recalculate rating when the deductible selection changes, then verify the final issued package and record the prior and revised selections.

Rule 400 requires review before modifying or removing an attachment and requires the final endorsement set to match the approved disposition ([Rule 400.BC–BG](../../../manuals/underwriting/manual.md#L5425-L5443)). Rule 410 requires current-risk support, authorized selection, and prospective handling, and refers retroactive requests ([Rule 410.X–AU](../../../manuals/underwriting/manual.md#L5597-L5737)). The rating rules independently require recalculation after an accepted deductible change and prohibit retaining a prior factor ([rating rules 6.J and 6.R](../../../manuals/rating/manual.md#L4231-L4239) and [6.R](../../../manuals/rating/manual.md#L4289-L4297)).

## Minimum file checklist

Before binding, renewal, issue, or change, the file should make it possible for another reviewer to answer:

- What was requested, by whom, and for which policy term, insured, location, property, or operation?
- Which edition and exact wording were selected, and what does that wording actually change?
- What facts establish eligibility and resolve ownership, occupancy, use, condition, loss, protection, or claim concerns?
- What deductible was selected, for which coverage or peril, and was it fixed or percentage-based?
- What authority supports an exception, restriction, expansion, revision, removal, or unusual deductible treatment?
- What effective date was authorized, and was any known loss or retroactive request referred?
- Do the endorsement, schedule, declarations, underwriting record, and rating entry agree?
- If the deductible changed, was the premium recalculated using the factor for the final selection?

If any answer is unresolved, do not bind or finalize the transaction. Clarify or refer it under the applicable underwriting rule.

For edition and state-attachment selection, see [Editions and State Attachments](../../policy-assembly/editions-and-state-attachments.md). For rating inputs and adjustments, see [Rating Inputs and Adjustments](../rating/inputs-and-adjustments.md).
