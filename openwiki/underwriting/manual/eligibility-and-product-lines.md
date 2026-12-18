---
type: underwriting-guidance
title: Eligibility and Product-Line Selection
description: Underwriting guidance for selecting and evaluating HO-3, HO-4, HO-5, HO-6, and DP-3 risks. Summarizes occupancy, construction, use, Coverage A authority, product fit, referral, and declination boundaries.
tags: [underwriting, eligibility, product-selection, personal-lines, property]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-ea6397bf6ad5bac1c652ab3a
    resource: repo://forms/HO/MS/HO-4/2021-10.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Eligibility and Product-Line Selection

This page is an underwriting decision aid for the five personal-lines property products in scope. It translates the manual's product-specific eligibility rules into a selection sequence; it does **not** grant coverage, amend a policy, or override the issued form. The manual is internal carrier direction, must be applied before binding, and cannot be used to alter coverage ([Rules 100.A–100.E](../../../manuals/underwriting/manual.md#L9-L30)).

## Selection sequence

Use the actual risk as presented. Establish the applicant's insurable interest, property type, occupancy, use, condition, construction, and requested limits before choosing a product. A product that appears to fit does not cure an unresolved referral or authorize a bind outside delegated authority.

```mermaid
flowchart TD
    Start["Start with verified risk facts"] --> Interest["Confirm insurable interest and property type"]
    Interest --> Occupancy["Classify occupancy and use"]
    Occupancy --> Owner["Owner occupied private residence"]
    Occupancy --> Tenant["Tenant occupied private residence"]
    Occupancy --> Condo["Condominium unit used as private residence"]
    Occupancy --> Dwelling["Lawful dwelling property exposure"]
    Owner --> HO3["Evaluate HO-3 or HO-5"]
    Tenant --> HO4["Evaluate HO-4"]
    Condo --> HO6["Evaluate HO-6"]
    Dwelling --> DP3["Evaluate DP-3"]
    HO3 --> Limits["Check line limits and authority"]
    HO4 --> Limits
    HO6 --> Limits
    DP3 --> Limits
    Limits --> Condition["Check construction condition and protection"]
    Condition --> Referral["Mandatory referral or unresolved discrepancy"]
    Condition --> Accept["Eligibility satisfied within authority"]
    Referral --> Review["Hold binding for underwriting disposition"]
    Review --> Accept
    Review --> Decline["Decline only where the rule requires or review determines"]
```

*This flow shows the underwriting sequence; it does not determine policy coverage or replace the applicable form.*

### Stop and refer before binding

