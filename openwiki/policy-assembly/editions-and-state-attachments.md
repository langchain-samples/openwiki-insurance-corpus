---
type: "Reference"
title: "Policy Assembly: Editions, Endorsements, and State Attachments"
openwiki_generated: true
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-3e56fc05a722b22e22786e30
    resource: repo://bulletins/FL/oir-2023-04-roof-age-nonrenewal.md
  - id: openwiki-source-3c9f3e7c3b76f6a61601b18d
    resource: repo://forms/DP/FL/DP-01-09/2021-03.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-f4ebd2ece3eaf490178dfc41
    resource: repo://forms/HO/MS/HO-3/2018-09.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
  - id: openwiki-source-8460fe3c58470ce6ec8d9b51
    resource: repo://training/choosing-the-governing-edition.md
  - id: openwiki-source-a6e7a7f52df2ed58605a3898
    resource: repo://training/guidance-versus-contract.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---


# Policy Assembly: Editions, Endorsements, and State Attachments

A policy is assembled from documents that do not all have the same job. The governing contract starts with the issued base-form edition, then incorporates the declarations and the endorsements that were made effective for that policy. A state amendatory form can change the base policy where its wording applies. A bulletin, manual, memorandum, or training module can explain or constrain work around that contract, but it does not silently become contract wording.

The repository makes this distinction structural: `forms/` and `bulletins/` are frozen authority, while manuals and training are living or interpretive material. A new form edition is a new file, and the old file remains available for policies written under it. [README](../../README.md) describes this source split and the rule that a prior edition continues to govern policies written under it.

## The assembly model

```mermaid
flowchart TD
    R["Issued policy record"] --> D["Declarations and selected details"]
    R --> B["Base form edition"]
    R --> E["Endorsements made effective"]
    B --> C["Contract as issued"]
    D --> C
    E --> C
    S["State amendatory form"] --> E
    C --> A["Coverage analysis"]
    U["Bulletin, manual, memorandum, or training"] --> G["Selection or interpretation aid"]
    G --> A
```

*This flow separates the documents that compose the issued contract from documents that guide selection or interpretation.*

Read the flow in this order:

1. **Identify the issued policy and its effective period.** Use the policy record and the wording actually attached to it, not a familiar form title, a quote, or a current specimen. [Choosing the Governing Edition](../../training/choosing-the-governing-edition.md) says that the issued record and attached wording establish the governing edition and that a renewal can introduce revised wording.
2. **Select the base edition whose effective wording was issued for the coverage at issue.** The date of a claim is not, by itself, a license to substitute a later edition. The 2018-09 HO-3 says it is superseded by 2024-03 for policies effective on or after 2024-03-01, while preserving its force for policies written under it. [HO-3 2018-09](../../forms/HO/MS/HO-3/2018-09.md) and [HO-3 2024-03](../../forms/HO/MS/HO-3/2024-03.md) therefore establish a boundary between those editions; the older wording remains relevant to its own policies.
3. **Add the declarations and completed selections.** The 2018-09 HO-3 says the declarations identify the insured risk, limits, and deductible, and that the policy consists of the provisions, endorsements, and declarations that apply. [HO-3 2018-09](../../forms/HO/MS/HO-3/2018-09.md) makes the declarations part of the assembled policy, not a generic description to be replaced by an internal summary.
4. **Apply effective endorsements and state amendments.** An endorsement must belong to the policy, match its subject and jurisdiction, and be made effective. Its attachment is not a title-only operation: [Attaching Endorsements Correctly](../../training/attaching-endorsements.md) requires checking the insured, location or subject, policy term, effective date, selections, schedules, and complete pages.
5. **Resolve a conflict at the contract layer before consulting guidance.** The Florida HO 01 09 endorsement says unchanged policy terms remain applicable, but its conflicting provision controls and the provisions are read together where possible. [HO 01 09 Florida 2023-07](../../forms/HO/FL/HO-01-09/2023-07.md) therefore amends the applicable policy; it does not replace every unrelated base-form provision.

## Effective dates and supersession

### Governing edition

The controlling edition is the edition issued for the policy or coverage at issue, confirmed against the attached wording and the policy record. A later file is not automatically retroactive merely because it is newer. The [repository README](../../README.md) describes frozen forms as historical authority and states that a prior edition continues to govern every policy written under it. [Choosing the Governing Edition](../../training/choosing-the-governing-edition.md) adds the operational safeguard: if labels or attached materials conflict, compare the issued wording and document the basis rather than guessing.

