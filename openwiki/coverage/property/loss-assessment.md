---
type: coverage
title: Loss Assessment
description: HO-6 loss assessment coverage responds only when an association charge traces to a policy-covered property loss or covered liability, and its limits, deductibles, and exclusions vary by form and edition. This page compares HO-6 and HO 04 35, then connects an assessment to the association’s governing documents and master-policy claim.
tags: [HO-6, loss assessment, condominium, association, master policy, property coverage]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-e5342e2c1fb1ab6c2adceea1
    resource: repo://forms/HO/MS/HO-04-35/2014-04.md
  - id: openwiki-source-ca7a750da91cc1e96f01bfb9
    resource: repo://forms/HO/MS/HO-04-35/2023-02.md
  - id: openwiki-source-f3cb52e7b5948c2336ee1642
    resource: repo://forms/HO/MS/HO-6/2014-04.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-2cf1b29512817bd0bdda6254
    resource: repo://training/condo-master-policy-gap.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---
# Loss Assessment

Loss assessment coverage is the unit-owner policy’s possible response when a condominium or other property association charges the owner or tenant for a share of a covered loss. The charge itself is not enough: the reviewer must identify the association’s authority, the property or liability involved, the cause of loss, the allocation to the insured, and the applicable form and edition.

> **Scope.** This page compares the [HO-6 2014-04 form](../../../forms/HO/MS/HO-6/2014-04.md), [HO-6 2023-02 form](../../../forms/HO/MS/HO-6/2023-02.md), [HO 04 35 2014-04 endorsement](../../../forms/HO/MS/HO-04-35/2014-04.md), and [HO 04 35 2023-02 endorsement](../../../forms/HO/MS/HO-04-35/2023-02.md). The policy in force and any attached endorsement control; the training material is context, not a substitute for the policy wording.

## Coverage decision in one view

```mermaid
flowchart TD
    A["Association sends an assessment"] --> B["Identify authority and allocation"]
    B --> C{"Legally chargeable to insured"}
    C -->|"No"| X["Not covered"]
    C -->|"Yes"| D["Identify property or liability basis"]
    D --> E{"Covered cause or covered liability"}
    E -->|"No"| X
    E -->|"Yes"| F["Separate covered and excluded amounts"]
    F --> G["Apply applicable deductible"]
    G --> H["Apply edition specific limit"]
    H --> I["Coordinate master policy and other recovery"]
```

*This decision path summarizes the policy tests and the claims-review sequence; it is not a coverage grant by itself.*

The practical order is important. The [claims manual’s condominium chapter](../../../manuals/claims/manual.md#L4719-L4903) says to classify the damaged interest as an individual unit, common element, or association property; verify the cause rather than relying only on an association or contractor description; and keep unit-owner, association, and vendor interests separate. For an assessment specifically, it directs the reviewer to confirm the demand’s basis, purpose, damaged property interest, and applicable assessment limit before discussing payment ([manual](../../../manuals/claims/manual.md#L4861-L4910)).

## What can trigger coverage?

### Direct physical loss to collective or association property

The common property trigger is an assessment legally charged to the insured because collective property suffered direct physical loss from a covered cause. The 2023 HO 04 35 endorsement defines the relevant property as “Collective Property,” defines direct physical loss as accidental physical loss or physical damage to tangible property, and asks whether the cause would be covered if the collective property were owned by the insured ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L70-L98)). It pays only the portion properly allocated to the insured and excludes an assessment that is not legally enforceable or concerns property owned solely by the insured ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L111-L118)).

