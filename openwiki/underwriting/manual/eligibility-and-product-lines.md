---
type: underwriting-guidance
title: Eligibility and Product Lines
description: Manual eligibility guidance for selecting HO-3, HO-5, HO-4, HO-6, or DP-3 based on occupancy, construction and condition, protection class, valuation limits, and product fit. Thresholds are underwriting controls, not policy coverage terms.
tags: [underwriting, eligibility, homeowners, dwelling-property, product-selection]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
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
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-a6e7a7f52df2ed58605a3898
    resource: repo://training/guidance-versus-contract.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Eligibility and Product Lines

This page is **underwriting guidance, not coverage**. Use it to select and evaluate a product; do not use it to add, remove, or interpret coverage. Guidance cannot change the contract, and a coverage decision must be based on the applicable form language and established facts ([guidance versus contract](../../../training/guidance-versus-contract.md)). The applicable policy form controls if this page and the form appear to differ.

The controlling underwriting source is the [Underwriting Manual](../../../manuals/underwriting/manual.md). Rules 110–150 provide the product-specific gates below; Rules 100 and 200 require reliable support, verification, and documentation. A referral is not an automatic coverage denial, and an underwriting threshold is not a policy exclusion or limitation unless the applicable contract separately says so.

## Select the product before applying thresholds

```mermaid
flowchart TD
    Start["Identify the actual occupancy and property interest"] --> Owner{"Owner occupied residence?"}
    Owner -->|"Yes"| Unit{"Condominium unit?"}
    Unit -->|"Yes"| HO6["Evaluate HO-6"]
    Unit -->|"No"| Choice["Evaluate HO-3 or HO-5"]
    Owner -->|"No"| Tenant{"Resident tenant and contents exposure?"}
    Tenant -->|"Yes"| HO4["Evaluate HO-4"]
    Tenant -->|"No"| DP3["Evaluate DP-3 only if lawful residential dwelling fit"]
    Choice --> Thresholds["Apply product limits, protection class, condition, and use rules"]
    HO6 --> Thresholds
    HO4 --> Thresholds
    DP3 --> Thresholds
    Thresholds --> Decision["Accept, refer, or decline and document the basis"]
```

*This flow summarizes the product-fit sequence; the cited manual rules control each branch and threshold.*

Start with the exposure, not the requested form:

- **HO-3 — Homeowners 3 Special Form:** Use for an owner-occupied dwelling used as the insured’s residence. Rule 110 requires owner occupancy and treats tenant, roomer, boarder, transient, commercial, and unlawful uses as referral or decline conditions. The 2024-03 form describes the residence premises as where the insured resides and applies Coverage A to residential use ([HO-3 form](../../../forms/HO/MS/HO-3/2024-03.md#L38-L106); [Rule 110](../../../manuals/underwriting/manual.md#L315-L371)).
- **HO-5 — Homeowners 5 Comprehensive Form:** Use for the more selective comprehensive-form owner-occupied placement. Rule 120 requires owner occupancy, no rental or transient use, active occupancy, and no construction, major renovation, or unrepaired damage without review. The form identifies itself as the Comprehensive Form and applies residence-premises property coverage subject to its terms ([HO-5 form](../../../forms/HO/MS/HO-5/2022-06.md#L1-L25); [Rule 120](../../../manuals/underwriting/manual.md#L725-L765)).
- **HO-4 — Homeowners 4 Contents Broad Form:** Use for a resident tenant’s personal-property exposure, not for the building. Rule 130 requires tenant occupancy in a private residence and rejects vacancy; the 2021-10 form expressly provides no Coverage A for the dwelling and insures covered property only to the insured’s interest ([HO-4 form](../../../forms/HO/MS/HO-4/2021-10.md#L1-L20), [HO-4 Coverage A](../../../forms/HO/MS/HO-4/2021-10.md#L78-L90); [Rule 130](../../../manuals/underwriting/manual.md#L1075-L1111)).
- **HO-6 — Homeowners 6 Unit-Owners Form:** Use for a legally established condominium unit used as a private residence by the named insured. Confirm the association’s master coverage and the unit owner’s repair responsibility before selecting Coverage A. The form applies Coverage A to building property the unit owner owns or is legally responsible for, not property solely belonging to the association ([HO-6 form](../../../forms/HO/MS/HO-6/2023-02.md#L1-L18); [HO-6 Coverage A](../../../forms/HO/MS/HO-6/2023-02.md#L78-L96); [Rule 140](../../../manuals/underwriting/manual.md#L1293-L1365)).
- **DP-3 — Dwelling Property 3 Special Form:** Use for an eligible dwelling-property exposure with lawful residential occupancy, an insurable interest, sound construction, and supportable valuation. Do not infer that DP-3 automatically accepts a rental, vacant, seasonal, transient, business, or agricultural risk: Rule 150 separately requires review or referral for those conditions. The form covers the described dwelling at the residence premises and defines that premises principally as a private residence ([DP-3 form](../../../forms/DP/MS/DP-3/2026-01.md#L1-L45), [DP-3 definitions and Coverage A](../../../forms/DP/MS/DP-3/2026-01.md#L62-L175); [Rule 150](../../../manuals/underwriting/manual.md#L1619-L1715)).

A request that does not fit one product should be referred rather than forced into another. For example, HO-4 is not a substitute for dwelling coverage, HO-6 is not a substitute for a whole-building homeowners form, and DP-3 is not a shortcut around occupancy or condition review.

## Product-specific thresholds

The following are **manual eligibility thresholds**. They govern accept, refer, or decline authority; they do not describe the amount or scope the policy will pay.

| Product | Coverage A limit control | Protection class control | Occupancy and product gate |
| --- | --- | --- | --- |
| **HO-3** | Accept at or above **$150,000**; refer above **$1,500,000** ([Rule 110.A–B](../../../manuals/underwriting/manual.md#L315-L329)). | Refer above **class 8** ([Rule 110.C](../../../manuals/underwriting/manual.md#L329-L333)). | Owner-occupied residence only; refer tenant, roomer, boarder, transient, or commercial use; decline unlawful use ([Rule 110.D–J](../../../manuals/underwriting/manual.md#L335-L371)). |
| **HO-5** | Accept from **$300,000 through $2,500,000**; below the floor is declined and above the ceiling is referred ([Rule 120.A–B](../../../manuals/underwriting/manual.md#L725-L739)). | Accept only through **class 6**; refer outside that requirement ([Rule 120.C](../../../manuals/underwriting/manual.md#L739-L743)). | Owner-occupied insured location; refer rental, transient, vacant, construction, or major-renovation risks ([Rule 120.D–I](../../../manuals/underwriting/manual.md#L745-L797)). |
| **HO-4** | No Coverage A dwelling limit is selected under this contents form. Review Coverage D as a percentage of Coverage A only as a consistency check under Rule 130.S; this is not a dwelling-limit floor ([HO-4 Coverage A](../../../forms/HO/MS/HO-4/2021-10.md#L78-L90); [Rule 130.S](../../../manuals/underwriting/manual.md#L1187-L1191)). | Refer above **class 9** ([Rule 130.C](../../../manuals/underwriting/manual.md#L1081-L1089)). | Resident tenant using the premises as a private primary residence; decline vacancy; refer secondary/intermittent, sublet, undisclosed shared, or materially business use ([Rule 130.A, E–K](../../../manuals/underwriting/manual.md#L1077-L1129)). |
| **HO-6** | Accept Coverage A from **$5,000 through $250,000**, inclusive ([Rule 140.A](../../../manuals/underwriting/manual.md#L1293-L1301)). The form’s separate **80%** replacement-cost threshold is a contract loss-settlement condition, not a manual eligibility floor ([HO-6 form](../../../forms/HO/MS/HO-6/2023-02.md#L78-L86)). | Rule 140 does not state a product-specific protection-class ceiling; apply the general verification and referral controls in Rule 200.AA and document the determination ([Rule 200.AA](../../../manuals/underwriting/manual.md#L2121-L2127)). | Legally established condominium unit, private residential use by named insured; refer transient rental, nonresident/no regular use, lodging, business, or substantial renovation; confirm master policy and repair responsibility ([Rule 140.C–R](../../../manuals/underwriting/manual.md#L1305-L1375)). |
| **DP-3** | Require at least **$75,000**; refer above **$750,000** without approval ([Rule 150.E–F](../../../manuals/underwriting/manual.md#L1651-L1665)). | Rule 150 does not state a product-specific protection-class ceiling; verify protection class and refer unsupported classifications under Rule 200.AA ([Rule 200.AA](../../../manuals/underwriting/manual.md#L2121-L2127)). | Lawful residential occupancy, insurable interest, sound construction, and serviceable condition; refer unclear occupancy, vacancy/unoccupancy, seasonal/intermittent occupancy, transient/lodging, business, agricultural, and nonresidential outbuilding exposures ([Rule 150.A–D, N–Q, AE–AI](../../../manuals/underwriting/manual.md#L1619-L1651), [Rule 150.N–Q](../../../manuals/underwriting/manual.md#L1717-L1741), [Rule 150.AE–AI](../../../manuals/underwriting/manual.md#L1823-L1863)). |

### Valuation thresholds are not coverage promises

Rules 110 and 150 require valuation support and review of the **80% condition** when information is incomplete or when establishing dwelling valuation ([Rule 110.BJ–BK](../../../manuals/underwriting/manual.md#L585-L593); [Rule 150.BC–BD](../../../manuals/underwriting/manual.md#L1981-L1993)). Treat that as an underwriting valuation control. It does not guarantee replacement-cost settlement. The applicable form, endorsements, loss-settlement provisions, and facts control coverage. For HO-6 in particular, the form states its own 80% replacement-cost threshold ([HO-6 Coverage A](../../../forms/HO/MS/HO-6/2023-02.md#L78-L86)); do not rewrite that contract rule as an underwriting limit.

The DP-3 form likewise contains its own Coverage A payment and loss-settlement language ([DP-3 Coverage A](../../../forms/DP/MS/DP-3/2026-01.md#L154-L175)). Do not use the form’s wording to change the DP-3 manual floor or referral ceiling in the table.

## Common construction, condition, and protection review

A product fit does not overcome a property hazard. Across the products, review:

1. **Construction and condition.** Confirm construction information, sound condition, roof and foundation condition, electrical and heating systems, plumbing, maintenance, and any active or unrepaired damage. The product rules make these conditions acceptance or referral issues: HO-3 ([Rule 110.K–Z](../../../manuals/underwriting/manual.md#L371-L459)), HO-5 ([Rule 120.H–Q](../../../manuals/underwriting/manual.md#L765-L821)), HO-4 ([Rule 130.V–AA](../../../manuals/underwriting/manual.md#L1201-L1239)), HO-6 ([Rule 140.K–O, U–AN](../../../manuals/underwriting/manual.md#L1333-L1357), [Rule 140.U–AN](../../../manuals/underwriting/manual.md#L1417-L1491)), and DP-3 ([Rule 150.D, H–M, Q–T](../../../manuals/underwriting/manual.md#L1635-L1651), [Rule 150.H–M](../../../manuals/underwriting/manual.md#L1681-L1715), [Rule 150.Q–T](../../../manuals/underwriting/manual.md#L1733-L1771)).
2. **Protection class and emergency access.** Verify the reported class with reliable location and protection information; do not rely on an unsupported applicant statement. Review access, water supply, and response conditions when material. Rule 200.AA requires referral when the class cannot be supported, and Rule 200.AB–AD and AF address access, water supply, and response capability ([Rule 200.AA–AF](../../../manuals/underwriting/manual.md#L2121-L2167)).
3. **Construction records.** Apply predominant exterior-wall construction and resolve incomplete or conflicting descriptions before taking an underwriting position ([Rule 200.A–B](../../../manuals/underwriting/manual.md#L2018-L2031)). Maintain the evidence and final determination for both construction and protection class; unresolved material discrepancies must be referred before binding or renewal ([Rule 200.AO](../../../manuals/underwriting/manual.md#L2201-L2209)).
4. **High-limit review.** When Coverage A exceeds **$750,000**, Rule 200.F requires a wind-mitigation inspection before final underwriting action ([Rule 200.F](../../../manuals/underwriting/manual.md#L2041-L2047)). This cross-product inspection control does not replace a product’s own limit ceiling or referral rule.
5. **Roof-age controls.** A roof age at or above **15 years** requires inspection findings before binding, and at or above **25 years** is declined under Rule 210.A–B ([Rule 210.A–B](../../../manuals/underwriting/manual.md#L2213-L2223)). These are manual controls; they are not statements about whether a form covers a roof loss.

## Bind, refer, or decline

- **Bind/accept** only after the product fit, applicable limit range, occupancy, condition, and protection information are supported. Rule 100.AE requires verification before crediting protective features, Rule 100.AH requires unresolved material occupancy, maintenance, or condition concerns to be referred, and Rule 100.AX requires the Manual to be followed unless authorized carrier direction applies ([Rules 100.AE, 100.AH, 100.AX](../../../manuals/underwriting/manual.md#L191-L213), [Rules 100.AH, 100.AX](../../../manuals/underwriting/manual.md#L213-L320)).
- **Refer** when the rule says refer, when a limit exceeds authority, when protection class or construction cannot be verified, or when facts conflict. Do not solve a referral by changing the requested limit, describing a different occupancy, or relying on an unsupported protective feature. Record the source, issue, authority, and disposition ([Rule 200.AA, AO](../../../manuals/underwriting/manual.md#L2121-L2127), [Rule 200.AO](../../../manuals/underwriting/manual.md#L2201-L2209)).
- **Decline** where the rule expressly requires decline—such as HO-3 unlawful use, HO-4 vacancy, or HO-5 Coverage A below its floor—or where the risk remains outside the applicable product eligibility after review. Record the facts and rule supporting the decision ([Rule 110.J, BP](../../../manuals/underwriting/manual.md#L367-L371), [Rule 120.A, BF](../../../manuals/underwriting/manual.md#L725-L733), [Rule 130.E, AJ](../../../manuals/underwriting/manual.md#L1099-L1107), [Rule 150.AR, BB](../../../manuals/underwriting/manual.md#L1885-L1901)).

The underwriting file should show the product considered, occupancy and ownership, Coverage A or contents-limit rationale, construction and condition evidence, protection-class source, any referral or approval, and the final disposition. That record supports consistent eligibility handling; it does not amend the policy or decide a future claim.