The HO-3 series illustrates the rule. [HO-3 2018-09](../../forms/HO/MS/HO-3/2018-09.md) identifies its effective date as 2018-09-01 and expressly marks itself superseded by [HO-3 2024-03](../../forms/HO/MS/HO-3/2024-03.md) for policies effective on or after 2024-03-01. The 2024-03 form identifies 2024-03-01 as its effective date. Thus, the 2024-03 wording supersedes the 2018-09 wording for the stated forward-looking boundary, while the 2018-09 wording remains the governing base form for policies written under it.

The edition decision is separate from the loss question. Once the applicable edition is selected, the base form itself can direct the timing of the substantive analysis: the 2018-09 HO-3 says coverage is determined under the terms that apply when the loss occurs. [HO-3 2018-09](../../forms/HO/MS/HO-3/2018-09.md) therefore supplies a loss-time rule within the already selected policy, not a rule that authorizes importing a later edition.

### Supersession is not deletion

Supersession identifies which new edition applies at the stated boundary; it does not erase the old edition. Preserve the old source when analyzing a policy written under it, and do not rewrite its operative text. This follows from the repository’s frozen-authority rule and the explicit supersession marker in [HO-3 2018-09](../../forms/HO/MS/HO-3/2018-09.md).

## State attachments and precedence

A state amendatory form is a contract document when it is attached and made effective for the relevant policy. It narrows the assembly problem rather than replacing the base form wholesale: first select the base edition, then apply the state wording to the provisions it actually changes.

The Florida HO 01 09 2023-07 endorsement supplies the precedence rule directly: it applies to property and interests insured in Florida, leaves terms unchanged unless they differ, and controls over a conflicting policy provision. Its scope section also preserves a provision that can be read consistently with the policy and says the endorsement does not create coverage beyond its express terms. [HO 01 09 Florida 2023-07](../../forms/HO/FL/HO-01-09/2023-07.md) therefore **amends** the applicable HO-3 policy; it does not make every Florida policy identical or turn an unmodified provision into a changed one.

The same pattern appears in the Florida DP endorsement. [DP 01 09 Florida 2021-03](../../forms/DP/FL/DP-01-09/2021-03.md) says that it amends the policy only to the extent its terms apply, that unaffected terms remain unchanged, and that its conflicting provision controls. It also says a changed provision does not create coverage where coverage otherwise does not exist. The endorsement therefore **modifies** the applicable DP-3 contract within its stated scope rather than **replacing** the base policy.

When several attachments address the same subject, record which one is effective for the policy and read the applicable provisions together. Do not infer priority from document order, a form title, or a system label alone. The training source **requires** reviewing the full set of attached changes because endorsements can interact, and **requires** treating a listed-but-missing endorsement as a document problem rather than treating the schedule as the missing wording. [Attaching Endorsements Correctly](../../training/attaching-endorsements.md) supports those attachment controls.

## Bulletins are not endorsements

A bulletin may direct or explain regulatory expectations without becoming a policy amendment. [Florida Bulletin OIR-2023-04](../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md) states that it applies to Florida residential property underwriting and nonrenewal practices, is effective upon issuance, and applies its requirements to actions taken on or after 2023-04-11. The same bulletin expressly says that it does not itself amend an insurance policy and cannot be used to alter policy terms without applicable filing and notice requirements.

That distinction prevents a common category error. The bulletin **guides** underwriting and nonrenewal conduct, including reliable roof-age information, documented review, accurate notices, and consideration of timely policyholder information. It does not by itself **amend** the HO-3 or DP-3 contract, and its expectations must not be recast as a coverage grant or loss-settlement term. The bulletin itself also separates roof-age underwriting practice from policy authorization for an actual-cash-value roof schedule: a schedule cannot be applied to a loss unless the policy form authorizes it.

## Internal rules control processing, not contract wording

The underwriting manual supplies the operational gate around assembly. Rule 300 **requires** confirmation of the requested effective date before binding, **refers** material endorsement changes for the required authority, and **prohibits** treating a pending referral as approval. [Underwriting manual](../../manuals/underwriting/manual.md) therefore **constrains** when personnel may bind or change an attachment; it does not **amend** the issued HO-3 or DP-3 wording. That contract-versus-guidance boundary is also stated by [Guidance Versus Contract Language](../../training/guidance-versus-contract.md), which says guidance supports analysis but cannot add, remove, or revise a contractual obligation.

Rule 400 makes the attachment process auditable. It **requires** the underwriter to review each requested endorsement, confirm eligibility, match it to the named insured, location, and property, use wording appropriate to the coverage intent, and suspend or refer requests supported by unresolved or conflicting information. It also **prohibits** using an endorsement to cure an ineligible risk or to address a known loss retroactively. [Underwriting manual](../../manuals/underwriting/manual.md) establishes those controls, while [Attaching Endorsements Correctly](../../training/attaching-endorsements.md) **explains** the corresponding document checks for dates, schedules, pages, insureds, and subjects.

