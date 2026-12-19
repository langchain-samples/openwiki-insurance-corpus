---
type: coverage
title: Wind, Hail, and Percentage Deductibles
description: Explains when wind or hail deductibles apply, how percentage deductibles are calculated and subtracted, how they interact with other deductibles and named-storm periods, and how Colorado, Florida, Louisiana, and Texas overlays affect disclosure and administration.
tags: [wind, hail, deductibles, percentage-deductible, named-storm, state-overlays]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-ea49da73d188dae27727c39a
    resource: repo://bulletins/CO/doi-2019-05-hail-deductibles.md
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-53b0fcac982bbc589328cd99
    resource: repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md
  - id: openwiki-source-38049e374f54d1eb9a15f4ef
    resource: repo://bulletins/TX/b-2021-08-windstorm-deductibles.md
  - id: openwiki-source-822f35c9e6943f4967e8b585
    resource: repo://forms/HO/CO/HO-01-05/2022-10.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-1fa05a0fd929d1f05f011dff
    resource: repo://forms/HO/LA/HO-01-17/2020-09.md
  - id: openwiki-source-884e0e1bd1dfb4241d618135
    resource: repo://forms/HO/MS/HO-23-77/2014-02.md
  - id: openwiki-source-a831e6cf8f75394917fb0dc8
    resource: repo://forms/HO/MS/HO-23-77/2022-07.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-25d651d4a45fc0fd8ab047e2
    resource: repo://forms/HO/MS/HO-5/2022-06.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Wind, Hail, and Percentage Deductibles

A wind, hail, or windstorm deductible is a contract term that leaves a stated portion of an otherwise covered loss with the insured before the insurer pays. It is not the same thing as a coverage exclusion, a coinsurance or insured-to-value condition, an additional-living-expense percentage, or an underwriting rule. The attached endorsement and declarations determine the contractual deductible; state bulletins add disclosure and administration requirements and may impose limits that must be checked against the policy and applicable law.

## The governing model

The analysis has two distinct parts:

1. **Coverage and trigger.** Confirm that the claimed damage is covered direct physical loss caused by the peril named in the deductible. Wind or hail in the area is not, by itself, enough. The Colorado bulletin requires the loss to result from a covered cause for which the deductible applies ([Colorado Bulletin DOI-2019-05, B.2.3–B.2.9](../../../bulletins/CO/doi-2019-05-hail-deductibles.md#L75-L105)); the Texas bulletin likewise requires the facts of the reported event to fall within the policy language ([Texas Bulletin B-2021-08, B.2.7–B.2.13](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md#L53-L75)).
2. **Amount and payment.** Determine the covered amount under the policy’s valuation and coverage provisions, calculate the percentage against the policy-defined basis, and then subtract the applicable deductible. The 2022 HO 23 77 endorsement defines the percentage deductible by applying the applicable percentage to the applicable limit of liability and says payment is reduced afterward ([HO 23 77, W.1.1–W.1.9](../../../forms/HO/MS/HO-23-77/2022-07.md#L19-L57)). The Texas amendatory endorsement similarly calculates from the applicable limit of liability and applies the deductible before determining payment ([HO 01 45 Texas, T.1.2–T.1.6](../../../forms/HO/TX/HO-01-45/2022-01.md#L31-L45)).

```mermaid
flowchart TD
    Start["Reported property damage"] --> Cause{"Covered wind or hail cause?"}
    Cause -->|"No"| Other["Apply coverage terms and any other applicable deductible"]
    Cause -->|"Yes"| Scope["Identify covered property and covered amount"]
    Scope --> Basis["Read the endorsement and declarations for the calculation basis"]
    Basis --> Percent["Apply the stated percentage to the applicable policy limit"]
    Percent --> Relationship{"What does the contract say about other deductibles?"}
    Relationship --> One["Apply the controlling deductible without duplication"]
    Relationship --> Separate["Apply separate deductibles only if the contract permits them"]
    One --> Payment["Subtract deductible from covered loss and apply limits"]
    Separate --> Payment
```

This flow summarizes the contract-first method. It does not turn a bulletin disclosure into a coverage grant or resolve a conflict between a form and law; those questions require the controlling policy language and the applicable state rule.

## What a percentage deductible means

A percentage deductible is normally calculated from a policy value or limit, not from the repair estimate itself. In the 2022 HO 23 77 form, the applicable percentage is applied to the applicable limit of liability, and the form directs the insurer to use the limit applicable to the damaged covered property ([HO 23 77, W.1.4 and W.1.33–W.1.37](../../../forms/HO/MS/HO-23-77/2022-07.md#L35-L57) and [HO 23 77, W.1.33–W.1.37](../../../forms/HO/MS/HO-23-77/2022-07.md#L127-L143)). The older 2014 edition likewise uses the limit of liability for the covered dwelling and says the calculation does not change merely because the damage is less than that limit ([HO 23 77 2014, W.3.3–W.3.4](../../../forms/HO/MS/HO-23-77/2014-02.md#L233-L247)). Texas’s form makes the same point: the declarations percentage is calculated using the applicable limit for the damaged property ([HO 01 45 Texas, T.1.2–T.1.6](../../../forms/HO/TX/HO-01-45/2022-01.md#L31-L45)).

A simplified example illustrates the order, not a universal policy result:

- Coverage A limit: $400,000.
- Wind/hail percentage shown in the declarations: 2%.
- Contractual percentage deductible: $8,000 ($400,000 × 0.02).
- Covered wind/hail loss after coverage determinations: $30,000.
- Amount before other policy limits or adjustments: $22,000 after subtracting the deductible.

If the covered loss is less than or equal to the calculated deductible, the contract may produce no payment even though the cause is covered. The 2014 HO 23 77 expressly states that result ([HO 23 77 2014, W.1.12–W.1.14](../../../forms/HO/MS/HO-23-77/2014-02.md#L71-L82)). Do not instead calculate “2% of the repair estimate” unless the applicable form expressly uses that basis.

The applicable policy limit may differ by damaged property or coverage. The 2022 HO 23 77 says not to combine limits unless the applicable basis requires combination and leaves the treatment of dwelling, other structures, personal property, and loss of use to that basis ([HO 23 77, W.1.33–W.1.39](../../../forms/HO/MS/HO-23-77/2022-07.md#L127-L151)). The 2014 form is narrower: it uses the limit of insurance for the covered dwelling ([HO 23 77 2014, W.3.3–W.3.4](../../../forms/HO/MS/HO-23-77/2014-02.md#L233-L247)). Edition and attached endorsements therefore matter.

## What loss the deductible reaches

The deductible reaches only covered loss within its stated peril scope. The Colorado amendatory endorsement defines a windstorm or hail loss as covered direct physical loss, subtracts the deductible from the covered amount, and excludes property for which windstorm or hail coverage is unavailable ([HO 01 05 Colorado, T.1.1–T.1.8](../../../forms/HO/CO/HO-01-05/2022-10.md#L29-L49)). The Florida endorsement similarly limits the deductible to covered loss caused by windstorm or hail and says another deductible may apply to loss not caused by those perils ([HO 01 09 Florida, T.1.1–T.1.16](../../../forms/HO/FL/HO-01-09/2023-07.md#L29-L73)).

A weather event does not convert excluded damage into covered damage. For example, the Florida form excludes flood, surface water, storm surge, and water entering without a wind-created opening, while preserving the deductible for otherwise covered wind or hail damage ([HO 01 09 Florida, T.1.29–T.1.35](../../../forms/HO/FL/HO-01-09/2023-07.md#L99-L127)). The 2022 HO 23 77 similarly covers rain, snow, sleet, sand, or dust entering through an opening first created by windstorm or hail, but does not extend coverage through the deductible endorsement ([HO 23 77, W.1.2–W.1.3](../../../forms/HO/MS/HO-23-77/2022-07.md#L27-L35)).

Mixed-cause and multi-item losses require the policy’s allocation and occurrence rules. Colorado treats related damage from the same windstorm or hail event as one loss and says several damaged items do not create a separate deductible ([HO 01 05 Colorado, T.1.14–T.1.24](../../../forms/HO/CO/HO-01-05/2022-10.md#L65-L105)). Louisiana instead expressly directs the insurer to apply the wind/hail deductible to the wind/hail portion and another applicable deductible to remaining covered loss when causes are mixed ([HO 01 17 Louisiana, T.1.15–T.1.20](../../../forms/HO/LA/HO-01-17/2020-09.md#L67-L87)). The 2022 HO 23 77 prohibits duplicate deduction of the same percentage deductible and refers mixed deductible treatment back to the applicable terms ([HO 23 77, W.1.38–W.1.40](../../../forms/HO/MS/HO-23-77/2022-07.md#L143-L151)).

The valuation method does not erase the deductible. Louisiana applies it to replacement-cost and actual-cash-value settlements and before repair, replacement, or cash payment ([HO 01 17 Louisiana, T.1.21–T.1.26](../../../forms/HO/LA/HO-01-17/2020-09.md#L89-L105)). Colorado likewise applies it before payment limitations and treats related damage from the same occurrence together ([HO 01 05 Colorado, T.1.8 and T.1.14–T.1.24](../../../forms/HO/CO/HO-01-05/2022-10.md#L45-L49) and [HO 01 05 Colorado, T.1.40–T.1.44](../../../forms/HO/CO/HO-01-05/2022-10.md#L141-L151)). Replacement-cost settlement, depreciation, roof settlement, and insured-to-value conditions remain separate questions; Colorado’s bulletin specifically warns that deductible administration must not improperly change the policy’s valuation method ([Colorado Bulletin DOI-2019-05, B.1.15–B.1.17](../../../bulletins/CO/doi-2019-05-hail-deductibles.md#L41-L50)).

## Interaction with the ordinary deductible

Do not assume that the wind/hail deductible is added to, substituted for, or merged with the all-other-perils deductible. Read the form’s relationship clause and the declarations together.

- **Separate application can be contractual.** Florida’s endorsement says the Windstorm and Hail Deductible applies separately from any other deductible, while also directing the insurer to apply the deductible applicable to the covered loss ([HO 01 09 Florida, T.1.5–T.1.6](../../../forms/HO/FL/HO-01-09/2023-07.md#L41-L49)).
- **No duplication is also contractual.** The 2022 HO 23 77 says another deductible is not applied to the same covered windstorm or hail loss unless its terms require it, and the same percentage deductible is not deducted twice ([HO 23 77, W.1.38–W.1.39](../../../forms/HO/MS/HO-23-77/2022-07.md#L143-L151)). Texas also prohibits more than one deductible for the same covered loss unless the policy clearly permits it ([Texas Bulletin B-2021-08, B.2.17–B.2.20](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md#L101-L115)).
- **A state overlay may require the relationship to be disclosed.** Florida requires the disclosure to say whether the hurricane deductible applies separately, replaces, or is combined with another deductible ([Florida Bulletin OIR-2022-01, B.2.3–B.2.8](../../../bulletins/FL/oir-2022-01-hurricane-deductible.md#L79-L98)). Louisiana requires disclosure of whether the hurricane deductible applies separately and how multiple deductibles are determined ([Louisiana Bulletin LDI-2020-07, B.2.7–B.2.16](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L79-L108)).

Other percentages do not become wind/hail deductibles by label. Texas expressly requires an insurer to describe coinsurance thresholds separately from deductibles and to describe an ALE percentage accurately without treating it as changing the windstorm or hail deductible ([Texas Bulletin B-2021-08, B.1.7–B.1.10](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md#L29-L45)). Colorado similarly requires the relationship to any base deductible minimum to be stated without implying broader application than the policy provides ([Colorado Bulletin DOI-2019-05, B.1.15–B.1.17](../../../bulletins/CO/doi-2019-05-hail-deductibles.md#L41-L50)).

### Read the base form with the endorsement

A base homeowners form may supply a general deductible floor or an ordering rule, while an attached wind/hail endorsement supplies the peril-specific calculation. In the Mississippi HO-3 2024-03 form, Section I loss cannot have a deductible below $1,000, the deductible applies unless modified by endorsement, and multiple-deductible losses are governed by the policy and applicable law ([HO-3 Mississippi 2024-03, S.29–S.34](../../../forms/HO/MS/HO-3/2024-03.md#L789-L799)). The Mississippi HO-5 2022-06 form also sets a $1,000 floor, but says to apply only the deductible for the cause involved and, where more than one could apply, the one producing the greater reduction in payment ([HO-5 Mississippi 2022-06, S.1–S.5](../../../forms/HO/MS/HO-5/2022-06.md#L901-L909)).

Those base-form rules do not eliminate the need to read the attached endorsement. The 2022 HO 23 77, for example, defines the percentage deductible separately and says another deductible is not applied to the same covered windstorm or hail loss unless its terms require it ([HO 23 77, W.1.38–W.1.40](../../../forms/HO/MS/HO-23-77/2022-07.md#L143-L151)). When the base form and endorsement appear to differ, apply the endorsement’s precedence clause and the law applicable to the policy period rather than selecting the larger or smaller amount by intuition.

## Named-storm and hurricane variations

A named-storm period is a trigger or timing mechanism defined by the contract; it is not automatically a separate coverage grant or proof that damage was caused by the storm. Florida’s endorsement starts the period when a governmental weather authority issues the designation and extends it for 72 hours after the designation ends ([HO 01 09 Florida, T.3.1–T.3.6](../../../forms/HO/FL/HO-01-09/2023-07.md#L153-L175)). Texas uses the same 72-hour tail and permits reliance on governmental-weather-authority information ([HO 01 45 Texas, T.3.1–T.3.5](../../../forms/HO/TX/HO-01-45/2022-01.md#L171-L189)). Louisiana also provides a 72-hour continuation and requires the insurer to determine timing from reliable weather information and the facts of the loss ([HO 01 17 Louisiana, T.3.1–T.3.6](../../../forms/HO/LA/HO-01-17/2020-09.md#L197-L217)). Colorado’s endorsement instead defines the Named Storm Period around an official advisory, watch, warning, or similar declaration applicable to the residence premises; it does not use the same 72-hour clause in the cited provision ([HO 01 05 Colorado, T.3.1–T.3.5](../../../forms/HO/CO/HO-01-05/2022-10.md#L231-L243)).

A designation does not establish covered loss. Florida says the insurer determines whether the loss occurred during the period from the available facts and that damage discovered during the period does not by itself establish when it occurred ([HO 01 09 Florida, T.3.7–T.3.14](../../../forms/HO/FL/HO-01-09/2023-07.md#L175-L203)). Texas likewise says the period does not make an otherwise excluded or non-physical loss covered ([HO 01 45 Texas, T.3.15–T.3.21](../../../forms/HO/TX/HO-01-45/2022-01.md#L213-L237)).

A named-storm deductible and a wind/hail deductible are not interchangeable labels. The policy must state which deductible applies to which event and how the terms interact. Florida’s bulletin requires the event or condition triggering the hurricane deductible, the basis for a percentage, a named-storm minimum of 2%, and a hurricane maximum of 10% in its disclosure requirements ([Florida Bulletin OIR-2022-01, B.2.4–B.2.10](../../../bulletins/FL/oir-2022-01-hurricane-deductible.md#L83-L104)). Louisiana’s bulletin caps a hurricane deductible at 5% and requires the percentage basis to be disclosed ([Louisiana Bulletin LDI-2020-07, B.2.13–B.2.16](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L101-L113)).

## State overlays and form checkpoints

The following is a comparison of the verified sources. It is a research aid, not a substitute for the declarations, attached endorsement, current law, or the policy period.

| State | Contract form checkpoint | Bulletin or regulatory overlay | Operational consequence |
|---|---|---|---|
| **Colorado** | HO 01 05 sets a windstorm and hail deductible between 1% and 5%, applies it only to covered windstorm or hail loss, and treats related damage from one occurrence as one loss ([HO 01 05, T.1.1–T.1.24](../../../forms/HO/CO/HO-01-05/2022-10.md#L29-L105)). | DOI-2019-05 requires a plainly stated deductible, identifies the covered-loss basis for a percentage, caps a windstorm and hail deductible at 5%, and requires disclosure of its relationship to a base deductible ([Colorado Bulletin DOI-2019-05, B.1.5–B.1.9](../../../bulletins/CO/doi-2019-05-hail-deductibles.md#L17-L29) and [B.2.2–B.2.9](../../../bulletins/CO/doi-2019-05-hail-deductibles.md#L65-L83)). | Verify the applicable form and declarations, then document cause, covered amount, value used, occurrence grouping, and the explanation given to the policyholder. The bulletin is an administration and disclosure overlay; it does not retroactively rewrite an issued policy ([Colorado Bulletin DOI-2019-05, B.1.3–B.1.4](../../../bulletins/CO/doi-2019-05-hail-deductibles.md#L11-L17)). |
| **Florida** | HO 01 09 sets a 2% minimum and 15% maximum for its Windstorm and Hail Deductible and says it applies separately from another deductible ([HO 01 09, T.1.1–T.1.6](../../../forms/HO/FL/HO-01-09/2023-07.md#L29-L49)). | OIR-2022-01 requires clear disclosure, a named-storm minimum of 2%, a hurricane maximum of 10%, the calculation basis, and the relationship to other deductibles ([Florida Bulletin OIR-2022-01, B.2.4–B.2.10](../../../bulletins/FL/oir-2022-01-hurricane-deductible.md#L83-L104)). | Do not silently reconcile the form’s 15% ceiling with the bulletin’s 10% disclosure ceiling. Identify the governing policy edition, endorsement, effective law, and applicable regulatory requirement; escalate an apparent conflict instead of guessing. |
| **Louisiana** | HO 01 17 sets a 2% minimum and 5% maximum, applies the deductible to covered direct physical loss, and allocates mixed causes between the wind/hail portion and another applicable deductible ([HO 01 17, T.1.1–T.1.20](../../../forms/HO/LA/HO-01-17/2020-09.md#L29-L87)). | LDI-2020-07 requires a disclosed percentage basis, caps the hurricane deductible at 5%, requires disclosure of whether deductibles are separate, and requires a 72-hour continuation after a named-storm designation ends ([Louisiana Bulletin LDI-2020-07, B.2.7–B.2.16](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L79-L113) and [B.3.20–B.3.22](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L207-L219)). | Check the policy’s named-storm wording and cause allocation. A notice or internal procedure cannot authorize a deductible absent from the contract ([Louisiana Bulletin LDI-2020-07, B.1.12–B.1.17](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L45-L57)). |
| **Texas** | HO 01 45 sets a 1% minimum and 10% maximum, calculates from the applicable limit, and applies the deductible separately from another deductible ([HO 01 45, T.1.1–T.1.6](../../../forms/HO/TX/HO-01-45/2022-01.md#L29-L45)). | B-2021-08 sets a 1% minimum for a named-storm windstorm and hail deductible, a 5% hurricane ceiling, and a 10% ceiling for a windstorm deductible in a seacoast territory; it also requires the territory basis and separate treatment to be disclosed ([Texas Bulletin B-2021-08, B.2.3–B.2.8](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md#L45-L59)). | Confirm whether the policy is subject to named-storm, hurricane, ordinary windstorm, or seacoast treatment before applying the declarations percentage. Do not use the all-other-perils minimum, a coinsurance threshold, or an ALE percentage as a substitute ([Texas Bulletin B-2021-08, B.1.7–B.1.10](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md#L29-L45)). |

### Contract language versus disclosure and underwriting material

The contract is the source of the insured’s deductible obligation. Colorado’s bulletin says an insurer may not impose a hail deductible absent from the policy or different from the applicable policy documents and must verify the applicable deductible before adjusting a claim ([Colorado Bulletin DOI-2019-05, B.1.5–B.1.9](../../../bulletins/CO/doi-2019-05-hail-deductibles.md#L17-L29)). Florida’s bulletin says its disclosure section does not alter policy coverage and cannot substitute for policy language ([Florida Bulletin OIR-2022-01, B.1.12–B.1.18](../../../bulletins/FL/oir-2022-01-hurricane-deductible.md#L45-L63)). Louisiana likewise says the policy and endorsements govern contractual rights and that internal guidance cannot conflict with the policy ([Louisiana Bulletin LDI-2020-07, B.1.11–B.1.16](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L39-L55)). Texas requires underwriting and rating practices to support the separate deductible but still prohibits applying a deductible not permitted by the policy or law ([Texas Bulletin B-2021-08, B.1.10–B.1.15](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md#L37-L57)).

Accordingly, treat these as separate evidence layers:

- **Declarations and attached endorsement:** selected percentage, covered property, calculation basis, trigger, occurrence rule, and relationship to other deductibles.
- **State bulletin or law:** required disclosures, notice timing, state caps or floors, named-storm terminology, and administration standards.
- **Underwriting or claims manual:** internal implementation, system or workflow instructions, and evidence-retention procedures. These can guide operations but cannot replace or contradict the contract. The Texas bulletin expressly requires automated systems to apply the issued policy and to be tested for errors ([Texas Bulletin B-2021-08, B.2.37–B.2.38](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md#L205-L211)).

## Claim-handling checklist

Before applying a wind, hail, hurricane, or named-storm deductible, record:

1. The policy edition, declarations, attached endorsement, and effective date.
2. The reported cause and the evidence supporting covered wind, hail, or named-storm causation.
3. The coverage and property limits used as the calculation basis.
4. The covered amount before the deductible, with excluded and unrelated damage removed.
5. Whether the loss is one occurrence, separate occurrences, or a mixed-cause loss under the contract.
6. Whether another deductible applies, and whether the policy permits separate application or prohibits duplication.
7. The named-storm designation and the contract’s start and end rules, if relevant.
8. The state disclosure or notice that was delivered and any required change notice.
9. The payment explanation showing the covered amount, deductible, other applicable adjustments, and resulting payment.

This documentation is not merely an internal preference. Colorado requires claim documentation supporting the basis for applying a hail deductible ([Colorado Bulletin DOI-2019-05, B.2.24–B.2.27](../../../bulletins/CO/doi-2019-05-hail-deductibles.md#L113-L125)); Louisiana requires the claim file to identify the policy provision and facts supporting a hurricane deductible ([Louisiana Bulletin LDI-2020-07, B.2.21–B.2.24](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L127-L139)); and Texas requires the claim file to support a separate deductible and the policy terms in effect ([Texas Bulletin B-2021-08, B.2.16–B.2.21](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md#L95-L121)).

## Related coverage context

For roof valuation and replacement-cost questions that remain separate from deductible calculation, see [Roof settlement](../settlement/roof-settlement.md). State-specific context is also available in [Colorado](../../state-overlays/colorado.md), [Florida](../../state-overlays/florida.md), [Louisiana](../../state-overlays/louisiana.md), and [Texas](../../state-overlays/texas.md).
