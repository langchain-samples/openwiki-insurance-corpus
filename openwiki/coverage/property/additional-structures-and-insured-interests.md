---
type: coverage guide
title: Additional Structures and Insured Interests
description: Contract guide to Coverage B other structures, the Coverage A boundary between attached and detached property, ownership and legal responsibility, use and rental restrictions, condominium property, and insurable interest. It also explains how HO 17 32 and HO 04 35 change the base HO-6 coverage.
tags: [coverage, property, other structures, insured interest, condominium, rental, loss assessment]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-2df49a4c1f1ae37b72a78afd
    resource: repo://forms/DP/MS/DP-3/2012-11.md
  - id: openwiki-source-c531dafe936bf2c73c0f7189
    resource: repo://forms/DP/MS/DP-3/2020-08.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-ca7a750da91cc1e96f01bfb9
    resource: repo://forms/HO/MS/HO-04-35/2023-02.md
  - id: openwiki-source-b238688fb17199907b043689
    resource: repo://forms/HO/MS/HO-17-32/2014-04.md
  - id: openwiki-source-e727058d16eee86c951e380a
    resource: repo://forms/HO/MS/HO-3/2011-05.md
  - id: openwiki-source-f4ebd2ece3eaf490178dfc41
    resource: repo://forms/HO/MS/HO-3/2018-09.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-5fa60aca9c9099c490cc764a
    resource: repo://forms/HO/MS/HO-4/2013-07.md
  - id: openwiki-source-ea6397bf6ad5bac1c652ab3a
    resource: repo://forms/HO/MS/HO-4/2021-10.md
  - id: openwiki-source-4f94313ce4b8747616211a66
    resource: repo://forms/HO/MS/HO-5/2015-01.md
  - id: openwiki-source-25d651d4a45fc0fd8ab047e2
    resource: repo://forms/HO/MS/HO-5/2022-06.md
  - id: openwiki-source-f3cb52e7b5948c2336ee1642
    resource: repo://forms/HO/MS/HO-6/2014-04.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Additional Structures and Insured Interests

## Scope and reading rule

This page describes contract coverage, not underwriting appetite and not the claims procedure. A form may require notice, records, inspection, or reasonable protection after a loss; those are claim duties and do not themselves make an otherwise ineligible structure covered. Conversely, an underwriting rule about whether a risk may be written does not expand the property insured by Coverage A or Coverage B. See [eligibility and product lines](../../underwriting/manual/eligibility-and-product-lines.md) for underwriting context, [property coverages A–D](../parts/property-a-d.md) for the broader coverage map, and [loss assessment](loss-assessment.md) for the related subject.

The operative form and attached endorsements control. The provisions below compare the corpus editions and identify the acting endorsement before describing what it changes.

## The property boundary: Coverage A versus Coverage B

The practical first question is whether the item is part of the dwelling or a separate structure on the residence premises.

```mermaid
erDiagram
    RESIDENCE_PREMISES ||--o{ DWELLING : contains
    RESIDENCE_PREMISES ||--o{ OTHER_STRUCTURE : contains
    COVERAGE_A ||--|| DWELLING : insures
    COVERAGE_B ||--o{ OTHER_STRUCTURE : insures
    OTHER_STRUCTURE }o--|| INSURABLE_INTEREST : requires
    ASSOCIATION ||--o{ LOSS_ASSESSMENT : imposes
    HO_04_35 ||--o{ LOSS_ASSESSMENT : may_cover
```
This relationship view shows the contract boundary between the dwelling, other structures, an insured interest, and association assessments.

### Coverage A: the dwelling and attached property