After processing, the manual **requires** a review that confirms the final endorsement set implements the approved underwriting decision and **requires** a record of the facts, rationale, and authority for each attachment, revision, or removal. [Underwriting manual](../../manuals/underwriting/manual.md) thus **governs** internal workflow and recordkeeping; the attached form **governs** the contractual result. The latter is the applicable form wording, not the manual’s shorthand or a training explanation.

## Forms, guidance, memoranda, and training

Use the source class that answers the question:

| Source class | Role in assembly | What it may do | What it may not do |
| --- | --- | --- | --- |
| Base form edition | Frozen contract authority | State coverage, exclusions, conditions, definitions, and duties for the issued edition | Be replaced by a current specimen merely because it is newer |
| Endorsement or state amendatory form | Frozen contract authority attached to a policy | Amend, add, remove, or limit identified policy wording; control a conflict within its scope | Create coverage beyond its express terms or silently amend an unattached policy |
| Declarations and schedules | Issued policy details | Identify the insured risk, selected limits, deductibles, and applicable attachments | Supply absent operative wording merely by listing a form |
| Bulletin | Regulatory authority for the addressed conduct | Set effective-date expectations and administrative or underwriting requirements | Amend the insurance contract by itself |
| Manual or internal rule | Living internal guidance | Direct underwriting, claims, or operational decisions within company authority | Override the issued contract or create an insured’s coverage |
| Memorandum | Edition-change interpretation | Explain what an edition filing or revision changed and why | Substitute for the filed or issued form wording |
| Training module or FAQ | Education and interpretation aid | Teach review steps, surface issues, and explain the distinction between guidance and contract | Broaden, narrow, or replace contract language |

[Guidance Versus Contract Language](../../training/guidance-versus-contract.md) states the governing boundary plainly: guidance can identify issues and organize facts, but the contract determines coverage; a training summary cannot add, remove, or revise an obligation. [Choosing the Governing Edition](../../training/choosing-the-governing-edition.md) likewise treats underwriting notes as file history or intent, not a replacement for issued coverage language.

## A practical review record

For a defensible assembly, preserve a short record containing:

- the policy term and the policy or coverage effective date;
- the base form line, edition, and evidence that it was issued for the policy;
- each attached endorsement or state amendatory form, its edition, jurisdiction, effective date, and completed selections;
- the declarations and schedules that identify limits, deductibles, insured property, and applicable attachments;
- any bulletin or internal rule used to make an underwriting or administrative decision, clearly labeled as guidance or regulatory direction rather than contract wording; and
- unresolved conflicts, missing pages, or mismatched labels escalated instead of resolved by assumption.

This record follows the attachment checks in [Attaching Endorsements Correctly](../../training/attaching-endorsements.md) and the edition-review safeguards in [Choosing the Governing Edition](../../training/choosing-the-governing-edition.md). For a coverage conclusion, cite the assembled contract documents first, then identify the bulletin, manual, memorandum, or training source only for the decision or interpretation it actually supports.

## Worked boundaries from the seed sources

- **HO-3 edition boundary:** [HO-3 2018-09](../../forms/HO/MS/HO-3/2018-09.md) is effective 2018-09-01 and remains relevant to policies written under it; [HO-3 2024-03](../../forms/HO/MS/HO-3/2024-03.md) is effective 2024-03-01 and is the later edition at the supersession boundary stated by the older form.
- **Florida HO attachment:** [HO 01 09 Florida 2023-07](../../forms/HO/FL/HO-01-09/2023-07.md) is effective 2023-07-01 and **controls** a conflicting policy provision within its scope while leaving consistent or unaffected terms applicable.
- **Florida DP attachment:** [DP 01 09 Florida 2021-03](../../forms/DP/FL/DP-01-09/2021-03.md) is effective 2021-03-01 and **controls** a conflict within its scope without creating coverage absent from the policy.
- **Florida roof-age bulletin:** [OIR-2023-04](../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md) is effective upon issuance on 2023-04-11 and **guides** the insurer’s roof-age underwriting and nonrenewal conduct; it does not amend the policy.

The safe conclusion is therefore not “use the newest document.” It is: identify the issued base edition, preserve its historical boundary, attach only the effective and applicable contract amendments, apply their stated conflict rules, and keep regulatory, internal, interpretive, and educational material in its proper authority lane.
