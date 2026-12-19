---
type: underwriting-guidance
title: North Carolina Homeowners Appetite Guideline
description: North Carolina underwriting controls for roof age and condition, wind and hail, water and fungi exposure, prior losses, referral, and delegated authority. Separates internal appetite rules from policy and regulatory handling requirements.
tags: [North Carolina, homeowners, underwriting, roof, wind, water, fungi, prior losses]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-f746f2b2238c7adabef58c79
    resource: repo://bulletins/NC/ncdoi-2018-03-fungi-disclosure.md
  - id: openwiki-source-3bd145be9dd2d256294b3e9a
    resource: repo://bulletins/NC/ncdoi-2021-06-claims-handling.md
  - id: openwiki-source-a18ccaad3bb970c7f28bf589
    resource: repo://forms/HO/NC/HO-01-32/2018-05.md
  - id: openwiki-source-b4a32c6164f88c97824a6cfb
    resource: repo://guidelines/appetite/nc-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# North Carolina Homeowners Appetite Guideline

Use this page with the [North Carolina state overlay](../../state-overlays/north-carolina.md), the [Property and Water Risk Manual](../manual/property-and-water-risk.md), the [State Exceptions Manual](../manual/state-exceptions.md), and the [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md). It summarizes the North Carolina appetite; it does not change the policy, an endorsement, a deductible, or a regulatory duty. When a state exception is stricter than a general manual rule, apply the North Carolina exception and escalate conflicts rather than choosing the more permissive treatment.

## Binding decision at a glance

```mermaid
flowchart TD
    A["Collect property and loss information"] --> B{"Coverage A above $700,000?"}
    B -->|Yes| R["Refer to authority and hold binding"]
    B -->|No| C{"Roof age at or above 18 years?"}
    C -->|Yes| D["Obtain roof inspection and hold binding"]
    C -->|No| E{"Unresolved roof, water, storm, or claim issue?"}
    D --> F{"Inspection supports acceptable condition?"}
    F -->|No| R
    F -->|Yes| E
    E -->|Yes| R
    E -->|No| G["Bind only within documented authority"]
```

*This flow summarizes the North Carolina state exception and the referral gates; it is not a substitute for the detailed rules below.*

## Core underwriting controls

### Roof age, condition, and evidence