For DP-3, Coverage A insures the dwelling at the residence premises and includes structures attached by a permanent connection; additions, alterations, and permanently installed fixtures are treated as dwelling property. A permanently attached garage is also addressed as dwelling property when used incidentally to the residence premises ([DP-3 2026-01, I.A A.1–A.4 and A.11–A.12](../../../forms/DP/MS/DP-3/2026-01.md#L154-L185)).

The HO-3 and HO-5 dwelling forms follow the same core boundary: HO-3 treats an attached structure as part of the dwelling unless the connection is only a fence, utility line, or similar connection, while HO-5 expressly says a roof-connected structure is ordinarily part of the dwelling ([HO-3 2024-03, I.A A.1–A.3](../../../forms/HO/MS/HO-3/2024-03.md#L81-L96); [HO-5 2022-06, I.A A.1–A.9](../../../forms/HO/MS/HO-5/2022-06.md#L103-L126)).

HO-6 is different in subject matter: Coverage A is unit-owner building property that the unit owner owns or is legally responsible for, including attached fixtures, permanently installed components, and building property assigned to the unit owner by governing documents or law. Detached structures are not Coverage A property under the HO-6 provision; they must qualify elsewhere, ordinarily under Coverage B ([HO-6 2023-02, I.A A.1–A.5 and A.16–A.18](../../../forms/HO/MS/HO-6/2023-02.md#L80-L101)).

HO-4 is the renter form in this corpus. Its Coverage A section expressly says Coverage A is not provided and does not insure the dwelling, additions, detached structures, or the insured's dwelling interest ([HO-4 2021-10, I.A A.1–A.4 and A.17–A.27](../../../forms/HO/MS/HO-4/2021-10.md#L68-L125)). Do not treat a renter's possession of a building as Coverage A ownership or as a substitute for an applicable property provision.

### Coverage B: what qualifies as an other structure

Across the dwelling forms, Coverage B generally requires all of the following:

1. **Location.** The structure is on the residence premises.
2. **Physical separation.** It is set apart from the dwelling by clear space, or connected only by a fence, utility line, or similar connection. A common wall or ordinary enclosed connection generally moves the property into the dwelling boundary instead of Coverage B.
3. **Relationship to the residence.** The structure is used for a purpose related to the residence premises or its residential occupancy.
4. **A covered property interest.** The insured owns the structure, or has the legal responsibility and insurable interest required by the form.

DP-3 2026 states the location, clear-space or limited-connection, and residence-related-use requirements in B.1; HO-3 2024 states the same separation rule and separately requires ownership or an insurable interest in B.2–B.3; and HO-6 2023 ties the structure to the residential occupancy of the Residence Premises in B.1–B.2 ([DP-3 2026-01, I.B B.1](../../../forms/DP/MS/DP-3/2026-01.md#L291-L296); [HO-3 2024-03, I.B B.1–B.5](../../../forms/HO/MS/HO-3/2024-03.md#L155-L175); [HO-6 2023-02, I.B B.1–B.4](../../../forms/HO/MS/HO-6/2023-02.md#L134-L147)).

Typical qualifying property includes a detached garage, carport, shed, private storage building, private workshop, and permanently installed residential improvements. The form may separately address fixtures, building materials, structures under construction, and a structure temporarily removed for repair. These are still subject to the form's location, use, ownership, limit, peril, and exclusion provisions. DP-3 2026, for example, covers construction materials intended for the other structure, a structure in construction, temporarily removed structures, fences and retaining walls, paved surfaces, and detached garages, while excluding land and vehicles from the structure coverage ([DP-3 2026-01, I.B B.4–B.9](../../../forms/DP/MS/DP-3/2026-01.md#L304-L337)).

Coverage B covers the structure, not automatically everything stored in it. DP-3 says a structure used for personal-property storage may be covered but the stored personal property is not covered under Coverage B; the applicable Coverage C provision must be analyzed separately ([DP-3 2026-01, I.B B.10](../../../forms/DP/MS/DP-3/2026-01.md#L338-L340)). Land, soil, water, vegetation, and a vehicle or its equipment are likewise not converted into Coverage B property merely because they are next to or inside a covered structure ([DP-3 2026-01, I.B B.7–B.10](../../../forms/DP/MS/DP-3/2026-01.md#L328-L340); [HO-3 2024-03, I.B B.9–B.10](../../../forms/HO/MS/HO-3/2024-03.md#L187-L192)).

## Limits and edition differences

Coverage B is a separate limit from Coverage A; damage to a dwelling and an other structure is not automatically combined into one limit. The amount and wording vary by line and edition:

| Form line and edition | Coverage B treatment in the corpus |
| --- | --- |
| DP-3 2012-11 | Ten percent of Coverage A; the limit does not increase because repair or replacement cost exceeds it. The form also requires residence-related use and excludes non-tenant rental and most business uses, subject to its stated exceptions ([DP-3 2012-11, I.B B.1–B.8](../../../forms/DP/MS/DP-3/2012-11.md#L313-L341)). |
| DP-3 2020-08 | Ten percent of Coverage A, with detailed examples for detached garages, fences, pools, utility buildings, storage, and incidental residential use ([DP-3 2020-08, I.B B.1–B.15](../../../forms/DP/MS/DP-3/2020-08.md#L298-L367)). |
| DP-3 2026-01 | Fifteen percent of Coverage A. Debris removal, reasonable repairs, and other covered expenses do not increase the limit ([DP-3 2026-01, I.B B.1–B.3](../../../forms/DP/MS/DP-3/2026-01.md#L291-L303)). |
| HO-3 2011-05 and 2018-09 | Ten percent of Coverage A, applied to the total amount available for other structures rather than increased for the number or type of structures ([HO-3 2011-05, I.B B.1–B.2](../../../forms/HO/MS/HO-3/2011-05.md#L121-L128); [HO-3 2018-09, I.B B.1–B.2](../../../forms/HO/MS/HO-3/2018-09.md#L143-L150)). |
| HO-3 2024-03 | Ten percent of Coverage A; the limit applies to the Coverage B property described in that section ([HO-3 2024-03, I.B B.1](../../../forms/HO/MS/HO-3/2024-03.md#L155-L157)). |
| HO-5 2015-01 and 2022-06 | Ten percent of Coverage A. The limit does not increase because more than one other structure is involved ([HO-5 2015-01, I.B B.1–B.3](../../../forms/HO/MS/HO-5/2015-01.md#L180-L193); [HO-5 2022-06, I.B B.1–B.2 and B.35](../../../forms/HO/MS/HO-5/2022-06.md#L185-L193) and [B.35](../../../forms/HO/MS/HO-5/2022-06.md#L249-L255)). |
| HO-4 2013-07 and 2021-10 | The forms include a Coverage B section for other structures, but the cited sections do not state a numeric Coverage B percentage. HO-4 2021 requires ownership or legal responsibility and residence-related use ([HO-4 2013-07, I.B B.1](../../../forms/HO/MS/HO-4/2013-07.md#L145-L147); [HO-4 2021-10, I.B B.1–B.2](../../../forms/HO/MS/HO-4/2021-10.md#L127-L133)). |
| HO-6 2014-04 and 2023-02 | The unit-owner forms include Coverage B for other structures tied to residential occupancy. The cited Coverage B sections do not state a numeric percentage; HO-6 Coverage A instead addresses the unit owner's building property and responsibility boundary ([HO-6 2014-04, I.B B.1–B.3](../../../forms/HO/MS/HO-6/2014-04.md#L187-L195); [HO-6 2023-02, I.A A.1–A.5](../../../forms/HO/MS/HO-6/2023-02.md#L80-L101)). |

Use the declarations and the actual edition attached to the policy for the operative limit. The DP-3 change from ten percent in 2020-08 to fifteen percent in 2026-01 is a contract difference, not an underwriting rule and not a claims adjustment discretion.

## Ownership, legal responsibility, and insurable interest

Coverage is not created merely by possession, proximity, management, or payment of a repair bill. The form asks whose property interest is insured and, in some editions, who is legally responsible for the structure.

- DP-3 2026 covers an other structure to the extent of the insured's ownership interest and separately covers a structure when the insured is legally responsible for its damage, limited to the insured's legal responsibility and insurable interest. It does not cover another person's separate interest unless the insured is legally responsible for it ([DP-3 2026-01, I.B B.20–B.21](../../../forms/DP/MS/DP-3/2026-01.md#L377-L385)).
- HO-3 2024 requires that an other structure be owned by the insured or held in a way that gives the insured an insurable interest, and limits a jointly owned structure to the insured's interest ([HO-3 2024-03, I.B B.3 and B.19–B.20](../../../forms/HO/MS/HO-3/2024-03.md#L161-L165) and [B.19–B.20](../../../forms/HO/MS/HO-3/2024-03.md#L221-L226)).
- HO-5 2022 excludes a structure the insured does not own unless the insured has a duty to insure it, and does not cover property held solely for another person ([HO-5 2022-06, I.B B.21](../../../forms/HO/MS/HO-5/2022-06.md#L225-L228)).
- HO-4's Coverage B requires that the renter own the structure or be legally responsible for it; the absence of HO-4 Coverage A does not remove that separate Coverage B requirement ([HO-4 2021-10, I.A A.1–A.4](../../../forms/HO/MS/HO-4/2021-10.md#L68-L79) and [I.B B.1](../../../forms/HO/MS/HO-4/2021-10.md#L127-L130)).
- HO-6 Coverage A uses a different responsibility test: building property is covered when the unit owner owns it or is responsible under governing documents or applicable law. That test is for unit building property and should not be used to assume that association-owned common property is the unit owner's Coverage A property ([HO-6 2023-02, I.A A.1–A.4 and A.16–A.17](../../../forms/HO/MS/HO-6/2023-02.md#L80-L91) and [L104-L108](../../../forms/HO/MS/HO-6/2023-02.md#L104-L108)).

A mortgage, lien, joint ownership, lease, or governing-document obligation may affect the insured's interest or who is entitled to payment, but it does not automatically increase the Coverage B limit. Analyze the policy's payment and other-insurance provisions separately from the property-eligibility question.

## Rental and business use

Rental and business use are contract eligibility boundaries, not merely rating facts.

The base dwelling forms generally preserve only narrow private or incidental uses. HO-3 2024 excludes an other structure rented or held for rental to a non-tenant of the dwelling, except for a dwelling tenant's private use, and excludes whole or partial business use subject to its incidental-use wording ([HO-3 2024-03, I.B B.6–B.9](../../../forms/HO/MS/HO-3/2024-03.md#L176-L187)). HO-5 2022 allows private garage or storage rental in its stated provisions but excludes other rental and business use ([HO-5 2022-06, I.B B.4–B.12](../../../forms/HO/MS/HO-5/2022-06.md#L195-L213)). DP-3 2026 excludes an other structure used primarily for business, a structure occupied by a tenant or held for rental, and a structure located on premises the insured does not own, rent, or occupy ([DP-3 2026-01, I.B B.11–B.12 and B.23](../../../forms/DP/MS/DP-3/2026-01.md#L341-L350) and [B.23](../../../forms/DP/MS/DP-3/2026-01.md#L389-L393)).

A change in use can therefore change eligibility even when ownership is unchanged. The HO-3 requires prompt notice of a change in an other structure's use, ownership, or condition; DP-3 requires the structure to remain on the residence premises and tied to an eligible premises interest ([HO-3 2024-03, I.B B.29–B.30](../../../forms/HO/MS/HO-3/2024-03.md#L257-L265); [DP-3 2026-01, I.B B.23](../../../forms/DP/MS/DP-3/2026-01.md#L389-L393)).

### Acting endorsement: HO 17 32 Unit-Owners Rental to Others

**HO 17 32 acts first on the HO-6 base form.** It applies only while the unit is rented to others and controls over a conflicting base-form provision ([HO 17 32 2014-04, W.0](../../../forms/HO/MS/HO-17-32/2014-04.md#L10-L24)). The endorsement changes the rental-unit analysis by:

- covering property the unit owner owns and uses in connection with rental occupancy, including permanently installed property for which the owner is responsible, appliances, furnishings, equipment, improvements and betterments, and repair or maintenance materials ([HO 17 32 2014-04, W.1 W.1–W.9](../../../forms/HO/MS/HO-17-32/2014-04.md#L28-L49));
- covering property of others at the rental unit only when the owner is legally responsible, while not covering a tenant's personal property merely because it is in the unit ([HO 17 32 2014-04, W.1 W.14–W.16](../../../forms/HO/MS/HO-17-32/2014-04.md#L54-L58)); and
- adding covered loss of rent when a covered loss makes the rental unit unfit for rental occupancy, while excluding rent loss caused by cancellation, expiration, nonrenewal, or a tenant's failure to pay when the unit remains fit ([HO 17 32 2014-04, W.1 W.17–W.22](../../../forms/HO/MS/HO-17-32/2014-04.md#L59-L70)).

The endorsement does not turn the tenant into an insured, does not insure the tenant's personal property merely because it is present, and does not increase policy limits unless the policy expressly says so ([HO 17 32 2014-04, W.0 and W.1 W.4, W.15–W.16](../../../forms/HO/MS/HO-17-32/2014-04.md#L10-L24) and [L31-L58](../../../forms/HO/MS/HO-17-32/2014-04.md#L31-L58)).

## Condominium property and association assessments

HO-6 separates the unit owner's building property from property the association is responsible to insure. Coverage A follows the governing documents or applicable law for property within the unit; the association's responsibility is not silently transferred to the unit owner ([HO-6 2023-02, I.A A.16–A.17](../../../forms/HO/MS/HO-6/2023-02.md#L104-L108)). A detached structure serving the unit must independently meet Coverage B's location, residential-use, and other-structure requirements ([HO-6 2023-02, I.B B.1–B.4](../../../forms/HO/MS/HO-6/2023-02.md#L134-L147)). See [HO-6](../forms/ho-6.md) for the unit-owner form overview.

### Acting endorsement: HO 04 35 Loss Assessment Coverage

**HO 04 35 acts first on the base HO-6 loss-assessment question.** It applies only while attached, controls over a conflicting policy provision, and leaves nonconflicting provisions in place ([HO 04 35 2023-02, W.0 W.1–W.7](../../../forms/HO/MS/HO-04-35/2023-02.md#L9-L39)). It does not make association common property Coverage A or Coverage B property. Instead, it provides a separate route for the unit owner's legally chargeable share of a qualifying association assessment.

The endorsement covers the insured's share of an assessment imposed by an association in the insured's capacity as an owner or tenant when the assessment arises from covered direct physical loss to collective property, a deductible under a master policy, or covered property damage for which the association is legally responsible ([HO 04 35 2023-02, W.1 W.1–W.15](../../../forms/HO/MS/HO-04-35/2023-02.md#L47-L69) and [L101-L116](../../../forms/HO/MS/HO-04-35/2023-02.md#L101-L116)). Coverage is limited to the portion properly allocated to the insured and excludes an assessment for property owned solely by the insured, ordinary maintenance or improvement, betterment, fines, intentional or dishonest acts, and other listed causes ([HO 04 35 2023-02, W.1 W.15–W.33](../../../forms/HO/MS/HO-04-35/2023-02.md#L64-L100)).

This is an important boundary: an association assessment may be covered under HO 04 35 even though the damaged collective property is not the unit owner's Coverage A property. The endorsement still does not erase exclusions, create coverage for an otherwise excluded loss, or increase a policy limit unless it expressly does so ([HO 04 35 2023-02, W.0 W.5–W.11](../../../forms/HO/MS/HO-04-35/2023-02.md#L25-L49)).

## Practical coverage checklist

For a structure or property interest, identify the following in order:

1. **Form and edition:** confirm whether the policy is DP-3, HO-3, HO-4, HO-5, or HO-6 and verify the edition and declarations limit.
2. **Physical classification:** determine whether the item is attached to the dwelling, separated by clear space, or connected only by a fence, utility line, or similar connection.
3. **Premises:** confirm that the property is at the defined residence premises and that the insured owns, rents, occupies, or is otherwise legally responsible for the relevant premises interest as the form requires.
4. **Interest:** identify ownership, joint ownership, lien or mortgage interests, a duty to insure, governing-document responsibility, and any legally enforceable obligation. Limit payment to the insured's interest where the form says so.
5. **Use:** record private residential, storage, garage, rental, business, agricultural, public, or other use. Do not assume that incidental use or a tenant's use is treated the same under every form.
6. **Endorsement:** for an HO-6 rental unit, apply HO 17 32 before analyzing rental property and loss of rent; for a qualifying condominium assessment, apply HO 04 35 before treating the assessment as a base-form property loss.
7. **Limit and cause of loss:** apply the edition-specific Coverage B limit, the relevant Coverage A or Coverage C provision, covered-peril or direct-physical-loss language, and all exclusions. Claim duties such as prompt notice, protection from further damage, records, and inspection govern adjustment after the eligibility analysis; they do not replace it.
