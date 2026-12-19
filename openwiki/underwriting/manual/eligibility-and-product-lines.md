---
type: underwriting-guidance
title: Eligibility and Product Lines
description: Underwriting eligibility and product-fit guidance for HO-3, HO-4, HO-5, HO-6, and DP-3. Covers occupancy, limits, property use, acceptance, referral, decline, documentation, and state-appetite overlays.
tags: [underwriting, eligibility, homeowners, dwelling-property, occupancy]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-ea6397bf6ad5bac1c652ab3a
    resource: repo://forms/HO/MS/HO-4/2021-10.md
  - id: openwiki-source-25d651d4a45fc0fd8ab047e2
    resource: repo://forms/HO/MS/HO-5/2022-06.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
  - id: openwiki-source-1a7fd187295c6f9ef57d73cb
    resource: repo://guidelines/appetite/ca-homeowners.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-1a23ac5f105f70e05c6ce688
    resource: repo://guidelines/appetite/la-homeowners.md
  - id: openwiki-source-b4a32c6164f88c97824a6cfb
    resource: repo://guidelines/appetite/nc-homeowners.md
  - id: openwiki-source-ff8a10adb5aaa9d147aa506d
    resource: repo://guidelines/appetite/ny-homeowners.md
  - id: openwiki-source-da67a262bebb42780999bd2a
    resource: repo://guidelines/appetite/tx-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Eligibility and Product Lines

This page translates Rules 110–150 into an operating guide for selecting among HO-3, HO-4, HO-5, HO-6, and DP-3. It separates **product fit** (what property and occupancy the form is designed to insure) from **underwriting disposition** (accept, refer, or decline under the manual). A referral or decline in this page is an underwriting decision, not a contract exclusion; the issued policy controls coverage.

## Product-fit starting point

