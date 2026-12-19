---
type: underwriting-guidance
title: Louisiana Homeowners Appetite Guideline
description: Carrier underwriting guidance for Louisiana homeowners risks, with focused handling for roof condition, wind and hail, water backup, prior losses, referrals, and delegated authority. Separates internal appetite rules from Louisiana regulation and the issued policy contract.
tags: [underwriting, homeowners, Louisiana, roof, wind, water, prior-losses, authority]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-53b0fcac982bbc589328cd99
    resource: repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md
  - id: openwiki-source-1fa05a0fd929d1f05f011dff
    resource: repo://forms/HO/LA/HO-01-17/2020-09.md
  - id: openwiki-source-1a23ac5f105f70e05c6ce688
    resource: repo://guidelines/appetite/la-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---
# Louisiana Homeowners Appetite Guideline

## Purpose and boundary

This page summarizes the carrier's internal Louisiana homeowners appetite. It is a selection and referral guide, not a policy, endorsement, binder, or coverage grant. The declarations, insuring agreement, exclusions, conditions, endorsements, and applicable law control the policy relationship; the carrier guide must not alter them ([H.0.1–H.0.4](../../../guidelines/appetite/la-homeowners.md#L16-L30), [H.0.22](../../../guidelines/appetite/la-homeowners.md#L94-L96)).

