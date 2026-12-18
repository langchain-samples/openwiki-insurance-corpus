---
type: policy-assembly
title: "Policy Assembly: Editions, Endorsements, and State Attachments"
description: "Assembly map for selecting the governing base-form edition, attaching endorsements and state amendatory forms, applying bulletin and law constraints, and preserving the policy-in-force timeline. Use it to distinguish contract wording from declarations, operational disclosure, and internal underwriting guidance."
tags: [policy assembly, governing edition, endorsements, state forms, bulletins, declarations, policy timeline]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-cd26c30cc942869b52618f95
    resource: repo://forms/HO/MS/HO-04-90/2010-10.md
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-e727058d16eee86c951e380a
    resource: repo://forms/HO/MS/HO-3/2011-05.md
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
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Policy Assembly: Editions, Endorsements, and State Attachments

This page describes how to build the policy package that governs a particular transaction and loss. It is a **policy-assembly** map, not a substitute for reading the issued forms. The corpus distinguishes frozen authority in `forms/` and `bulletins/` from living internal guidance in `manuals/` and interpretive training in `training/`; the repository README explains that a new form edition is a new file and that the earlier edition remains available for policies written under it (`repo://README.md#L13-L31`).

## Assembly model

The effective date selects the base-form edition for the policy transaction. The package is then completed with only the endorsements and state wording that were actually made effective, the Declarations selections, and any applicable law. Bulletins and internal guidance affect implementation and communication, but they do not silently replace the contract wording.

```mermaid
flowchart TD
  date["Policy effective date"] --> base["Select governing base edition"]
  base --> state["Attach applicable state form"]
  state --> endorsement["Attach effective endorsements"]
  endorsement --> declarations["Apply Declarations selections"]
  declarations --> package["Record policy in force"]
  bulletin["Regulatory bulletin"] --> state
  law["Applicable law"] --> package
  guidance["Underwriting guidance"] --> endorsement
  package --> loss["Use package in force when loss occurs"]
```

*The diagram shows the assembly path and the separate bulletin, law, and guidance inputs that constrain the issued package.*

### What each layer does

| Layer | Assembly effect | Governing treatment |
| --- | --- | --- |
| Base form edition | Supplies the general insuring agreement, definitions, coverages, exclusions, conditions, and loss-period rules. | Select by the wording issued for the policy effective date; a later edition `supersedes` an earlier edition for the later effective-date population, while the earlier edition remains applicable to policies written under it. |
| Endorsement | Changes a base provision only to the extent the endorsement says it does. | An attached endorsement `modifies` conflicting base wording and leaves unmodified wording in place. An express coverage grant can `write back` only the base exclusion or limitation it actually addresses. |
| State amendatory form | Adapts the package to a state and can add state-specific contractual terms. | The state form `implements` the related bulletin or state requirement in the contract layer, but only if the form is applicable and attached. |
| Bulletin | Sets regulatory disclosure, timing, recordkeeping, or process expectations. | A bulletin constrains issuance and communications; it does not replace policy language or create coverage. |
| Declarations | Identifies the insured risk and selected limits, deductibles, premises, and scheduled details. | Read with the applicable forms; it supplies transaction-specific values, not a new form edition. |
| Applicable law | Limits enforceability and may require a term to conform. | Law controls where the policy says it does, and the affected wording is changed only to the extent required. |
| Manual and training | Controls carrier underwriting workflow and teaches a review method. | Guidance `constrains` attachment and escalation without changing contract meaning. |

## 1. Select the governing base edition by policy effective date

Use the issued policy's effective date and the edition markers in the frozen form files. Do not choose the newest text merely because the claim is recent, and do not choose an edition because its result is more or less favorable. The policy itself says that coverage applies to loss or occurrence during the policy period and is subject to the conditions existing when the loss or occurrence takes place (HO-3 2024-03, `AGR.8`; `repo://forms/HO/MS/HO-3/2024-03.md#L27-L29`).

For the HO-3 editions represented in this corpus:

