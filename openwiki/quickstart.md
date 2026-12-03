---
type: policy-assembly
title: Coverage Wiki Quickstart
description: Route a coverage or operational question to the governing issued policy package, with special handling for the HO 04 90 water-backup editions. Use this map to separate contract authority, regulatory overlays, internal guidance, and interpretation.
tags: [coverage, policy-assembly, claims, underwriting, rating, state-overlays, navigation]
sources:
  - resource: repo://README.md
  - resource: repo://forms/HO/MS/HO-04-90/2010-10.md
  - resource: repo://forms/HO/MS/HO-04-90/2026-01.md
  - resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - resource: repo://openwiki/claims/guidelines/water-loss-handling.md
  - resource: repo://openwiki/coverage/perils/water-backup.md
  - resource: repo://openwiki/policy-assembly/editions-and-state-attachments.md
  - resource: repo://training/choosing-the-governing-edition.md
  - id: openwiki-source-7dd90be03dbdd65accd7c766
    resource: repo://bulletins/CA/cdi-2022-03-earthquake-offer.md
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-3bd145be9dd2d256294b3e9a
    resource: repo://bulletins/NC/ncdoi-2021-06-claims-handling.md
  - id: openwiki-source-d2d0e0eee59ab93741467060
    resource: repo://bulletins/TX/b-2019-02-prompt-payment.md
  - id: openwiki-source-38049e374f54d1eb9a15f4ef
    resource: repo://bulletins/TX/b-2021-08-windstorm-deductibles.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-0d6a76164fce2d196a0998b8
    resource: repo://forms/HO/NY/HO-01-31/2016-04.md
  - id: openwiki-source-1a7fd187295c6f9ef57d73cb
    resource: repo://guidelines/appetite/ca-homeowners.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-1a23ac5f105f70e05c6ce688
    resource: repo://guidelines/appetite/la-homeowners.md
  - id: openwiki-source-b4a32c6164f88c97824a6cfb
    resource: repo://guidelines/appetite/nc-homeowners.md
  - id: openwiki-source-ff8a10adb5aaa9d147aa506d
    resource: repo://guidelines/appetite/ny-homeowners.md
  - id: openwiki-source-da67a262bebb42780999bd2a
    resource: repo://guidelines/appetite/tx-homeowners.md
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
  - id: openwiki-source-826017f9c17ff1c446a5e4f6
    resource: repo://guidelines/claims/mold-claim-handling.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
  - id: openwiki-source-fe5cf28f9b15285dd496cba1
    resource: repo://guidelines/claims/water-loss-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-add01ee6690ea277c5253419
    resource: repo://manuals/rating/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-9a9291b2de270f91ca242ea5
    resource: repo://memoranda/HO-3-2024-03.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
  - id: openwiki-source-a6e7a7f52df2ed58605a3898
    resource: repo://training/guidance-versus-contract.md
generated: { by: "openwiki/0.6.1", at: "2026-12-03T05:42:35.722Z" }
verified:
  - by: openwiki/0.6.1
    at: 2026-12-03T05:42:35.722Z
---

# Coverage Wiki Quickstart

