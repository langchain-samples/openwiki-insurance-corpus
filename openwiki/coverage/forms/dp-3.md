---
type: insurance form reference
title: DP-3 Form Line and Editions
description: Edition-aware reference for the DP-3 Dwelling Property 3 Special Form, its 2012-11, 2020-08, and 2026-01 policy editions, material coverage and settlement differences, supersession, and related filing memoranda and state amendatory interactions.
tags: [DP-3, dwelling property, policy forms, editions, loss settlement, supersession, state endorsements]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-3c9f3e7c3b76f6a61601b18d
    resource: repo://forms/DP/FL/DP-01-09/2021-03.md
  - id: openwiki-source-2df49a4c1f1ae37b72a78afd
    resource: repo://forms/DP/MS/DP-3/2012-11.md
  - id: openwiki-source-c531dafe936bf2c73c0f7189
    resource: repo://forms/DP/MS/DP-3/2020-08.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-94a64462d39a6acab87c2fe5
    resource: repo://forms/DP/TX/DP-01-45/2022-01.md
  - id: openwiki-source-170b3963f6789c029227b3a1
    resource: repo://memoranda/DP-3-2020-08.md
  - id: openwiki-source-937248036a7bdc72c8e4e601
    resource: repo://memoranda/DP-3-2026-01.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---
# DP-3 Form Line and Editions

## Authority and edition lifecycle

DP-3 is the Dwelling Property 3 — Special Form policy line. The policy form is the
operative authority: determine coverage, limits, valuation, exclusions, conditions, and
claim duties from the edition identified in the policy and any applicable endorsement.
A filing memorandum explains why wording was revised and how the revision is intended to
be understood; it is interpretive context, not a substitute for the form.

The editions in this line are effective-date versions, not interchangeable documents:

```mermaid
stateDiagram-v2
    DP3_2012_11 : DP-3 2012-11
    DP3_2020_08 : DP-3 2020-08
    DP3_2026_01 : DP-3 2026-01
    DP3_2012_11 --> DP3_2020_08 : policies effective on or after 2020-08-01
    DP3_2020_08 --> DP3_2026_01 : policies effective on or after 2026-01-01
```

This diagram shows the supersession chain while preserving each older edition for policies written under it.

- **2012-11** applies from 2012-11-01. The form identifies itself as superseded by
  2020-08 for policies effective on or after 2020-08-01, but expressly remains in
  force for policies written under it. See the [2012-11 form](../../../forms/DP/MS/DP-3/2012-11.md).
- **2020-08** applies from 2020-08-01. It identifies itself as superseded by 2026-01
  for policies effective on or after 2026-01-01, while remaining in force for policies
  written under 2020-08. See the [2020-08 form](../../../forms/DP/MS/DP-3/2020-08.md).
- **2026-01** applies from 2026-01-01 and is the current seeded DP-3 edition. Its
  opening agreement makes the policy-period and residence-premises connection explicit,
  and permits changes only by written endorsement. See the [2026-01 form](../../../forms/DP/MS/DP-3/2026-01.md).

For a claim, first identify the policy’s effective period and edition, then apply that
edition’s text and endorsements. Do not back-apply 2026-01 wording to a 2020-08 policy,
or treat the 2020-08 filing memorandum as an authority that displaces the 2020-08 form.
The same rule preserves 2012-11 terms for policies written under that edition.

## Material comparison by edition

### Coverage A — Dwelling and settlement

The editions differ materially in the Coverage A settlement architecture.

