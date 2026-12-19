---
type: policy-assembly
title: Editions, Endorsements, and State Attachments
description: Determine the operative policy by matching line, state, edition, and effective date, then compose the base form with applicable state amendatory wording and endorsements. Preserve superseded editions because the edition issued for the policy and the wording in force for the loss govern the analysis.
tags: [policy assembly, governing edition, endorsements, state forms, effective dates]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-2df49a4c1f1ae37b72a78afd
    resource: repo://forms/DP/MS/DP-3/2012-11.md
  - id: openwiki-source-48dea96d38ab997673315d4e
    resource: repo://forms/HO/FL/HO-01-09/2019-01.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-e727058d16eee86c951e380a
    resource: repo://forms/HO/MS/HO-3/2011-05.md
  - id: openwiki-source-f4ebd2ece3eaf490178dfc41
    resource: repo://forms/HO/MS/HO-3/2018-09.md
  - id: openwiki-source-7141172002662a827fdbb3e4
    resource: repo://forms/HO/TX/HO-01-45/2019-01.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
  - id: openwiki-source-8460fe3c58470ce6ec8d9b51
    resource: repo://training/choosing-the-governing-edition.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---
# Editions, Endorsements, and State Attachments

## Assembly rule

A policy is an assembled package, not a form title. Start with the issued policy record and identify the **line of business**, **state**, **base-form edition**, policy effective period, declarations, and every attached endorsement or amendatory form. Then read the documents together in the order that preserves their scope and precedence. The [README](../../README.md#the-two-halves) describes `forms/` and `bulletins/` as frozen authority: a revision is a new file, while the prior edition remains available because it continues to govern policies written under it.

Use the wording issued for the policy at issue. Do not substitute a current template, a familiar form title, a quote, a specimen, a system description, or a later edition merely because it is easier to find. The [governing-edition training module](../../training/choosing-the-governing-edition.md#l2--key-concepts) says to match the edition label to the wording attached to the account, review renewals rather than assume continuity, and escalate when labels, wording, or attachments conflict.

```mermaid
flowchart TD
    A["Collect issued policy record"] --> B["Identify line and state"]
    B --> C["Match base form edition and effective date"]
    C --> D{"Is the edition superseded?"}
    D -->|"No"| E["Retain as governing base wording"]
    D -->|"Yes"| F["Use it if issued for the policy at issue"]
    E --> G["Collect declarations and attached forms"]
    F --> G
    G --> H["Select state amendatory form by state and effective date"]
    H --> I["Apply endorsements and schedules by their effective dates"]
    I --> J["Resolve conflicts using specific controlling wording"]
    J --> K["Document the assembled operative package"]
```

*This flow shows the decision path from the issued record to the operative policy package.*

## 1. Select the governing base edition

### Route by line, form, state, and date

Use the repository path and frontmatter together. A path such as `forms/HO/MS/HO-3/2018-09.md` identifies the homeowners line, multistate base, HO-3 form, and 2018-09 edition; the file records its effective date as `2018-09-01`. A path such as `forms/DP/MS/DP-3/2026-01.md` identifies the DP-3 line and 2026-01 edition, whose frontmatter records an effective date of `2026-01-01`. The path is load-bearing: it is the evidence channel for line, state, form, and edition, not a cosmetic filename convention ([README](../../README.md#conventions)).

The edition that governs is the wording issued for the policy and coverage being analyzed. The date of the loss alone does not authorize replacing an earlier issued form with a later form. For example, the 2012-11 [DP-3](../../forms/DP/MS/DP-3/2012-11.md) is marked superseded for policies effective on or after 2020-08-01, but it expressly remains in force for policies written under it. The 2011-05 [HO-3](../../forms/HO/MS/HO-3/2011-05.md) likewise remains in force for policies written under that edition even though the 2018-09 form superseded it for policies effective on or after 2018-09-01. Supersession is therefore a routing signal, not permission to delete historical authority.

The current forms can materially change operative language. The 2012-11 DP-3 states that the policy language governs and that written agreement is required to change it, while the 2026-01 DP-3 incorporates the Declarations and says its terms may be changed only by written endorsement ([2012-11 DP-3](../../forms/DP/MS/DP-3/2012-11.md#agr--agreement), [2026-01 DP-3](../../forms/DP/MS/DP-3/2026-01.md#agr--agreement)). The HO-3 editions also differ in their agreement and coverage language: the 2018-09 form makes the policy consist of provisions, endorsements, and Declarations and determines coverage under terms applying when the loss occurs; the 2024-03 form similarly limits coverage to the policy period and conditions existing when the loss or occurrence takes place ([2018-09 HO-3](../../forms/HO/MS/HO-3/2018-09.md#agr--agreement), [2024-03 HO-3](../../forms/HO/MS/HO-3/2024-03.md#agr--agreement)). Do not carry a conclusion from one edition into another without comparing the relevant provision.

### Renewals and superseded editions

Treat each renewal or rewrite as a new routing event. Confirm whether the renewal continues the prior base edition, adopts a revised edition, or changes the attached state form or endorsements. Preserve the prior package for a loss or coverage period governed by it. A later edition can be relevant for a later policy term without becoming retroactive authority for an earlier term.

## 2. Add state-specific amendments

A multistate base form can be accompanied by a state amendatory form. The state file is not a replacement for the base form unless its text says so; it is an attachment that changes the base policy only to the stated extent.

- The 2019-01 [Florida HO 01 09](../../forms/HO/FL/HO-01-09/2019-01.md#t0--scope-and-precedence) applies only to property and interests to which the policy applies, changes the policy only where it expressly differs, and says the endorsement controls if it conflicts with the policy. Its supersession marker routes Florida policies effective on or after 2023-07-01 to the 2023-07 edition while preserving the 2019-01 edition for policies written under it.
- The 2023-07 [Florida HO 01 09](../../forms/HO/FL/HO-01-09/2023-07.md#t0--scope-and-precedence) applies to insured property and interests in Florida, keeps unchanged policy terms applicable, and says it becomes part of the policy when made effective. Its scope does not broaden coverage beyond its express terms.
- The 2019-01 [Texas HO 01 45](../../forms/HO/TX/HO-01-45/2019-01.md#t0--scope-and-precedence) applies to insurance for property located in Texas, changes the contract only where it expressly provides a change, and gives a specific endorsement provision precedence over an inconsistent applicable provision.
- The 2022-01 [Texas HO 01 45](../../forms/HO/TX/HO-01-45/2022-01.md#t0--scope-and-precedence) uses the same assembly principle: read applicable terms together where possible, but apply the controlling term where there is a conflict. It expressly says that an endorsement changing the windstorm and hail deductible must be made part of the policy and that the endorsement in effect when the loss occurs is applied.

State routing must therefore use both the property state and the effective date. Do not attach a Florida or Texas amendatory form to a different state, and do not use the newer state edition solely because it is the newest file.

## 3. Attach endorsements, declarations, and schedules

An endorsement changes, adds, removes, limits, or clarifies policy language only through the issued policy package. The [endorsement-attachment training module](../../training/attaching-endorsements.md#l2--key-concepts) requires review of the policy information, named insured, policy term, location or subject, effective date, completed selections, schedules, and all referenced pages before treating an attachment as complete. A listed endorsement without its wording is a document problem; an attached but unlisted endorsement requires reconciliation with the policy record.

Use the acting document first when describing relationships:

- **The state amendatory endorsement overrides** an inconsistent base-policy provision within its stated scope; unchanged base provisions remain applicable.
- **The endorsement amends** only the provisions it expressly changes; silence does not create broader coverage.
- **The schedule identifies** selected endorsements or covered property, but **the attached endorsement supplies** the operative language.
- **The declarations incorporate or state** the limits, deductibles, named insured, residence premises, and other selections that the form makes part of the policy; they do not replace the form wording.
- **A later corrective endorsement changes** the issued package only through the established written correction process; informal notes or oral statements do not rewrite an issued form.

Read the entire attachment set for overlap and stacking. When two endorsements address the same issue, compare their operative grants, exclusions, conditions, definitions, schedules, and effective dates. If they cannot be reconciled, preserve the conflict and escalate rather than silently choosing the more familiar form.

## 4. Resolve conflicts and time-dependent provisions

Apply the assembled package in this order:

1. Identify the policy term and the loss or occurrence date.
2. Select the base form for the line and state routing, using the edition issued for that policy term.
3. Select the state amendatory form whose state and effective date match the policy.
4. Add declarations, schedules, and endorsements that were actually made effective for the policy and subject of insurance.
5. Apply the specific amendment to the provision it addresses. The state forms generally preserve provisions they do not change and give their inconsistent or specific wording priority within scope.
6. Apply the terms in force when the loss or occurrence takes place where the form makes the provision time-dependent. A later change does not retroactively alter an earlier loss merely because the policy record is now current.
7. Record the source edition, state attachment, effective date, and any unresolved conflict in the file note.

The dates can control a provision inside an otherwise continuous policy. The Texas 2022-01 endorsement says the deductible is determined from the Declarations in effect when the loss occurs and that an endorsement changing the deductible is applied when it is in effect; its notice section separately says a deductible change applies as of its effective date, not the report or payment date. The Florida 2023-07 endorsement similarly states that the deductible applicable to a claim is determined from the policy in effect when the covered loss occurs. These provisions illustrate why both the policy package and the event date must be captured.

## 5. Evidence and escalation checklist

Before concluding that a package is operative, record:

- line of business and base-form identifier;
- policy state and property location;
- base edition and policy effective dates;
- supersession marker, if any, without discarding the superseded file;
- declarations and schedule pages that identify limits, deductibles, selections, or attached forms;
- each endorsement or amendatory form, its edition, effective date, and subject;
- whether the attachment is complete, legible, and actually issued for the named insured and policy term;
- the loss or occurrence date and any endorsement effective date that could change the result; and
- conflicts, missing wording, or uncertain attachment status requiring escalation.

If the record is incomplete or inconsistent, describe the uncertainty and the evidence reviewed. Do not fill the gap with a current template, a training example, a quote, an underwriting note, or an assumption about customary wording. The training guidance treats those materials as context rather than a substitute for the issued policy wording and recommends escalation when labels conflict, wording is missing, or attachment status is uncertain.

## Related guidance

- [DP-3 form overview](../coverage/forms/dp-3.md)
- [HO-3 form overview](../coverage/forms/ho-3.md)
- [Florida state overlay](../state-overlays/florida.md)
- [Texas state overlay](../state-overlays/texas.md)
- [Quickstart](../quickstart.md)
