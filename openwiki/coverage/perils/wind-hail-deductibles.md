---
type: coverage
title: Wind, Hail, Hurricane, and Named-Storm Deductibles
description: Contract guide to when windstorm, hail, hurricane, and named-storm deductibles apply, how percentage deductibles are calculated, and how mixed causes and different property parts are handled. Separates policy mechanics from Florida and Texas disclosure and administration requirements.
tags: [windstorm, hail, hurricane, named storm, deductibles, property coverage, Florida, Texas]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-38049e374f54d1eb9a15f4ef
    resource: repo://bulletins/TX/b-2021-08-windstorm-deductibles.md
  - id: openwiki-source-3c9f3e7c3b76f6a61601b18d
    resource: repo://forms/DP/FL/DP-01-09/2021-03.md
  - id: openwiki-source-94a64462d39a6acab87c2fe5
    resource: repo://forms/DP/TX/DP-01-45/2022-01.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Wind, Hail, Hurricane, and Named-Storm Deductibles

A wind, hail, hurricane, or named-storm deductible is a loss-sharing term. It reduces the amount payable for an otherwise covered loss; it does not make an excluded loss covered. The declarations and the applicable deductible endorsement control the actual amount and trigger for a particular policy. The examples below use the supplied Florida, Texas, and Mississippi forms; they are not interchangeable rules for every state or policy.

## The core contract sequence

Read the policy in this order:

1. **Determine coverage and cause.** Decide whether the claimed property and damage are covered, and whether windstorm or hail caused covered direct physical loss. A deductible cannot supply missing coverage. Florida DP-01-09 T.1–T.3, Texas DP-01-45 T.1–T.2 and T.9–T.13, and Texas HO-01-45 T.1 and T.12 all make the deductible conditional on an otherwise covered loss (`forms/DP/FL/DP-01-09/2021-03.md`, `forms/DP/TX/DP-01-45/2022-01.md`, `forms/HO/TX/HO-01-45/2022-01.md`).
2. **Identify the applicable deductible.** Use the deductible and policy terms in effect when the loss occurs. A later limit change, deductible change, report date, or payment date does not retroactively select a different deductible. Texas HO-01-45 T.5–T.6 and T.39–T.40 and Texas DP-01-45 T.25–T.26 establish this for their forms (`forms/HO/TX/HO-01-45/2022-01.md`, `forms/DP/TX/DP-01-45/2022-01.md`).
3. **Determine the covered amount and basis.** Apply coverage, exclusions, valuation, limitations, and the applicable property limit before calculating the deductible where the form so provides. Texas DP-01-45 T.13–T.14 and T.48–T.50 expressly sequence coverage and valuation before the deductible (`forms/DP/TX/DP-01-45/2022-01.md`).
4. **Subtract the deductible once for the applicable loss or occurrence.** The insured remains responsible for the deductible portion; payment of the remainder does not reimburse it. Separate deductibles for each damaged item are not presumed. Florida DP-01-09 T.5–T.10 and Texas HO-01-45 T.13–T.15 and T.41–T.42 state these mechanics (`forms/DP/FL/DP-01-09/2021-03.md`, `forms/HO/TX/HO-01-45/2022-01.md`).

```mermaid
flowchart TD
    A["Reported property damage"] --> B{"Is the damage otherwise covered?"}
    B -->|No| C["Apply exclusion or coverage limit; no deductible creates coverage"]
    B -->|Yes| D{"Did windstorm or hail cause covered direct physical loss?"}
    D -->|No| E["Use another applicable deductible, if any"]
    D -->|Yes| F["Identify policy and deductible in effect at loss"]
    F --> G["Determine covered amount and applicable property limit"]
    G --> H["Apply windstorm, hail, hurricane, or named-storm trigger"]
    H --> I["Subtract the applicable deductible from the covered amount"]
    I --> J["Pay only the remaining covered amount, subject to all limits"]
```

*This flow shows the contract decision sequence; a particular form can add state-specific terms or a different controlling endorsement.*

## Triggers and mixed causes

### Wind or hail must be a covered cause

The trigger is not merely bad weather, a weather alert, or the insured's description of the claim. Florida HO-01-09 (2023-07) applies its deductible to covered loss caused by windstorm or hail and says it does not apply to loss not caused by either peril (T.3–T.4 and T.16). Texas HO-01-45 (2022-01) likewise requires the facts of the loss to establish causation and says a report alone does not determine the deductible (T.23 and T.48). The Texas form also says an assigned storm name or public weather notice does not control coverage (T.45–T.46). Use the loss facts and the policy's definitions and exclusions, not the storm label alone (`forms/HO/FL/HO-01-09/2023-07.md`, `forms/HO/TX/HO-01-45/2022-01.md`).

A qualifying wind or hail cause can coexist with another cause. The supplied forms generally apply the special deductible when wind or hail contributes to covered damage:

- Florida DP-01-09 T.2 and T.22 apply it when windstorm or hail acts alone or with another cause, while permitting allocation between covered and noncovered causes when the facts allow.
- Florida HO-01-09 T.3, T.7, and T.16 apply it when windstorm or hail causes or contributes to covered physical damage, including a loss with both wind and hail.
- Texas DP-01-45 T.8–T.9 and T.33–T.35 apply it to the covered portion of direct physical loss when windstorm or hail is a cause, without displacing exclusions.
- Texas HO-01-45 T.16 and T.43 apply it to the covered windstorm or hail loss when another cause also contributes (`forms/DP/FL/DP-01-09/2021-03.md`, `forms/HO/FL/HO-01-09/2023-07.md`, `forms/DP/TX/DP-01-45/2022-01.md`, `forms/HO/TX/HO-01-45/2022-01.md`).

Common examples remain coverage questions first. Florida HO-01-09 treats wind-driven rain as windstorm only when rain enters through a wind-created opening (T.7–T.9). Texas HO-01-45 applies the deductible to wind-driven material, fallen or wind-driven trees or objects, wind with rain, and hail with rain when windstorm or hail directly causes the covered damage (T.8–T.11). Those provisions do not cover rain, flood, wear, or other excluded damage merely because wind or hail was present (`forms/HO/FL/HO-01-09/2023-07.md`, `forms/HO/TX/HO-01-45/2022-01.md`).

### Occurrence and repeated damage

The deductible is ordinarily applied to the covered loss from the same occurrence rather than separately to every item. Florida DP-01-09 T.7–T.10 applies one deductible to the total covered loss from the same occurrence; continuing wind or hail conditions do not by themselves establish a new occurrence. Texas DP-01-45 T.16–T.17 and T.41–T.42 similarly treat wind and hail damage as potentially one occurrence while allowing separate treatment when the facts establish separate occurrences (`forms/DP/FL/DP-01-09/2021-03.md`, `forms/DP/TX/DP-01-45/2022-01.md`).

## Percentage floors, ceilings, and calculation basis

A percentage deductible is not calculated from an arbitrary repair estimate. The controlling form must identify the percentage and the basis—typically the amount of insurance or the applicable limit for the damaged property.

| Form or rule | Floor and ceiling stated in the supplied source | Calculation or application basis |
| --- | --- | --- |
| Florida DP-01-09 (2021-03) | At least 2%; no more than 10% (T.1) | Amount of insurance applicable to the damaged property (T.5) |
| Florida HO-01-09 (2023-07) | Minimum 2%; maximum 15% (T.1–T.2) | Policy limits applicable to the damaged property (T.10); dwelling, personal property, and structures are addressed separately in T.11–T.13 |
| Texas DP-01-45 (2022-01) | At least 1%; no more than 5% (T.4–T.5) | Applicable amount of insurance and terms governing the covered property (T.21); the deductible follows the applicable coverage rather than combining separate coverages (T.23–T.25) |
| Texas HO-01-45 (2022-01) | At least 1%; no more than 10% in the supplied windstorm-and-hail section (T.2) | Amount shown in the declarations multiplied using the applicable limit for the damaged property (T.5–T.6) |
| Texas HO-01-45 seacoast provisions | Windstorm deductible capped at 10% for covered property in a seacoast territory (T.1–T.6 of “Seacoast Territories”) | Damaged-property location controls; the deductible applies only to covered property in the seacoast territory (T.7 and T.25–T.26) |

These values are form-specific. For example, the Florida DP and HO forms do not share the same ceiling: the supplied DP endorsement states 10%, while the supplied 2023-07 HO endorsement states 15%. The Texas DP and HO forms also state different ceilings. Do not copy a percentage from a related form, bulletin, or underwriting rule into a policy without checking the declarations and controlling endorsement.

For property parts, calculate from the limit or amount applicable to the damaged part when the endorsement says so. Florida HO-01-09 applies the deductible to dwelling loss, associated covered property, personal property, and structures under the respective provisions (T.10–T.13). Texas DP-01-45 addresses building and property contained in the building, personal property, and separate coverage limits (T.21–T.26). Texas HO-01-45 applies the deductible to Coverage A and to any other coverage identified in the declarations (T.5–T.7 and T.17–T.19). A multi-part claim does not automatically justify multiplying the deductible by the number of items (`forms/HO/FL/HO-01-09/2023-07.md`, `forms/DP/TX/DP-01-45/2022-01.md`, `forms/HO/TX/HO-01-45/2022-01.md`).

## Hurricane and named-storm are not synonyms for every policy

Use the policy's actual trigger:

- **Windstorm and hail deductible:** The supplied Florida and Texas endorsements are peril-based. They trigger on covered windstorm or hail, including specified mixed-cause situations, not simply because a named storm exists. Texas HO-01-45 expressly says the weather event's name does not control (T.45–T.46).
- **Named-storm deductible:** A named-storm trigger is a separate contract concept only when the policy or endorsement says so. The Texas bulletin distinguishes named storm, hurricane, windstorm, and hail and requires the policy to state which peril the separate deductible covers (B.2.7–B.2.9). The supplied Mississippi HO-3 defines “named storm” as a storm assigned a name by a governmental weather authority, including directly associated wind, rain, storm surge, and other conditions, but excluding an unnamed windstorm (DEF.14). That definition alone does not establish a named-storm deductible; the deductible must still appear in the applicable policy or endorsement (`bulletins/TX/b-2021-08-windstorm-deductibles.md`, `forms/HO/MS/HO-3/2024-03.md`).
- **Hurricane deductible:** Treat it as a separate trigger when the policy uses that term. Florida Bulletin OIR-2022-01 requires disclosure of the event or condition that triggers the hurricane deductible and the relationship between hurricane and named-storm deductibles when both appear (B.2.4–B.2.5 and B.2.25). It requires a disclosed named-storm minimum of 2% and a hurricane maximum of 10% (B.2.7–B.2.8). Those are Florida disclosure/regulatory requirements; they do not silently amend a policy's coverage wording (`bulletins/FL/oir-2022-01-hurricane-deductible.md`).

The supplied Texas bulletin sets different regulatory boundaries: a named-storm windstorm-and-hail deductible may not be below 1%, a hurricane deductible may not exceed 5%, and a windstorm deductible for property in a seacoast territory may not exceed 10% (B.2.3–B.2.5). The bulletin also requires the policy to identify the triggering event and prohibits applying a separate deductible outside the policy language (B.2.7–B.2.10). These requirements do not turn every Texas windstorm-and-hail deductible into a named-storm or hurricane deductible (`bulletins/TX/b-2021-08-windstorm-deductibles.md`).

## Florida administration and disclosure layer

Florida Bulletin OIR-2022-01 is an administration and disclosure requirement, not a substitute for the policy. For a personal residential policy providing hurricane coverage, the insurer must disclose the hurricane deductible before binding or renewal, use consistent terminology, identify the trigger, state whether it is separate from or combined with another deductible, and disclose the property value or other calculation basis (B.2.1–B.2.6). The disclosure belongs on the declarations page or with it and must be clear and conspicuous (B.2.10–B.2.12). The bulletin expressly says a disclosure must not expand, limit, or replace policy language (B.1.17–B.1.18).

The bulletin also requires a revised disclosure before a hurricane-deductible change takes effect (B.2.19–B.2.22), requires the relationship between hurricane and named-storm terms to be explained when both appear (B.2.25), and requires at least 45 days' notice before an increase in a windstorm deductible (B.3.10–B.3.12). Separately, the supplied Florida HO-01-09 (2023-07) form states 60 days' written notice before an increase in the windstorm deductible (its deductible-change provision, T.1–T.3). Apply the notice term that governs the issued policy and applicable law; do not treat the bulletin's disclosure requirement as a coverage amendment (`bulletins/FL/oir-2022-01-hurricane-deductible.md`, `forms/HO/FL/HO-01-09/2023-07.md`).

## Texas administration and disclosure layer

Texas Bulletin B-2021-08 requires a separate windstorm or hail deductible to be clearly described in the policy, with the conditions that trigger it and the value or limit used in its calculation (B.2.1–B.2.2 and B.2.11–B.2.12). The insurer must identify whether the separate deductible applies to windstorm, hail, hurricane, named storm, or another stated peril (B.2.7), explain mixed-cause application, and not apply it to damage outside the policy's trigger (B.2.8–B.2.10 and B.2.20). The notice must distinguish windstorm from hail and disclose when the separate deductible applies instead of another deductible (B.3.1–B.3.8).

For increases, the bulletin requires at least 30 days' written notice before a windstorm deductible increase (B.3.9–B.3.13). The supplied Texas DP-01-45 endorsement repeats a 30-day notice rule for an increase, while the supplied Texas HO-01-45 endorsement states 45 days for an increase (Texas DP-01-45 deductible-change provision T.1–T.13; Texas HO-01-45 T.1–T.5). The issued form and applicable law therefore matter. The bulletin governs administration and disclosure; it does not silently change the deductible trigger or create coverage (`bulletins/TX/b-2021-08-windstorm-deductibles.md`, `forms/DP/TX/DP-01-45/2022-01.md`, `forms/HO/TX/HO-01-45/2022-01.md`).

## Claim-handling checklist

When deciding whether to apply a special deductible, document:

- the policy, declarations, endorsement, and deductible in effect on the date of loss;
- the damaged property and the limit or amount used as the calculation basis;
- the covered cause, including evidence supporting or rejecting wind, hail, hurricane, or named-storm status;
- any concurrent covered, excluded, or noncovered causes and the allocation method;
- whether the damage is one occurrence or separate occurrences;
- the coverage part to which the deductible applies and whether another deductible is displaced or remains applicable; and
- the disclosure or notice required by the governing state and issued form.

For roof-specific investigation and causation issues, see [Roof Claim Handling](../../claims/guidelines/roof-claim-handling.md). For the division of Coverage A through D, see [Property A–D](../parts/property-a-d.md). State-specific context is available in [Florida](../../state-overlays/florida.md) and [Texas](../../state-overlays/texas.md).
