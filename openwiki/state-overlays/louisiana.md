---
type: state-overlay
title: Louisiana State Overlay
description: Louisiana overlay for hurricane, named-storm, windstorm, and hail deductibles, including bulletin supersession, disclosure timing, filing controls, claim deadlines, and the attached HO 01 17 contract terms. Separates regulatory and contractual requirements from internal Louisiana underwriting constraints.
tags: [Louisiana, state overlay, hurricane deductible, named storm, windstorm, hail, notices, policy administration]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-c682388a7af0924de5ae99dd
    resource: repo://bulletins/LA/ldi-2012-05-hurricane-deductible.md
  - id: openwiki-source-53b0fcac982bbc589328cd99
    resource: repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md
  - id: openwiki-source-1fa05a0fd929d1f05f011dff
    resource: repo://forms/HO/LA/HO-01-17/2020-09.md
  - id: openwiki-source-1a23ac5f105f70e05c6ce688
    resource: repo://guidelines/appetite/la-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Louisiana State Overlay

This overlay is the Louisiana implementation map for deductible disclosures, storm-period administration, amendatory-form terms, and state-specific policy servicing. It is a control layer, not a substitute for the issued policy, declarations, applicable law, or the exact form edition in force.

## Governing instruments and precedence

The Louisiana set contains two bulletins and one amendatory-form edition:

| Instrument | Edition and effective date | Status and role |
| --- | --- | --- |
| Louisiana Bulletin LDI-2012-05 — *Hurricane Deductible Notice* | 2012-05-01 | Superseded by LDI-2020-07 for policies effective on or after 2020-07-15, but remains in force for policies written under the earlier bulletin. The source expressly marks that transition (`repo://bulletins/LA/ldi-2012-05-hurricane-deductible.md#L1-L8`). |
| Louisiana Bulletin LDI-2020-07 — *Hurricane Deductible Notice and Named Storm Periods* | 2020-07-15 | Current bulletin in this corpus. It applies its requirements to affected personal residential property business issued, delivered, renewed, or modified on or after its effective date (`repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L1-L8`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L63-L69`). |
| HO 01 17 Louisiana Amendatory Endorsement — Edition 2020-09 | 2020-09-01 | Contract layer for HO-3 Louisiana business when attached. It modifies the policy for Louisiana law, controls a conflicting policy provision, and leaves nonconflicting provisions applicable (`repo://forms/HO/LA/HO-01-17/2020-09.md#L1-L9`). |

The form **implements** the bulletin relationship in the contract: its T.1.71 says the insurer will provide deductible notice as required by LDI-2020-07 and that the notice does not alter the endorsement (`repo://forms/HO/LA/HO-01-17/2020-09.md#L198-L202`). That is an implementation link, not permission to use a notice to create, remove, or expand coverage. The 2020 bulletin likewise says summaries cannot alter the policy and that the policy and endorsements govern contractual rights (`repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L27-L43`). For assembly and effective-date handling, see [Policy Assembly: Editions, Endorsements, and State Attachments](../policy-assembly/editions-and-state-attachments.md).

```mermaid
flowchart TD
  date["Policy or transaction effective date"] --> bulletin["Select applicable Louisiana bulletin"]
  date --> form["Verify attached HO 01 17 edition and declarations"]
  bulletin --> disclosure["Deliver required deductible disclosure"]
  form --> contract["Apply contractual trigger and deductible"]
  disclosure --> claim["Reported storm loss"]
  contract --> claim
  claim --> period["Determine named storm period and loss facts"]
  period --> payment["Apply deductible in force for the loss"]
  payment --> explanation["Explain result and retain support"]
  internal["Appetite and R540 internal controls"] --> bind["Bind, refer, or decline"]
```

*The flow separates bulletin selection, contract administration, claim determination, and internal underwriting authority.*

## Contractual deductible mechanics: HO 01 17 (2020-09)

When attached, HO 01 17 provides the operative windstorm-and-hail deductible terms:

- It applies to covered direct physical loss caused by windstorm or hail. The form sets a **2% minimum** and **5% maximum**, applies the deductible before payment, and leaves the insured responsible for the deductible portion (`T.1`–`T.7`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L35-L49`).
- Windstorm includes wind, gusts, and wind-driven debris; hail includes hailstone impact and resulting direct physical damage. Windstorm or hail need not be the sole cause, and wind-driven rain is included only when it enters through an opening created by windstorm or hail (`T.8`–`T.14`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L49-L63`).
- The deductible is separate from a deductible for a loss not caused by windstorm or hail. In a mixed covered loss, apply it to the windstorm-or-hail portion and the other deductible to the remaining covered portion; related damage from the same event is one occurrence, while separate weather events may be separate occurrences (`T.15`–`T.20`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L63-L75`).
- The deductible applies across covered dwelling, other structures, personal property, applicable loss-of-use, debris-removal, and other covered property or costs described in the endorsement. It does not create coverage, increase a limit, or overcome an exclusion (`T.21`–`T.26`, `T.37`–`T.47`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L75-L113`, `repo://forms/HO/LA/HO-01-17/2020-09.md#L145-L160`).
- The applicable deductible is the one determined by the policy terms in effect at the time of loss. A later change is not retroactive to a loss that began before its effective date (`T.2.8`–`T.2.13`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L209-L221`).

The 2020 bulletin independently caps a hurricane deductible at **five percent of the applicable covered loss** and requires the calculation basis to be disclosed (`B.2.13`–`B.2.16`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L85-L97`). Do not silently substitute that bulletin wording for the form's 2%–5% contractual selection or for the declarations. For the legacy LDI-2012-05 population, the bulletin stated that the windstorm-and-hail deductible could not exceed **five percent of insured value** (`B.2.10`–`B.2.12`; `repo://bulletins/LA/ldi-2012-05-hurricane-deductible.md#L63-L73`).

## Named storm period and storm-loss administration

HO 01 17 defines a Named Storm Period as beginning when a named-storm designation takes effect and continuing for **72 hours after the designation ends**. Reliable weather information, including governmental weather-authority information, may establish the designation. Loss timing is determined from the facts, not solely from the date damage is discovered; a loss that begins during the period remains subject to the provision even if damage continues afterward (`T.3.1`–`T.3.6`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L261-L273`). LDI-2020-07 requires the notice to explain when the period begins and ends and to state the 72-hour continuation (`B.1.5`–`B.1.7`, `B.3.20`–`B.3.22`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L19-L31`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L209-L223`).

For an insured, HO 01 17 requires prompt notice of a loss that may be related to a named storm, protection of covered property, preservation of damaged property when practicable, cooperation, and production of available weather, photograph, receipt, repair, ownership, and condition information (`T.3.7`–`T.3.16`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L273-L301`). A storm designation alone does not establish that all damage was caused by the storm, and pre-period damage is not converted into storm damage merely because it is discovered during the period (`T.3.17`–`T.3.24`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L289-L301`).

For claims administration, LDI-2020-07 requires a reasonable investigation, a policy-and-facts basis for applying a hurricane deductible, a clear explanation of the basis and payment effect, documentation of named-storm-period determinations, and correction of improper applications (`B.4.1`–`B.4.20`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L259-L299`). The form adds these operative service deadlines:

- acknowledge receipt of a claim within **14 days**;
- after receiving all requested items, accept or reject the claim within **30 business days**; and
- pay an accepted claim within **30 business days** (`T.5.1`–`T.5.6`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L421-L447`).

The form also requires a proof of loss when reasonably requested and requires the insured to provide the requested information (`T.5.2`–`T.5.4`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L433-L441`). A claim payment does not waive investigation of other damage or establish coverage for damage not included in that payment (`T.3.20`–`T.3.24`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L301-L309`).

## Required Louisiana notices and disclosures

### Issuance, binding, renewal, and policy changes

For the current LDI-2020-07 population, the disclosure must be clear, conspicuous, understandable, consistent with the contract, endorsements, declarations, and law, and provided before the applicant is bound when offered coverage is subject to a hurricane deductible. At renewal, it is required when the renewed policy includes, changes, or continues a hurricane deductible (`B.1.1`–`B.1.4`, `B.2.2`–`B.2.6`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L15-L25`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L63-L81`).

The disclosure must identify, in policy-consistent terminology:

- the hurricane or other storm deductible and the coverage to which it applies;
- the event, weather determination, governmental designation, policy definition, or other condition that triggers it;
- the named storm period's beginning and end, including the 72-hour continuation;
- whether it is separate from or related to another deductible and how multiple deductibles are ordered;
- the calculation basis, including the insured value or other policy basis for a percentage deductible; and
- the effect on the covered loss, without suggesting that a percentage is a fixed dollar amount or that a deductible changes coverage (`B.1.4`–`B.1.12`, `B.2.6`–`B.2.16`, `B.3.1`–`B.3.15`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L21-L43`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L73-L97`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L181-L209`).

A deductible change must be communicated before it becomes applicable. For an **increase in a windstorm deductible**, LDI-2020-07 requires written notice at least **30 days before** the increase takes effect; the notice must identify the old and new deductible, state the effective date, be sent to the address in the insurer's records or electronically where permitted and documentable, and not be obscured as a routine administrative change (`B.3.5`–`B.3.19`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L189-L217`). The bulletin also requires updated disclosure when a deductible is added, changed, removed, or affected by a replacement, amendment, or renewal, and requires the renewal disclosure to reflect the new policy terms (`B.3.4`, `B.3.10`–`B.3.18`, `B.3.28`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L187-L215`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L231-L233`).

HO 01 17 independently makes the 30-day increase rule a contract administration term: notice must identify the affected deductible, the nature of the change, and its effective date; the deductible in effect when the loss occurs controls, and the change cannot apply to a loss that began earlier (`T.2.1`–`T.2.13`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L205-L221`). The form permits delivery by mail, electronic means, or another legally permitted method, makes the latest contact information supplied by the insured operative, and preserves applicable-law requirements (`T.2.5`–`T.2.7`, `T.2.20`–`T.2.24`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L209-L225`).

### Form, delivery, records, and filing controls

The disclosure may be in a separate notice, policy material, endorsement, declarations, or another lawful method, but it must be reasonably accessible and retainable. Oral explanations do not replace the written notice; electronic delivery must be retainable, and paper must be provided on request where applicable law requires it (`B.1.3`, `B.1.13`–`B.1.14`, `B.2.18`–`B.2.20`, `B.3.8`, `B.3.15`–`B.3.17`, `B.3.37`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L17-L29`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L97-L105`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L195-L213`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L251-L253`).

Before using a hurricane-deductible notice with an applicant or policyholder, the insurer must file it for Department review, identify the forms and endorsements to which it applies, and use it only after Department approval and implementation. Material revisions must be filed before use; the approved notice must be used without alteration, and the insurer must retain evidence that the version delivered was approved and applicable (`B.5.1`–`B.5.12`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L319-L331`). The insurer remains responsible when a producer, administrator, or other representative delivers the notice, and must ensure consistent terminology across underwriting, policy issuance, billing, claims, customer service, declarations, and automated systems (`B.2.12`, `B.2.26`–`B.2.30`, `B.2.43`–`B.2.49`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L81-L105`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L145-L161`).

Maintain the notice content, delivery method, delivery evidence, applicable policy form, deductible calculation, claim-file basis, and any correction. The bulletin requires those records to be available to the Department; a materially inaccurate or incomplete notice must be corrected, and an inconsistent notice cannot be used to impose a term not contained in the policy (`B.1.14`, `B.2.17`–`B.2.18`, `B.3.26`–`B.3.33`, `B.4.2`–`B.4.20`, `B.5.8`–`B.5.16`; `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L39-L43`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L93-L105`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L221-L261`, `repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md#L285-L331`).

### Legacy LDI-2012-05 population

For policies written under LDI-2012-05, retain the earlier bulletin rather than applying the current bulletin retroactively. Its operative baseline required a clear written notice before the applicant became obligated and before renewal, identification of covered property and loss circumstances, separate statement of the hurricane deductible, disclosure of whether windstorm, hail, or both triggered it, the geographic area and calculation basis, and a deductible no greater than 5% of insured value (`B.2.1`–`B.2.13`; `repo://bulletins/LA/ldi-2012-05-hurricane-deductible.md#L49-L77`). It also required revised notice before an in-force deductible change, clear advance notice before an increase at renewal, notice of a new deductible before acceptance, and records showing delivery (`B.2.21`–`B.2.25`; `repo://bulletins/LA/ldi-2012-05-hurricane-deductible.md#L87-L101`).

The legacy bulletin also required filing before use and Department approval before an approved notice became effective (`B.5.1`–`B.5.7`; `repo://bulletins/LA/ldi-2012-05-hurricane-deductible.md#L259-L271`). Do not infer the current bulletin's named-storm-period language or its 30-day windstorm-increase deadline for a legacy policy unless the applicable policy, law, or later effective transaction supplies that rule.

## Other HO 01 17 policy-administration deadlines

These are contractual administration terms of the 2020-09 endorsement, separate from the storm-deductible disclosure rules:

- **Cancellation:** written notice for nonpayment at least **10 days** before the effective cancellation date; for reasons other than nonpayment, at least **30 days**. The notice states the reason and effective date/time. (`T.4.1`–`T.4.19`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L313-L349`).
- **Nonrenewal:** written notice at least **30 days before** policy expiration, identifying the policy, named insured, and expiration date. Electronic communication does not replace written notice where written notice is required (`T.4.34`–`T.4.40`, `T.4.48`–`T.4.50`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L379-L391`, `repo://forms/HO/LA/HO-01-17/2020-09.md#L407-L411`).
- **Suit:** a legal action against the insurer must be brought within **two years after the date of loss**, subject to applicable law and the form's other conditions (`T.7.1`–`T.7.7`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L593-L607`).
- **Loss duties:** report loss promptly, protect property, permit inspection, preserve evidence, and retain supporting records. The endorsement uses “prompt” or “as soon as practicable” rather than a fixed number of days (`T.3.7`–`T.3.16`, `T.6.12`–`T.6.16`, `T.8.7`–`T.8.13`; `repo://forms/HO/LA/HO-01-17/2020-09.md#L273-L301`, `repo://forms/HO/LA/HO-01-17/2020-09.md#L546-L577`, `repo://forms/HO/LA/HO-01-17/2020-09.md#L657-L670`).

## Internal Louisiana constraints — not policy terms

Keep the appetite guide and underwriting manual separate from the bulletins and attached endorsement. They constrain selection, authority, referral, and documentation; they do not amend the insuring agreement, declarations, or deductible wording. The appetite guide expressly says it is not a policy, endorsement, binder, or coverage grant and that declarations control the coverage shown (`H.0.1`–`H.0.4`; `repo://guidelines/appetite/la-homeowners.md#L16-L33`).

Relevant internal controls include:

- obtain a wind-mitigation inspection when Coverage A exceeds $500,000 (`H.3.3`–`H.3.4`);
- apply the policy's windstorm deductible, do not offer below the hurricane-deductible floor, do not exceed the maximum named-storm deductible, provide the required increase notice, apply the named-storm window, explain differences from other deductibles, and do not describe a deductible as waived without policy authority (`H.3.8`–`H.3.14`; `repo://guidelines/appetite/la-homeowners.md#L626-L655`);
- bind Coverage A only within $500,000 line authority, refer amounts above that authority, and do not write Coverage A above $750,000 (`H.7.2`–`H.7.10`; `repo://guidelines/appetite/la-homeowners.md#L1381-L1411`, `repo://manuals/underwriting/manual.md#L7187-L7203`);
- refer when the maximum windstorm-and-hail deductible is unavailable for selection or the submission is outside the named-storm window, and retain support for exceptions (`540.BA`–`540.BE`; `repo://manuals/underwriting/manual.md#L7496-L7530`); and
- decline roof age at or above 20 years and refer unresolved roof, condition, occupancy, loss-history, or other state-exception issues under Rule 540. Those are appetite decisions, not reasons to rewrite a deductible notice or claim determination (`540.A`–`540.AM`; `repo://manuals/underwriting/manual.md#L7187-L7275`).

For the broader contract mechanics, use [Wind, Hail, Hurricane, and Named-Storm Deductibles](../coverage/perils/wind-hail-deductibles.md). For the separate state-exception workflow, see [Louisiana appetite guidance](../underwriting/guidelines/louisiana-appetite.md) and [state exceptions](../underwriting/manual/state-exceptions.md) when those related pages are available.
