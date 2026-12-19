---
type: coverage
title: Water Damage
description: How Dwelling Property and Homeowners forms distinguish sudden, accidental water discharge from gradual seepage, excluded water sources, ensuing loss, mitigation, and fungi-related damage. Includes the effect of water-damage, fungi, and water-backup endorsements.
tags: [water damage, sudden accidental discharge, seepage, ensuing loss, mitigation, fungi, coverage]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-0ac4f0d1fc1220eee9804cfe
    resource: repo://forms/DP/MS/DP-04-95/2021-05.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-af35759075f03e69c4b0c838
    resource: repo://forms/HO/MS/HO-04-27/2016-05.md
  - id: openwiki-source-0de2907066d0f023c5c2e68b
    resource: repo://forms/HO/MS/HO-04-81/2018-09.md
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-ea6397bf6ad5bac1c652ab3a
    resource: repo://forms/HO/MS/HO-4/2021-10.md
  - id: openwiki-source-25d651d4a45fc0fd8ab047e2
    resource: repo://forms/HO/MS/HO-5/2022-06.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Water Damage

Water coverage is a causation question, not a conclusion reached merely because water is present. Start with direct physical loss to covered property, identify the immediate water source and the path it took, then apply the base-form exclusions, any applicable named-peril or open-peril language, and endorsements. The recurring controlling distinction is **“sudden and accidental”** or **“accidental discharge or overflow”** versus **“continuous or repeated seepage or leakage”** or water that enters from below ground, flood, surface runoff, or a sewer/drain/sump route.

The comparison below uses the current seed forms: [DP-3 2026-01](../../../forms/DP/MS/DP-3/2026-01.md), [HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md), [HO-4 2021-10](../../../forms/HO/MS/HO-4/2021-10.md), [HO-5 2022-06](../../../forms/HO/MS/HO-5/2022-06.md), and [HO-6 2023-02](../../../forms/HO/MS/HO-6/2023-02.md). The water-specific endorsements are [DP-04-95 2021-05](../../../forms/DP/MS/DP-04-95/2021-05.md), [HO-04-27 2016-05](../../../forms/HO/MS/HO-04-27/2016-05.md), [HO-04-81 2018-09](../../../forms/HO/MS/HO-04-81/2018-09.md), and [HO-04-90 2027-01](../../../forms/HO/MS/HO-04-90/2027-01.md).

## Coverage decision flow

```mermaid
flowchart TD
    Start["Direct physical loss to covered property"] --> Source["Identify the immediate water source and path"]
    Source --> System["Sudden and accidental discharge or overflow from a covered system or appliance"]
    Source --> Gradual["Continuous or repeated seepage or leakage"]
    Source --> ExcludedWater["Flood, surface water, groundwater, or water below ground"]
    Source --> Backup["Sewer, drain, sump, or related equipment"]
    System --> Covered["Potential base-form coverage for resulting damage"]
    Gradual --> NoCover["Excluded gradual water damage"]
    ExcludedWater --> NoCover
    Backup --> Endorsement["Check applicable water-backup endorsement"]
    Endorsement --> Endorsed["Covered only to the endorsement's terms, limits, and exclusions"]
    Endorsement --> NoCover
    Covered --> Mitigate["Stop the source, protect property, preserve evidence, and give notice"]
    Endorsed --> Mitigate
```

*This flow summarizes the source, exclusion, endorsement, and mitigation sequence stated in the cited forms.*

## The controlling distinction: sudden discharge versus gradual seepage

Across all five lines, sudden water release from a covered plumbing, heating, air-conditioning, sprinkler, or household-appliance system is treated differently from water that escapes gradually. The forms use phrases such as **“sudden and accidental”**, **“accidental discharge or overflow”**, and **“direct physical loss caused by”** the discharge. DP-3 defines “sudden and accidental” as **“abrupt, unintended, and unexpected”**, including an unexpected plumbing discharge but excluding repeated seepage, leakage, corrosion, or wear ([DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L134-L140)). HO-4 similarly defines the phrase as **“abrupt, unintended, and unexpected”** and expressly excludes gradual seepage, leakage, wear, deterioration, or neglect ([HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L63-L67)).

The five lines then implement that distinction in their peril grants:

| Line | Sudden/accidental grant | Gradual-water boundary |
| --- | --- | --- |
| DP-3 | Covers accidental discharge or overflow from plumbing, heating, air-conditioning, sprinkler, or household-appliance systems, and resulting damage from a sudden and accidental system event. | Excludes repeated seepage/leakage; the base exclusions also use the direct-cause language for water exclusions. |
| HO-3 | Covers accidental discharge or overflow from plumbing, heating, or air-conditioning systems; separate provisions cover household appliances and sprinklers, while excluding repair of the source system. | Excludes **“continuous or repeated seepage or leakage”** and preserves the sudden-and-accidental grant for direct physical loss. |
| HO-4 | Treats accidental discharge or overflow as a named peril and covers direct physical loss; the system or appliance from which water escaped is not covered under the peril. | Excludes continuous/repeated seepage or leakage and separately excludes gradual water damage. |
| HO-5 | Covers direct physical loss from accidental discharge or overflow and sudden/accidental tearing apart, cracking, burning, or bulging of covered water systems. | Excludes constant/repeated seepage or leakage **“that occurs over time.”** |
| HO-6 | Covers accidental discharge or overflow and sudden/accidental tearing apart, cracking, burning, or bulging, with resulting water or steam damage. | Excludes constant/repeated seepage or leakage **“that occurs over time.”** |