Across the lines, refer rather than assume when material facts are incomplete or conflicting. Rule 100 requires current, reliable information and verification of material risk characteristics, and prohibits binding a risk that requires referral ([Rules 100.H–100.K](../../../manuals/underwriting/manual.md#L39-L57)). The construction chapter separately requires complete construction information, classification by predominant exterior wall construction, and referral of material roof or construction concerns ([Rules 200.A–200.E](../../../manuals/underwriting/manual.md#L1963-L2000)).

The practical stop conditions are:

- **Unresolved identity, interest, occupancy, use, or valuation:** suspend the product decision and resolve the discrepancy. Do not select a form merely because it appears closest.
- **Active work or unstable condition:** refer construction, renovation, structural distress, impaired roof or systems, unrepaired damage, and incomplete repairs under the applicable line rule.
- **Out-of-authority limit:** refer the risk and record the authority and disposition. Do not split or reshape the risk to avoid referral ([Rules 100.C and 100.F](../../../manuals/underwriting/manual.md#L15-L30)).
- **Explicit decline:** use a decline only where the applicable manual rule says to decline, or after the authorized referral review determines that the risk is not acceptable. A manual eligibility rule is not a policy exclusion.

## Product fit and line rules

The line rules below are the controlling underwriting chapter groups. The forms explain what property each product is designed to insure; the manual determines whether the carrier will accept the presented risk.

### HO-3 — owner-occupied dwelling, standard special-form placement

**Product fit.** Evaluate HO-3 when the risk is an owner-occupied dwelling used as the insured's residence. The current HO-3 form describes Coverage A for the dwelling and attached structures and requires the premises to be principally used as the insured's private residence ([HO-3 Coverage A, A.1–A.4](../../../forms/HO/MS/HO-3/2024-03.md#L97-L105)).

**Limits and protection.** Under Rule 110, Coverage A must be at least **$150,000**; limits above **$1,500,000** require referral. Protection class above **8** also requires referral ([Rules 110.A–110.C](../../../manuals/underwriting/manual.md#L317-L329)). Record the accepted limit, valuation support where applicable, protection-class source, and any referral disposition.

**Occupancy and use.** Accept only owner-occupied residential use. Refer tenant, roomer, or boarder occupancy; short-term or transient lodging; commercial activity; and manufacturing, repair, storage, or processing activity ([Rules 110.D–110.I](../../../manuals/underwriting/manual.md#L331-L365)). Decline unlawful occupancy or unlawful property use under Rule 110.J ([manual Rule 110.J](../../../manuals/underwriting/manual.md#L367-L373)).

**Construction and condition.** Require sound maintenance. Refer visible roof deterioration, active leakage, structural movement, damaged exterior, unrepaired loss damage, material renovation or reconstruction, unusual fire-exposure construction, unsafe electrical or heating systems, and recurring plumbing or drainage concerns ([Rules 110.K–110.X](../../../manuals/underwriting/manual.md#L375-L473)). These are underwriting referral boundaries, not statements that the policy form excludes the condition.

### HO-5 — higher-value owner-occupied comprehensive placement

**Product fit.** Evaluate HO-5 only for an owner-occupied dwelling used as the insured location and presenting a stable personal residential risk. The form provides dwelling, other-structure, personal-property, and loss-of-use sections; its Coverage A and Coverage C limits are structurally related ([HO-5 Coverage A, A.1–A.10](../../../forms/HO/MS/HO-5/2022-06.md#L107-L177); [Coverage C, C.1–C.2](../../../forms/HO/MS/HO-5/2022-06.md#L257-L263)). Product fit is therefore more demanding than simply having a dwelling and personal property.

**Limits and protection.** Rule 120 requires Coverage A of at least **$300,000** and no more than **$2,500,000**. A submission below $300,000 is declined; a submission above $2,500,000 is referred. Protection class must not exceed **6**; a higher class is referred ([Rules 120.A–120.C](../../../manuals/underwriting/manual.md#L727-L741)). Do not lower or reshape the requested value to retain an otherwise ineligible submission.

**Occupancy and use.** Accept only owner occupancy. Refer rental activity, short-term guest or transient use, vacancy, construction, major renovation, unrepaired damage, material roof deterioration, unresolved water intrusion, foundation concerns, unsafe electrical or heating conditions, and solid-fuel or uncontrolled fuel-storage exposures ([Rules 120.D–120.Q](../../../manuals/underwriting/manual.md#L743-L799)). Business, agricultural, livestock, aggressive-animal, pool, trampoline, and other material liability exposures are also referral conditions under Rules 120.R–120.X ([manual Rules 120.R–120.X](../../../manuals/underwriting/manual.md#L801-L847)).

**Declination boundary.** The clear numeric decline boundary is Coverage A below $300,000. Other Rule 120 conditions use referral or “do not accept without review” language; they do not authorize an automatic policy-coverage conclusion.

### HO-4 — tenant contents and loss-of-use placement

**Product fit.** Evaluate HO-4 for a resident tenant's personal property and related tenant exposure, not for insuring the dwelling structure. The current HO-4 form expressly provides no Coverage A and no amount of insurance for the dwelling ([HO-4 Coverage A, A.1–A.3](../../../forms/HO/MS/HO-4/2021-10.md#L67-L75)); its Coverage C insures personal property for which the insured has an insurable interest ([HO-4 Coverage C, C.1](../../../forms/HO/MS/HO-4/2021-10.md#L193-L199)). Do not manufacture a Coverage A limit or use HO-4 as a substitute for a dwelling form.

**Occupancy and interest.** Rule 130 requires a tenant-occupied private residence and a clear insurable interest in the contents. Refer transient, business-related, unclear, shared, rooming, boarding, sublet, or association-managed occupancy that is not confirmed ([Rules 130.A–130.B and 130.H–130.K](../../../manuals/underwriting/manual.md#L1077-L1139); [Rules 130.T–130.U](../../../manuals/underwriting/manual.md#L1191-L1201)). Confirm that the applicant is the resident tenant and responsible for the contents.

**Location, condition, and limits.** Protection class above **9** is referred, and the residence must have a complete identifiable mailing address ([Rules 130.C–130.D](../../../manuals/underwriting/manual.md#L1113-L1123)). Vacancy is a decline; uncertain or ending occupancy is referred. The applicant's non-primary or inconsistent tenant use is referred, and unlawful use is declined ([Rules 130.E–130.G](../../../manuals/underwriting/manual.md#L1091-L1117)). Rule 130.S requires review of the requested Coverage D relationship to Coverage A for consistency; because the form provides no Coverage A, this is a consistency check—not a dwelling-limit threshold ([manual Rule 130.S](../../../manuals/underwriting/manual.md#L1183-L1189)).

**Construction and condition.** Refer a building under construction, renovation, or major repair; decline when it is not suitable for normal tenant occupancy. Also refer visible unrepaired damage, water intrusion or dampness, and unsafe core building systems; decline when the condition creates an unacceptable fire or water exposure ([Rules 130.V–130.Z](../../../manuals/underwriting/manual.md#L1201-L1239)).

### HO-6 — condominium unit-owner placement

**Product fit.** Evaluate HO-6 for a legally established condominium unit used as a private residence by the named insured. Coverage A is for building property the unit owner owns or is legally responsible for, including attached fixtures and permanently installed components ([HO-6 Coverage A, A.1–A.4](../../../forms/HO/MS/HO-6/2023-02.md#L78-L88)). The association's master policy and governing documents therefore matter to the product fit, but the underwriting rule is not authority to rewrite either contract.

**Limits.** Rule 140 accepts Coverage A only from **$5,000 through $250,000**, inclusive. Document the selected limit and its support; a requested limit outside that range is not an ordinary bind and requires the applicable underwriting disposition ([Rule 140.A](../../../manuals/underwriting/manual.md#L1295-L1301)).

**Ownership, occupancy, and association.** Confirm insurable interest, condominium status, named-insured private residential use, completed residential structure, association master coverage, and the unit owner's repair responsibility. Refer primarily business use, transient rental, nonresident ownership without regular residential use, non-condominium ownership interests, substantial renovation or structural alteration, unavailable or disputed master coverage, and a Coverage A request inconsistent with repair responsibility ([Rules 140.B–140.L and 140.P–140.T](../../../manuals/underwriting/manual.md#L1299-L1411)).

**Declination boundary.** Lodging or guest accommodation used primarily as the unit's purpose is declined. A unit under active construction without regular residential occupancy is also declined; other construction and condition concerns are referred ([Rules 140.G and 140.M](../../../manuals/underwriting/manual.md#L1325-L1333); [Rules 140.K–140.M](../../../manuals/underwriting/manual.md#L1359-L1371)).

### DP-3 — dwelling-property placement

**Product fit.** Evaluate DP-3 for a lawful residential dwelling-property exposure, including a residence-premises exposure with rental-value characteristics, when the risk satisfies Rule 150. The current form includes Coverage D for fair rental value of a rented part of the residence premises when a covered loss makes that part unfit for residential use ([DP-3 Coverage D, D.1–D.5](../../../forms/DP/MS/DP-3/2026-01.md#L696-L725)). This product fit does not bypass an HO-3, HO-5, HO-4, or HO-6 referral.

**Limits and valuation.** Coverage A must be at least **$75,000**. A request above **$750,000** requires referral approval. Require a supportable replacement-cost estimate and refer conflicting or unsupported valuation ([Rules 150.E–150.G](../../../manuals/underwriting/manual.md#L1643-L1657)). The DP-3 form itself describes Coverage A as dwelling property and limits payment to the amount needed to repair or replace covered property; those form mechanics do not change the manual's authority thresholds ([DP-3 Coverage A, A.1–A.3](../../../forms/DP/MS/DP-3/2026-01.md#L154-L169)).

**Occupancy, use, and condition.** Require lawful residential occupancy and an insurable interest. Refer unclear or intermittent occupancy, inadequate care, active vacancy concerns, renovation or substantial repair, unrepaired loss, impaired protection or access, business, farming, agricultural, transient, lodging, boarder, or roomer exposures ([Rules 150.A–150.D and 150.N–150.Q](../../../manuals/underwriting/manual.md#L1621-L1643); [Rules 150.AE–150.AI](../../../manuals/underwriting/manual.md#L1801-L1831)). Refer structural distress, roof or plumbing problems, unsafe electrical systems, moisture, flood or drainage history, unusual construction, manufactured or modular construction, and incomplete construction until the condition is verified and acceptable ([Rules 150.H–150.M and 150.AP–150.AS](../../../manuals/underwriting/manual.md#L1661-L1719); [Rules 150.AP–150.AS](../../../manuals/underwriting/manual.md#L1865-L1889)).

**Declination boundary.** Rule 150 expressly declines property consisting solely of land or a site without an eligible dwelling exposure. Other out-of-appetite or unresolved conditions are referral matters unless an authorized review determines that the risk must be declined ([Rule 150.AR](../../../manuals/underwriting/manual.md#L1879-L1883); [Rules 150.BB–150.BC](../../../manuals/underwriting/manual.md#L1939-L1951)).

## Coverage A and product-selection quick reference

| Product | Coverage A underwriting boundary | Primary occupancy / property fit | Key disposition boundary |
| --- | --- | --- | --- |
| **HO-3** | Minimum **$150,000**; above **$1,500,000** refer | Owner-occupied dwelling used as the insured's residence | Unlawful occupancy or use: decline; tenant, transient, commercial, unusual construction, and adverse condition: refer |
| **HO-5** | Minimum **$300,000**; maximum **$2,500,000** | Owner-occupied personal residence; protection class 6 or better | Below $300,000: decline; above $2,500,000 or adverse occupancy, construction, condition, or liability: refer |
| **HO-4** | **No Coverage A** under the form; no dwelling limit | Resident tenant's contents at a private primary residence | Vacancy and unlawful use: decline; unclear tenancy, shared/sublet/business use, and unsuitable condition: refer or decline as stated in Rule 130 |
| **HO-6** | **$5,000–$250,000**, inclusive | Named-insured owner of a completed condominium unit used as a private residence | Primary lodging or active construction without regular occupancy: decline; ownership, association, repair-responsibility, and condition issues: refer |
| **DP-3** | Minimum **$75,000**; above **$750,000** requires referral approval | Lawful residential dwelling-property exposure, including supported rental-value exposure | Land-only property: decline; valuation, occupancy, construction, use, and condition concerns: refer |

The table is a selection summary, not a replacement for the numbered rules. Record the requested and accepted limit, the verified occupancy and use, construction and condition evidence, and the disposition of every referral. For product-specific loss, occupancy, and prior-loss handling, continue to [Liability, Losses, and Occupancy](./liability-losses-and-occupancy.md). For form dependencies, see [DP-3](../../coverage/forms/dp-3.md), [HO-3](../../coverage/forms/ho-3.md), [HO-4](../../coverage/forms/ho-4.md), [HO-5](../../coverage/forms/ho-5.md), and [HO-6](../../coverage/forms/ho-6.md).

## Underwriting record requirements

Before binding or declining, retain enough evidence to reproduce the decision:

1. **Product rationale:** why the selected line matches the property, insured interest, occupancy, and use.
2. **Limit support:** requested and accepted Coverage A, or the relevant HO-4 Coverage C / Coverage D analysis; valuation support and any authority approval.
3. **Occupancy and use:** who occupies the premises, whether it is primary, tenant, seasonal, rented, transient, business, or otherwise mixed.
4. **Construction and condition:** predominant wall construction, roof and systems condition, active work, access, protection class, and any inspection or photograph relied upon.
5. **Disposition:** bind within authority, refer with the reason and approval, or decline with the specific manual basis. Never describe a manual referral or declination as a policy exclusion, and never promise that underwriting acceptance changes the form's coverage.