| Policy effective date | Governing HO-3 base edition | Why |
| --- | --- | --- |
| 2011-05-01 through 2018-08-31 | HO-3 2011-05, when that is the issued form | The file identifies the 2011-05 effective date and says it is `superseded` by 2018-09 for policies effective on or after 2018-09-01; it remains in force for policies written under it (`repo://forms/HO/MS/HO-3/2011-05.md#L1-L9`). |
| 2018-09-01 through 2024-02-29 | HO-3 2018-09 | Its supersession marker says the 2024-03 edition applies to policies effective on or after 2024-03-01, while 2018-09 remains in force for policies written under it (`repo://forms/HO/MS/HO-3/2018-09.md#L1-L9`). |
| 2024-03-01 onward | HO-3 2024-03, subject to the actual issued record | The 2024-03 file is effective 2024-03-01 (`repo://forms/HO/MS/HO-3/2024-03.md#L1-L7`). Confirm that this is the form issued for the policy rather than inferring it from a current template. |

The base form is not the whole policy. The 2018 form defines the policy as the applicable provisions, endorsements, and Declarations and says that the Declarations identify the named insured, residence premises, insurance, limits, and deductible (`AGR.1`–`AGR.2`; `repo://forms/HO/MS/HO-3/2018-09.md#L13-L17`). Therefore, preserve the base edition and the transaction-specific Declarations together in the policy record.

## 2. Preserve the policy-in-force timeline

Treat each effective change as a dated addition to the policy package:

1. Record the base edition selected at policy inception or renewal.
2. Record each endorsement's form number, edition, effective date, attachment status, and the policy term to which it belongs.
3. Record the applicable state form separately from a multistate base form. A state form does not, by itself, change the base-form edition.
4. Record the Declarations values in force for that term, including the selected deductible and applicable limits.
5. At a claim, evaluate the package in force when the loss occurred, not a later replacement form or later endorsement.

The 2024 HO-3 agreement makes the temporal rule explicit: coverage is based on the conditions existing when the loss or occurrence takes place (`AGR.8`; `repo://forms/HO/MS/HO-3/2024-03.md#L27-L30`). The Florida amendatory form applies its windstorm deductible to loss occurring during the policy period and says the deductible is determined from the policy in effect when the covered loss occurs; changes after the loss do not alter that deductible (`T.1`, provisions **T.41**–**T.42**; `repo://forms/HO/FL/HO-01-09/2023-07.md#L139-L142`).

### Endorsement edition example: HO 04 90

The same timeline rule applies to endorsements. HO 04 90 Edition 2010-10 is marked `superseded` by Edition 2027-01 for policies effective on or after 2027-01-01, while 2010-10 remains in force for policies written under it (`repo://forms/HO/MS/HO-04-90/2010-10.md#L1-L9`). Edition 2027-01 is effective 2027-01-01 and is effective only when attached to the policy (`repo://forms/HO/MS/HO-04-90/2027-01.md#L1-L17`). Thus, a 2027-01 endorsement is not a retroactive replacement for a 2010-10 endorsement on an earlier policy term; verify the endorsement actually attached and the date it became effective.

## 3. Read endorsements with the selected base form

An endorsement is part of the policy only when its attachment and effective date are supported. HO 04 90 Edition 2027-01 states that it modifies the insurance, is effective only when attached, forms part of the policy, and controls over a conflicting policy provision while leaving unmodified provisions unchanged (`W.1`–`W.5`; `repo://forms/HO/MS/HO-04-90/2027-01.md#L13-L25`). The Florida HO 01 09 form uses the same structure: it is attached to and forms part of the policy, changes the policy only where its terms differ, controls over a conflict, and preserves unchanged terms (`T.1`–`T.3`, `T.6`; `repo://forms/HO/FL/HO-01-09/2023-07.md#L10-L22`).

Apply that interaction narrowly:

- **Specific wording controls a conflict.** Use the endorsement's express replacement, exception, limit, condition, or definition for the subject it addresses. Do not treat its title, a schedule entry, or a general assumption as a broader grant.
- **Unchanged base wording survives.** The Florida endorsement expressly preserves every base limitation, condition, exclusion, or duty that it does not change (`T.6`; `repo://forms/HO/FL/HO-01-09/2023-07.md#L17-L22`).
- **An express grant can write back a base exclusion only to its stated extent.** The HO-3 2018 base excludes loss caused by sewer or drain backup and sump discharge or overflow in Coverage A, paragraph **A.12** (`repo://forms/HO/MS/HO-3/2018-09.md#L105-L108`). HO 04 90 Edition 2027 then provides coverage for direct physical loss caused by Water Backup and Sump Discharge or Overflow, but keeps separate exclusions, including flood, surface water, maintenance failure, and equipment replacement (`W.2`–`W.4`, `W.15`–`W.21`, `W.29`–`W.31`; `repo://forms/HO/MS/HO-04-90/2027-01.md#L27-L45`). Read together, the endorsement `writes back` only the described covered-water loss; it does not erase every water exclusion or create coverage for failed equipment itself.
- **No attachment, no endorsement effect.** The 2027 HO 04 90 preamble says attachment is a condition of effectiveness (`W.1`; `repo://forms/HO/MS/HO-04-90/2027-01.md#L13-L17`). An endorsement offered, quoted, listed, or intended but not made part of the issued package cannot be applied as though it were attached.

