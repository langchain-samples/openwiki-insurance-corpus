---
type: policy assembly concept
title: Editions and State Attachments
description: How an issued base edition, endorsements, state amendatory forms, bulletins, memoranda, and effective dates combine to determine the policy package and the wording used for review.
tags: [policy assembly, editions, endorsements, state forms, effective dates]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-bd188977e852f2ea442dcec3
    resource: repo://bulletins/FL/oir-2019-11-roof-age.md
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-48dea96d38ab997673315d4e
    resource: repo://forms/HO/FL/HO-01-09/2019-01.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-7433017bf6321ec1bc9e4bb0
    resource: repo://memoranda/HO-3-2018-09.md
  - id: openwiki-source-9a9291b2de270f91ca242ea5
    resource: repo://memoranda/HO-3-2024-03.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
  - id: openwiki-source-8460fe3c58470ce6ec8d9b51
    resource: repo://training/choosing-the-governing-edition.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---
# Editions and State Attachments

A policy is read as an issued package, not as an isolated form title or a current template. The assembly starts with the base policy edition issued for the policy term, then incorporates the endorsements and schedules attached to that record. State-specific amendatory forms and applicable regulatory material may change how the package is administered or how a provision operates in that jurisdiction. The forms repository reflects this separation by organizing state forms beneath jurisdiction directories and, where wording changes, by retaining distinct dated editions (for example, Florida HO-01-09 has 2019-01 and 2023-07 versions).

## The assembly model

```mermaid
flowchart TD
    A[Issued policy record] --> B[Base edition for the term]
    B --> C[Declarations and schedules]
    C --> D[Attached endorsements]
    D --> E[State amendatory forms]
    E --> F[Applicable bulletins and legal requirements]
    F --> G[Policy package used for review]
    H[Effective dates] --> B
    H --> D
    H --> E
    H --> F
```

Use this order as a review method rather than assuming that a later-looking document automatically controls:

1. **Identify the transaction and term.** A renewal, rewrite, or correction may have a different package from the prior policy even when the insured and coverage name are unchanged.
2. **Confirm the governing base edition.** Match the edition identified in the issued record to the wording actually attached. Do not select an edition because it is familiar, current, broader, or more restrictive.
3. **Read declarations and schedules with the base form.** They connect the general wording to selected limits, property, locations, and other policy-specific details. A schedule should be confirmed as attached and incorporated; a listing alone is not the operative coverage language.
4. **Apply attached endorsements.** An endorsement may add, remove, replace, clarify, or narrow wording. Read its operative language with the provision it changes, and review the complete endorsement set for interactions, duplicate attachments, and conflicting amendments.
5. **Check jurisdiction-specific attachments.** A state form can amend a general form for the applicable location. It belongs in the analysis only when the issuance record and jurisdiction connect it to the policy at issue.
6. **Check external requirements and explanations.** Bulletins can impose requirements on underwriting, notices, claims, or forms used after a stated effective date. Memoranda explain revisions between editions; they help identify what changed but do not replace the issued wording.

## Effective dates and transitions

Effective dates answer different questions and must not be conflated:

- The **policy term and issuance date** help identify which base edition and attachments were issued for the contract.
- An **endorsement effective date** identifies when that change applies. The file should distinguish a requested or pending change from one actually issued; do not treat an unapproved endorsement as coverage.
- A **state form or revised edition effective date** controls when that wording may be used. A renewal issued after the transition may use revised wording even if the prior term did not.
- A **bulletin effective date** generally controls the regulated action addressed by the bulletin. The sampled bulletins require prospective application to actions, policies, notices, or filings on or after their effective dates; they do not by themselves establish that a particular form was attached to an older policy.

When dates or labels conflict, preserve the uncertainty, gather the issuance record and complete attachments, and escalate rather than choosing the wording that produces the preferred coverage result. Current templates, quotes, applications, internal notes, and system labels can be useful evidence, but they do not supersede the final issued package.

## Review checklist

Before relying on a policy package, confirm:

- the insured, policy term, jurisdiction, and relevant risk or location;
- the base edition and the evidence that it was issued for that term;
- declarations, schedules, and all referenced pages are present and legible;
- every listed endorsement is attached, and every attached endorsement was intended;
- endorsement effective dates and required selections or schedules are complete;
- state amendments are applicable to the jurisdiction and transaction;
- bulletins or other regulatory requirements apply to the action or policy by date; and
- the conclusion is based on the wording actually issued, with unresolved conflicts documented and escalated.

For claims and underwriting alike, preserve the issued wording relied on and the basis for selecting it. A memorandum can explain why an edition changed, while the policy record establishes whether that edition and its attachments govern this account. See [Choosing the Governing Edition](../../training/choosing-the-governing-edition.md) and [Attaching Endorsements Correctly](../../training/attaching-endorsements.md) for the underlying review practices.
