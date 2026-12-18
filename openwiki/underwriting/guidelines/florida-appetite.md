---
type: underwriting-guidance
title: Florida Homeowners Appetite
description: Internal Florida homeowners underwriting guidance for roof age and condition, wind and hail, water backup, prior losses, referrals, handling, and delegated authority. Separates internal attachment rules from Florida bulletin constraints and contractual settlement terms.
tags: [Florida, homeowners, underwriting, roof, wind-and-hail, water-backup, referrals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-bd188977e852f2ea442dcec3
    resource: repo://bulletins/FL/oir-2019-11-roof-age.md
  - id: openwiki-source-3e56fc05a722b22e22786e30
    resource: repo://bulletins/FL/oir-2023-04-roof-age-nonrenewal.md
  - id: openwiki-source-3c9f3e7c3b76f6a61601b18d
    resource: repo://forms/DP/FL/DP-01-09/2021-03.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---

# Florida Homeowners Appetite

## Scope and control boundaries

This page is an operational summary of the Florida internal appetite guide and the Personal Lines Underwriting Manual. It is **internal underwriting guidance**: it controls whether and how a risk may be considered for attachment, referral, or binding within delegated authority. It does not grant coverage, change a deductible, amend an endorsement, or determine claim coverage. The issued policy and endorsements control coverage and settlement. Do not provide the manual’s internal language to an applicant or insured. See [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md#L1-L31) and [Florida Homeowners Appetite Guide](../../../guidelines/appetite/fl-homeowners.md#L1-L33).

The Florida guide is the product-specific operating source; the manual supplies carrier-wide controls and state exception rules. If the sources, a current filed rule, or the account facts conflict, hold the action and escalate to the authorized underwriting source. Never resolve a conflict by changing the recorded facts, splitting the risk, or treating a referral as approval.

### Decision path

```mermaid
flowchart TD
    Start["Pre-bind Florida homeowners review"] --> Facts["Verify roof, wind, water, loss and valuation facts"]
    Facts --> Roof{"Roof age and condition within controls?"}
    Roof -->|"No or unresolved"| Refer["Hold and refer with evidence"]
    Roof -->|"Yes"| Wind{"Wind mitigation and deductible supported?"}
    Wind -->|"No or unresolved"| Refer
    Wind -->|"Yes"| Water{"Water backup exposure and limit acceptable?"}
    Water -->|"No or unresolved"| Refer
    Water -->|"Yes"| Losses{"Prior-loss review clear?"}
    Losses -->|"No or unresolved"| Refer
    Losses -->|"Yes"| Authority{"Within personal binding authority?"}
    Authority -->|"No"| Refer
    Authority -->|"Yes"| Bind["Bind only after final file and authority review"]
    Refer --> Approval{"Authorized approval with conditions?"}
    Approval -->|"No"| Stop["Do not bind"]
    Approval -->|"Yes"| Bind
```

*This flow summarizes the inspected Florida guide and manual controls for attachment and referral; it is not a coverage or claim decision tree.*

## 1. Roof age and condition

### Internal attachment rules

- Obtain roof age from credible, property-specific evidence such as installation records, contractor documentation, or an inspection report. Do not rely on an applicant estimate when records conflict; refer uncertain age. The Florida guide requires complete information about condition, material, installation, and maintenance before consideration. [Florida guide, H.2.1–H.2.6](../../../guidelines/appetite/fl-homeowners.md#L406-L433)
- The Florida guide requires a roof inspection before binding at **15 years or greater** and says **do not bind at 20 years or greater**. [Florida guide, H.2.2–H.2.4](../../../guidelines/appetite/fl-homeowners.md#L411-L424)
- The broader manual’s Rule 210 independently requires inspection findings at **15 years or greater** and states a **25-year decline threshold that discretionary authority may not override**. [Manual, Rules 210.A–210.B](../../../manuals/underwriting/manual.md#L2213-L2223) These are not safely harmonized by inference. Until the current Florida state-exception version is confirmed, treat an age at or above the product guide’s 20-year no-bind threshold, and any disagreement about age or source, as a hold/referral; do not use the manual’s 25-year wording to bypass the stricter product rule.
- Review the primary roof and attached roof areas, material, drainage, flashing, vents, penetrations, photographs, and signs of patching, staining, sagging, missing or displaced materials, debris, or structural movement. Mixed materials, extensive patchwork, installation defects, temporary coverings, unclear imagery, unsafe access, or unverified condition require underwriting review. [Florida guide, H.2.7–H.2.20 and H.2.32–H.2.38](../../../guidelines/appetite/fl-homeowners.md#L429-L499) [Manual, Rules 210.E–210.L](../../../manuals/underwriting/manual.md#L2237-L2283)
- Do not bind with active leakage, visible interior water damage, or ongoing water intrusion. Obtain repair records for reported roof damage and replacement documentation for a claimed replacement; confirm major work and resolve discrepancies before binding. Temporary, cosmetic, or unsupported work is not sufficient by itself. [Florida guide, H.2.14–H.2.23](../../../guidelines/appetite/fl-homeowners.md#L469-L515)
- Review prior roof, water, wind, and hail losses against the current roof condition and repair history. Refer inconsistent or unclear history. Document the roof condition, source of age information, inspection evidence, and any referral or approval. [Florida guide, H.2.21–H.2.31](../../../guidelines/appetite/fl-homeowners.md#L500-L541)

### Roof settlement is contractual, not appetite

The Florida guide instructs underwriting to apply its internal roof schedule at **15 years or greater**, but that instruction does not itself change a policy’s loss settlement. The 2023 HO Florida endorsement says the actual cash value roof schedule applies when roof age reaches **10 years**, and settlement uses the roof’s condition immediately before loss. [HO 01 09 (2023-07), T.6–T.10](../../../forms/HO/FL/HO-01-09/2023-07.md#L620-L633) Apply the issued form and endorsements for a claim; do not use an underwriting note, age threshold, or verbal representation to alter settlement. For the page that explains the contractual settlement mechanics, see [Roof settlement](../../coverage/settlement/roof-settlement.md).

## 2. Wind and hail

### Internal attachment and pricing controls

- Obtain a wind mitigation inspection before binding when Coverage A **exceeds $500,000**. Accept the report only when complete, legible, property-specific, and supported for each credited construction feature. Refer conflicting descriptions, photographs, roof data, opening protection, unusual construction, substantial additions, or prior wind damage/incomplete repairs. Do not grant mitigation credit from an applicant statement, listing, temporary panel, or unverified covering alone. [Florida guide, H.3.1–H.3.14](../../../guidelines/appetite/fl-homeowners.md#L603-L657)
- Apply the selected wind or named-storm deductible consistently across the application, quote, declarations, and underwriting file. Do not approve a deductible above the applicable internal ceiling or change it after a loss is reported or storm conditions are known without authority. Explain that a wind deductible can apply separately from other deductibles. [Florida guide, H.3.15–H.3.19](../../../guidelines/appetite/fl-homeowners.md#L657-L680)
- Review prior wind, hail, and storm losses for repair quality and recurring exposure. Refer repeated claims, unrepaired hail damage, suspected fraud, altered reports, or inconsistent storm-damage representations. Bind only when wind and hail information is complete, supported, consistent with the selected deductible, and otherwise within appetite. [Florida guide, H.3.27–H.3.34](../../../guidelines/appetite/fl-homeowners.md#L688-L737)

### Wind and hail are policy terms at claim time

The 2023 HO endorsement sets the contractual Windstorm and Hail Deductible at a minimum of **2%** and a maximum of **15%**, applies it to covered windstorm or hail loss, and states that it does not create coverage for an otherwise excluded loss. [HO 01 09 (2023-07), T.1–T.6](../../../forms/HO/FL/HO-01-09/2023-07.md#L23-L41) The older DP endorsement instead states a **2%–10%** range. [DP 01 09 (2021-03), T.1–T.6](../../../forms/DP/FL/DP-01-09/2021-03.md#L20-L40) Use the form attached to the actual policy; an internal appetite ceiling or the other product’s range does not amend the contract.

For a claim, the HO form defines windstorm as wind causing direct physical loss and includes wind-driven rain only when rain enters through a wind-created opening; it separately excludes loss caused solely by rain without such an opening and by flood, surface water, storm surge, waves, tidal water, or overflow. [HO 01 09 (2023-07), T.7–T.16 and T.29–T.35](../../../forms/HO/FL/HO-01-09/2023-07.md#L42-L65) Underwriting review of wind exposure therefore does not decide whether a reported loss is covered.

## 3. Water backup

### Internal attachment rules

- Treat water backup as a separate, source-specific exposure. It may be considered when the risk presents a controllable sewer, drain, or sump discharge/overflow exposure and the property is otherwise acceptable. Obtain a clear source description; do not classify surface water entering through doors, windows, foundations, or exterior openings as water backup. [Florida guide, H.4.1–H.4.6](../../../guidelines/appetite/fl-homeowners.md#L747-L777)
- Refer any requested water backup limit **above $10,000**. Record the requested limit. [Florida guide, H.4.7–H.4.8](../../../guidelines/appetite/fl-homeowners.md#L773-L779)
- Refer recurring sump discharge, frequent overflow, known drainage concerns, repeated sewage discharge or drain blockage, neglected drain lines, damaged plumbing fixtures, unresolved sanitary-system concerns, or incomplete/temporary/unsupported corrective work. An isolated prior backup may be considered only after reviewing cause, repairs, and corrective action. [Florida guide, H.4.11–H.4.27](../../../guidelines/appetite/fl-homeowners.md#L788-L863)
- Verify backwater-device condition and refer an inoperative, impaired, bypassed, or poorly maintained device. Ask whether heavy rainfall or neighborhood flooding has caused backup; do not represent the endorsement as flood, storm-surge, or tidal-water coverage. [Florida guide, H.4.12–H.4.24](../../../guidelines/appetite/fl-homeowners.md#L803-L849)
- When handling a reported backup, distinguish discharge from a dwelling plumbing system from backup through a sewer, drain, or sump system. Preserve source evidence and refer uncertain causation. The internal guide states that a water-backup loss must be reported within **60 days after discovery**; this is an internal handling instruction, not automatically a contractual deadline. The 2023 HO endorsement instead requires prompt notice, so do not represent a 60-day period as the insured’s contractual safe harbor unless the applicable policy says so. [Florida guide, H.4.37–H.4.44](../../../guidelines/appetite/fl-homeowners.md#L897-L929) [HO 01 09 (2023-07), T.5.1–T.5.2 and T.8.21](../../../forms/HO/FL/HO-01-09/2023-07.md#L401-L417) [HO 01 09 (2023-07), T.8.21–T.8.24](../../../forms/HO/FL/HO-01-09/2023-07.md#L631-L668)

The broader manual contains a different internal authority trigger: it refers water-backup requests above **$25,000** and requires review of check valves and private sewer, septic, lateral, and drainage conditions. [Manual, Rules 220.U–220.AC](../../../manuals/underwriting/manual.md#L2725-L2775) Because the Florida product guide’s $10,000 trigger is stricter, do not quote or bind above $10,000 without resolving the governing current rule; in all cases, do not attach above $25,000 without the manual’s authorized approval.

## 4. Prior losses and referral

- Review available prior-loss information before binding, covering the preceding **5 years**. At **2 paid property claims**, refer for underwriting review; do not bind until authorized direction is received. [Florida guide, H.5.1–H.5.3](../../../guidelines/appetite/fl-homeowners.md#L987-L1002)
- For each loss, obtain cause, damaged property, repairs, mitigation, and final disposition. Referral is required for unresolved cause, incomplete or cosmetic/temporary repair, uncertain mitigation, repeated damage to the same feature/system, unclear roof damage, uncertain water source or remediation, unresolved fire origin/remediation, unclear theft/security/vacancy facts, liability allegations tied to a continuing hazard, suspected fraud or misrepresentation, or loss information that cannot be obtained or reconciled. [Florida guide, H.5.5–H.5.27](../../../guidelines/appetite/fl-homeowners.md#L1006-L1107)
- Do not disregard a claim because it was handled by another insurer, was minor in the applicant’s view, was closed without payment, or arose from a broad weather event. Consider the full cause and current condition. Do not omit, minimize, or rewrite loss information to avoid referral. [Florida guide, H.5.4 and H.5.17–H.5.25, H.5.33–H.5.39](../../../guidelines/appetite/fl-homeowners.md#L1000-L1006) [Florida guide, H.5.33–H.5.39](../../../guidelines/appetite/fl-homeowners.md#L1120-L1158)
- Submit the loss description, cause, repair status, supporting evidence, and applicant explanation with the referral. Do not represent that referral guarantees approval or a particular result. Do not bind until underwriting communicates approval, then follow every stated condition exactly. [Florida guide, H.5.28–H.5.43](../../../guidelines/appetite/fl-homeowners.md#L1108-L1178)

The manual adds mandatory referral controls: a reported loss at or above **$100,000** requires referral and a binding hold; an open claim blocks binding, renewal, or broadened coverage pending disposition; and a disputed claim suspends underwriting action. [Manual, Rule 310.A–310.C](../../../manuals/underwriting/manual.md#L4415-L4433) These are attachment/handling controls, not claim coverage decisions.

## 5. Handling and documentation

Before binding, complete the pre-bind review, use current and reliable risk information, verify material characteristics, document the underwriting action and referral basis, and do not bind a risk requiring referral. The manual requires use within delegated authority, referral outside it, and contemporaneous account records. [Manual, Rules 100.C–100.I and 100.V–100.X](../../../manuals/underwriting/manual.md#L25-L31) [Manual, Rules 100.V–100.Z](../../../manuals/underwriting/manual.md#L275-L327)

For a loss or post-bind change, keep underwriting and claim decisions separate. The internal guide requires opening the loss file on notice, beginning reasonable mitigation within **7 days after discovery**, preserving evidence, separating emergency stabilization from permanent repair, and escalating unusual coverage, valuation, fraud, or litigation concerns. These are internal handling instructions; apply the actual policy duties and applicable law to the insured. [Florida guide, H.6.1–H.6.12 and H.6.39](../../../guidelines/appetite/fl-homeowners.md#L1182-L1243) [Florida guide, H.6.39](../../../guidelines/appetite/fl-homeowners.md#L1354-L1358)

For the 2023 HO form, the contractual claims-handling terms require claim acknowledgement within **14 days**, acceptance or rejection within **85 business days after requested items are received**, and payment of an accepted claim within **20 business days**, subject to the form, applicable law, and the claim facts. [HO 01 09 (2023-07), T.5.1–T.5.7](../../../forms/HO/FL/HO-01-09/2023-07.md#L401-L417) [HO 01 09 (2023-07), T.5.31–T.5.34](../../../forms/HO/FL/HO-01-09/2023-07.md#L461-L477) The form also requires prompt notice and reasonable protection of covered property; a request for proof of loss or information is not itself a coverage denial. [HO 01 09 (2023-07), T.5.1–T.5.2 and T.5.49–T.5.50](../../../forms/HO/FL/HO-01-09/2023-07.md#L401-L417) [HO 01 09 (2023-07), T.5.49–T.5.50](../../../forms/HO/FL/HO-01-09/2023-07.md#L509-L520)

Preserve the report source, record the reported cause, location, date/discovery, affected property, policy status, and material evidence. The 2023 bulletin says roof age cannot independently deny, limit, or delay a claim; adjust under the policy in force at loss. [OIR-2023-04, B.4.1–B.4.3](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md#L258-L264)

## 6. Authority and referral mechanics

- The Florida product guide gives routine underwriters binding authority for Coverage A at or below **$600,000**; a senior underwriter may bind at or below **$900,000**. Above the routine limit, refer to the senior underwriter; above senior authority, obtain approval before quoting, binding, or changing coverage. [Florida guide, H.7.1–H.7.3](../../../guidelines/appetite/fl-homeowners.md#L1362-L1374)
- Use the completed replacement-cost estimate, not an unsupported requested limit, to test authority. Refer unreliable valuation, unresolved discrepancies, unavailable required inspection evidence, exceptions, open claims, unrepaired damage, or nonroutine property, occupancy, construction, or liability conditions. Do not split, restructure, or adjust the risk to avoid referral. [Florida guide, H.7.4–H.7.10 and H.7.17–H.7.28](../../../guidelines/appetite/fl-homeowners.md#L1374-L1458)
- Approval is personal and current: do not rely on another underwriter’s authority without documented approval, do not bind based on anticipated approval, and obtain fresh approval when material information changes. Preserve referral communications, approval conditions, and the approving underwriter in the file. [Florida guide, H.7.29–H.7.36](../../../guidelines/appetite/fl-homeowners.md#L1485-L1522)

The general manual states a separate binding-authority ceiling of **$800,000** for a line underwriter and **$1,500,000** for a senior underwriter. [Manual, Rule 300.A–300.D](../../../manuals/underwriting/manual.md#L3993-L4015) The product-specific Florida guide is stricter at $600,000/$900,000, so use the product guide’s lower limits unless the current approved Florida state-exception rule expressly controls; never use the broader manual number to bypass a stricter product delegation.

## 7. Florida bulletin constraints and time limits

These are regulatory or filing/notice constraints, not internal appetite thresholds:

- OIR-2023-04 applies to Florida residential property underwriting, renewal, and nonrenewal actions on or after **2023-04-11**. It requires reliable roof-age information, distinction between age and condition, consideration of credible replacement/repair evidence, and accurate reasons in adverse notices. [OIR-2023-04, B.1 and B.2.1–B.2.7](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md#L8-L28)
- The 2023 bulletin states an actual-cash-value roof schedule at **10 years** and requires that schedule to be authorized by the policy form; this is a settlement/contract constraint, not a 10-year attachment decline. [OIR-2023-04, B.2.8–B.2.10](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md#L61-L68)
- Before binding at **15 years**, the 2023 bulletin requires a roof inspection consistent with filed underwriting standards and disclosure that inspection may affect eligibility, terms, premium, or whether coverage is offered. [OIR-2023-04, B.3.1–B.3.6](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md#L172-L191)
- The 2023 bulletin requires written nonrenewal notice at least **120 days** before policy expiration and a clear, specific principal reason. [OIR-2023-04, B.3.16–B.3.23](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md#L228-L255)
- OIR-2019-11 is marked superseded by OIR-2023-04 for policies effective on or after 2023-04-11, while remaining in force for policies written under the older edition. Its older rules include inspection at **20 years or greater**, ACV schedule at **15 years or greater**, and at least **90 days**’ nonrenewal notice. Do not apply those older thresholds to current actions when the 2023 bulletin governs. [OIR-2019-11 header and B.2.3, B.3.1, B.3.24](../../../bulletins/FL/oir-2019-11-roof-age.md#L1-L8) [OIR-2019-11, B.2.3](../../../bulletins/FL/oir-2019-11-roof-age.md#L55-L61) [OIR-2019-11, B.3.1 and B.3.24](../../../bulletins/FL/oir-2019-11-roof-age.md#L159-L166) [OIR-2019-11, B.3.24](../../../bulletins/FL/oir-2019-11-roof-age.md#L230-L235)

Bulletin constraints govern lawful underwriting, notice, filing, and claim handling; they do not turn internal thresholds into coverage exclusions. See the [Florida state overlay](../../state-overlays/florida.md) for related state-level context and [renewal and adverse action](../manual/renewal-and-adverse-action.md) for notice workflow.
