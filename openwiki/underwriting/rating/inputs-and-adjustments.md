---
type: underwriting-guidance
title: Rating Inputs and Adjustments
description: Internal reference for the property facts, evidence gates, deductible treatment, credits, surcharges, endorsements, and state-exception controls used before releasing a homeowners or dwelling rating. It separates rating-plan inputs from policy coverage and requires referral when material facts or support are unresolved.
tags: [underwriting, rating, property-risk, deductibles, mitigation, state-exceptions]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-25d651d4a45fc0fd8ab047e2
    resource: repo://forms/HO/MS/HO-5/2022-06.md
  - id: openwiki-source-add01ee6690ea277c5253419
    resource: repo://manuals/rating/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Rating Inputs and Adjustments

This page describes **internal rating and underwriting guidance**, not policy coverage, a coverage interpretation, or state regulation. The underwriting manual says to use its direction for acceptance and referral, not to alter coverage, and to apply it before binding.[[Underwriting Manual, Rules 100.A–100.E](../../../manuals/underwriting/manual.md#L9-L35)] The rating manual is a reference for material inputs and adjustments; the applicable policy form, endorsement, and law remain separate sources of authority.

## Operating sequence

Use this order for a new quote, rewrite, endorsement, or renewal review:

```mermaid
flowchart TD
  A["Collect complete submission"] --> B["Verify location, occupancy, use, construction, age, roof, and protection"]
  B --> C{"Material fact or source conflict?"}
  C -->|"Yes"| D["Hold rating and refer"]
  C -->|"No"| E["Select form and establish valuation"]
  E --> F["Set limits and deductible treatment"]
  F --> G["Apply supported credits, surcharges, and endorsement charges"]
  G --> H{"Final file and system result consistent?"}
  H -->|"No"| D
  H -->|"Yes"| I["Release rating result"]
```

This flow reflects the manual’s requirements to hold incomplete submissions, verify material inputs, document sources, and refer unresolved conflicts before final rating.[[Rating Manual, Part 1](../../../manuals/rating/manual.md#L13-L90)]

### Minimum input record

Record the source of every material input and retain the submission image, intake record, valuation support, inspection, certificate, or other evidence used. At minimum, capture:

- **Risk identity and location:** named insured, insured location, complete address, and any normalization. Confirm the location before applying territory or protection treatment; conflicting location information is a referral issue.[[Rating Manual, Rules 1.A–1.D](../../../manuals/rating/manual.md#L17-L38)]
- **Occupancy and use:** owner occupied, tenant occupied, seasonal, vacant, or another clearly classified use; also record incidental business, short-term rental, room rental, or shared occupancy. Unclear or nonstandard use must be referred before the rating basis is finalized.[[Rating Manual, Rules 1.B and 1.H](../../../manuals/rating/manual.md#L21-L26)][[Rating Manual, Rule 1.AD](../../../manuals/rating/manual.md#L184-L190)]
- **Construction and protection:** construction class, dwelling age where material, protection class, and reliable fire-protection information. Mixed, unknown, materially altered, or location-inconsistent construction must not be guessed.[[Rating Manual, Rules 1.E–1.F and 1.V](../../../manuals/rating/manual.md#L39-L54)][[Rating Manual, Table 2](../../../manuals/rating/manual.md#L273-L283)]
- **Roof:** covering type, current condition, completed replacement or repair status, and the evidence’s relationship to the insured dwelling. Roof-related treatment requires current, property-specific evidence.[[Rating Manual, Rule 1.G](../../../manuals/rating/manual.md#L45-L50)][[Rating Manual, Part 8](../../../manuals/rating/manual.md#L4995-L5026)]
- **Form and transaction:** selected form, effective transaction, requested limits, endorsements, and any change that can alter eligibility. Form selection must follow property type, occupancy, and requested coverage, not a preferred premium result.[[Rating Manual, Rules 1.H–1.I](../../../manuals/rating/manual.md#L49-L62)] The source forms include HO-3 2024-03, HO-5 2022-06, and DP-3 2026-01; these are policy-form sources, not substitutes for rating-manual instructions.[[HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md#L1-L8)][[HO-5 2022-06](../../../forms/HO/MS/HO-5/2022-06.md#L1-L8)][[DP-3 2026-01](../../../forms/DP/MS/DP-3/2026-01.md#L1-L9)]

## Territory, construction, and base rate

1. Confirm the insured location and use the territory assigned to that location; do not substitute a nearby territory for convenience. Document the rating-system territory result and any approved override.[[Rating Manual, Rules 1.C–1.D](../../../manuals/rating/manual.md#L29-L38)]
2. Confirm construction and protection class from reliable evidence. The base-rate tables use territory, construction, and protection class together; for HO-3, Table 2 requires the assigned territory and selected base rate to be documented.[[Rating Manual, Table 2 Rules](../../../manuals/rating/manual.md#L273-L283)] Comparable tables exist for HO-5, HO-4/HO-6, and DP-3; use the table for the selected product rather than borrowing a rate from another form.[[Rating Manual, Table 3](../../../manuals/rating/manual.md#L1252-L1262)][[Rating Manual, Table 5](../../../manuals/rating/manual.md#L3210-L3220)]
3. Refer uncertain territory, mixed or unknown construction, and uncertain responding fire protection. A rate is not final merely because a system can produce a row; the source facts must support that row.[[Rating Manual, Rules 2.B–2.C](../../../manuals/rating/manual.md#L275-L281)][[Rating Manual, Rules 1.E and 1.V](../../../manuals/rating/manual.md#L39-L42)][[Underwriting Manual, Rule 300.K](../../../manuals/underwriting/manual.md#L4049-L4055)]

## Valuation and limits

Establish the replacement-cost estimate using approved carrier methodology and compare the dwelling limit with that estimate. Record valuation inputs, the resulting estimate, the selected limit, and the explanation or approval for any material variance.[[Rating Manual, Rules 1.J–1.K](../../../manuals/rating/manual.md#L63-L74)]

The underwriting manual separately requires reasonable market-value support for the dwelling limit and directs application of the eighty-percent condition when valuation support is incomplete; treat a valuation concern as an underwriting review item, not as permission to invent a limit.[[Underwriting Manual, Rules 110.BJ–110.BK](../../../manuals/underwriting/manual.md#L681-L693)] Special designs, custom features, historic properties, unusual construction, or energy equipment require enhanced valuation review or referral.[[Underwriting Manual, Rules 110.BL–110.BO](../../../manuals/underwriting/manual.md#L693-L711)]

Also identify detached or attached structures, additions, and unusual uses. Do not assume every structure shares the dwelling’s construction, use, roof condition, or rating treatment.[[Rating Manual, Rule 1.P](../../../manuals/rating/manual.md#L111-L117)][[Rating Manual, Part 12](../../../manuals/rating/manual.md#L8262-L8278)]

## Deductibles

### All other perils (AOP)

- Apply an AOP deductible of **at least $500**; reject an entry below that floor and document the correction.[[Rating Manual, Rules 6.A–6.B](../../../manuals/rating/manual.md#L4189-L4200)]
- Use only deductible options available in the rating system and the option applicable to the coverage package and risk location. Do not create a custom deductible or manually substitute a factor without underwriting authority.[[Rating Manual, Rules 6.D–6.G](../../../manuals/rating/manual.md#L4203-L4223)]
- Confirm the final deductible before applying its factor. If the deductible changes, recalculate; the factor must correspond to the final selection.[[Rating Manual, Rules 6.J and 6.M–6.R](../../../manuals/rating/manual.md#L4244-L4275)]
- Do not bind with an unresolved, waived, conflicting, or unsupported deductible. A waiver, below-floor request, or other exception requires controlled underwriting disposition.[[Rating Manual, Rules 6.K–6.L and 6.P](../../../manuals/rating/manual.md#L4252-L4267)]

### Peril-specific, catastrophe, and wind treatment

A separate catastrophe or peril deductible is not interchangeable with AOP. Apply the peril-specific deductible before AOP for the affected peril, confirm its applicability from the location and selected coverage, and do not apply it to excluded or unrelated coverage.[[Rating Manual, Rules 1.L–1.M](../../../manuals/rating/manual.md#L75-L86)][[Rating Manual, Rules 6.T–6.U and 6.AA–6.AF](../../../manuals/rating/manual.md#L4299-L4327)][[Rating Manual, Rules 6.BR–6.BT](../../../manuals/rating/manual.md#L4540-L4555)]

Wind deductible availability is controlled by approved system treatment and the manual’s ceiling/referral rules. Do not infer eligibility from property characteristics alone; revalidate it when location, occupancy, construction, protection, or territory changes.[[Rating Manual, Rules 6.Y–6.AJ](../../../manuals/rating/manual.md#L4337-L4382)] Mitigation credits do not replace or reduce deductible requirements; review the two adjustments independently.[[Rating Manual, Rule 9.W](../../../manuals/rating/manual.md#L5588-L5598)]

## Evidence-backed credits and surcharges

A credit is available only when the feature is installed, operational, attributable to the rated location and structure, and supported by current evidence. An applicant statement may identify a feature, but it is not enough where verification is available.[[Rating Manual, Rules 1.U and 1.AE](../../../manuals/rating/manual.md#L98-L105)][[Underwriting Manual, Rule 500.O](../../../manuals/underwriting/manual.md#L5937-L5948)] Never stack overlapping protective-device credits unless the rating logic permits it.[[Rating Manual, Rule 7.AM](../../../manuals/rating/manual.md#L4958-L4968)]

### Protective-device credit

The rating manual specifies a **15% central station discount** after qualifying protective-device evidence is validated. Verify that the device serves the insured location, is installed and operational, has an identified monitoring arrangement when monitoring is required, and remains active; remove or recalculate the credit when service is interrupted, the device is bypassed, or evidence becomes stale.[[Rating Manual, Rules 7.A–7.E](../../../manuals/rating/manual.md#L4647-L4678)][[Rating Manual, Rules 7.J–7.O](../../../manuals/rating/manual.md#L4688-L4720)][[Rating Manual, Rules 7.AJ–7.AK](../../../manuals/rating/manual.md#L4944-L4952)]

### Roof credit and surcharge

The manual specifies a **20% new-roof premium credit** only for completed replacement supported by evidence. Verify covering type, scope, location, and completion; a proposal, contract, localized patch, outbuilding replacement, or ambiguous repair is not completed dwelling replacement.[[Rating Manual, Rules 8.1–8.5](../../../manuals/rating/manual.md#L4995-L5040)]

Apply a roof surcharge only for a confirmed material condition indicating increased exposure, and refer active leakage, interior staining, missing/lifted/curled/cracked covering, structural irregularity, temporary protection, or other unresolved defects. Do not remove a surcharge until evidence establishes correction across the affected area.[[Rating Manual, Rules 8.6–8.7 and 8.12](../../../manuals/rating/manual.md#L5041-L5056)][[Rating Manual, Rules 8.19–8.26](../../../manuals/rating/manual.md#L5111-L5168)] Roof condition rating is separate from any policy roof valuation or loss-settlement provision; do not describe one as the other.[[Rating Manual, Rule 8.30](../../../manuals/rating/manual.md#L5173-L5187)]

### Wind mitigation credit

The rating manual specifies a **35% opening-protection credit** when verified protection meets carrier requirements. Review the rated structure’s exterior doors, windows, garage-door glazing, removable-panel hardware, impact-resistant glazing, and roof openings or skylights when applicable. Evidence must identify the protected opening, show installed—not merely planned or stored—protection, and be attributable to the rated address.[[Rating Manual, Rules 9.A–9.D](../../../manuals/rating/manual.md#L5387-L5414)][[Rating Manual, Rules 9.E–9.M](../../../manuals/rating/manual.md#L5415-L5472)]

Do not credit incomplete, damaged, inaccessible, decorative, mismatched, or stale protection, and do not extend dwelling credit to detached or unrated property. Resolve conflicts between inspection reports, photographs, contractor statements, and applicant descriptions before applying the credit.[[Rating Manual, Rules 9.P–9.V](../../../manuals/rating/manual.md#L5490-L5560)][[Rating Manual, Rules 9.AA–9.AD](../../../manuals/rating/manual.md#L5600-L5628)]

## Endorsement factors and premium basis

Use the applicable endorsement row in **Table 10 — Endorsement Premiums** only after confirming that the endorsement description, risk characteristics, and rating basis match. The table includes flat and limit-based premium bases; where specified, the factor is applied to premium developed before that adjustment. Document the endorsement and selected premium, and refer a mismatch rather than selecting the most favorable row.[[Rating Manual, Rules 10.A–10.B](../../../manuals/rating/manual.md#L5869-L5889)] Examples in the table include water backup, roof-surfacing actual-cash-value treatment, ordinance or law, scheduled personal property, earthquake, identity fraud, and windstorm-or-hail percentage deductible options.[[Rating Manual, Table 10](../../../manuals/rating/manual.md#L5887-L5905)]

This is a rating instruction only. Whether an endorsement changes coverage, and what the applicable form says, must be determined from the issued form and endorsement—not inferred from the premium table.

## State-exception controls

Apply only the state-exception treatment applicable to the risk and transaction. Part 12 requires verification of the named insured, risk location, occupancy, construction class, dwelling use, eligible territory, and wind exposure before applying state-specific treatment.[[Rating Manual, Rules 12.A–12.I](../../../manuals/rating/manual.md#L8155-L8190)] The state-exception page lists, among other controls, a **45% opening-protection credit**, **10% new-roof discount**, and **10% central station discount**, each only when acceptable verification supports it; it also requires referral for coastal wind maximums, roof-age thresholds, deterioration, incomplete repairs, and interrupted protective-device service.[[Rating Manual, Rules 12.H–12.Y](../../../manuals/rating/manual.md#L8176-L8249)]

The same page includes a **15% earth-movement deductible when earthquake coverage applies**, subject to eligibility and underwriting approval for any alteration.[[Rating Manual, Rules 12.AA–12.AE](../../../manuals/rating/manual.md#L8249-L8261)] It also requires a confirmed replacement-cost basis, supported dwelling characteristics, and referral of incomplete valuation information.[[Rating Manual, Rules 12.AF–12.AH](../../../manuals/rating/manual.md#L8261-L8271)] Do not carry a state-exception credit or deductible into another state, form, peril, or transaction without confirming that the applicable rating-manual instruction supports it.

## File closeout and referral standard

Before releasing the rating result:

1. Reconcile the application, inspection, valuation, loss, location, and system data. Resolve or refer material conflicts; do not choose the most favorable source by assumption.[[Rating Manual, Rules 1.AO–1.AQ](../../../manuals/rating/manual.md#L251-L271)]
2. Confirm the final form, territory, construction, protection class, occupancy, valuation, limits, AOP and separate deductibles, credits, surcharges, endorsements, and any state exception.
3. Retain the evidence and record the reason for each applied or denied adjustment. Unsupported credits, guessed inputs, manual factor substitutions, and undocumented verbal approvals are not acceptable.[[Underwriting Manual, Rules 100.H–100.J and 100.V–100.X](../../../manuals/underwriting/manual.md#L31-L47)][[Rating Manual, Rule 1.AP](../../../manuals/rating/manual.md#L263-L271)]
4. Refer before binding when a material input is missing, stale, conflicting, outside authority, or not supported by an approved system option. Binding authority and eligibility pages may impose additional constraints; this page does not replace them.
