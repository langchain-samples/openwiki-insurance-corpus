---
type: underwriting eligibility guide
title: Eligibility and Product Lines
description: Underwriting rules for selecting HO-3, HO-6, and DP-3 products based on occupancy, ownership, construction, condition, and dwelling limits. Use this page to distinguish standard owner-occupied homeowners risks, condominium unit-owner risks, and dwelling-property risks requiring referral.
tags: [underwriting, eligibility, product-lines, homeowners, dwelling-property]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---

# Eligibility and Product Lines

This page summarizes the product-selection rules in the [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md). The manual is internal underwriting direction: it governs acceptance, referral, and documentation, but does not grant or alter coverage. Coverage remains governed by the applicable policy form and endorsements.

## Product selection at a glance

| Product | Intended risk | Key eligibility boundary | Coverage A direction |
|---|---|---|---|
| **HO-3 Homeowners 3** | A conventional dwelling used as the insured's private residence | Owner-occupied residence; tenant, roomer, boarder, transient, commercial, and unlawful uses require referral or decline under the stated rules | Accept at least **$150,000**; refer above **$1,500,000** |
| **HO-6 Unit-Owners** | A legally established condominium unit owned and used as a private residence by the named insured | Verify condominium status, insurable interest, completed structure, and association master coverage; non-condominium interests and several nonstandard uses require referral | Accept **$5,000–$250,000** |
| **DP-3 Dwelling Property** | A dwelling with lawful residential occupancy where dwelling-property underwriting, rather than standard homeowners eligibility, is appropriate | Verify lawful occupancy, insurable interest, condition, valuation, utilities, and care; unclear, vacant, intermittent, or materially changing risks require referral | Require at least **$75,000**; refer above **$750,000** |

The product line is selected from the risk's actual ownership, occupancy, use, and physical condition—not from an assumption that a prior policy or requested form is still appropriate. Material uncertainty must be documented and referred before binding.

## Selection flow

```mermaid
flowchart TD
    start["Start with ownership and occupancy"] --> condo{"Legally established condominium unit?"}
    condo -->|Yes| ho6["Evaluate HO-6"]
    condo -->|No| owner{"Owner-occupied private residence?"}
    owner -->|Yes| ho3["Evaluate HO-3"]
    owner -->|No or unclear| dp3["Evaluate DP-3 facts and referral triggers"]
    ho6 --> checks["Verify limits, condition, use, and required insurance"]
    ho3 --> checks
    dp3 --> checks
    checks --> bind{"All eligibility and authority requirements satisfied?"}
    bind -->|Yes| accept["Document and bind"]
    bind -->|No| refer["Refer or decline as directed"]
```

*This flow summarizes the manual's product-specific eligibility gates; it is not a coverage determination.*

## HO-3: standard homeowners eligibility

HO-3 is for an owner-occupied dwelling used as the insured's residence. The manual requires Coverage A of at least $150,000 and refers limits above $1,500,000. It also requires the dwelling to be maintained in sound condition. Visible roof deterioration, active leakage, temporary repairs, structural movement, foundation distress, unrepaired loss damage, unsafe electrical systems, and material renovation or reconstruction are referral conditions.

Tenant, roomer, or boarder occupancy is a referral condition, as are short-term lodging or transient occupancy and commercial activity on the premises. Manufacturing, repair, storage, or processing activity is also referred. Unlawful occupancy or unlawful property use is declined. These rules keep the standard homeowners form aligned with a stable private-residential exposure rather than a rental, lodging, business, or unusual-use risk.

The HO-3 form describes the residence premises as the location where the insured resides and states that Coverage A applies while the premises is principally used as a private residence. It also recognizes that a change in risk, occupancy, ownership, or use may affect coverage, reinforcing the need to review material changes rather than rely on an earlier acceptance.

## HO-6: condominium unit-owner eligibility

HO-6 requires a valid insurable interest in a legally established condominium unit. The unit must be used as a private residence by the named insured, be within a completed residential structure, and have appropriate association master property coverage. Coverage A is accepted from $5,000 through $250,000.

Refer a unit occupied primarily for business, used for transient rental, used primarily as lodging or guest accommodation, or exposed to regular public access unrelated to ordinary residential use. Refer cooperative, stock-ownership, leasehold, or similar interests that are not condominium units. Also refer substantial renovation, reconstruction, or structural alteration; active construction without regular residential occupancy is declined. Unrepaired fire, water, wind, collapse, or other loss damage and unsafe habitability or access conditions require referral.

The HO-6 form limits Coverage A to building property the unit owner owns or is legally responsible for, including qualifying improvements, fixtures, and permanently installed components. The manual's requirement to confirm association master coverage is therefore an underwriting control for the boundary between association responsibility and the unit owner's retained building exposure.

## DP-3: dwelling-property eligibility

DP-3 requires lawful residential occupancy and an applicant with an insurable interest in the dwelling. The dwelling must have sound construction and reasonably serviceable condition. Coverage A must be at least $75,000, and a supportable replacement-cost estimate is required; Coverage A above $750,000 requires referral approval.

Refer dwellings with deferred maintenance that impairs weather resistance or safe occupancy; roof damage or leakage; foundation movement, settlement, cracking, or problematic drainage; unsafe electrical conditions; unreliable or temporary heat; active plumbing leakage or unresolved water damage; visible mold or persistent moisture; and unrepaired fire, smoke, or heat damage. Renovation, restoration, or substantial repair also requires referral when it materially changes the hazard.

Occupancy needs particular care. Unoccupied dwellings lacking regular care, supervision, or maintenance are referred, as are seasonal or intermittent occupancy patterns when the dwelling may remain unattended. The manual also directs referral where vacancy status cannot be established and applies a vandalism exclusion after 30 consecutive days of vacancy. These are underwriting and coverage-administration concerns that must be recorded rather than resolved by assumption.

The DP-3 form defines the residence premises around a dwelling used principally as a private residence and states that the policy applies only to property lawfully owned, used, or possessed by an insured. Those form requirements support the manual's separate controls for lawful use, insurable interest, occupancy, and property condition.

## Common controls and documentation

Before binding any line:

1. Verify material ownership, occupancy, use, condition, valuation, and limit information with reliable sources.
2. Compare the facts with the product-specific rules above; do not assume favorable conditions that are not supported by the account record.
3. Refer risks outside delegated authority, risks with unresolved material concerns, and requested exceptions. Do not split a risk to avoid referral.
4. Document the underwriting action, the material facts relied on, the rule basis, and any referral outcome in the account record.
5. Reassess when material risk information changes or conflicts with prior information.

The manual expressly distinguishes underwriting direction from coverage. A referral or acceptance decision must not be represented as a coverage grant, and an underwriting rule must not be used to rewrite the policy form.