- **Inspection trigger:** Under North Carolina Rule 550.B, obtain a roof inspection before binding when the roof is **18 years or older**, and hold binding pending review of the inspection. Document the inspection source and condition findings in the risk file ([Rule 550.B](../../../manuals/underwriting/manual.md#L7535-L7538)). Rule 210’s general inspection trigger is **15 years or older**; for a North Carolina risk, use the North Carolina-specific Rule 550.B threshold and retain Rule 210’s evidence, condition, and age-limit controls.
- **General age limit:** Rule 210 separately requires a decline at **25 years or older** and does not permit discretionary authority to override that limit. Verify age from reliable evidence; refer uncertain age and do not treat an unsupported replacement statement or cosmetic appearance as proof of replacement ([Rule 210.A–D](../../../manuals/underwriting/manual.md#L2211-L2234)).
- **Condition is controlling:** Refer visible deterioration, missing, lifted, curled, cracked, or damaged covering, active leakage, temporary or incomplete patching, weather-related roof repairs, impaired drainage, damaged flashing, or defective penetrations. Do not bind until the condition is evaluated and any required corrective action is documented ([Rule 210.E–M](../../../manuals/underwriting/manual.md#L2235-L2290)). The NC guide likewise requires sufficient evidence of condition, records completed repairs, and refers questionable photographs or unresolved storm damage ([NC Homeowners Appetite Guide H.2.40–H.2.43](../../../guidelines/appetite/nc-homeowners.md#L641-L663); [H.3.9–H.3.15](../../../guidelines/appetite/nc-homeowners.md#L704-L727)).
- **File standard:** Record the source of roof age, inspection findings, roof defects, repair evidence, binding hold, and disposition. Do not rely on an applicant statement where available evidence indicates unresolved damage ([Rule 210.A–D](../../../manuals/underwriting/manual.md#L2211-L2234); [NC Homeowners Appetite Guide H.3.10–H.3.13](../../../guidelines/appetite/nc-homeowners.md#L713-L724)).

### Wind and hail

Wind and hail may be bound only when the dwelling, roof, and surrounding hazards support the requested exposure. Obtain enough information to identify wind-driven rain, roof uplift, falling-object, and hail exposure, and review roof age, material, visible condition, prior repair, exterior openings, trees, detached structures, and exterior equipment ([NC Homeowners Appetite Guide H.3.1–H.3.3](../../../guidelines/appetite/nc-homeowners.md#L663-L679); [H.3.16–H.3.17](../../../guidelines/appetite/nc-homeowners.md#L751-L758); [H.3.44–H.3.47](../../../guidelines/appetite/nc-homeowners.md#L872-L884)).

A wind mitigation inspection is required when **Coverage A exceeds $500,000**. Apply the named-storm deductible minimum and do not approve a wind deductible above the applicable ceiling; communicate deductible requirements accurately and document any eligibility exception ([NC Homeowners Appetite Guide H.3.4–H.3.8](../../../guidelines/appetite/nc-homeowners.md#L676-L700); [H.3.18–H.3.20](../../../guidelines/appetite/nc-homeowners.md#L765-L777)). Unrepaired prior storm damage is a referral condition before new business or renewal ([H.3.14–H.3.15](../../../guidelines/appetite/nc-homeowners.md#L725-L737)). Treat the $500,000 figure as an inspection threshold, not as delegated authority: the NC guide separately limits routine binding authority to Coverage A up to $700,000 ([H.7.1–H.7.4](../../../guidelines/appetite/nc-homeowners.md#L1473-L1490)).

### Water, plumbing, and backup

Identify every source of water entering or leaving the location and refer unresolved water entry. Refer active leakage, moisture staining, mold evidence, wet building materials, unexplained water staining, impaired drainage, recurring similar water damage, and reported sewer, drain, or sump-backup losses. Do not bind while a material condition remains unresolved ([Rule 220.A–C](../../../manuals/underwriting/manual.md#L2603-L2630); [Rule 220.D–G](../../../manuals/underwriting/manual.md#L2631-L2660); [Rule 220.T–U](../../../manuals/underwriting/manual.md#L2698-L2724)). Review the cause, location, severity, repairs, mitigation, and current condition rather than relying on a claim label or cosmetic repair.

Apply the available water-backup and sump-overflow sublimit. Refer a requested water-backup limit **above $25,000** and do not issue that limit without authorized approval; document the requested limit, rationale, authority, and final disposition ([Rule 220.V–X](../../../manuals/underwriting/manual.md#L2725-L2745)). Do not treat surface water, runoff, ponding, or rising groundwater as water backup merely because it later contacts a drain, and distinguish backup from discharge through a failed plumbing pipe ([NC Homeowners Appetite Guide H.4.1–H.4.10](../../../guidelines/appetite/nc-homeowners.md#L906-L950)).

### Fungi and microbial conditions

Treat fungi, wet or dry rot, bacteria, mold, odor, and microbial growth as conditions requiring fact-specific review, not as automatic water-backup damage. Identify the source and path of water, separate direct physical damage from remediation, and obtain contractor or other reliable findings before attributing microbial growth to a reported backup ([NC Homeowners Appetite Guide H.4.20–H.4.24](../../../guidelines/appetite/nc-homeowners.md#L982-L1002); [H.4.33–H.4.37](../../../guidelines/appetite/nc-homeowners.md#L1031-L1055)). A request to change the fungi and bacteria aggregate is a referral and may not be altered without authority review ([Rule 550.AL](../../../manuals/underwriting/manual.md#L7668-L7671)).

## Prior losses and mandatory referrals

Obtain available prior-loss information before binding when an application, report, or applicant disclosure indicates a property-related event. Treat even a minor or allegedly uncovered event as material underwriting information. Refer **2 paid property claims within the prior 3 years**, incomplete or unavailable loss information, unresolved discrepancies, and losses involving unresolved water, roof, storm, fire, theft, liability, or maintenance conditions ([NC Homeowners Appetite Guide H.5.1–H.5.9](../../../guidelines/appetite/nc-homeowners.md#L1086-L1144)). Request evidence that identifies the damaged area, cause, corrective work, and present condition; refer work that is incomplete, temporary, cosmetic, or unrelated to the cause ([H.5.15–H.5.18](../../../guidelines/appetite/nc-homeowners.md#L1156-L1170); [H.5.27–H.5.31](../../../guidelines/appetite/nc-homeowners.md#L1194-L1213)).

Rule 310 creates mandatory referral and binding holds independent of the NC appetite guide:

- Refer a reported loss at or above **$100,000** and hold binding authority pending disposition.
- Refer every **open claim**; do not bind, renew, or broaden coverage pending disposition.
- Refer every disputed claim and suspend underwriting action until resolved or directed otherwise.

Document the loss source, claim status, allegations, dispute, referral disposition, and any conditions imposed ([Rule 310.A–C](../../../manuals/underwriting/manual.md#L4413-L4439)). These are control requirements, not discretionary appetite preferences.

## North Carolina authority and state exceptions

Rule 550 requires referral and no binding pending authority review when **Coverage A exceeds $700,000**. Record the proposed Coverage A, referral disposition, and approving authority ([Rule 550.A](../../../manuals/underwriting/manual.md#L7531-L7534)). This ceiling is distinct from the wind-mitigation inspection trigger at $500,000: the former is a North Carolina authority gate, while the latter is an inspection requirement.

Also refer unresolved ownership or insurable-interest information, conflicting occupancy, business or care activity, rental or short-term lodging, vacancy or unoccupancy, construction or major renovation, unrepaired structural, water, fire, wind, hail, or storm damage, unsafe premises, foundation or settlement concerns, incomplete or conflicting loss information, and unsupported protection information ([Rule 550.C–Q](../../../manuals/underwriting/manual.md#L7535-L7605); [Rule 550.AF–AB](../../../manuals/underwriting/manual.md#L7649-L7680)). North Carolina-specific authority handling also requires referral for requests to change the fungi and bacteria aggregate and for seacoast deductible or inadequately described coastal exposure issues ([Rule 550.AL–AO](../../../manuals/underwriting/manual.md#L7668-L7679)).

Do not bind, renew, broaden, or change terms while a mandatory referral or binding hold remains unresolved. Record the issue, evidence reviewed, action required, authority decision, and final disposition. Do not use discretionary authority to bypass the Rule 210 25-year decline, the Rule 550 $700,000 authority gate, a mandatory Rule 310 referral, or an unresolved condition expressly requiring a hold.

## Regulatory and policy handling constraints

The underwriting rules above govern selection, referral, authority, and documentation. They do not decide coverage after a loss. For claim or policy communications, apply the issued homeowners form and endorsements, including the [North Carolina HO-01-32 form](../../../forms/HO/NC/HO-01-32/2018-05.md), rather than converting an appetite rule into a coverage promise.

For fungi disclosures and claim-related administration, follow the [North Carolina DOI fungi disclosure bulletin](../../../bulletins/NC/ncdoi-2018-03-fungi-disclosure.md) and the carrier’s North Carolina exception implementation described in the [claims-handling bulletin](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md).

The HO-01-32 form states that the most payable for all loss caused by fungi, wet or dry rot, or bacteria is **$5,000**, regardless of the number of insureds, claims, damaged properties, or occurrences, and that the form does not cover such loss unless coverage is expressly provided ([HO-01-32 T.8–T.10](../../../forms/HO/NC/HO-01-32/2018-05.md#L683-L689)). The fungi bulletin requires a clear, conspicuous disclosure using the same $5,000 statement and policy terminology; for new coverage the written notice must be available before the applicant is bound, and records must show the notice used and how it was delivered ([Fungi Disclosure B.2.1–B.2.10](../../../bulletins/NC/ncdoi-2018-03-fungi-disclosure.md#L61-L79); [B.3.2–B.3.25](../../../bulletins/NC/ncdoi-2018-03-fungi-disclosure.md#L185-L229)). Do not use a disclosure to create coverage or to turn a policy limitation into a broader promise.

For a reported fungi claim, do not deny or limit solely because fungi are alleged or observed. Investigate whether a covered cause produced the condition, distinguish fungi damage from other covered damage, give a written explanation for any limitation or partial denial, and preserve the supporting claim record ([Fungi Disclosure B.4.1–B.4.14](../../../bulletins/NC/ncdoi-2018-03-fungi-disclosure.md#L261-L287)). The general NC claims-handling bulletin requires acknowledgment within **30 days** after receipt and acceptance or denial within **30 business days** after all requested items necessary to evaluate the claim are received, with a clear written decision; a denial must identify the policy basis and material facts ([Claims Handling B.4.2–B.4.7](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L249-L260)). The NC appetite guide also says to report a suspected water-backup loss within **60 days after discovery**; treat that as an operational handling instruction, while the form independently requires prompt notice, protection from further damage, records of repair expense, inspection access, and cooperation ([NC Homeowners Appetite Guide H.4.30–H.4.32](../../../guidelines/appetite/nc-homeowners.md#L1027-L1040); [HO-01-32 T.15–T.20](../../../forms/HO/NC/HO-01-32/2018-05.md#L697-L713)).

Preserve the relevant form, disclosure, inspection, repair, loss-history, referral, authority, delivery, and claim-communication records.

### Operational checklist

1. Confirm North Carolina location, ownership, occupancy, business or rental use, Coverage A, roof age and source, roof condition, water sources, protection features, and prior-loss information.
2. Apply the North Carolina **18-year roof inspection hold**, the Rule 210 evidence and condition controls, and the **$500,000 wind-mitigation inspection** trigger.
3. Identify unresolved roof, wind, water, fungi, storm, prior-loss, open-claim, discrepancy, or state-exception issues.
4. Apply the **$700,000 Coverage A authority referral**, the **above-$25,000 water-backup referral**, the Rule 310 **$100,000 / open / disputed claim** referrals, and all other mandatory Rule 550 referrals.
5. Obtain authorized disposition before binding or changing any referred term; document the evidence, decision, authority, and communication.
6. If a loss or fungi issue is being handled, use the issued form and required North Carolina disclosure or claims-handling procedure, not an underwriting shorthand; track the 30-day acknowledgment and 30-business-day decision deadlines where applicable.