The controlling text for that comparison is in [DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L1342-L1357), [HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L525-L535), [HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L563-L579), [HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L581-L591), and [HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L582-L592). The broader water endorsement reinforces the same boundary: [HO-04-27](../../../forms/HO/MS/HO-04-27/2016-05.md#L43-L61) grants sudden and unintended discharge from listed systems and appliances but excludes **“constant or repeated seepage or leakage”**; [DP-04-95](../../../forms/DP/MS/DP-04-95/2021-05.md#L43-L69) grants accidental system discharge and excludes constant/repeated seepage or leakage.

### What is usually covered when the event qualifies

The ordinary grant is for direct physical loss to covered property caused by the water, not a general promise to repair every failed water-bearing component. HO-3 says it covers resulting damage but not the plumbing system, appliance, or sprinkler system from which the water escaped ([HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L525-L535)). HO-4 makes the same source-versus-result distinction ([HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L565-L579)). HO-5 and HO-6 likewise cover damage to other covered property while excluding the system or appliance that failed ([HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L586-L592); [HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L582-L592)).

The endorsement can change that result. HO-04-27 expressly covers the cost to repair the portion of a listed system or appliance from which water escaped after breaking, cracking, burning, bulging, or freezing ([HO-04-27](../../../forms/HO/MS/HO-04-27/2016-05.md#L51-L59)). That is an endorsement-specific write-back, not a rule that the base form pays to replace the failed source in every water loss.

## Source exclusions and the water-backup boundary

The base forms consistently exclude three major water families:

1. **Below-ground or subsurface water.** The forms exclude water below the surface of the ground, including water that exerts pressure on, seeps through, or leaks through a building or other structure ([DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L1453-L1462); [HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L489-L493); [HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L571-L579); [HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L583-L591); [HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L588-L606)).
2. **Flood, surface water, and bodies of water.** Flood, surface water, waves, tidal water, overflow of a body of water, spray, and related waterborne material are excluded, often with the causation phrase **“whether the water is driven by wind or otherwise”** ([HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L489-L490); [HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L677-L679); [HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L698-L702); [HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L600-L606)). DP-3 also excludes flood, surface water, waves, tidal water, overflow, and spray ([DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L1453-L1462)).
3. **Sewer, drain, sump, and related equipment.** The base forms exclude water that backs up through or overflows from these systems ([DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L1453-L1462); [HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L485-L493); [HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L567-L579); [HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L698-L702); [HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L588-L606)). A water-backup limit or reference does not itself restore excluded coverage; HO-4 says its sublimit **“does not create coverage for a loss excluded by this section”** ([HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L671-L675)).

The separate endorsements are therefore important, but narrow. DP-04-95 covers direct physical loss from water or waterborne material backing up through a sewer or drain and from water overflowing or discharging from a sump, sump pump, or related equipment ([DP-04-95](../../../forms/DP/MS/DP-04-95/2021-05.md#L43-L47)). HO-04-90 covers direct physical loss caused by **“Water Backup”** or **“Sump Discharge or Overflow”**, including resulting damage from covered water; in its 2027 form the cause may be mechanical failure, electrical interruption, obstruction, accidental activation, or inability to remove water, but it must be accidental ([HO-04-90](../../../forms/HO/MS/HO-04-90/2027-01.md#L64-L100)).

Those write-backs do not convert excluded water into covered water. DP-04-95 still excludes openings, flood/surface water, below-ground water, repeated seepage/leakage, pollutants, fungi, and failure to maintain the system, while covering resulting direct physical loss from covered backup ([DP-04-95](../../../forms/DP/MS/DP-04-95/2021-05.md#L55-L75)). HO-04-90 excludes flood, openings, below-ground water, and repeated seepage/leakage while requiring direct physical loss caused by the endorsed backup or sump event ([HO-04-90](../../../forms/HO/MS/HO-04-90/2027-01.md#L104-L119)).

## Ensuing loss: preserve the covered peril, not the excluded water

An ensuing-loss clause does not make the excluded water source covered. It preserves a separate, otherwise covered peril that follows the excluded condition. In current HO-3, the other-structure water provision instead requires that a covered cause of loss **“independently causes the damage”** for resulting loss to be covered ([HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L203-L203)). HO-4 similarly says an excluded water or freezing condition may be followed by ensuing loss **“caused by a covered peril”** ([HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L297-L299)). HO-5 states that exclusions for backup, flood/surface water, and seepage do not apply to ensuing loss caused by a covered cause of loss, and separately preserves sudden-and-accidental discharge ([HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L164-L170)). HO-6 uses the same preservation for excluded backup, flood/surface water, and freezing ([HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L249-L251) and [HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L353-L355)).

DP-3 expresses the same causation structure in its general exclusions: wear and tear, mechanical breakdown, rust/corrosion, and defective work are excluded, but the form covers a **“resulting loss caused by a covered peril if the resulting loss is otherwise covered”** ([DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L1505-L1522)). The water endorsements retain the same limitation: DP-04-95 covers resulting direct physical loss only when caused by a covered water backup, and HO-04-90 covers only direct physical loss caused by the endorsed backup or sump event ([DP-04-95](../../../forms/DP/MS/DP-04-95/2021-05.md#L69-L75); [HO-04-90](../../../forms/HO/MS/HO-04-90/2027-01.md#L97-L110)).

A practical causation question is therefore: *What distinct covered peril caused the ensuing damage after the excluded water condition?* “Water was present” or “water later caused fungi” is not enough where the form requires a covered cause, direct physical loss, or an endorsement-specific source.

## Mitigation, notice, and preservation conditions

Mitigation duties are part of the coverage analysis, not merely claim-administration advice. The common requirements are to use reasonable means to stop or reduce the release when safe, protect covered property from further damage, give prompt notice, preserve damaged property and evidence when reasonably possible, and permit inspection. DP-04-95 states those duties directly and makes compliance a condition of coverage when noncompliance prejudices the insurer ([DP-04-95](../../../forms/DP/MS/DP-04-95/2021-05.md#L75-L95)). HO-04-27 likewise requires reasonable steps to stop or reduce escape and protect property, with prejudice-based condition language ([HO-04-27](../../../forms/HO/MS/HO-04-27/2016-05.md#L81-L91)).

The five base lines provide related preservation and mitigation rules: DP-3 covers reasonable temporary pumping or draining to protect covered property after a covered loss ([DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L1061-L1065)); HO-3 covers reasonable water removal when necessary to prevent further covered damage and requires reasonable measures to limit water and resulting damage ([HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L461-L462)); HO-4 covers water removal after a covered loss and requires reasonable steps to prevent additional damage ([HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L391-L393)); HO-5 covers reasonable water removal after covered damage and requires reasonable means to limit damage ([HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L529-L533)); and HO-6 covers extraction after a covered loss when necessary to prevent further covered damage ([HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L404-L408)).

The endorsements make the same preservation proposition in source-specific terms. DP-04-95 requires retaining damaged property and preserving evidence when reasonably possible ([DP-04-95](../../../forms/DP/MS/DP-04-95/2021-05.md#L81-L95)). HO-04-90 covers reasonable protective measures after covered backup or sump discharge and requires inspection access ([HO-04-90](../../../forms/HO/MS/HO-04-90/2027-01.md#L104-L119)).

Reasonableness is bounded by safety and coverage: stop the source when safe, use emergency measures tied to the covered loss, document the source and path, retain invoices and photographs, and do not treat permanent improvements or replacement of an excluded source system as emergency mitigation.

## Water and fungi, wet rot, dry rot, and bacteria

The fungi interaction has two separate questions: **(1) what caused the moisture or water loss, and (2) what fungi coverage, if any, applies to the resulting condition?** HO-04-81 grants fungi coverage only when fungi results from a covered cause of loss and the covered cause first causes direct physical loss; it excludes fungi arising from constant/repeated seepage or leakage and discharge/overflow, and from flood ([HO-04-81](../../../forms/HO/MS/HO-04-81/2018-09.md#L46-L59)). Its limit applies when fungi, wet or dry rot, or bacteria result from water or moisture; a covered water loss does not create a separate fungi limit ([HO-04-81](../../../forms/HO/MS/HO-04-81/2018-09.md#L176-L190)).

The base lines are not identical in scope. HO-3 excludes fungi, wet rot, dry rot, and bacteria and directs readers to a limited fungi endorsement for any exception ([HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L628-L635)). HO-4 excludes mold, wet rot, dry rot, and bacteria resulting from continuous leakage or seepage ([HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L569-L575)). HO-5 excludes mold, fungus, wet rot, dry rot, bacteria, and other microbial matter regardless of whether caused by water damage, humidity, condensation, or another source ([HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L625-L630)). HO-6 excludes mold, fungus, wet rot, dry rot, and bacteria as named-peril causes but covers a named peril that follows the excluded condition ([HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L606-L614)). DP-3 excludes mold and similar conditions as causes while preserving resulting loss caused by a covered peril ([DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L1505-L1522)).

The operational result is conservative: document the original water event and its timing, stop and dry the affected area promptly, and separate covered physical repair from testing, remediation, monitoring, or pre-existing microbial conditions. The fungi endorsement's reasonable-and-necessary remediation and testing provisions apply only when the underlying fungi loss is covered ([HO-04-81](../../../forms/HO/MS/HO-04-81/2018-09.md#L55-L81)).

## Line-by-line handling summary

- **DP-3:** Apply the sudden-and-accidental definition, then the system/appliance discharge grant and water exclusions. Its general resulting-loss language preserves a separate covered peril, not excluded water itself ([DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L134-L140); [DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L1342-L1357); [DP-3](../../../forms/DP/MS/DP-3/2026-01.md#L1505-L1522)).
- **HO-3:** Treat accidental system discharge as covered resulting damage subject to source-system exclusions; apply the broad water exclusions and require an independently covered cause where the form preserves resulting loss ([HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L525-L535); [HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L203-L203); [HO-3](../../../forms/HO/MS/HO-3/2024-03.md#L485-L493)).
- **HO-4:** The named-peril grant covers accidental discharge/overflow, but sewer/sump, flood/surface, below-ground, and gradual-water exclusions remain operative; water removal is tied to a covered loss ([HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L565-L579); [HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L667-L679); [HO-4](../../../forms/HO/MS/HO-4/2021-10.md#L391-L393)).
- **HO-5:** The broadest base peril grant here still does not cover excluded water sources or gradual leakage; it expressly preserves ensuing loss and sudden-and-accidental discharge ([HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L164-L170); [HO-5](../../../forms/HO/MS/HO-5/2022-06.md#L584-L604)).
- **HO-6:** Apply the same sudden/gradual distinction, then the water-source exclusions and ensuing-loss provisions; the form separately covers reasonable extraction after a covered loss ([HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L582-L606); [HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L249-L251); [HO-6](../../../forms/HO/MS/HO-6/2023-02.md#L404-L408)).

### Related pages

- [Water loss handling](../../claims/guidelines/water-loss-handling.md)
- [Fungi and bacteria](fungi-and-bacteria.md)
- [Water backup](water-backup.md)