<!-- openwiki: broken internal link [../README.md#L13-L31] heading anchor "L13-L31" does not exist in "../README.md". Fix the href or restore the target, then delete this comment. -->
This is a task-routing map, not a substitute for an issued policy, endorsement, state form, bulletin, claims procedure, underwriting rule, or rating procedure. Start with the issued package and follow the evidence path; the repository path carries line, state, form, and edition context ([repository layout](../README.md#L13-L31)).

## Route every question

```mermaid
flowchart TD
    q["Coverage or operational question"] --> facts["Identify line state effective date"]
    facts --> package["Read declarations and verify attachments"]
    package --> edition["Select the governing frozen form editions"]
    edition --> subject["Identify coverage part cause and damaged interest"]
    subject --> contract["Read base form and attached endorsements together"]
    contract --> branch{"What work remains"}
    branch --> claims["Claims handling and evidence"]
    branch --> assembly["Policy assembly and state overlay"]
    branch --> internal["Underwriting rating and authority"]
```
*Caption: The route selects the issued contract before branching to claims, assembly, or internal operational controls.*

<!-- openwiki: broken internal link [policy-assembly/editions-and-state-attachments.md#L39-L43] heading anchor "L39-L43" does not exist in "policy-assembly/editions-and-state-attachments.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../training/choosing-the-governing-edition.md#L69-L83] heading anchor "L69-L83" does not exist in "../training/choosing-the-governing-edition.md". Fix the href or restore the target, then delete this comment. -->
1. **Identify the package.** Record line, state, policy-effective date, insured location, declarations, base form, endorsement labels and editions, schedules, and referenced pages. Verify that each endorsement is actually attached, complete, legible, and matched to the insured, location, subject, and policy term. A date or system label selects a candidate; it does not prove attachment ([assembly entry gate](policy-assembly/editions-and-state-attachments.md#L39-L43), [governing-edition method](../training/choosing-the-governing-edition.md#L69-L83)).
<!-- openwiki: broken internal link [../README.md#L33-L41] heading anchor "L33-L41" does not exist in "../README.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [policy-assembly/editions-and-state-attachments.md#L63-L71] heading anchor "L63-L71" does not exist in "policy-assembly/editions-and-state-attachments.md". Fix the href or restore the target, then delete this comment. -->
2. **Select the edition.** Use the wording issued for the applicable policy interval, not the newest repository file or a familiar title. Preserve older frozen forms for policies written under them; if the package is incomplete or conflicting, hold the interpretation and obtain the issued copy or escalate ([source lifecycle](../README.md#L33-L41), [edition selection](policy-assembly/editions-and-state-attachments.md#L63-L71)).
<!-- openwiki: broken internal link [policy-assembly/editions-and-state-attachments.md#L25-L37] heading anchor "L25-L37" does not exist in "policy-assembly/editions-and-state-attachments.md". Fix the href or restore the target, then delete this comment. -->
3. **Read the assembled contract.** An attached endorsement modifies or writes back the base form only within its stated terms; unmodified policy terms remain applicable. Apply any state amendatory form to the contract, then apply bulletins and internal manuals separately ([authority relationships](policy-assembly/editions-and-state-attachments.md#L25-L37)).
4. **Branch only after contract review.** Use [Water Loss Claim Handling](claims/guidelines/water-loss-handling.md) for operational intake, mitigation, evidence, valuation, payment, recovery, and closure; use [Policy Editions and State Attachments](policy-assembly/editions-and-state-attachments.md) for assembly; and use [Water Backup and Sump Overflow](coverage/perils/water-backup.md) for the edition-aware coverage comparison.

## HO 04 90 water-backup checkpoint

For an HO-3 water-backup question, confirm the attached endorsement edition before using any limit, deductible, exclusion, condition, or settlement rule:

| Edition | Routing fact | Read next |
| --- | --- | --- |
| **2010-10** | Earlier wording remains applicable to policies written under it; it states a $5,000 limit and $500 endorsement deductible. | [2010-10 form](../forms/HO/MS/HO-04-90/2010-10.md) |
| **2026-01** | Replaces 2010-10 for policies written on or after 2026-01-01. It covers direct physical loss to Coverage A, B, and C property from sewer or drain backup or sump discharge or overflow, with a default $10,000 policy-period sublimit, separate $1,000 deductible, new maintenance condition, and backflow-prevention requirement for finished below-grade areas. Coverage C is ACV unless the Declarations say otherwise. | [2026-01 form](../forms/HO/MS/HO-04-90/2026-01.md) · [coverage comparison](coverage/perils/water-backup.md) |
| **2027-01** | A separate later edition. Do not apply it to a 2026 policy merely because it is newer; confirm the stated boundary and issued attachment. | [2027-01 form](../forms/HO/MS/HO-04-90/2027-01.md) |

<!-- openwiki: broken internal link [../forms/HO/MS/HO-04-90/2026-01.md#L1-L56] heading anchor "L1-L56" does not exist in "../forms/HO/MS/HO-04-90/2026-01.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [coverage/perils/water-backup.md#L42-L73] heading anchor "L42-L73" does not exist in "coverage/perils/water-backup.md". Fix the href or restore the target, then delete this comment. -->
The 2026-01 result is not a generic “water damage” rule: distinguish sewer/drain reverse flow and sump discharge or overflow from plumbing, appliance, precipitation, flood, surface water, and subsurface water. Then apply the exact attached wording, declarations, retained exclusions, conditions, valuation, sublimit, and deductible ([2026-01 source](../forms/HO/MS/HO-04-90/2026-01.md#L1-L56), [coverage decision path](coverage/perils/water-backup.md#L42-L73)). Attachment must be verified before treating the endorsement as contract authority.

## Keep the authority boundaries visible

- **Contract authority:** issued base forms, attached endorsements, declarations, schedules, and applicable state amendatory forms.
- **Regulatory overlay:** state bulletins constrain issuance, disclosure, rating, or claims administration; they do not invent a policy coverage term or deductible.
- **Internal guidance:** claims, underwriting, appetite, authority, and rating manuals constrain operations and referrals; they do not create, restrict, waive, or interpret coverage.
<!-- openwiki: broken internal link [../README.md#L15-L27] heading anchor "L15-L27" does not exist in "../README.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../training/guidance-versus-contract.md#L61-L83] heading anchor "L61-L83" does not exist in "../training/guidance-versus-contract.md". Fix the href or restore the target, then delete this comment. -->
- **Interpretation:** memoranda and training explain changes or review methods; they do not replace issued wording ([document families](../README.md#L15-L27), [guidance boundary](../training/guidance-versus-contract.md#L61-L83)).

Before publishing a position, confirm the exact line, state, effective date, declarations, attached forms and editions, cause path, damaged interest, and state overlay. Keep causation, coverage, scope, valuation, payment authority, eligibility, and rating as separate work products. If attachment, edition, causation, regulatory, or evidence facts remain unresolved, do not guess—escalate.