## 4. Apply the Florida state form and bulletin as separate layers

### Florida amendatory contract layer

HO 01 09 Edition 2023-07 is a Florida amendatory endorsement for line HO-3, effective 2023-07-01 (`repo://forms/HO/FL/HO-01-09/2023-07.md#L1-L8`). When attached to a Florida HO-3 policy, it supplies contractual changes such as the Windstorm and Hail Deductible. The form sets a two-percent minimum and fifteen-percent maximum, applies the deductible to otherwise covered windstorm or hail loss, and applies it separately from another deductible where its terms require that treatment (section **T.1 — Windstorm and Hail Deductible**, provisions **T.1**–**T.6**; `repo://forms/HO/FL/HO-01-09/2023-07.md#L57-L71`). Those are contract terms of the attached form, not conclusions to be imported into every Florida policy without checking the issued package and Declarations.

The form also makes the law boundary explicit: it applies subject to Florida law, and a provision inconsistent with applicable law is amended only to the extent required by that law (`T.10`; `repo://forms/HO/FL/HO-01-09/2023-07.md#L25-L31`). The 2024 HO-3 agreement likewise says coverage is determined from the facts, policy terms, and applicable law (`AGR.9`; `repo://forms/HO/MS/HO-3/2024-03.md#L29-L31`).

### Florida bulletin and implementation layer

Florida Bulletin OIR-2022-01 applies to an admitted insurer issuing or renewing personal residential property coverage with hurricane coverage on and after its effective date (`B.1.5`, `B.2.1`–`B.2.2`; `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L21-L25`, `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L53-L57`). It requires a clear disclosure before binding or renewal, consistent terminology across the policy, application, Declarations, and communications, and disclosure of the trigger and calculation basis (`B.2.2`–`B.2.6`; `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L55-L65`). It also requires disclosure on or with the Declarations page and requires the insurer to correct conflicts among application, policy, Declarations, endorsement, and notice materials (`B.2.10`, `B.2.22`; `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L71-L73`, `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L93-L95`).

Treat the bulletin as a control on disclosure and implementation, not as a hidden contract amendment. The bulletin expressly says it governs disclosure practices and does not alter policy coverage, and that the disclosure cannot substitute for policy language or expand or limit the policy (`B.1.12`, `B.1.18`; `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L35-L47`). The Florida state form `implements` the related contractual notice obligation where it is attached: its **T.2 — Notice of Deductible Change** provisions **T.1**–**T.3** require at least 60 days' written notice (`repo://forms/HO/FL/HO-01-09/2023-07.md#L169-L176`), while the bulletin independently requires at least 45 days' notice before an increase in a windstorm deductible (`B.3.11`; `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L183-L185`). Keep both records: the form's contract term and the bulletin's disclosure obligation.

Do not collapse labels without checking the wording. The bulletin requires the disclosure to distinguish a hurricane deductible from other deductibles and to identify the applicable trigger (`B.1.8`, `B.2.3`–`B.2.5`; `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L27-L31`, `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L57-L63`). The attached Florida form, by contrast, names a Windstorm and Hail Deductible and defines the losses to which it applies (section **T.1 — Windstorm and Hail Deductible**, provisions **T.1**–**T.9**; `repo://forms/HO/FL/HO-01-09/2023-07.md#L57-L75`). The disclosure must accurately connect the consumer-facing label to the controlling policy term; it must not be used to infer coverage the form does not provide.

## 5. Apply Declarations, law, and guidance without changing their roles

### Declarations are transaction data

