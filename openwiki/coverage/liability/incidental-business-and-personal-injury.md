---
type: coverage
title: Liability, Incidental Business, and Personal Injury
description: Coverage E pays covered bodily-injury and property-damage liability, while Coverage F pays specified medical expenses without regard to fault. This page compares the HO and DP base forms and explains how the 2011-05 liability, business-pursuit, farmers, and personal-injury endorsements change the grant, exclusions, limits, defense, and insured duties.
tags: [Coverage E, Coverage F, personal liability, medical payments, business pursuits, personal injury]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-19eae0a75ead05045c824d4b
    resource: repo://forms/HO/MS/HO-04-96/2011-05.md
  - id: openwiki-source-48b56021dc3e482bccea702e
    resource: repo://forms/HO/MS/HO-24-71/2011-05.md
  - id: openwiki-source-914d8ff237a5543166c6b70c
    resource: repo://forms/HO/MS/HO-24-73/2011-05.md
  - id: openwiki-source-f4fc59de1cb7591d8be379e1
    resource: repo://forms/HO/MS/HO-24-82/2011-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-ea6397bf6ad5bac1c652ab3a
    resource: repo://forms/HO/MS/HO-4/2021-10.md
  - id: openwiki-source-25d651d4a45fc0fd8ab047e2
    resource: repo://forms/HO/MS/HO-5/2022-06.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Liability, Incidental Business, and Personal Injury

## Scope and reading rule

This is a coverage reference, not claim-handling direction. The policy, the applicable edition, the declarations, and attached endorsements control. Read an endorsement with the base form: an endorsement changes the base form only to the extent stated, and an applicable conflicting provision controls. For operational handling, see [Liability claim handling](../../claims/guidelines/liability-claim-handling.md) and [Liability specialty and recovery](../../claims/manual/liability-specialty-and-recovery.md). For a compact Coverage E/F reference, see [Liability E and F](../parts/liability-e-f.md).

The source set contains one current DP-3 and four current HO base forms, plus four 2011-05 HO endorsements:

- [DP-3, Edition 2026-01](../../../forms/DP/MS/DP-3/2026-01.md)
- [HO-3, Edition 2024-03](../../../forms/HO/MS/HO-3/2024-03.md)
- [HO-4, Edition 2021-10](../../../forms/HO/MS/HO-4/2021-10.md)
- [HO-5, Edition 2022-06](../../../forms/HO/MS/HO-5/2022-06.md)
- [HO-6, Edition 2023-02](../../../forms/HO/MS/HO-6/2023-02.md)
- [HO 04 96, Edition 2011-05](../../../forms/HO/MS/HO-04-96/2011-05.md)
- [HO 24 71, Edition 2011-05](../../../forms/HO/MS/HO-24-71/2011-05.md)
- [HO 24 73, Edition 2011-05](../../../forms/HO/MS/HO-24-73/2011-05.md)
- [HO 24 82, Edition 2011-05](../../../forms/HO/MS/HO-24-82/2011-05.md)

## The coverage decision in one view

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Parse error on line 8: ...se and no exclusion"] Trigger -> De Expecting 'DIAMOND_STOP', 'TAGEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'SQE' -->
```text
flowchart TD
    Loss["Claimed loss"] --> Type{"What is claimed"}
    Type -->|"Bodily injury or property damage"| E["Coverage E liability"]
    Type -->|"Necessary medical expenses after accident"| F["Coverage F medical payments"]
    Type -->|"Personal injury offense"| PI["HO 24 82 only when attached"]
    E --> Trigger{"Covered occurrence and no exclusion"}
    F --> Accident{"Covered accident and eligible person"}
    PI --> Offense{"Covered offense and no exclusion"]
    Trigger --> Defense["Apply defense and damages terms"]
    Accident --> Medical["Apply no-fault medical terms"]
    Offense --> Defense
    Defense --> End["Apply limit and conditions"]
    Medical --> End
```

*The diagram separates the base Coverage E/F pathways from the endorsement-created personal-injury pathway; it does not decide coverage by itself.*

## Coverage E — Personal Liability

### Core grant