The HO-6 forms express the same basic property concept as an additional coverage, but with edition-specific limits. The 2014-04 form covers a loss assessment for covered loss to property collectively owned by association members and requires the assessment to be made against members on the same basis; its additional coverage limit is $1,000 ([HO-6 2014-04](../../../forms/HO/MS/HO-6/2014-04.md#L595-L603)). The 2023-02 form covers an assessment for covered loss to property owned collectively by unit owners when the assessment is legally made against the insured, and its loss-assessment additional coverage limit is $2,000 ([HO-6 2023-02](../../../forms/HO/MS/HO-6/2023-02.md#L448-L456)).

### An association or master-policy deductible

A master-policy deductible is a distinct assessment question. Under 2023 HO 04 35, the endorsement covers the insured’s share of a deductible applicable to a master policy insuring collective property, but only when the underlying direct physical loss was caused by a covered cause and the association charged the deductible to the insured ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L99-L110)). The 2023 HO-6 form likewise covers an association-imposed deductible when it arises from covered damage and the governing documents allocate it to the insured; it does not cover a deductible imposed because of the insured’s conduct ([HO-6 2023-02](../../../forms/HO/MS/HO-6/2023-02.md#L452-L456)).

The 2014 editions require special care. The 2014 HO-6 property assessment provisions cover the assessment for covered collective property loss but do not state a separate deductible-assessment grant in that section ([HO-6 2014-04](../../../forms/HO/MS/HO-6/2014-04.md#L595-L603)). Its liability-assessment provisions expressly exclude an assessment attributable to an association deductible or similar retained amount ([HO-6 2014-04](../../../forms/HO/MS/HO-6/2014-04.md#L1463-L1474)). By contrast, the 2014 HO 04 35 endorsement says it pays the insured’s share of an association deductible when the deductible results from a covered loss and the association’s property insurance applies ([HO 04 35 2014-04](../../../forms/HO/MS/HO-04-35/2014-04.md#L37-L60)). Do not carry the 2023 deductible treatment backward or assume that an association’s bill establishes coverage.

### Covered liability or property damage for which the association is legally responsible

Both form families also address assessment exposure arising from liability. The 2023 HO 04 35 endorsement covers an assessment arising from property damage for which the association is legally liable, including a judgment, settlement, or expense, when the assessment is imposed because of the insured’s ownership or tenancy interest ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L111-L118)). The 2014 HO 04 35 wording separately describes a liability claim against the association arising from an occurrence to which liability coverage applies ([HO 04 35 2014-04](../../../forms/HO/MS/HO-04-35/2014-04.md#L37-L60)).

The HO-6 liability sections use a similar but not identical formulation. The 2014 form covers an assessment arising from bodily injury or property damage caused by an occurrence for which an insured would be legally liable without the association ([HO-6 2014-04](../../../forms/HO/MS/HO-6/2014-04.md#L1463-L1469)). The 2023 form covers a loss assessment charged by an association when it results from covered property damage for which an insured is liable and the assessment follows the association’s governing documents ([HO-6 2023-02](../../../forms/HO/MS/HO-6/2023-02.md#L1268-L1273)).

## Limits and deductibles by edition

| Form and edition | Property-loss assessment limit or sublimit | Deductible treatment shown in the source | Important distinction |
|---|---:|---|---|
| HO-6 2014-04 | $1,000 additional coverage for covered collective-property loss | The property assessment provision states the sublimit; the liability-assessment provision excludes an association deductible or similar retained amount | Do not treat a deductible bill as covered under the 2014 HO-6 liability assessment wording ([source](../../../forms/HO/MS/HO-6/2014-04.md#L595-L603), [source](../../../forms/HO/MS/HO-6/2014-04.md#L1463-L1474)) |
| HO-6 2023-02 | $2,000 additional coverage for covered collective-property loss | An association deductible can be covered when it follows covered damage and is allocated under the governing documents | The deductible cannot be imposed because of the insured’s conduct ([source](../../../forms/HO/MS/HO-6/2023-02.md#L448-L456)) |
| HO 04 35 2014-04 | $10,000 maximum for the endorsement’s loss assessment coverage | The endorsement applies the applicable deductible to the covered assessment; it also expressly covers an association deductible arising from a covered loss where association property insurance applies | The $10,000 limit is not increased by the number of assessments ([source](../../../forms/HO/MS/HO-04-35/2014-04.md#L135-L152), [source](../../../forms/HO/MS/HO-04-35/2014-04.md#L183-L191)) |
| HO 04 35 2023-02 | $25,000 maximum for loss assessment | The deductible applies only to the covered portion; the endorsement says the policy deductible is applied to the covered loss and not more than once for the same covered loss ([source](../../../forms/HO/MS/HO-04-35/2023-02.md#L283-L299), [source](../../../forms/HO/MS/HO-04-35/2023-02.md#L408-L425)) | The limit applies to covered loss assessments arising from the same occurrence regardless of the number of insureds, claims, assessments, members, or associations ([source](../../../forms/HO/MS/HO-04-35/2023-02.md#L241-L263)) |

A deductible is not a way to convert an excluded charge into a covered one. The 2023 HO 04 35 deductible section requires the reviewer to determine the covered assessment first, apply exclusions and limitations, and then apply the deductible; excluded amounts remain the insured’s responsibility in addition to the deductible ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L408-L425)). The 2014 endorsement similarly applies the deductible only to the covered portion and does not apply it to an assessment that does not result from covered loss ([HO 04 35 2014-04](../../../forms/HO/MS/HO-04-35/2014-04.md#L183-L191)).

## Exclusions and non-covered assessment types

The recurring exclusion boundary is **covered accidental loss versus an association expense or obligation that is not a covered loss**. Across the editions, the following categories require a denial or allocation to the uncovered portion when the cited exclusion applies:

- **Maintenance and condition:** ordinary maintenance, upkeep, repair, restoration, improvement, replacement, wear, deterioration, corrosion, decay, settling, and latent defect are not covered merely because the association billed them. The 2023 HO 04 35 wording also excludes faulty or defective planning, design, workmanship, construction, renovation, and materials ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L117-L125)); the 2014 endorsement excludes maintenance, repair, replacement, improvement, deterioration, and defective construction categories ([HO 04 35 2014-04](../../../forms/HO/MS/HO-04-35/2014-04.md#L163-L182)).
- **Uncovered causes:** an excluded cause remains excluded when it is the basis of the assessment. The 2014 endorsement specifically identifies earthquake or earth movement and flood or surface water; the 2023 endorsement likewise excludes earth events, flood or surface water, neglect, lack of maintenance, and deterioration unless a covered portion can be separately established ([HO 04 35 2014-04](../../../forms/HO/MS/HO-04-35/2014-04.md#L153-L166), [HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L304-L315)).
- **Betterment and planned capital work:** an assessment for an increase in value, betterment, expansion, modernization, enhancement, reserve, contingency fund, or a cost that would have been incurred without direct physical loss is not a covered loss assessment ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L125-L130), [HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L330-L336)).
- **Fines and intentional or dishonest conduct:** fines, penalties, sanctions, intentional loss, and dishonest, fraudulent, criminal, or malicious acts by an insured are excluded. The 2023 endorsement states these exclusions directly ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L125-L128)); the 2014 HO-6 liability assessment section excludes fines, penalties, punitive charges, and expected, intentional, dishonest, fraudulent, criminal, or malicious conduct ([HO-6 2014-04](../../../forms/HO/MS/HO-6/2014-04.md#L1469-L1478)).
- **Contractual, economic, and administrative amounts:** the 2023 HO 04 35 endorsement excludes contractual liability assumed by the association unless the liability exists without the contract, breach-based or economic-only loss, market or investment value loss, interest, financing charges, collection costs, and administrative expenses ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L125-L130)).
- **Property and allocation mismatch:** the assessment must concern collective or association property, or a liability covered by the relevant wording. Amounts for property owned solely by the insured, another unit owner, or property outside the association’s qualifying interest are not automatically covered ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L111-L118), [HO-6 2023-02](../../../forms/HO/MS/HO-6/2023-02.md#L1268-L1278)).

The forms also contain timing and authority conditions. A covered loss must occur during the policy period or while the relevant interest exists, and the assessment must be legally enforceable and properly allocated. The 2023 HO 04 35 endorsement excludes an assessment imposed before the covered loss, subject to the endorsement’s stated treatment of an assessment made after ownership ends for a loss during the insured interest; it also requires prompt notice and supporting association records ([HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L125-L130), [HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L215-L239)).

## Master-policy interaction: what to obtain and what it proves

A master policy and an association assessment answer different questions. The master policy may insure collective property and may pay a covered loss while leaving a deductible or other legally allocated obligation to unit owners. Conversely, the existence of an association master-policy claim does not prove that the unit-owner policy covers the assessment. The [condominium master-policy-gap training](../../../training/condo-master-policy-gap.md#L136-L180) emphasizes that the declaration, master policy, and unit-owner policy can assign responsibility differently, and that a deductible assessment is covered only if the unit-owner policy’s terms apply.

For an assessment review, request and compare:

1. the written assessment notice or demand, including the amount, date, stated purpose, and allocation method;
2. the association declaration, bylaws, or governing instrument showing authority to assess and the insured’s legal share;
3. the master-policy declarations, coverage, deductible, claim decision, and payment or exhaustion information;
4. the cause-of-loss report, photos, repair scope, invoices, and records identifying the damaged collective property; and
5. the unit-owner policy declarations and attached endorsements in force on the loss date.

These records establish facts; they do not replace the policy test. The training material expressly warns that the assessment notice can show the reason, property, and association action, but that an assessment alone does not establish unit-owner coverage ([training](../../../training/condo-master-policy-gap.md#L141-L179)). The claims manual likewise requires a complete association damage statement identifying affected property and claimed repairs, and a documented assessment limit before payment discussions ([manual](../../../manuals/claims/manual.md#L4883-L4903)).

### Separate the three connected but different exposures

- **Association property damage:** determine whether the master policy or another policy covers the common or collective property and whether the unit-owner form covers a resulting assessment.
- **Unit property or improvements:** determine whether the unit owner is responsible for the damaged interior, fixtures, or betterments under the declaration and policy. Do not turn a unit repair obligation into an assessment claim without a legally imposed charge.
- **Assessment or deductible:** analyze the association’s charge independently. A shared pipe, common-area loss, or master-policy payment may be related facts, but they do not answer the assessment coverage question by themselves.

This separation reflects the training context that a master policy may insure property while the unit owner remains responsible to repair it, and that the declaration and master policy must be read together ([training](../../../training/condo-master-policy-gap.md#L756-L763)).

## Claims-handling checklist

Before accepting or rejecting an assessment-based demand:

- confirm the reporting party, association identity, and authority to communicate;
- classify the affected interest as unit, common element, or association property;
- verify the cause independently and separate direct physical loss from maintenance, deterioration, or defective work;
- obtain the assessment notice, governing authority, allocation, master-policy information, and repair or loss records;
- determine whether the demand is for covered physical loss, a covered liability/property-damage obligation, a master-policy deductible, or an excluded expense;
- allocate mixed demands between covered and uncovered components before applying the deductible;
- apply the correct edition’s sublimit or endorsement limit, then account for other insurance and recoveries; and
- document payment authority and avoid duplicate payment between unit, association, and vendor scopes.

The [claims manual](../../../manuals/claims/manual.md#L4719-L4903) supports this separation-oriented workflow: verify authority, classify property, independently verify cause, inspect beyond the initially reported area, distinguish direct damage from maintenance, review duplicated scopes, and confirm the assessment’s basis and limit before discussing payment.

## Edition comparison at a glance

The principal change is not merely the dollar amount. The 2014-04 HO-6 property-assessment sublimit is $1,000, while the 2023-02 HO-6 sublimit is $2,000; the 2014-04 HO 04 35 limit is $10,000, while the 2023-02 endorsement limit is $25,000 ([HO-6 2014-04](../../../forms/HO/MS/HO-6/2014-04.md#L595-L603), [HO-6 2023-02](../../../forms/HO/MS/HO-6/2023-02.md#L448-L456), [HO 04 35 2014-04](../../../forms/HO/MS/HO-04-35/2014-04.md#L135-L152), [HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L283-L299)). The deductible treatment also differs materially: 2023 HO-6 expressly covers a properly allocated association deductible after covered damage, while the 2014 HO-6 liability-assessment wording excludes an association deductible; the 2014 HO 04 35 endorsement expressly includes a covered association deductible, and the 2023 HO 04 35 endorsement covers a master-policy deductible subject to its covered-cause and allocation requirements ([HO-6 2014-04](../../../forms/HO/MS/HO-6/2014-04.md#L1463-L1474), [HO-6 2023-02](../../../forms/HO/MS/HO-6/2023-02.md#L452-L456), [HO 04 35 2014-04](../../../forms/HO/MS/HO-04-35/2014-04.md#L37-L60), [HO 04 35 2023-02](../../../forms/HO/MS/HO-04-35/2023-02.md#L99-L110)). Always identify the governing edition and attached endorsement before quoting a limit or promising payment.