| Product | Use it when the core exposure is | First eligibility question |
| --- | --- | --- |
| **HO-3 Special Form** | An owner-occupied dwelling used principally as the insured's private residence | Is the applicant the resident owner, and is the dwelling primarily residential? Rule 110 requires owner occupancy; tenant, roomer, boarder, transient, commercial, and unlawful uses move the risk out of straight-through acceptance. [[HO-3 form](../../../forms/HO/MS/HO-3/2024-03.md#L79-L105)] [[Rule 110](../../../manuals/underwriting/manual.md#L315-L349)] |
| **HO-5 Comprehensive Form** | A higher-value, owner-occupied personal residence with a stable, well-supported risk | Does it meet the higher Coverage A and protection-class authority, and is it actively occupied without rental, transient, vacancy, construction, or major renovation exposure? The form describes the residence premises as the dwelling where the insured resides and applies dwelling coverage while the premises is used residentially. [[HO-5 form](../../../forms/HO/MS/HO-5/2022-06.md#L54-L66)] [[HO-5 form](../../../forms/HO/MS/HO-5/2022-06.md#L109-L115)] [[Rule 120](../../../manuals/underwriting/manual.md#L725-L760)] |
| **HO-4 Contents Broad Form** | A resident tenant's personal property and tenant interest at a private residence | Is the applicant the resident tenant with an insurable interest in the contents, at a complete and identifiable address? HO-4 does not provide Coverage A for the dwelling. [[HO-4 form](../../../forms/HO/MS/HO-4/2021-10.md#L71-L96)] [[Rule 130](../../../manuals/underwriting/manual.md#L1075-L1114)] |
| **HO-6 Unit-Owners Form** | A condominium unit owner's building items, improvements, and household contents | Is the location a legally established condominium unit, the applicant has an ownership interest, and Coverage A reflects responsibility under the condominium documents? [[HO-6 form](../../../forms/HO/MS/HO-6/2023-02.md#L73-L91)] [[Rule 140](../../../manuals/underwriting/manual.md#L1293-L1340)] |
| **DP-3 Dwelling Property** | A lawful residential dwelling exposure that does not fit the owner-occupied HO-3/HO-5 path, subject to DP-3 authority | Is there an identifiable dwelling, lawful residential occupancy, insurable interest, supportable valuation, and reliable condition/occupancy information? [[DP-3 form](../../../forms/DP/MS/DP-3/2026-01.md#L96-L108)] [[Rule 150](../../../manuals/underwriting/manual.md#L1619-L1667)] |

The table is a routing aid, not permission to bypass a product rule. For example, moving a tenant-occupied dwelling from HO-3 to DP-3 does not cure an unverified ownership interest, unlawful use, unsafe condition, or an exposure that still requires referral.

## The acceptance path

```mermaid
flowchart TD
    A["Identify property and occupancy"] --> B{"Product fit is clear?"}
    B -->|"No"| R["Refer for product or occupancy review"]
    B -->|"Yes"| C{"Core eligibility is satisfied?"}
    C -->|"No"| D["Decline when the rule requires decline"]
    C -->|"Uncertain"| R
    C -->|"Yes"| E{"Limit, protection, condition, and use within authority?"}
    E -->|"No or unusual"| R
    E -->|"Yes"| F["Accept and document basis"]
    R --> G{"Referral authority approves?"}
    G -->|"No"| D
    G -->|"Yes"| F
```

This flow shows the manual's disposition logic: establish fit, test eligibility, route authority exceptions, and document the result. It does not change the manual's individual rules.

### Common acceptance baseline

Across products, require a describable location, a legitimate insurable interest, truthful material information, and a property condition that can be evaluated. The product-specific rules then add different occupancy, limit, ownership, and protection requirements:

- **HO-3:** Coverage A must be at least **$150,000**; refer above **$1,500,000** and protection class above **8**. Straight-through acceptance is limited to an owner-occupied residence. [[Rule 110](../../../manuals/underwriting/manual.md#L315-L349)]
- **HO-5:** Coverage A must be at least **$300,000** and no more than **$2,500,000**; refer above that ceiling and protection class above **6**. Accept only the owner's occupied personal residence. [[Rule 120](../../../manuals/underwriting/manual.md#L725-L760)]
- **HO-4:** Accept only a tenant-occupied private residence with the applicant's insurable interest in the contents; protection class above **9** is a referral. Vacancy is a decline, while uncertain or ending occupancy is a referral. [[Rule 130](../../../manuals/underwriting/manual.md#L1075-L1114)]
- **HO-6:** Coverage A must be **$5,000–$250,000**; confirm condominium ownership, completed residential construction, association master coverage, and the unit owner's repair responsibility. [[Rule 140](../../../manuals/underwriting/manual.md#L1293-L1340)]
- **DP-3:** Require lawful residential occupancy, an insurable interest, sound and serviceable construction, Coverage A of at least **$75,000**, and referral approval for Coverage A above **$750,000**. [[Rule 150](../../../manuals/underwriting/manual.md#L1619-L1670)]

Do not accept on assumptions. The manual repeatedly requires the file to preserve the stated limit, occupancy, location, condition, valuation, and the source or evidence used to support the decision.

## Occupancy and use dependencies

### Owner-occupied residence: HO-3 and HO-5

HO-3 is the owner-occupied dwelling path: the dwelling must be used as the insured's residence. Tenant, roomer, or boarder occupancy; short-term lodging; commercial activity; manufacturing, repair, storage, or processing; unlawful use; and materially different occupancy are not straight-through HO-3 acceptances. Refer or decline according to the applicable Rule 110 condition and document the arrangement. [[Rule 110](../../../manuals/underwriting/manual.md#L337-L367)]

HO-5 is narrower in practice. It requires owner occupancy and expressly sends rental activity, transient guest occupancy, vacancy, construction, major renovation, and unrepaired damage to referral; the manual also requires review of business, agricultural, livestock, animal, pool, and recreational exposures. [[Rule 120](../../../manuals/underwriting/manual.md#L753-L810)] [[Rule 120](../../../manuals/underwriting/manual.md#L833-L910)]

### Tenant contents: HO-4

HO-4 is for the resident tenant's contents, not the dwelling itself. Confirm the tenant's continuing primary residence, the applicant's ownership or responsibility for the contents, and any sublet, rooming, boarding, shared occupancy, business, care, or commercial-property exposure. Vacancy is a decline; uncertain primary occupancy, undisclosed shared occupancy, or subletting is a referral until the actual arrangement is established. [[Rule 130](../../../manuals/underwriting/manual.md#L1075-L1150)]

The HO-4 form's Coverage A section states that dwelling Coverage A is not provided, while its other-structures language is separately framed around property connected to the residence premises. Treat that form structure as product context—not as a substitute for the manual's eligibility decision. [[HO-4 form](../../../forms/HO/MS/HO-4/2021-10.md#L71-L96)]

### Condominium unit ownership: HO-6

HO-6 requires an ownership interest in a legally established condominium unit used as a private residence by the named insured. Refer transient rental, primarily business use, lodging, public access beyond ordinary residential use, non-condominium cooperative or leasehold interests, substantial renovation, active construction without regular residential occupancy, and unrepaired damage. [[Rule 140](../../../manuals/underwriting/manual.md#L1310-L1360)]

Before setting Coverage A, obtain enough condominium information to identify the unit owner's repair responsibility and confirm suitable association master property coverage. Refer when master coverage is unavailable, disputed, materially limited, or when the requested limit does not match the unit owner's responsibility. [[Rule 140](../../../manuals/underwriting/manual.md#L1372-L1411)]

### Dwelling-property occupancy: DP-3

DP-3 begins with a lawful residential dwelling and an insurable interest, but it is not a blanket solution for nonowner or unusual occupancy. The manual requires referral for unclear or inconsistent occupancy, legal or access uncertainty, unsound construction, deferred maintenance, roof or foundation defects, unsafe systems, active leaks, unresolved water or fire damage, and unreliable access or protection. [[Rule 150](../../../manuals/underwriting/manual.md#L1619-L1718)]

Unoccupancy is a material underwriting fact. Refer an unoccupied dwelling lacking regular care, seasonal or intermittent occupancy with uncertain oversight, and any vacancy that cannot be established. Rule 150 also directs the underwriter to apply the vandalism exclusion after **30 consecutive days of vacancy**; this is a policy-administration instruction in the manual, not a reason to describe the eligibility guidance itself as a contract exclusion. [[Rule 150](../../../manuals/underwriting/manual.md#L1719-L1744)]

DP-3 also requires referral for transient occupancy, lodging, boarders, roomers, business or professional use, agricultural use, and nonresidential accessory structures or storage. Record the actual arrangement rather than relying on the applicant's product selection. [[Rule 150](../../../manuals/underwriting/manual.md#L1830-L1888)]

## Condition, hazard, and information triggers

The most common cross-product referral pattern is an exposure that cannot be reliably evaluated or that signals an active loss source:

- **Condition:** visible roof deterioration or leakage, structural movement, unsafe electrical or heating systems, active plumbing leakage, unresolved moisture, mold, unrepaired prior loss, or material renovation. These triggers recur across Rules 110, 120, 130, 140, and 150, with each product's acceptance authority applied separately. [[Rule 110](../../../manuals/underwriting/manual.md#L367-L430)] [[Rule 120](../../../manuals/underwriting/manual.md#L790-L857)] [[Rule 140](../../../manuals/underwriting/manual.md#L1408-L1450)] [[Rule 150](../../../manuals/underwriting/manual.md#L1668-L1740)]
- **Use and premises hazard:** commercial or agricultural activity, livestock, transient guests, hazardous storage, business property, pools or trampolines, unsafe access, restricted emergency response, and unmanaged vegetation. The issue is whether the actual use changes the residential exposure or requires authority review. [[Rule 110](../../../manuals/underwriting/manual.md#L349-L400)] [[Rule 120](../../../manuals/underwriting/manual.md#L858-L925)] [[Rule 130](../../../manuals/underwriting/manual.md#L1114-L1183)] [[Rule 150](../../../manuals/underwriting/manual.md#L1828-L1888)]
- **Loss and integrity:** repeated or open losses, disputed repairs, prior cancellation or nonrenewal, conflicting application and inspection information, suspected concealment, or material facts that cannot be verified. Refer when the facts need authority review; decline when the rule directs decline or the information cannot support a sound eligibility determination. [[Rule 110](../../../manuals/underwriting/manual.md#L527-L575)] [[Rule 120](../../../manuals/underwriting/manual.md#L925-L1014)] [[Rule 130](../../../manuals/underwriting/manual.md#L1183-L1290)] [[Rule 140](../../../manuals/underwriting/manual.md#L1450-L1617)] [[Rule 150](../../../manuals/underwriting/manual.md#L1744-L1830)]
- **Valuation and authority:** preserve the requested Coverage A, replacement-cost support, protection class, contents relationship, and any product-specific limit relationship. Referral is required when a limit exceeds authority, valuation conflicts with observed construction, or responsibility for the insured property is unclear. [[Rule 110](../../../manuals/underwriting/manual.md#L315-L337)] [[Rule 120](../../../manuals/underwriting/manual.md#L725-L753)] [[Rule 130](../../../manuals/underwriting/manual.md#L1230-L1266)] [[Rule 140](../../../manuals/underwriting/manual.md#L1293-L1310)] [[Rule 150](../../../manuals/underwriting/manual.md#L1660-L1688)]

## State-appetite overlay

The manual establishes the product baseline. State appetite guidance can be more restrictive or can add location-specific controls; apply the state guidance after identifying the product and before binding. This page summarizes the state overlays that materially affect occupancy, location, catastrophe exposure, condition, and referral handling; it does not replace the full state guideline.

### California

California's appetite permits owner-occupied risks with Coverage A of **$300,000–$2,000,000** and protection class no higher than **7**. A seasonal residence can be considered only when occupancy, maintenance, and access are disclosed; a brush-prone location requires defensible-space support. Obtain an acceptable roof inspection before binding at roof age **20 years or greater**, and refer when paid property claims reach **2** in the preceding **5 years**. The ordinary binding authority ceiling is **$1,000,000**, so a risk can fit appetite yet still require authority referral. [[California appetite](../../../guidelines/appetite/ca-homeowners.md#L91-L119)] [[California appetite](../../../guidelines/appetite/ca-homeowners.md#L180-L217)] [[California appetite](../../../guidelines/appetite/ca-homeowners.md#L305-L331)] [[California appetite](../../../guidelines/appetite/ca-homeowners.md#L932-L956)] [[California appetite](../../../guidelines/appetite/ca-homeowners.md#L1319-L1336)]

### Florida

Florida permits Coverage A of **$200,000–$900,000** for an owner-occupied or adequately cared-for seasonal residence. Obtain a roof inspection at roof age **15 years or greater**, but do not bind at **20 years or greater**; obtain a wind-mitigation inspection when Coverage A exceeds **$500,000**. Refer at **2 paid property claims in 5 years**. Routine line authority is **$600,000**, with senior authority up to **$900,000**, so limits and condition triggers are separate decisions. [[Florida appetite](../../../guidelines/appetite/fl-homeowners.md#L118-L151)] [[Florida appetite](../../../guidelines/appetite/fl-homeowners.md#L405-L432)] [[Florida appetite](../../../guidelines/appetite/fl-homeowners.md#L635-L653)] [[Florida appetite](../../../guidelines/appetite/fl-homeowners.md#L987-L1003)] [[Florida appetite](../../../guidelines/appetite/fl-homeowners.md#L1359-L1378)]

### Louisiana

Louisiana permits Coverage A of **$125,000–$750,000** and may consider primary, seasonal, or secondary residences only when they receive appropriate care; vacant, uninhabitable, or materially restoring dwellings should be declined. A roof age of **20 years or more** is outside appetite, and a wind-mitigation inspection is required above **$500,000**. Refer at **2 paid property claims in 5 years**. The ordinary Coverage A line authority is **$500,000**, independent of the higher appetite ceiling. [[Louisiana appetite](../../../guidelines/appetite/la-homeowners.md#L112-L147)] [[Louisiana appetite](../../../guidelines/appetite/la-homeowners.md#L401-L429)] [[Louisiana appetite](../../../guidelines/appetite/la-homeowners.md#L434-L448)] [[Louisiana appetite](../../../guidelines/appetite/la-homeowners.md#L967-L978)] [[Louisiana appetite](../../../guidelines/appetite/la-homeowners.md#L1377-L1392)]

### North Carolina

North Carolina permits owner-occupied primary residences with Coverage A of **$150,000–$1,000,000**. A roof inspection is required at roof age **18 years or greater**, and the state refers risks with **2 paid property claims within 3 years**. The ordinary delegated Coverage A ceiling is **$700,000**; unusual occupancy, business or public-facing activity, unresolved condition, and catastrophe exposure are referral signals even when the limit is within authority. [[North Carolina appetite](../../../guidelines/appetite/nc-homeowners.md#L109-L139)] [[North Carolina appetite](../../../guidelines/appetite/nc-homeowners.md#L458-L476)] [[North Carolina appetite](../../../guidelines/appetite/nc-homeowners.md#L1077-L1091)] [[North Carolina appetite](../../../guidelines/appetite/nc-homeowners.md#L1473-L1498)]

### New York

New York permits Coverage A of **$200,000–$1,500,000**, protection class through **8**, and owner-occupied principal residences with a supported insurable interest. Refer when material facts, occupancy, valuation, or inspection information cannot be reconciled; refer at **3 paid property claims within 3 years**. The ordinary Coverage A line authority is **$750,000**, so the appetite ceiling and delegated authority are different gates. [[New York appetite](../../../guidelines/appetite/ny-homeowners.md#L109-L137)] [[New York appetite](../../../guidelines/appetite/ny-homeowners.md#L1027-L1042)] [[New York appetite](../../../guidelines/appetite/ny-homeowners.md#L1359-L1377)]

### Texas

Texas permits Coverage A of **$150,000–$1,200,000**, protection class through **8**, and a dwelling used principally as the named insured's private residence. It also requires no vacancy or abandonment, excludes known severe brush or wildfire-interface exposure beyond appetite and recurring flood conditions that materially impair the risk, and requires a roof inspection at **15 years** while not binding at **25 years**. Refer at **2 paid property claims in 3 years**. Routine authority is **$800,000** and senior authority **$1,200,000**. [[Texas appetite](../../../guidelines/appetite/tx-homeowners.md#L60-L93)] [[Texas appetite](../../../guidelines/appetite/tx-homeowners.md#L101-L129)] [[Texas appetite](../../../guidelines/appetite/tx-homeowners.md#L158-L177)] [[Texas appetite](../../../guidelines/appetite/tx-homeowners.md#L451-L465)] [[Texas appetite](../../../guidelines/appetite/tx-homeowners.md#L653-L669)]

## File and referral standard

For every accepted, referred, or declined risk, preserve:

1. The selected product and the reason it fits the actual property and occupancy.
2. The named insured's insurable interest, ownership or tenancy, and occupancy arrangement.
3. Coverage A or Coverage D limits as applicable, valuation support, protection class, and the source for each material value.
4. Condition, construction, access, protective-system, loss-history, and state-appetite facts that affected the decision.
5. Any discrepancy, missing information, referral authority, decision, and corrective requirement.

Do not solve an eligibility problem by changing the product, limit, occupancy description, or valuation without support. If the material facts cannot be verified, use the rule's referral or decline path and record why.

## Related pages

- [HO-3 form](../../coverage/forms/ho-3.md)
- [DP-3 form](../../coverage/forms/dp-3.md)
- [Binding authority](../guidelines/binding-authority.md)
- [Liability, losses, and occupancy](liability-losses-and-occupancy.md)