Coverage E is third-party liability coverage. The common operative structure is payment of damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence. In the 2024-03 HO-3 wording, the damages must arise from conduct by an insured or conduct for which the insured is legally responsible; the occurrence must be at an insured location or arise from personal activities, and the damage must occur during the policy period. The form states the grant directly: “We will pay, on behalf of an ‘insured’, those ‘damages’ for which an insured is legally liable because of ‘bodily injury’ or ‘property damage’ caused by an ‘occurrence’.” ([HO-3 E.1 and E.5](../../../forms/HO/MS/HO-3/2024-03.md#L933-L941))

The grant is not first-party reimbursement for the insured’s own injury or property. It responds to the insured’s legal liability to another person, subject to the occurrence, territory, policy-period, limit, and exclusion wording. The base forms apply the insurance separately to each insured, but that separation does not increase the occurrence limit. ([HO-3 E.5-E.6](../../../forms/HO/MS/HO-3/2024-03.md#L937-L943); [HO-4 E.30-E.33](../../../forms/HO/MS/HO-4/2021-10.md#L1033-L1041))

### Defense and supplementary payments

The base forms generally promise a defense at the insurer’s expense against a claim or suit seeking covered damages, permit investigation and settlement, and end the duty to defend when the applicable limit has been exhausted. The exact trigger and supplementary payments vary by form:

- **HO-3 2024-03** covers a claim or suit, pays reasonable expenses incurred at the insurer’s request, and pays bond premiums when available through an acceptable bond provider. ([HO-3 E.2-E.4](../../../forms/HO/MS/HO-3/2024-03.md#L935-L941))
- **HO-4 2021-10** specifies counsel of the insurer’s choice, pays defense expenses and taxed costs in addition to damages, pays bond premiums without an obligation to furnish a bond, and pays post-judgment interest within the stated conditions. ([HO-4 E.2-E.7](../../../forms/HO/MS/HO-4/2021-10.md#L1007-L1021))
- **HO-5 2022-06** similarly provides counsel of choice, expenses and taxed costs, bond premiums, and interest before payment of the part of the judgment within the limit. ([HO-5 E.2-E.7](../../../forms/HO/MS/HO-5/2022-06.md#L1129-L1145))
- **HO-6 2023-02** provides a defense against a suit, pays requested assistance expenses, and pays interest as required by law; its grant states that the duty ends when judgments or settlements exhaust the limit. ([HO-6 E.2-E.7](../../../forms/HO/MS/HO-6/2023-02.md#L1016-L1030))

These are contract provisions. Whether a particular pleading triggers a defense still depends on the allegations, the entire policy, and applicable law; do not convert the coverage summary into an internal assignment or escalation rule.

### Common exclusion families

Across the current HO forms, outcome usually turns on the relationship between the occurrence and an exclusion. The recurring families are:

- expected or intended injury or damage, with a reasonable-force-to-protect-persons-or-property exception in the principal Coverage E wording;
- business and professional services;
- motor vehicles, aircraft, watercraft, and related loading, unloading, entrustment, or business-use provisions;
- contractual liability, workers compensation and similar statutory obligations;
- property owned, rented, occupied, used, borrowed, or in the insured’s care, custody, or control;
- intentional loss, controlled substances, communicable disease, abuse, molestation, corporal punishment, and war or nuclear hazards; and
- premises that are not insured locations and punitive, exemplary, fine, penalty, or otherwise uninsurable damages.

The operative business wording is especially important. HO-3 says, “We do not cover bodily injury or property damage arising out of a ‘business’ conducted by an insured. This exclusion does not apply to activities ordinarily incident to nonbusiness pursuits.” ([HO-3 E.7-E.20](../../../forms/HO/MS/HO-3/2024-03.md#L941-L961)) HO-4 instead says the exclusion applies to a business “conducted from any location” and whether or not the business is owned or operated by an insured. ([HO-4 E.8-E.10](../../../forms/HO/MS/HO-4/2021-10.md#L1019-L1025)) HO-5 uses similarly broad “from any location” wording, while HO-6 contains a business-pursuit exclusion with the express exception for activities ordinarily incident to nonbusiness pursuits. ([HO-5 E.8-E.11](../../../forms/HO/MS/HO-5/2022-06.md#L1141-L1151); [HO-6 E.8-E.11](../../../forms/HO/MS/HO-6/2023-02.md#L1022-L1028))

“Incidental to nonbusiness pursuits” is therefore an exception to an exclusion, not a blanket grant for a commercial activity. A business-pursuit endorsement is materially different: it affirmatively grants stated business-pursuit coverage, then applies its own limits and exclusions.

## Coverage F — Medical Payments to Others

Coverage F is a limited, no-fault medical-payments grant. It pays necessary medical expenses because of bodily injury caused by an accident; payment is not dependent on the insured’s legal liability. The eligible person and location/activity connection are form-specific, but the recurring pathways are injury on an insured location, injury away from it because of a condition or insured activity, and certain residence-employee or animal situations. ([HO-3 F.1-F.8](../../../forms/HO/MS/HO-3/2024-03.md#L983-L999); [HO-4 F.1-F.7](../../../forms/HO/MS/HO-4/2021-10.md#L1075-L1089))

The common boundaries are equally important:

- expenses must be reasonable and necessary and generally must be incurred within three years after the accident;
- payment is not an admission of liability;
- the injured person may have to submit to a physical examination and authorize relevant medical records;
- the coverage does not apply to the insured or regular household residents, subject to a residence-employee exception in some forms;
- workers compensation or similar benefits, business, professional services, vehicles, watercraft, aircraft, abuse, controlled substances, war, and nuclear hazards remain material exclusions.

HO-3 2024-03 includes accidents on an insured location with permission and away-from-location injuries arising from an insured-location condition, insured activities, a residence employee, or an animal not used in business. ([HO-3 F.3-F.8](../../../forms/HO/MS/HO-3/2024-03.md#L989-L999)) HO-4 2021-10 expressly caps medical expenses for bodily injury to any one person at the applicable limit, regardless of the number of insureds, claimants, claims, or persons injured. ([HO-4 F.1-F.7](../../../forms/HO/MS/HO-4/2021-10.md#L1075-L1091)) HO-5 2022-06 has the three-year period, no-fault payment, and away-from-location condition/activity/residence-employee pathways, while its exclusions expressly reach business conducted from an insured location or by an insured. ([HO-5 F.1-F.20](../../../forms/HO/MS/HO-5/2022-06.md#L1197-L1231)) HO-6 2023-02 covers permitted persons on an insured location and several away-from-location situations, but its away-from-location condition pathway is tied to negligence of an insured. ([HO-6 F.1-F.7](../../../forms/HO/MS/HO-6/2023-02.md#L1064-L1076))

Coverage F is not a substitute for Coverage E. F can pay covered medical expenses without resolving legal fault; E addresses covered legal liability and defense. A payment under F does not itself establish liability. ([HO-3 F.9-F.10](../../../forms/HO/MS/HO-3/2024-03.md#L997-L1001))

## Base-form comparison

| Form and edition | Coverage E grant and defense | Coverage F and material boundary |
|---|---|---|
| **HO-3 2024-03** | BI/PD damages from an occurrence at an insured location or from personal activities; defense for a covered claim or suit; requested-assistance expenses and bond premiums. | No-fault necessary medical expenses for qualifying persons on or away from an insured location, including condition, activities, residence employee, and qualifying animal pathways; business exclusion preserves activities ordinarily incidental to nonbusiness pursuits. |
| **HO-4 2021-10** | BI/PD occurrence grant; counsel of insurer’s choice; defense expenses and taxed costs in addition to damages, bond premiums, and post-judgment interest; detailed motor-vehicle and watercraft exceptions. | No-fault medical expenses, three-year period, and a per-person applicable-limit rule; qualifying injury may arise from an insured-location condition, residence premises, insured activity, residence employee, or animal. |
| **HO-5 2022-06** | BI/PD occurrence grant with counsel of choice; expenses, taxed costs, bond premiums, and judgment interest; business exclusion applies to a business conducted from any location whether or not owned or operated by an insured. | No-fault medical expenses for eligible third parties; three-year period; excludes insureds and regular household residents and business, professional-service, vehicle, watercraft, aircraft, abuse, war, and nuclear hazards. |
| **HO-6 2023-02** | BI/PD grant, occurrence within the coverage territory and policy period; no contract liability except liability existing without the contract; business and separate business-pursuit exclusions include the nonbusiness-activity exception. | No-fault medical expenses; covers permitted persons on an insured location and specified away-from-location conditions, activities, residence employees, and animals; its condition pathway requires negligence of an insured. |
| **DP-3 2026-01** | The supplied DP-3 is a property form with Coverage A-D and Section I conditions; it does not present HO Section II Coverage E or Coverage F grants. Do not import HO liability coverage into DP-3 without a separately attached provision. | No Coverage F grant appears in the supplied DP-3 liability material. The DP-3’s Coverage D/E references concern property-related additional living or rental-value provisions, not HO Coverage E/F liability. |

Evidence for the DP-3 distinction is its property Coverage D and additional-living-expense provisions and its Section I conditions, rather than a Coverage E or Coverage F section. ([DP-3 Coverage D](../../../forms/DP/MS/DP-3/2026-01.md#L701-L740); [DP-3 Section I conditions](../../../forms/DP/MS/DP-3/2026-01.md#L1701-L1759))

## Endorsement changes — all supplied 2011-05 editions

### HO 04 96 — No Section II — Liability Coverages

HO 04 96 is not an incidental-business endorsement. It is titled **No Section II — Liability Coverages** and supplies a replacement liability wording in its “Coverage Provided” section. Its operative grant pays personal-liability damages for BI/PD caused by an occurrence within the coverage territory after the insured’s legal liability is established, and it separately provides no-fault medical payments coverage. It expressly lists personal activities, household activities, domestic employees, volunteers, animals, and premises occupied as a residence as potential liability contexts, subject to its exclusions. ([HO 04 96 title and attachment](../../../forms/HO/MS/HO-04-96/2011-05.md#L1-L12); [HO 04 96 coverage and exclusions](../../../forms/HO/MS/HO-04-96/2011-05.md#L55-L107))

The material change is therefore structural: the endorsement’s wording replaces the ordinary Section II liability presentation rather than adding a narrow business or personal-injury carve-back. It still excludes business, professional services, employee injury (with a domestic-employee exception in the stated circumstances), owned or controlled property, vehicles, watercraft, aircraft, communicable disease, controlled substances, pollution, crime, abuse, and contract-assumed liability. Its business exclusion says coverage does not apply to BI/PD “arising out of or in connection with a ‘business’ conducted by an insured.” ([HO 04 96 exclusions and coverage conditions](../../../forms/HO/MS/HO-04-96/2011-05.md#L91-L160))

### HO 24 71 — Business Pursuits

HO 24 71 affirmatively grants personal-liability and medical-payments coverage for a business pursuit of an insured. It reaches BI/PD arising from the pursuit, the pursuit premises, the insured’s acts or omissions within the pursuit, and acts of persons for whom the insured is legally responsible. It also covers qualifying continuous or repeated exposure when the exposure begins during the policy period. ([HO 24 71 grant](../../../forms/HO/MS/HO-24-71/2011-05.md#L55-L93))

Its most material change is the limit: **$100,000** is the most payable for damages arising from business-pursuits liability; the limit is part of, and does not increase, the applicable liability limit. The endorsement applies the limit to the total damages and regardless of the number of insureds, claimants, claims, or suits. ([HO 24 71 limit](../../../forms/HO/MS/HO-24-71/2011-05.md#L160-L171))

The endorsement is not unrestricted business insurance. It retains exclusions for professional services, criminal conduct, vehicles, aircraft, watercraft, animals used in business pursuits, property in the insured’s control, faulty work, pollution, employee injury and workers compensation, and other listed matters. Its “What Remains Excluded” section again excludes BI/PD arising out of a business pursuit, so the grant must be read as limited to the stated endorsement coverage and not as a repeal of every business-related exclusion. ([HO 24 71 remaining exclusions](../../../forms/HO/MS/HO-24-71/2011-05.md#L306-L337); [HO 24 71 further exclusions](../../../forms/HO/MS/HO-24-71/2011-05.md#L383-L415))

The insured also has pursuit-specific duties: preserve relevant business records, provide the nature and scope of the pursuit, report material changes, and identify a pursuit conducted outside an insured location. ([HO 24 71 pursuit duties](../../../forms/HO/MS/HO-24-71/2011-05.md#L205-L215))

### HO 24 73 — Farmers Personal Liability

HO 24 73 expands the personal-liability model to covered farming. It defines an insured to include specified household persons and a person or organization acting within the scope of duties performed for the insured in connection with covered farming; it defines farm premises and farming; and it makes BI/PD liability arise from personal activities, farming, or ownership, maintenance, or use of farm premises. Its medical-payments grant likewise reaches covered personal activities, farming, farm premises, and qualifying animals. ([HO 24 73 definitions and grant](../../../forms/HO/MS/HO-24-73/2011-05.md#L45-L83))

The endorsement also changes the damages architecture by expressly addressing personal injury in its claim and suit definitions and in its limit-of-liability provisions, while its primary personal-liability grant remains stated in terms of BI/PD. It supplies a defense for covered suits, applies the occurrence limit collectively, and applies coverage separately to each insured without increasing that limit. ([HO 24 73 limits and supplementary payments](../../../forms/HO/MS/HO-24-73/2011-05.md#L90-L164))

Farming does not erase the normal liability boundaries. The endorsement excludes business as defined for compensation or financial gain, professional services, employee and statutory-benefit obligations, owned or controlled property, faulty work, motor vehicles, aircraft, watercraft, communicable disease, abuse, pollution, war, electronic-data loss, punitive or uninsurable damages, and association assessments. ([HO 24 73 exclusions](../../../forms/HO/MS/HO-24-73/2011-05.md#L85-L130))

### HO 24 82 — Personal Injury Coverage

HO 24 82 adds a separate personal-injury grant; it does not turn ordinary Coverage E into an all-purpose personal-injury policy. “Personal injury” is defined as injury arising from false arrest, detention, or imprisonment; malicious prosecution; wrongful eviction, wrongful entry, or invasion of private occupancy; and oral or written publication that slanders, libels, defames, or violates a person’s privacy. The offense must occur during the policy period and arise from an insured location or personal activities. ([HO 24 82 coverage definition and grant](../../../forms/HO/MS/HO-24-82/2011-05.md#L1-L18); [HO 24 82 W.1-W.8](../../../forms/HO/MS/HO-24-82/2011-05.md#L55-L73))

The endorsement provides a defense even when allegations are “groundless, false, or fraudulent,” but only for a claim or suit seeking covered personal-injury damages. Its limit applies to covered personal injury and is not increased by the number of claimants, persons injured, legal actions, or related claims. ([HO 24 82 defense and limit](../../../forms/HO/MS/HO-24-82/2011-05.md#L63-L73); [HO 24 82 limit terms](../../../forms/HO/MS/HO-24-82/2011-05.md#L250-L272))

The principal exclusions track the added exposure: knowing violation of another’s rights, knowing falsity, first publication before the policy period, criminal acts, professional services, business pursuits and business activity, vehicles and conveyances, communicable disease, abuse, pollutants, nonresidential or rented premises, employment-related practices, business advertising or publishing, privacy and electronic-data activity, and many specialized business or public-authority activities. The endorsement expressly preserves the exception for activities ordinarily incidental to nonbusiness pursuits in its business-pursuit exclusion. ([HO 24 82 exclusions](../../../forms/HO/MS/HO-24-82/2011-05.md#L72-L151))

## Contract boundaries versus internal handling

The forms impose contract duties such as prompt notice, forwarding demands and legal papers, cooperation, preserving evidence, examination under oath in some forms, medical-record authorization for Coverage F, and no voluntary payment, assumption of obligation, or expense without consent except for stated emergency measures. Those duties are coverage terms, not a substitute for the organization’s claim workflow. The base forms illustrate the distinction: HO-3 states prompt occurrence notice, forwarding of legal papers, cooperation, and a consent condition in E.21-E.24; HO-4 states similar duties plus examination under oath and no-action language; and HO-5/HO-6 provide their own form-specific versions. ([HO-3 E.21-E.24](../../../forms/HO/MS/HO-3/2024-03.md#L959-L967); [HO-4 E.27-E.33](../../../forms/HO/MS/HO-4/2021-10.md#L1027-L1041); [HO-5 E.27-E.33](../../../forms/HO/MS/HO-5/2022-06.md#L1177-L1195); [HO-6 E.4-E.7](../../../forms/HO/MS/HO-6/2023-02.md#L1020-L1028))

Accordingly, coverage analysis should identify the exact form and edition, determine whether the claimed harm is BI, PD, medical expense, or an endorsed personal injury, test the occurrence or accident and policy-period requirements, apply the applicable endorsement before relying on the base-form business exclusion, and then test every remaining exclusion and condition. That sequence is a contract-reading framework; the linked claims pages govern internal handling steps.