- **2012-11:** Coverage A settles covered dwelling loss on a replacement-cost basis
  when the dwelling meets an **80% insured-to-value threshold**. The form ties that
  basis to covered damage to property insured under Coverage A and otherwise applicable
  replacement-cost terms. See the [2012-11 Coverage A provisions](../../../forms/DP/MS/DP-3/2012-11.md#L177-L190).
- **2020-08:** Coverage A uses a **90% replacement-cost threshold**, measured against
  the replacement cost of the dwelling. The form also makes the declarations and
  endorsements part of the policy and states that coverage is subject to all terms,
  conditions, limitations, and exclusions. See the [2020-08 Coverage A provisions](../../../forms/DP/MS/DP-3/2020-08.md#L1-L18)
  and [2020-08 Coverage A settlement wording](../../../forms/DP/MS/DP-3/2020-08.md#L150-L160).
- **2026-01:** Coverage A states that the most payable under Coverage A is **80%** and
  limits payment to the amount necessary to repair or replace covered property, subject
  to the loss-settlement provisions. Separately, the form settles **roof surfacing on
  an actual-cash-value basis** unless an actual cash value roof schedule endorsement is
  attached. The roof rule is limited to roof surfacing; the form says the roof-age
  threshold does not itself decide whether a peril is covered. See the [2026-01 Coverage A and roof wording](../../../forms/DP/MS/DP-3/2026-01.md#L148-L170).

These thresholds and the roof-surfacing valuation rule are not drafting trivia: they can
change the amount payable. Use the edition’s own loss-settlement provisions together
with the declarations and any attached endorsement rather than inferring a settlement
basis from the DP-3 label alone.

### Coverage B — Other Structures

The base Coverage B limit is **10% of Coverage A** in both 2012-11 and 2020-08. The
2012-11 wording describes other structures as separated from the dwelling and covers a
broad set of residentially related structures, including garages, fences, driveways,
pools, utilities, and structures under construction, subject to its exclusions and
conditions. The 2020-08 wording retains the 10% limit but organizes eligibility and
exclusions differently, expressly addressing structures such as detached garages,
private driveways, fences, pools, utility buildings, outdoor cooking structures, and
fixtures. Compare the [2012-11 Coverage B text](../../../forms/DP/MS/DP-3/2012-11.md#L318-L380)
with the [2020-08 Coverage B text](../../../forms/DP/MS/DP-3/2020-08.md#L295-L380).

The 2026-01 edition raises the base Coverage B limit to **15% of Coverage A**. It also
states that the limit is not increased by debris removal, reasonable repairs, or other
covered expenses, and does not combine with Coverage A. Its coverage description
separately addresses construction materials, temporary removal, paved surfaces,
detached garages, residential use, vacancy, and insurable interest. See the [2026-01
Coverage B provisions](../../../forms/DP/MS/DP-3/2026-01.md#L285-L330).

### Coverage C — Personal Property

Coverage C states a **zero-percent limit** in each of the three seeded editions (2026-01
expressly states zero percent of the Coverage A limit), subject to the edition’s own
wording and any more specific limit. That common limit does not make the editions
identical. The 2012-11 form covers personal property at the
residence premises and in several temporary or storage situations; 2020-08 expressly
coordinates property at and away from the residence premises, student property, transit,
repair, laundry, and service custody; and 2026-01 describes personal property, resident
family members, temporary locations, storage, transport, and additional categories in a
more reorganized structure. Compare [2012-11 Coverage C](../../../forms/DP/MS/DP-3/2012-11.md#L375-L430),
[2020-08 Coverage C](../../../forms/DP/MS/DP-3/2020-08.md#L375-L430), and [2026-01 Coverage C](../../../forms/DP/MS/DP-3/2026-01.md#L325-L400).

The safe comparison is therefore: preserve the common limit as a starting point, then
read the applicable edition for who owns or uses the property, where it may be located,
what temporary-away conditions apply, and which special limits or exclusions control.

### Definitions, perils, and policy administration

The editions also change the operating vocabulary and claim administration around the
coverage grants.

- 2012-11 defines, among other terms, actual cash value, replacement cost, residence
  premises, insured location, vacancy, and sudden and accidental loss. Its agreement
  states the basic direct-physical-loss promise and the insured’s duties. See the
  [2012-11 agreement and definitions](../../../forms/DP/MS/DP-3/2012-11.md#L10-L92).
- 2020-08 adds a named-storm definition and revises the definitions and agreement to
  connect the declarations and endorsements to the policy, the limit of insurance to
  covered loss, and duties to the insurer’s obligation to pay. See the [2020-08
  agreement and definitions](../../../forms/DP/MS/DP-3/2020-08.md#L10-L145).
- 2026-01 carries named-storm and residence-premises concepts forward but makes
  insurable interest, policy period, applicable limits, law-required terms, and written
  endorsements explicit in its agreement. It also states that related damage from the
  same harmful conditions is treated as one occurrence. See the [2026-01 agreement and definitions](../../../forms/DP/MS/DP-3/2026-01.md#L10-L105).

Across the line, the forms contain detailed water, vacancy, fungi or microbial, weather,
ordinance-or-law, and post-loss provisions. Those subjects are edition-sensitive. For
example, 2026-01 includes a backup-and-sump-overflow limit reference and a microbial
remediation limit reference, while its Section I provisions separately address sudden
water discharge, repeated seepage, and roof-surfacing valuation. See the [2026-01
perils and exclusions](../../../forms/DP/MS/DP-3/2026-01.md#L1320-L1495). Do not
summarize such provisions by saying simply that “DP-3 covers” or “DP-3 excludes” a
cause without checking the edition and endorsements.

## What the filing memoranda explain

The filing memoranda are useful change maps. They explain the drafting reason and
intended clarification, but the corresponding form remains the authority for the actual
coverage position.

### 2020-08 memorandum

The 2020-08 memorandum says the filing revised terminology, clarified covered-property
eligibility and residence-premises relationships, coordinated loss settlement, clarified
deductible application, reorganized post-loss duties, and modernized drafting. See its
summary of filing changes in the [2020-08 memorandum](../../../memoranda/DP-3-2020-08.md#L10-L105).
Its Coverage A, B, and C notes explain that the revision distinguishes dwelling, other
structures, and personal property before applying limits, clarifies the separate Coverage
B limit and its source in the declarations, and coordinates Coverage C ownership,
location, and limit concepts. See the [2020-08 coverage change notes](../../../memoranda/DP-3-2020-08.md#L350-L445)
and [2020-08 classification and limits notes](../../../memoranda/DP-3-2020-08.md#L760-L810).
The memorandum also explains that the revised loss-settlement provisions identify the
applicable settlement methods, connect replacement-cost settlement to stated conditions,
address payment before repair or replacement, and distinguish replacement-cost from
actual-cash-value treatment. See the [2020-08 settlement change notes](../../../memoranda/DP-3-2020-08.md#L640-L710).

Read those explanations alongside the form’s 90% Coverage A threshold and the form’s
own loss-settlement provisions. The memorandum supports why the change matters; it does
not authorize applying the 2020-08 settlement language to 2012-11 policies.

### 2026-01 memorandum

The 2026-01 memorandum describes the revision as retaining the dwelling-policy structure
while clarifying terminology, organization, conditions, exclusions, and coverage
provisions. It identifies changes intended to separate coverage grants from limitations,
coordinate water provisions, clarify deductibles, reorganize post-loss duties, and
standardize claim administration. See the [2026-01 filing summary](../../../memoranda/DP-3-2026-01.md#L10-L90).

Its Coverage A change notes explain the revised replacement-cost wording, actual-cash-
value treatment, the condition for replacement-cost settlement, alternative treatment
when that condition is not met, and the relationship between repair, replacement,
depreciation, and the applicable limit. See the [2026-01 settlement change notes](../../../memoranda/DP-3-2026-01.md#L675-L750).
The memorandum specifically documents the 15% Coverage B limit, the separate limit and
residence-premises classification, and the treatment of business, rental, storage, and
other-structure use. It also explains the revised Coverage C framing around ownership or
use, family members, guests, property held for sale, business use, and property away from
the residence premises. See the [2026-01 Coverage B and C change notes](../../../memoranda/DP-3-2026-01.md#L400-L485).

Use the memorandum to locate and understand a change, then quote or apply the form
edition and any endorsement that governs the policy.

## State amendatory interactions

State endorsements do not create a fourth DP-3 edition. They amend the otherwise
applicable policy, including a DP-3 policy, only within their stated scope. When an
endorsement conflicts with the base form, its terms control; unchanged terms remain in
effect. The endorsement must be attached and applicable to the state, property, law, and
loss described by its scope.

### Florida — DP 01 09, Edition 2021-03

The Florida endorsement applies according to Florida law and says that it controls over
a conflicting policy provision, while leaving unaffected provisions in force. It also
states that it does not create coverage beyond its express terms. See the [Florida
endorsement scope and precedence](../../../forms/DP/FL/DP-01-09/2021-03.md#L10-L45).

For the DP-3 position, the material interaction in the supplied excerpt is the
**Windstorm and Hail Deductible**: the selected percentage must be at least **2%** and
not more than **10%**, and it applies to covered direct physical loss caused by
windstorm or hail. The endorsement applies the deductible to the covered loss before
payment, separately from other deductibles, without extending coverage to otherwise
excluded property or loss. See the [Florida windstorm and hail deductible provisions](../../../forms/DP/FL/DP-01-09/2021-03.md#L45-L95).

Thus, for a Florida DP-3 claim, read the governing DP-3 edition first, then apply DP
01 09 where its scope reaches the loss. Do not treat the Florida deductible language as
an amendment to unrelated DP-3 Coverage A, B, or C grants.

### Texas — DP 01 45, Edition 2022-01

The Texas endorsement applies to property located in Texas and to a loss subject to
Texas law. It states that an endorsement term controls a conflicting applicable term,
that unchanged terms remain effective, and that a Texas requirement does not itself
create coverage for otherwise uncovered property or causes of loss. See the [Texas
endorsement scope and precedence](../../../forms/DP/TX/DP-01-45/2022-01.md#L10-L55).

Its material DP-3 interaction is the **Windstorm or Hail Deductible**: it is separate
from a deductible for another peril, must be at least **1%**, must not exceed **5%**, and
is applied before the amount payable is determined for an otherwise covered loss. The
endorsement also ties its application to the stated Texas bulletin and says that the
deductible does not create coverage or displace exclusions. See the [Texas windstorm
and hail deductible provisions](../../../forms/DP/TX/DP-01-45/2022-01.md#L55-L110).

For a Texas DP-3 claim, the state endorsement therefore changes the deductible position
within its stated scope, but it does not replace the governing DP-3 edition or authorize
coverage outside that edition.

## Practical reading order

1. Identify the policy’s DP-3 edition and effective date.
2. Confirm whether the policy was written under a superseded edition; supersession does
   not erase that edition for existing policies.
3. Read the applicable Coverage A, B, and C provisions and the edition’s definitions,
   perils, exclusions, conditions, limits, and settlement provisions.
4. Check attached endorsements, especially the applicable state amendatory endorsement,
   and apply its precedence only within its stated scope.
5. Use the matching filing memorandum to understand the reason and intended
   interpretation of a material revision, without treating the memorandum as the form
   authority.
6. Determine coverage, valuation, deductible, and payment from the resulting policy
   text for the loss date; do not mix provisions from adjacent editions.