The Declarations select the insured, premises, applicable insurance, limits, and deductible; they do not select a different historical form edition. When an endorsement changes a listed limit or deductible, read the endorsement and the Declarations together and preserve the effective date of the changed value. The bulletin reinforces this operationally by requiring consistent terminology and disclosure across the Declarations and related materials (`B.2.3`, `B.2.10`, `B.2.22`; `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L57-L73`, `repo://bulletins/FL/oir-2022-01-hurricane-deductible.md#L93-L95`).

### Applicable law is a boundary condition

Start with the issued contract, then conform any inconsistent provision to applicable law only as required. The 2024 base form directs coverage analysis to the facts, policy terms, and applicable law (`AGR.9`; `repo://forms/HO/MS/HO-3/2024-03.md#L29-L31`), and the Florida endorsement states the same limited-conformance rule (`T.10`; `repo://forms/HO/FL/HO-01-09/2023-07.md#L25-L31`). Do not treat a bulletin disclosure, a manual instruction, or a training explanation as a replacement for that legal and contractual analysis.

### Underwriting guidance constrains attachment

The Personal Lines Underwriting Manual is internal carrier direction. It expressly says not to use the Manual to alter coverage or interpret guidance as a coverage grant; coverage is determined by carrier-issued terms (`100.D`; `repo://manuals/underwriting/manual.md#L31-L39`). It nevertheless constrains whether and when an endorsement may be attached: Rule 400 requires review before binding or renewal, matching to the named insured, location, and property, confirmation of the requested wording and effective date, and post-processing confirmation of the final endorsement set (`400.A`–`400.G`, `400.AB`, `400.AZ`, `400.BG`–`400.BI`; `repo://manuals/underwriting/manual.md#L5087-L5140`, `repo://manuals/underwriting/manual.md#L5249-L5260`, `repo://manuals/underwriting/manual.md#L5395-L5451`). Florida Rule 500 separately requires state eligibility review, a verified location, and documented handling of Florida exceptions (`500.A`–`500.B`, `500.AS`, `500.AX`; `repo://manuals/underwriting/manual.md#L5825-L5841`, `repo://manuals/underwriting/manual.md#L6181-L6221`). Guidance therefore `constrains` attachment and escalation; it does not add, remove, or reinterpret coverage.

The training module is useful as a review heuristic, not as authority. It says to read the endorsement rather than rely on its title, confirm the policy term and named insured, and follow policy language rather than an informal summary (`L.2.2`–`L.2.12`; `repo://training/attaching-endorsements.md#L61-L101`). Use those practices to find missing or conflicting documents, then resolve the issue from the issued forms, Declarations, bulletin requirements, and applicable law.

## 6. Assembly checklist and failure modes

Before treating a policy package as governing, confirm:

- **Edition:** the base form edition matches the policy effective date and any explicit supersession marker.
- **Timeline:** each endorsement is the correct edition, is attached, and has an effective date no later than the transaction or loss analysis for which it is being used.
- **State:** the state amendatory form applies to the risk, and its contractual terms are not being inferred from a bulletin alone.
- **Scope:** the endorsement matches the named insured, location, property, coverage intent, and selected Declarations values.
- **Interaction:** a specific endorsement provision is applied only to the conflict, exception, limit, or grant it addresses; unchanged base terms remain in place.
- **Disclosure:** bulletin-required disclosures are consistent with the policy and Declarations and are retained with the transaction record.
- **Law:** any legal conformance is identified rather than silently treated as a new form edition.
- **Guidance:** underwriting approval and documentation are complete, but internal guidance is not cited as if it were contract language.

Common assembly errors are applying the 2024 HO-3 to a 2018 policy because the loss occurred later, applying HO 04 90 Edition 2027 before it was attached and effective, treating the Florida bulletin as a coverage grant, or allowing an underwriting manual instruction to change a deductible or exclusion. Each error breaks the policy-in-force timeline or confuses an operational constraint with contract meaning.

### Related pages

- [HO-3 Homeowners 3](../coverage/forms/ho-3.md) — base-form coverage reference.
- [DP-3](../coverage/forms/dp-3.md) — parallel dwelling-property form reference.
- [Florida state overlay](../state-overlays/florida.md) — state-focused navigation.
- [Endorsements and deductibles](../underwriting/manual/endorsements-and-deductibles.md) — underwriting guidance reference.
- [State exceptions](../underwriting/manual/state-exceptions.md) — state underwriting reference.
- [Quickstart](../quickstart.md) — OpenWiki navigation and usage context.
