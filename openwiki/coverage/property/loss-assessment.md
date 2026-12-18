---
type: coverage guide
title: Loss Assessment
description: How condominium loss-assessment coverage is triggered, limited, and excluded, with a practical method for separating association obligations from unit-owner coverage. Highlights the HO-6 wording and why state and edition-specific forms must be checked before applying limits or deductible rules.
tags: [loss assessment, condominium, HO-6, property coverage, deductibles, exclusions]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-6f2e8c6b93df2e40df6addd5
    resource: repo://bulletins/IL/idoi-2017-10-water-backup-disclosure.md
  - id: openwiki-source-3bd145be9dd2d256294b3e9a
    resource: repo://bulletins/NC/ncdoi-2021-06-claims-handling.md
  - id: openwiki-source-822f35c9e6943f4967e8b585
    resource: repo://forms/HO/CO/HO-01-05/2022-10.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
  - id: openwiki-source-7141172002662a827fdbb3e4
    resource: repo://forms/HO/TX/HO-01-45/2019-01.md
  - id: openwiki-source-2cf1b29512817bd0bdda6254
    resource: repo://training/condo-master-policy-gap.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---
# Loss Assessment

Loss assessment is the unit owner's coverage question that begins **after an association charges the owner**. It is not a blanket promise to pay every condominium assessment. The adjuster must connect the assessment to a covered loss, the property interest involved, the association's governing documents, and the applicable form edition.

## The condominium gap

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-6/2023-02.md#L84-L109] file "../../forms/HO/MS/HO-6/2023-02.md" does not exist. Fix the href or restore the target, then delete this comment. -->
A master policy and an HO-6 insure different interests. The association may insure common property, while the unit-owner policy may insure the unit owner's legally responsible building property, fixtures, improvements, and betterments. Under the HO-6, Coverage A includes building property the unit owner owns or is legally responsible for under governing documents or applicable law, and includes permanently installed improvements and betterments. It does not cover property the governing documents place solely with the association ([HO-6 Coverage A](../../forms/HO/MS/HO-6/2023-02.md#L84-L109)).

That allocation makes ownership and repair responsibility separate questions from insurance response. A leaking common pipe can damage association property, unit-owner building property, and personal property in one event. A master-policy payment does not automatically cover upgrades inside the unit, and an HO-6 payment does not automatically make the association's common property the unit owner's covered property. Start with the declaration, bylaws or other governing documents, the master policy, the HO-6 declarations and endorsements, the assessment notice, and a componentized repair scope.

## What triggers loss-assessment coverage

For the 2023-02 HO-6, the property loss-assessment additional coverage responds when all of the following are supported:

1. **There is an actual assessment.** The charge is made against the insured by a condominium association, is legally enforceable against the insured, and is made under the association's governing documents.
<!-- openwiki: broken internal link [../../forms/HO/MS/HO-6/2023-02.md#L1260-L1275] file "../../forms/HO/MS/HO-6/2023-02.md" does not exist. Fix the href or restore the target, then delete this comment. -->
2. **The assessment arises from covered property damage.** The form covers an assessment resulting from covered property damage for which the insured is liable; it does not cover damage outside the policy's coverage ([HO-6 loss assessment coverage](../../forms/HO/MS/HO-6/2023-02.md#L1260-L1275)).
3. **The assessment concerns an association obligation, not merely a private repair bill.** Obtain the formal notice, allocation method, invoices, claim or loss information, and the governing-document provision that makes the owner responsible.
4. **The loss occurred during the applicable policy period and satisfies the form's coverage terms.** A charge's timing alone does not establish that the underlying damage was covered.

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-6/2023-02.md#L448-L457] file "../../forms/HO/MS/HO-6/2023-02.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The same edition separately states that an association deductible may be assessed for covered damage when the governing documents allocate that deductible to the unit owner; it excludes an assessment imposed because of the insured's own conduct ([HO-6 deductible assessment provision](../../forms/HO/MS/HO-6/2023-02.md#L448-L457)). Thus, do not treat every deductible assessment as covered or every covered association loss as automatically payable.

```mermaid
flowchart TD
    A[Association issues assessment] --> B[Obtain notice and governing documents]
    B --> C[Identify damaged property and cause]
    C --> D{"Covered loss under HO-6?"}
    D -->|No| E[No loss-assessment payment]
    D -->|Yes| F{"Legally imposed assessment?"}
    F -->|No| E
    F -->|Yes| G[Apply limit, exclusions, and conditions]
    G --> H[Coordinate with association and master policy]
```

This decision path separates the assessment, the underlying loss, and the policy response; it does not replace the applicable policy wording.

## Limits and what the limit does not do

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-6/2023-02.md#L448-L457] file "../../forms/HO/MS/HO-6/2023-02.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../training/condo-master-policy-gap.md#L210-L235] file "../../training/condo-master-policy-gap.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The 2023-02 HO-6 states that the most payable for loss assessment under the additional coverage is **$2,000**, subject to the assessment being made during the policy period and arising from a covered loss. The limit does not convert maintenance, repair, or replacement charges into covered assessments ([HO-6 E.43–E.46](../../forms/HO/MS/HO-6/2023-02.md#L448-L457)). Check the declarations and endorsements rather than importing a limit from another form or training material: the training source gives a **$25,000** maximum as an instructional answer, while the identified 2023-02 form provides **$2,000**. That conflict is an edition/source-control warning, not a reason to select either figure by assumption ([training discussion](../../training/condo-master-policy-gap.md#L210-L235)).

## Common exclusions and boundaries

The assessment should be tested against the underlying cause and the property damaged, not just the association's label. The HO-6 excludes or limits the response where the charge is for:

- maintenance, ordinary repair, improvement, or replacement not caused by a covered loss;
- damage not covered by the HO-6;
- the insured's own excluded conduct or violation-related fines, penalties, or assessments;
- a charge that is not legally imposed under the association's governing documents; or
- a loss that is actually the unit owner's direct property loss rather than an assessment.

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-6/2023-02.md#L1260-L1275] file "../../forms/HO/MS/HO-6/2023-02.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The form also requires prompt notice and supporting records, cooperation in reviewing the assessment, and preservation of relevant documents. Do not voluntarily pay a disputed assessment before checking the policy's consent and claim conditions; the 2023-02 wording says voluntary payment does not bind the insurer unless agreed ([HO-6 liability assessment conditions and exclusions](../../forms/HO/MS/HO-6/2023-02.md#L1260-L1275)).

## Practical claim review

Use this order:

1. **Classify the charge:** assessment, direct repair invoice, deductible allocation, maintenance charge, or improvement project.
2. **Map the property:** common element, limited common element, unit property, improvement or betterment, personal property, or undamaged neighboring material.
3. **Establish cause and coverage:** distinguish sudden covered damage from wear, deterioration, faulty work, seepage, maintenance, or another excluded cause.
4. **Verify legal allocation:** compare the declaration and assessment notice with the master policy and HO-6 wording. Maintenance responsibility does not by itself decide insurance responsibility.
5. **Separate the numbers:** allocate the assessment between covered damage, excluded work, betterment, deductible, and unrelated operating expense before applying the loss-assessment limit.
6. **Document the decision:** retain the notice, governing-document excerpt, master-policy position, repair scope, photographs, invoices, association claim information, and the explanation of how the limit was applied.

## State and edition differences

<!-- openwiki: broken internal link [../../forms/HO/FL/HO-01-09/2023-07.md#L42-L76] file "../../forms/HO/FL/HO-01-09/2023-07.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/CO/HO-01-05/2022-10.md#L42-L76] file "../../forms/HO/CO/HO-01-05/2022-10.md" does not exist. Fix the href or restore the target, then delete this comment. -->
State amendatory endorsements can change deductibles, claim duties, exclusions, and settlement mechanics without creating loss-assessment coverage. For example, the Florida HO 01 09 edition 2023-07 sets a 2%–15% windstorm-and-hail deductible range and says that deductible applies only to otherwise covered windstorm or hail loss ([Florida endorsement](../../forms/HO/FL/HO-01-09/2023-07.md#L42-L76)). Colorado's HO 01 05 edition 2022-10 sets a 1%–5% range and applies it only to covered direct physical loss ([Colorado endorsement](../../forms/HO/CO/HO-01-05/2022-10.md#L42-L76)). These are peril-deductible rules, not substitutes for the HO-6 loss-assessment grant.

<!-- openwiki: broken internal link [../../forms/HO/TX/HO-01-45/2019-01.md#L1-L8] file "../../forms/HO/TX/HO-01-45/2019-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Edition control matters as much as state. The Texas HO 01 45 edition 2019-01 is marked superseded for policies effective on or after 2022-01-01, while remaining applicable to policies written under that edition ([Texas endorsement](../../forms/HO/TX/HO-01-45/2019-01.md#L1-L8)). Determine the policy's effective date and attached forms before applying a limit, deductible basis, notice duty, or exclusion. Where an endorsement conflicts with the base policy, use the endorsement's precedence rule; otherwise, retain the unchanged policy terms.

## Scope note on bulletins

The reviewed `bulletins/` seed material addresses regulatory or operational overlays such as claims-handling standards, water-backup disclosure, and named-peril deductible administration. It does not supply the HO-6 loss-assessment grant, its limit, or its condominium-property trigger. Those bulletins are therefore deliberately not used to expand or replace the form analysis above; apply any bulletin that governs the claim in the relevant state and policy period alongside the form.

## Related reference

For the unit-owner form's broader property structure, see [HO-6](../forms/ho-6.md). Loss assessment is one part of the condominium gap analysis; it does not replace Coverage A for unit-owner building property, Coverage C for personal property, or a separate review of additional living expense and liability coverage.
