---
type: claims-guidance
title: Water Loss Claim Handling
description: Non-contractual operational guidance for intake, mitigation, source and duration investigation, coverage routing, scope review, payment, and referral of residential water-loss claims. It keeps sudden discharge, gradual leakage, external water, and backup causes separate and requires the attached policy and endorsement text to control.
tags: [claims handling, water loss, mitigation, coverage investigation, water backup]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-af35759075f03e69c4b0c838
    resource: repo://forms/HO/MS/HO-04-27/2016-05.md
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-fe5cf28f9b15285dd496cba1
    resource: repo://guidelines/claims/water-loss-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Water Loss Claim Handling

> **Status:** This is internal, non-contractual operational guidance. It is not a policy provision, coverage grant, write-back, promise to pay, or substitute for the policy, declarations, applicable endorsement, or law. Use the policy form and endorsement edition attached to the claim as the controlling text. The source guideline makes the same distinction in **H.0.1–H.0.3 and H.0.11** ([claims guideline](../../../guidelines/claims/water-loss-handling.md#L15-L35)).

## Operating decision flow

```mermaid
flowchart TD
  intake["Receive notice and record reported facts"] --> protect["Protect property and begin reasonable mitigation"]
  protect --> inspect["Inspect source, path, duration, and affected property"]
  inspect --> classify{"Classify source and duration"}
  classify --> discharge["Sudden accidental discharge or overflow"]
  classify --> gradual["Gradual leakage, seepage, or progressive condition"]
  classify --> external["External water, surface water, groundwater, or roof entry"]
  classify --> backup["Sewer, drain, or sump backup or overflow"]
  discharge --> failed["Separate failed component from resulting damage"]
  failed --> base["Apply base form and any attached limited water endorsement"]
  gradual --> refer["Refer for causation and coverage review"]
  external --> outside["Apply external-water and entry-path provisions"]
  backup --> verify["Verify the qualifying backup or sump mechanism"]
  verify --> endorsement["Apply attached water-backup endorsement if present"]
  base --> scope["Allocate covered damage and mitigation"]
  outside --> scope
  endorsement --> scope
  scope --> outcome{"Coverage and authority resolved?"}
  outcome -->|"Yes"| pay["Apply deductible, limit, valuation, and payment rules"]
  outcome -->|"No"| refer
```

*The flow summarizes the intake, mitigation, source classification, scope, payment, and referral sequence in Property Claims Handling Manual **Chapter 3, 3.A–3.G, 3.X–3.BR**, and claims guideline **H.6.1–H.6.54** ([manual](../../../manuals/claims/manual.md#L711-L817), [claims guideline](../../../guidelines/claims/water-loss-handling.md#L481-L654)).*

## 1. Intake, investigation, and mitigation

1. **Open and preserve the initial account.** Record the policy and loss location, reporter, date and time discovered, where water was first observed, suspected source, route of travel, affected building areas and contents, occupancy, prior leaks or repairs, actions already taken, and available witnesses or vendors. Keep reported information separate from verified findings. This implements claims guideline **H.6.1–H.6.3, H.6.8–H.6.18 and H.6.27–H.6.30** and manual **2.BD–2.BE and 3.B–3.G** ([guideline](../../../guidelines/claims/water-loss-handling.md#L481-L535), [manual](../../../manuals/claims/manual.md#L609-L613)).

2. **Protect people and property first.** When safe, instruct the insured to stop or isolate the water, protect contents, and use reasonable emergency drying, extraction, temporary protection, or other stabilization. Internal handling requires mitigation to begin within three days after discovery when covered water affects insured property; this is an operational instruction, not a new contractual deadline. Do not describe emergency authorization as acceptance of the whole claim. Follow manual **3.A–3.C and 3.X–3.Z** and claims guideline **H.6.10–H.6.11 and H.6.21–H.6.23** ([manual](../../../manuals/claims/manual.md#L711-L759), [guideline](../../../guidelines/claims/water-loss-handling.md#L489-L525)).

3. **Preserve evidence before demolition or permanent repair when practical.** Photograph context and detail, water lines, source components, connections, affected assemblies, contents, moisture conditions, and the route of migration. Retain failed pipes, hoses, valves, appliance parts, or other evidence when safe and reasonably possible. Obtain qualified findings where the source or duration cannot be reliably established. These controls follow manual **3.E, 3.H, 3.O–3.P, 3.AD, 3.BL and 3.BQ** and claims guideline **H.6.13–H.6.20** ([manual](../../../manuals/claims/manual.md#L729-L813), [guideline](../../../guidelines/claims/water-loss-handling.md#L501-L525)).

4. **Request focused proof.** Seek only records material to cause, duration, ownership, condition, mitigation, scope, and amount: photographs, estimates, invoices, drying logs, moisture readings, repair and maintenance records, statements, and relevant prior-loss records. If needed, request a sworn proof of loss and explain the applicable deadline from the operative form. Under the HO-3 2024-03 form, **S.13–S.16** require a signed, sworn proof within 90 days after request and identify the time, cause, interests, values, and supporting evidence ([HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md#L737-L749)); claims guideline **H.6.29–H.6.30** requires the request and deadline explanation to be documented ([claims guideline](../../../guidelines/claims/water-loss-handling.md#L535-L545)). Do not impose a proof requirement from a different edition without checking the policy.

## 2. Keep the four water routes distinct

### Sudden accidental discharge or overflow

Treat a report as a potential sudden discharge only after developing facts about the system, point of failure, timing, and whether the event was abrupt, unintended, and unexpected. Inspect plumbing, heating, air-conditioning, sprinkler, appliance, fixture, and supply-line conditions as applicable. A sudden discovery is not the same as a sudden event; an unexpected discovery can reveal repeated leakage or long-term seepage. Manual **3.F–3.I and 3.O–3.P** require the timing and component analysis, and claims guideline **H.1.1–H.1.5 and H.6.16–H.6.17** requires referral when duration or gradual conditions remain material ([manual](../../../manuals/claims/manual.md#L741-L765), [guideline](../../../guidelines/claims/water-loss-handling.md#L61-L71)).

### Gradual leakage, seepage, or progressive deterioration

Keep constant or repeated seepage, long-term leakage, corrosion, decay, deterioration, condensation, and recurring moisture separate from a discrete discharge. Compare staining, material breakdown, prior repairs, maintenance history, moisture findings, witness accounts, and vendor records. Refer when duration or allocation cannot be resolved; do not convert a maintenance condition into a sudden loss merely because the damage was discovered on one date. This follows manual **3.G, 3.U, 3.AU and 3.AT** and claims guideline **H.5.13–H.5.17 and H.5.33–H.5.37** ([manual](../../../manuals/claims/manual.md#L741-L747), [guideline](../../../guidelines/claims/water-loss-handling.md#L411-L445)).

### External water and roof or exterior entry

Determine whether water traveled over land, rose from below grade, entered through a foundation, wall, door, window, roof, or other opening, or came from an insured building system. Do not label all water found indoors as “outside water,” and do not label rain collecting on or near a roof drain as backup without evidence of a qualifying backup mechanism. Under HO-3 2024-03, **P.9–P.12** address backup, flood or surface water, groundwater, and sump-system failure; **P.29** excludes continuous or repeated seepage or leakage; **P.30–P.33** address accidental system discharge and freezing; and **P.38** requires a wind- or hail-created opening for covered interior rain entry ([HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md#L491-L551)). Apply the actual attached form and facts, not a contractor’s label.

### Sewer, drain, or sump backup and overflow

Confirm the physical mechanism: water must have backed up through a sewer or drain, or the facts must establish sump discharge or overflow under the applicable coverage. Identify the fixture, drain, cleanout, sewer, sump, pump, discharge line, blockage, surcharge, power interruption, mechanical failure, or other relevant condition. Standing water near a drain, the existence of a sump, or the word “backup” in an estimate is not enough. Manual **3.J–3.M** and claims guideline **H.4.1–H.4.13 and H.4.25–H.4.30** require source-specific investigation ([manual](../../../manuals/claims/manual.md#L765-L789), [guideline](../../../guidelines/claims/water-loss-handling.md#L315-L369)).

## 3. Coverage checkpoints: use the attached text

### Base HO-3 analysis

Start with the base form in effect on the date of loss. HO-3 2024-03 **P.1** requires accidental direct physical loss to covered property from a peril not excluded or limited. Its **P.30–P.33** provisions address accidental discharge, sudden system damage, freezing, and resulting damage while excluding the system or appliance in the circumstances stated. Its **P.9–P.12, P.19–P.23 and P.29** distinguish backup, external water, groundwater, mold or contamination, defective conditions, and repeated leakage. The base form’s **X.7–X.11 and X.29–X.35** also contain water, backup, groundwater, microbial, seepage, and discharge exclusions; **X.8** says backup is excluded unless a water-backup endorsement is attached ([HO-3 coverage and perils](../../../forms/HO/MS/HO-3/2024-03.md#L451-L575), [HO-3 exclusions](../../../forms/HO/MS/HO-3/2024-03.md#L571-L650)).

The practical split is therefore:

- evaluate the failed system, appliance, or component under the precise base-form or endorsement language;
- separately evaluate resulting direct physical damage to covered property;
- separate wear, deterioration, repeated leakage, maintenance, and defective-property costs from any resulting loss that the operative form expressly covers; and
- do not infer an ensuing-loss write-back. Apply it only when the acting policy text actually provides one, such as the relevant HO-3 2024-03 language in **A.28 and P.19–P.22** ([HO-3 conditions and ensuing-loss language](../../../forms/HO/MS/HO-3/2024-03.md#L121-L147), [HO-3 exclusions](../../../forms/HO/MS/HO-3/2024-03.md#L491-L551)).

### HO 04 27 Limited Water Damage Coverage, Edition 2016-05

If **HO 04 27** is attached and is the operative edition, apply its limited grant rather than assuming the base form answers the whole question. **W.1–W.8** address accidental discharge or overflow from specified plumbing, heating, air-conditioning, sprinkler, and household-appliance systems and contain provisions concerning the failed portion. **W.9–W.18** exclude or limit wear and tear, repeated seepage, backup, groundwater, flood or surface water, uncreated openings, condensation or microbial conditions, and certain diversion-system or water-feature losses. **W.19–W.23** address reasonable protection, stopping or reducing the escape, notice, preservation, and direct physical loss ([HO 04 27](../../../forms/HO/MS/HO-04-27/2016-05.md#L41-L105)).

Check the endorsement’s limits before payment. Its **Limit of Liability W.8** states a $2,500 maximum for covered water backup and sump overflow, while **W.11–W.13** address the fungi, wet or dry rot, or bacteria limit and evidence-supported payment ([HO 04 27 limits](../../../forms/HO/MS/HO-04-27/2016-05.md#L87-L119)). Those limits do not create coverage for an excluded source. Do not combine HO 04 27 treatment with HO 04 90 treatment unless the declarations and attached endorsements require that analysis.

### HO 04 90 Water Backup and Sump Discharge or Overflow, Edition 2027-01

If **HO 04 90 Edition 2027-01** is attached, read it with the base form. Its preamble **W.1–W.6** says it is effective only when attached, modifies the policy only as stated, and does not create coverage beyond its terms ([HO 04 90 attachment](../../../forms/HO/MS/HO-04-90/2027-01.md#L9-L39)). Its **W.1–W.14** define and cover Water Backup and Sump Discharge or Overflow, resulting damage, reasonable protective measures, and losses occurring suddenly or gradually. Its **W.15–W.22** address flood, surface water, groundwater, plumbing-fixture overflow, exterior drainage, sump maintenance, and maintenance duties; **W.23–W.30** address mitigation, notice, evidence, direct cause, and equipment that merely failed ([HO 04 90 coverage](../../../forms/HO/MS/HO-04-90/2027-01.md#L53-L150)).

The endorsement supplies additional fact-specific routes in **W.39–W.45** for blockage, collapse, break, malfunction, power or mechanical failure, interior or exterior drains, sump discharge, and the rule that a sump’s existence or indoor water alone does not establish the covered mechanism ([HO 04 90 causation](../../../forms/HO/MS/HO-04-90/2027-01.md#L214-L250)). Use that text only when the endorsement is actually attached and applicable. The base HO-3 backup exclusion is not a general write-back; the endorsement’s own coverage grant and conditions must be verified.

## 4. Scope, payment, and referral

### Allocate the physical loss

Build the estimate from documented damage, not from a general renovation scope. Inspect adjacent rooms and connected assemblies for migration, but tie each building, contents, access, demolition, cleaning, drying, reconstruction, and microbial-treatment item to the established source and damage path. Separate emergency services from permanent repairs, failed equipment from resulting damage, pre-existing conditions from new damage, and cleaning or restoration from replacement. Manual **3.I, 3.V–3.Z, 3.AE–3.BA and 3.BM–3.BO** and claims guideline **H.6.11, H.6.22–H.6.26 and H.6.31–H.6.43** govern this allocation ([manual](../../../manuals/claims/manual.md#L759-L789), [guideline](../../../guidelines/claims/water-loss-handling.md#L501-L545)).

Treat fungi, wet or dry rot, bacteria, sewage, and other contamination as separate issues when the facts support them. Obtain moisture findings and a supported causal connection before including microbial work. Route microbial questions to the applicable [fungi and bacteria guidance](../../coverage/perils/fungi-and-bacteria.md) and do not assume that a water endorsement’s limit creates coverage for an excluded microbial cause.

### Apply payment rules only after coverage is established

Before recommending payment, confirm the covered source, covered property, direct physical damage, applicable deductible, limit or sublimit, valuation method, interested payees, and support for each material charge. HO-3 2024-03 **S.33–S.40** addresses deductible, payment timing, payees, and repair or replacement election; **S.47** keeps appraisal separate from coverage; and **S.68–S.79** addresses documentation, mitigation expense, recovery, and the requirement that the person seeking payment establish coverage ([HO-3 payment conditions](../../../forms/HO/MS/HO-3/2024-03.md#L771-L849), [HO-3 claim conditions](../../../forms/HO/MS/HO-3/2024-03.md#L915-L945)). The claims guideline requires payment review against inspection findings and supporting records in **H.6.31, H.6.38–H.6.45**, and allows undisputed covered payment while a separate disputed portion remains under review in **H.1.29** ([claims guideline](../../../guidelines/claims/water-loss-handling.md#L535-L545), [claims guideline payment handling](../../../guidelines/claims/water-loss-handling.md#L121-L151)).

Do not apply a backup deductible, sublimit, or endorsement limit to unrelated damage, and do not pay the failed system, improvement, or preventive upgrade unless the operative policy text expressly covers it. For HO 04 90, the direct-cause and failed-equipment distinctions are in **W.29–W.31**; for HO 04 27, the applicable limit and direct-loss restrictions are in **W.1–W.3 and Limit of Liability W.1–W.13**.

### Refer rather than guess

Refer before a final coverage or payment position when the source is unresolved; duration is uncertain; evidence conflicts; repeated leakage, deterioration, corrosion, deferred maintenance, or construction defects may be involved; backup, sump, external water, contamination, or microbial causation is disputed; prior damage cannot be separated; access is restricted; a vendor’s scope is disproportionate; another party may be responsible; or the exposure exceeds assigned authority. Claims guideline **H.5.7–H.5.17, H.5.21–H.5.35 and H.7.4–H.7.5** and manual **3.AT, 3.BO, 19.R–19.U and 20.V–20.X** provide the referral and escalation rules ([claims guideline referrals](../../../guidelines/claims/water-loss-handling.md#L407-L445), [manual referral rules](../../../manuals/claims/manual.md#L6389-L6407), [manual authority and water provisions](../../../manuals/claims/manual.md#L6757-L6773)). Referral preserves investigation quality; it does not decide coverage.

If a product, contractor, utility, landlord, tenant, neighbor, municipality, or mitigation vendor may have caused or contributed to the loss, preserve the failed component, records, photographs, and contacts and route for recovery review. The base form’s HO-3 2024-03 **S.27–S.28** requires preservation of recovery rights after payment, and claims guideline **H.1.42–H.1.43 and H.5.25–H.5.27** addresses subrogation and responsible-party referral ([HO-3 recovery conditions](../../../forms/HO/MS/HO-3/2024-03.md#L725-L735), [claims guideline](../../../guidelines/claims/water-loss-handling.md#L141-L151), [claims guideline referrals](../../../guidelines/claims/water-loss-handling.md#L427-L435)).

## Closeout checklist

Before closing or issuing a final position, the file should show:

- the reported account and the verified source, route, and duration;
- mitigation instructions, start timing, invoices, drying or moisture evidence, and any safety referral;
- the distinction among sudden discharge, gradual leakage, external water, and backup or sump causes;
- the attached base form and endorsement editions actually reviewed;
- the policy provisions applied to the failed system, resulting damage, exclusions, ensuing-loss question, limits, deductibles, and valuation;
- the proof-of-loss request and response if used;
- a damage allocation tied to covered physical loss, with unrelated, prior, betterment, and unsupported work separated;
- referral, authority, recovery, contamination, and disputed-cause decisions; and
- the written explanation for payment, partial payment, limitation, denial, or continued investigation.

Claims guideline **H.6.43–H.6.54** requires the coverage, payment, communication, and closure record to be complete ([claims guideline closeout](../../../guidelines/claims/water-loss-handling.md#L559-L654)). For related operational context, see [intake, investigation, and mitigation](../manual/intake-investigation-and-mitigation.md), [property perils and loss types](../manual/property-perils-and-loss-types.md), [water backup](../../coverage/perils/water-backup.md), and [water damage](../../coverage/perils/water-damage.md).