Use the guideline to decide whether the presented risk is in appetite, needs documented referral, or should not be bound. Evaluate the submission as presented, resolve material inconsistencies, and record the basis for acceptance, referral, or declination ([H.0.5–H.0.8](../../../guidelines/appetite/la-homeowners.md#L31-L43), [H.0.18–H.0.21](../../../guidelines/appetite/la-homeowners.md#L82-L93)).

```mermaid
flowchart TD
    Start["Receive Louisiana homeowners submission"] --> Facts["Verify property, occupancy, roof, wind, water, and prior-loss facts"]
    Facts --> Coverage["Check Coverage A and requested terms"]
    Coverage --> Authority{"Within delegated authority?"}
    Authority -->|"No"| Refer["Refer with complete and balanced facts"]
    Authority -->|"Yes"| Roof{"Roof and current condition eligible?"}
    Roof -->|"No"| Decline["Do not bind or decline"]
    Roof -->|"Unclear"| Refer
    Roof -->|"Yes"| Storm{"Wind or hail requirements satisfied?"}
    Storm -->|"No or unclear"| Refer
    Storm -->|"Yes"| Losses{"Prior-loss review clear?"}
    Losses -->|"Referral trigger or unresolved damage"| Refer
    Losses -->|"Yes"| Bind["Bind only approved terms and document basis"]
    Refer --> Decision["Bind only after documented authorized decision"]
```

*This flow summarizes the carrier’s underwriting sequence; it does not create coverage or replace the applicable authority rules.*

## Carrier appetite: property and roof

### Baseline property fit

The carrier may consider qualifying owner-occupied, seasonal, and secondary residences when they are maintained and protected against preventable loss. Vacant, prolonged-neglect, uninhabitable, materially incomplete, or materially restored dwellings should be declined or referred. Occupancy, use, construction, exterior integrity, and unresolved hazards must fit a personal residential exposure ([H.1.3–H.1.11](../../../guidelines/appetite/la-homeowners.md#L105-L133), [H.1.61–H.1.65](../../../guidelines/appetite/la-homeowners.md#L377-L393)).

The carrier’s general Coverage A appetite is **$125,000 minimum to $750,000 maximum**. This is an internal eligibility range; it is distinct from the individual underwriter’s lower delegated authority described below ([H.1.1–H.1.2](../../../guidelines/appetite/la-homeowners.md#L98-L104)).

### Roof gate

A roof must be serviceable, free of unresolved damage, and evaluated as a complete system, including covering, flashing, penetrations, drainage, and visible supporting components. The carrier’s roof-age ceiling is **20 years**: a risk is outside appetite when roof age is at or above 20 years. Establish age from reliable evidence when the applicant cannot identify the installation period; a partial repair does not establish the age of the whole roof ([H.2.1–H.2.8](../../../guidelines/appetite/la-homeowners.md#L398-L429)).

Refer or do not bind when the roof has missing, loose, curled, cracked, brittle, or deteriorated covering; temporary or widespread patching; active leakage, water entry, or roof-attributed interior staining; sagging or deck deterioration; exposed underlayment or deck; defective flashing or penetrations; or obstructed/inadequate drainage. A prior roof claim does not prove that all damage was repaired, and unknown repair extent requires referral ([H.2.9–H.2.24](../../../guidelines/appetite/la-homeowners.md#L430-L520)). Record the evidence supporting the roof-age and condition decision and use the most adverse confirmed condition when information conflicts ([H.2.42–H.2.43](../../../guidelines/appetite/la-homeowners.md#L601-L608)).

## Wind and hail handling

For a Louisiana homeowners risk, confirm the wind and hail characteristics before offering terms and confirm that the roof is suitable for the exposure. Material roof alterations or repairs, unresolved storm damage, conflicting roof information, and active wind or hail damage require review before binding ([H.3.1–H.3.7](../../../guidelines/appetite/la-homeowners.md#L614-L647), [H.3.16–H.3.20](../../../guidelines/appetite/la-homeowners.md#L679-L701)).

A wind-mitigation inspection is required when **Coverage A exceeds $500,000**. An unavailable inspection is not satisfactory evidence of mitigation features; do not rely on verbal descriptions when material mitigation details remain uncertain ([H.3.3–H.3.5](../../../guidelines/appetite/la-homeowners.md#L620-L635), [H.3.31](../../../guidelines/appetite/la-homeowners.md#L739-L742)).

Apply and explain the windstorm or hail deductible shown in the applicable policy terms. The carrier guide says not to offer terms below the hurricane deductible floor or above the maximum named-storm deductible, to provide required notice before an increase takes effect, and not to describe the deductible as waived unless the policy says so ([H.3.8–H.3.14](../../../guidelines/appetite/la-homeowners.md#L648-L677)). These are carrier handling instructions; the contract controls whether and how the deductible applies.

## Water and water-backup handling

Water Backup coverage may be considered where the residence’s plumbing, drainage, and sewage systems appear maintainable. Ask about prior drain backup, sewer overflow, sump discharge, or septic events; identify the source and drainage arrangement; and distinguish backup through plumbing or drains from water entering through foundations, doors, roofs, exterior openings, or other surface-water routes ([H.4.1–H.4.10](../../../guidelines/appetite/la-homeowners.md#L761-L819)). Repeated backup losses at the same residence require additional underwriting review.

The carrier guide is not a coverage grant. The Louisiana homeowners form excludes loss caused by sewer, drain, or sump backup and separately excludes flood, surface water, waves, tidal water, overflow, and storm surge; apply the issued form and any applicable endorsement rather than inferring coverage from an appetite discussion ([HO-01-17/2020-09.md#L563-L571](../../../forms/HO/LA/HO-01-17/2020-09.md#L563-L571)).

## Prior-loss referral

Obtain available prior-loss information before binding. Refer an account with **two paid property claims within the prior five years**, and do not bind a referred account until underwriting issues a documented decision ([H.5.1–H.5.3](../../../guidelines/appetite/la-homeowners.md#L967-L980)). Review every reported property loss—paid, closed without payment, or open—for cause, location, damaged property, repair status, and whether the event indicates a continuing condition ([H.5.4–H.5.8](../../../guidelines/appetite/la-homeowners.md#L981-L1005)).

Always give focused review to repeated water damage, seepage, leakage, backup, overflow, plumbing failure, roof damage or leakage, and repeated weather losses. Request repair confirmation; do not treat a closed claim as proof of repair. Refer incomplete, temporary, cosmetic, unsupported, unexplained, or conflicting repair information, and do not bind an open claim at the insured location without underwriting approval ([H.5.9–H.5.20](../../../guidelines/appetite/la-homeowners.md#L1006-L1060), [H.5.24–H.5.31](../../../guidelines/appetite/la-homeowners.md#L1074-L1111)).

## Authority and referral protocol

The individual underwriter may bind only when the requested coverage is within delegated authority. The Louisiana guide sets **$500,000 Coverage A line authority**; a request above that amount must be referred, and the requested limit must not be reduced merely to evade referral ([H.7.1–H.7.5](../../../guidelines/appetite/la-homeowners.md#L1370-L1390)). The general appetite maximum of $750,000 therefore does not mean every underwriter may bind up to $750,000.

Refer endorsements that change the exposure beyond granted authority, any exception to a stated underwriting rule, unresolved underwriting conditions, material inspection concerns, prior-loss concerns outside delegated authority, and special handling not expressly authorized. Do not waive eligibility requirements, alter the risk description to avoid referral, or bind based on an anticipated future correction ([H.7.6–H.7.10](../../../guidelines/appetite/la-homeowners.md#L1391-L1418), [H.7.18–H.7.26](../../../guidelines/appetite/la-homeowners.md#L1450-L1477)).

A referral is not approval. Submit complete, balanced information—including unfavorable facts—then bind only after documented approval addresses the requested terms and conditions. Do not treat silence as approval, and document the authority basis and referral outcome ([H.7.11–H.7.17](../../../guidelines/appetite/la-homeowners.md#L1419-L1449), [H.7.27–H.7.35](../../../guidelines/appetite/la-homeowners.md#L1478-L1525)).

## Separate the three decision layers

### Carrier constraints

The thresholds and referral triggers on this page—Coverage A range, roof-age ceiling, roof-condition gates, wind-mitigation inspection trigger, prior-loss trigger, and delegated authority ceiling—are **carrier underwriting constraints**. They govern whether the carrier will consider or bind the submission and who must approve it. They do not create, remove, or interpret policy coverage.

### Louisiana regulation and manual controls

Louisiana requirements and state-specific manual controls are separate from carrier appetite. Bulletin LDI-2020-07 requires clear, accurate, policy-consistent hurricane-deductible and named-storm disclosures; the disclosure must be provided before binding when offered coverage has a hurricane deductible and at renewal when the deductible continues or changes ([B.1.1–B.1.7](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L15-L27), [B.2.1–B.2.10](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L63-L80)).

For named-storm administration, the bulletin requires written procedures identifying the information source and consistent application, and it says the period continues for **72 hours** after the named-storm designation ends ([B.2.21–B.2.25](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L107-L115), [B.3.20–B.3.22](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L219-L223)). A windstorm-deductible increase requires advance written notice at least **30 days** before it takes effect ([B.3.4–B.3.7](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L185-L193)). These are Louisiana notice and administration requirements, not permission to change the policy.

The manual contains general controls and a Louisiana-specific override. Rule 210 calls for a roof inspection at **15 years or older** and a general decline at **25 years or older** ([210.A–210.D](../../../manuals/underwriting/manual.md#L2211-L2234)); however, Rule 540 is the Louisiana state exception: decline at **20 years or older**, bind Coverage A only within **$500,000** line-underwriter authority, and do not write Coverage A above **$750,000** ([540.A–540.C](../../../manuals/underwriting/manual.md#L7187-L7204)). For this Louisiana page, apply Rule 540’s state-specific ceiling and authority limits rather than the conflicting general Rule 210 age ceiling.

Rule 220 requires referral for unresolved water entry, active leakage or moisture, and unexplained or recurring water conditions; it also refers a sewer, drain, or sump backup risk and any water-backup request above **$25,000** ([220.A–220.C](../../../manuals/underwriting/manual.md#L2603-L2624), [220.T–220.X](../../../manuals/underwriting/manual.md#L2698-L2737)). Rule 310 independently makes open claims mandatory referrals and requires referral for roof damage or leakage, recurring water intrusion, unresolved plumbing leakage, and backup or sanitation concerns ([310.A–310.C](../../../manuals/underwriting/manual.md#L4413-L4430), [310.Y–310.AC](../../../manuals/underwriting/manual.md#L4600-L4640)).

### Contract terms

The issued Louisiana homeowners form, endorsements, and declarations govern the insured’s coverage. For example, the windstorm and hail deductible form sets a **two percent minimum** and **five percent maximum**, applies the deductible to covered direct physical loss caused by windstorm or hail, and defines windstorm to include wind, gusts, and wind-driven debris ([T.1–T.4](../../../forms/HO/LA/HO-01-17/2020-09.md#L61-L69), [T.8](../../../forms/HO/LA/HO-01-17/2020-09.md#L75-L81)). The form also defines hurricane and tropical storm by governmental weather authority and requires reasonable maintenance of the roof, exterior walls, windows, doors, and protective devices ([T.3–T.5](../../../forms/HO/LA/HO-01-17/2020-09.md#L535-L547)). Apply those contract provisions to coverage and claims questions; do not use the carrier guide to promise coverage or change the policy.

## Related guidance

- [Louisiana state overlay](../../state-overlays/louisiana.md)
- [Property and water risk manual](../manual/property-and-water-risk.md)
- [State exceptions manual](../manual/state-exceptions.md)
- [Louisiana Homeowners Appetite source](../../../guidelines/appetite/la-homeowners.md)
- [Louisiana homeowners form HO-01-17/2020-09](../../../forms/HO/LA/HO-01-17/2020-09.md)
- [Louisiana hurricane deductible bulletin](../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md)
- [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md)
