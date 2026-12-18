---
type: coverage
title: Wind, Hail, Hurricane, and Named-Storm Deductibles
description: Compare percentage-deductible contract terms for wind and hail losses with hurricane and named-storm triggers, calculation bases, settlement interaction, edition changes, and state disclosure or minimum rules. Use the operative form and state rule for the policy period; a bulletin or notice constrains administration but does not replace the contract.
tags: [wind, hail, hurricane, named storm, deductibles, percentage deductible, state rules]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-18e62e3e0cc23c448e9a7a88
    resource: repo://bulletins/CO/doi-2013-01-hail-deductibles.md
  - id: openwiki-source-ea49da73d188dae27727c39a
    resource: repo://bulletins/CO/doi-2019-05-hail-deductibles.md
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-c682388a7af0924de5ae99dd
    resource: repo://bulletins/LA/ldi-2012-05-hurricane-deductible.md
  - id: openwiki-source-53b0fcac982bbc589328cd99
    resource: repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md
  - id: openwiki-source-d496c21c7ae0e4e3a043c47f
    resource: repo://bulletins/TX/b-2016-04-windstorm-deductibles.md
  - id: openwiki-source-38049e374f54d1eb9a15f4ef
    resource: repo://bulletins/TX/b-2021-08-windstorm-deductibles.md
  - id: openwiki-source-822f35c9e6943f4967e8b585
    resource: repo://forms/HO/CO/HO-01-05/2022-10.md
  - id: openwiki-source-884e0e1bd1dfb4241d618135
    resource: repo://forms/HO/MS/HO-23-77/2014-02.md
  - id: openwiki-source-a831e6cf8f75394917fb0dc8
    resource: repo://forms/HO/MS/HO-23-77/2022-07.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---

# Wind, Hail, Hurricane, and Named-Storm Deductibles

A percentage deductible is not a coverage exclusion. It is the policyholder's retained portion of an otherwise covered loss, calculated from the basis stated by the policy or endorsement and applied before payment. The operative contract controls the claim; a state bulletin or amendatory notice may constrain the form, disclosure, timing, or administration but does not itself create coverage.

For settlement context, see [Roof settlement](../settlement/roof-settlement.md). The state overlays provide related implementation context for [Colorado](../../state-overlays/colorado.md), [Florida](../../state-overlays/florida.md), [Louisiana](../../state-overlays/louisiana.md), and [Texas](../../state-overlays/texas.md).

## How to read the deductible

Determine the result in this order:

1. **Identify the operative document and edition.** A form, endorsement, declarations page, and any amendatory endorsement must be read together. The 2014 Mississippi HO 23 77 and Texas’s 2016 bulletin are expressly superseded for later policy periods, while the replacement editions preserve earlier terms for policies written under them.
2. **Establish covered causation and the trigger.** Wind, hail, hurricane, and named-storm labels do not automatically establish a deductible. The claim must fall within the peril wording and any event, designation, territory, or named-storm-period condition.
3. **Calculate the percentage from the contract basis.** Do not substitute the repair estimate, the amount of damage, or a different coverage limit unless the operative wording says to do so.
4. **Apply the deductible to the covered loss before payment.** Then apply the remaining valuation, limit, coinsurance, special-limit, and loss-settlement provisions. A deductible does not restore excluded damage or increase a policy limit.
5. **Check whether another deductible can also apply.** The contract and applicable rule should say whether the storm deductible replaces, is separate from, or is coordinated with another deductible; avoid assuming that two deductions are permitted for the same damage.

```mermaid
flowchart TD
    A["Identify operative form and state rule"] --> B["Is the reported cause and event within the contract trigger"]
    B -->|"No"| C["Use the applicable non-storm terms"]
    B -->|"Yes"| D["Determine covered loss and calculation basis"]
    D --> E["Apply percentage deductible before payment"]
    E --> F["Apply valuation limits and loss settlement terms"]
    F --> G["Document trigger, basis, notice, and edition"]
```

This decision path separates contract applicability from calculation and settlement. It does not make a storm name, weather notice, or nearby hail sufficient by itself; the cited policy and state rule must support the result.

### Contract comparison

| Contract source | Trigger and scope | Percentage basis / interaction |
| --- | --- | --- |
| [Colorado HO 01 05 (2022-10), T.1-T.8, T.72](../../../forms/HO/CO/HO-01-05/2022-10.md) | A “windstorm or hail loss” is direct physical loss caused by windstorm or hail. The deductible applies when windstorm or hail causes covered direct physical loss, including when another cause contributes; public weather notices do not control the determination. | The form states a **1% minimum** and **5% maximum** and determines the deductible from the terms governing the covered loss. It applies only to the covered portion, before payment, without restoring excluded coverage. |
| [Mississippi HO 23 77 (2014-02), W.1-W.6, W.9-W.11, W.17-W.23, W.42-W.43](../../../forms/HO/MS/HO-23-77/2014-02.md) | Applies to covered loss caused by windstorm or hail, whether either peril is direct, combines with another covered cause, or causes an opening, debris impact, or covered water entry. It applies separately to each covered loss and to loss occurring during the event even if discovered later. | The endorsement uses the property value or limit of liability applicable to the damaged property as the deductible base. The deductible is applied after valuation and before payment; the policy deductible does not apply to windstorm-or-hail loss when the percentage deductible applies. |
| [Mississippi HO 23 77 (2022-07), W.2-W.10, W.16-W.24, W.33-W.39, W.49-W.53](../../../forms/HO/MS/HO-23-77/2022-07.md) | Retains peril-based treatment but expands the enumerated wind and hail applications, including windborne debris, wind-driven rain, hail impact, pressure, and collapse. It applies to each windstorm-or-hail loss and is determined separately by covered property/limit. | The endorsement applies the percentage to the applicable limit of liability, subtracts it before payment, does not increase limits, and does not duplicate the same percentage deduction. Its 2022 wording is the operative replacement for the 2014 edition for policies effective on or after 2022-07-01. |
| [Texas HO 01 45 (2022-01), T.1-T.5, T.8-T.23, T.41-T.50](../../../forms/HO/TX/HO-01-45/2022-01.md) | Applies to a covered “Windstorm or Hail Loss,” defined as direct physical loss caused by windstorm or hail. It covers mixed causes and specified wind-driven material, falling objects, wind-driven rain through a storm-created opening, hail impact, and wind pressure; it does not depend on a public weather notice or a storm name. | The declarations percentage is at least **1%** and no more than **10%**, calculated from the applicable limit of liability for damaged property. It applies to the total covered windstorm-or-hail loss before payment and before any applicable loss-settlement provision or special limit. |

The forms illustrate why “percentage deductible” is not one universal method. Mississippi’s endorsement names a deductible base that depends on the covered property; Colorado’s form delegates the applicable basis to the terms governing the covered loss; Texas 2022 expressly uses the applicable limit of liability. The declarations and endorsements must therefore be checked rather than inferred from the percentage alone.

## Settlement interaction and claim handling

The percentage is applied to covered damage, not to excluded work. Colorado states that the deductible applies only to the covered portion and that the insurer will not cover the portion that does not exceed the deductible. Mississippi’s 2014 endorsement first determines the amount of covered loss under the applicable valuation provisions and then applies the percentage deductible. Texas’s 2022 endorsement applies it to the total covered windstorm-or-hail loss, then determines the amount payable, and expressly places the deduction before any loss-settlement provision or special limit. See the [Colorado form](../../../forms/HO/CO/HO-01-05/2022-10.md), [Mississippi 2014 endorsement](../../../forms/HO/MS/HO-23-77/2014-02.md), and [Texas form](../../../forms/HO/TX/HO-01-45/2022-01.md).

Practical consequences:

- A deductible can reduce or eliminate payment while coverage remains available; it does not convert covered damage into excluded damage.
- The insurer should determine causation and the covered amount before applying the deductible. Mixed-cause damage must be allocated only as the operative policy and facts permit.
- Repair, replacement, or the timing of discovery does not by itself change whether the deductible applies. The Texas form says the method of loss settlement does not control the deductible; Colorado says later discovery does not control applicability.
- Do not fold coinsurance, insured-to-value conditions, additional living expense, or special limits into the deductible unless the policy expressly does so. The state bulletins repeatedly require these concepts to remain distinct.

## State constraints and disclosure rules

The following are regulatory constraints or disclosure standards, not substitutes for the operative contract. The cited bulletin is the acting document for the stated edition and policy activity.

| State and acting document | Thresholds, trigger, and calculation | Notice / disclosure requirement |
| --- | --- | --- |
| **Colorado — DOI-2013-01 (policies written under that edition)** | A windstorm or hail deductible could not exceed **3% of the applicable property coverage limit** (**B.2.2-B.2.9**). The policy had to identify the affected coverage and event/conditions that trigger it. | Material terms had to be disclosed before binding; the basis (per loss, occurrence, or other stated basis), selected deductible, applicable limit, and relationship to another deductible had to be clear (**B.1.4-B.1.7, B.2.15-B.2.16**). [Bulletin DOI-2013-01](../../../bulletins/CO/doi-2013-01-hail-deductibles.md) |
| **Colorado — DOI-2019-05 (effective 2019-05-20)** | A windstorm-and-hail deductible may not exceed **5% of the applicable covered loss** (**B.2.3-B.2.9**). The policy must disclose the value used for a percentage calculation, state whether it applies separately to each covered loss, and require a covered cause; nearby hail alone is insufficient. | The deductible must be plainly stated in declarations/endorsements and disclosed before binding (**B.1.5-B.1.9, B.2.2-B.2.7**). The 2019 bulletin is prospective and does not retroactively change already-issued policy terms (**B.1.3-B.1.4**). It supersedes DOI-2013-01 for policies effective on or after 2019-05-20. [Bulletin DOI-2019-05](../../../bulletins/CO/doi-2019-05-hail-deductibles.md) |
| **Florida — OIR-2022-01 (effective 2022-01-20)** | The bulletin requires the disclosed named-storm deductible percentage to be at least **2%** and the hurricane deductible to be no more than **10%** (**B.2.4-B.2.8**). It requires the event/condition and percentage basis to be identified, but expressly does **not** itself prescribe a Section I minimum, an 80% condition, or an additional-living-expense limit (**B.1.12-B.1.13**). | The disclosure must be clear and conspicuous before binding or renewal, appear on the declarations page or with it, identify whether it replaces or combines with another deductible, and be acknowledged when the application requires selection/acceptance (**B.2.2-B.2.14**). A hurricane-deductible increase requires at least **45 days’ notice** (**B.3.10-B.3.12**). [Bulletin OIR-2022-01](../../../bulletins/FL/oir-2022-01-hurricane-deductible.md) |
| **Louisiana — LDI-2012-05 (policies written under that edition)** | A windstorm-and-hail deductible could not exceed **5% of insured value** (**B.2.4-B.2.12**). The notice had to identify the covered property, whether windstorm, hail, or both were included, the trigger/designation, geographic area, and calculation basis (**B.2.4-B.2.10, B.2.17-B.2.19**). | The applicant had to receive notice before becoming obligated; a renewal notice was required before renewal (**B.2.2-B.2.4**). A windstorm-deductible increase required written notice at least **30 days** before effectiveness (**B.3.9-B.3.14**). The hurricane deductible notice had to be filed and approved before use (**B.5.1-B.5.6**). [Bulletin LDI-2012-05](../../../bulletins/LA/ldi-2012-05-hurricane-deductible.md) |
| **Louisiana — LDI-2020-07 (effective 2020-07-15)** | A hurricane deductible may not exceed **5% of applicable covered loss** (**B.2.13-B.2.16**). The policy/disclosure must state the applicable insured value or other basis and the event or designation that triggers it (**B.1.5-B.1.6, B.2.8-B.2.14**). A named-storm period continues for **72 hours after the named-storm designation ends** (**B.3.20-B.3.22**). | Disclosure is required before binding and at renewal when the deductible is included, changed, or continued (**B.2.3-B.2.6**). An increase in a windstorm deductible requires advance written notice at least **30 days** before it takes effect, stating the prior and new deductible and effective date (**B.3.5-B.3.7**). LDI-2020-07 supersedes LDI-2012-05 for policies issued, delivered, renewed, or amended on or after its effective date. [Bulletin LDI-2020-07](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md) |
| **Texas — B-2016-04 (policies written under that edition)** | A separate windstorm/hail deductible had to be at least **1% of insured value**; a hurricane deductible could not exceed **3% of insured value** (**B.2.3-B.2.6**). The claim had to have a causal connection to covered windstorm or hail, and the occurrence/property basis had to be stated (**B.2.3, B.2.6-B.2.10, B.2.19-B.2.20**). | Terms had to be disclosed before binding and at issuance/renewal (**B.2.8, B.2.13-B.2.14; B.3.1-B.3.10**). A windstorm-deductible increase required at least **30 days’ notice** (**B.3.1-B.3.4**). [Bulletin B-2016-04](../../../bulletins/TX/b-2016-04-windstorm-deductibles.md) |
| **Texas — B-2021-08 (effective 2021-08-19)** | A named-storm windstorm-and-hail deductible may not be less than **1%**; a hurricane deductible may not exceed **5%**; for property in a **seacoast territory**, a windstorm deductible may not exceed **10%** (**B.2.3-B.2.8**). If the policy uses a named-storm period, it continues for **72 hours after designation ends** (**B.3.20-B.3.23**). | Separate windstorm and hail deductibles must each be identified, with triggers, basis, and whether each replaces another deductible (**B.3.1-B.3.18, B.3.20-B.3.25**). A windstorm-deductible increase requires written notice at least **30 days** before effectiveness (**B.3.12-B.3.14**). B-2021-08 supersedes B-2016-04 for policies effective on or after 2021-08-19. [Bulletin B-2021-08](../../../bulletins/TX/b-2021-08-windstorm-deductibles.md) |

### Named storm is not synonymous with wind or hail

The Texas 2022 form is expressly peril-based: a public weather notice and the assignment of a storm name do not control its coverage determination. By contrast, Louisiana’s 2020 bulletin addresses policies that use a named-storm period and requires the start/end source and the 72-hour continuation to be disclosed and administered consistently. A named-storm deductible therefore requires both the policy’s named-storm definition/period and the state rule applicable to that edition; do not infer a named-storm trigger from a generic wind or hail deductible.

## Edition and document control

- **Colorado:** DOI-2019-05 is the acting bulletin for policies effective on or after 2019-05-20; DOI-2013-01 remains relevant to policies written under its earlier edition. The 2022 Colorado HO 01 05 form expressly incorporates DOI-2019-05 in its deductible administration clause.
- **Louisiana:** LDI-2020-07 replaces LDI-2012-05 for later policy activity and adds named-storm-period rules, while the earlier bulletin remains relevant to policies written under it.
- **Texas:** B-2021-08 replaces B-2016-04 for later policy activity and changes the regulatory thresholds and notice framework. The 2022 Texas HO 01 45 form is the contract document for its policy period; its 1%–10% declarations range is not a blanket statement that every Texas risk may use every percentage, because B-2021-08 adds the separate hurricane and seacoast constraints.
- **Mississippi form edition:** HO 23 77 (2022-07) replaces the 2014-02 endorsement for policies effective on or after 2022-07-01. The 2014 wording remains relevant to policies written under that edition; the later endorsement should be used for later policies.

Always record the policy effective date, the declarations percentage and basis, the attached endorsement, the event/peril facts, and the state notice or bulletin edition used in the claim determination. A bulletin’s notice or implementation requirement cannot be used to silently broaden or change the contract.
