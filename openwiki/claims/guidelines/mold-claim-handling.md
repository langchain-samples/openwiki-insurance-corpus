---
type: claims-guidance
title: Fungi and Mold Claim Handling
description: Internal handling guidance for investigating moisture source, duration, and progression; separating covered water damage from fungi and mold limitations; managing mitigation and remediation; and escalating microbial-loss disputes under the applicable forms.
tags: [claims guidance, fungi, mold, water damage, remediation, mitigation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-0de2907066d0f023c5c2e68b
    resource: repo://forms/HO/MS/HO-04-81/2018-09.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-826017f9c17ff1c446a5e4f6
    resource: repo://guidelines/claims/mold-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Fungi and Mold Claim Handling

<!-- openwiki: broken internal link [../../manual/property-perils-and-loss-types.md] file "../../manual/property-perils-and-loss-types.md" does not exist. Fix the href or restore the target, then delete this comment. -->
> **Status and authority.** This is internal claims-guidance material. It directs investigation, mitigation, documentation, authority, and referral; it is not policy language and cannot create, remove, or expand coverage. The issued policy, attached endorsements, and applicable law control the coverage decision. See the [property claims manual](../../manual/property-perils-and-loss-types.md) for related loss-type context and [water-loss handling](./water-loss-handling.md) for the broader water workflow.

## Operating rule

Treat “mold” as an investigation signal, not a coverage conclusion. Open the issue when the report includes visible growth, odor, staining, moisture intrusion, concealed damage, or suspected fungi. Then establish the source, path, duration, affected property, and progression before deciding whether any water damage, fungi damage, remediation, testing, or related expense is covered.

The claims manual requires prompt contact, policy review, inspection when necessary, reasonable information requests, evidence preservation, and factual causation analysis. For water losses, mitigation should begin promptly and within three days of discovery when covered water affects insured property; uncertain duration, repeated leakage, and progressive deterioration must be referred. These are handling rules, not coverage grants ([manual 1.D, 1.F, 1.K–1.O](../../../manuals/claims/manual.md#L19-L71); [manual 3.A–3.G](../../../manuals/claims/manual.md#L709-L752)).

```mermaid
flowchart TD
    A["Report suggests moisture or fungi"] --> B["Open mold handling file and make prompt contact"]
    B --> C["Give safe emergency mitigation direction"]
    C --> D["Preserve pre-demolition evidence and inspect"]
    D --> E["Establish source path duration and affected property"]
    E --> F{"Source and duration supported?"}
    F -->|"No"| G["Refer unresolved causation or technical issue"]
    F -->|"Yes"| H["Apply HO-3 water terms and exclusions"]
    H --> I{"Fungi endorsement attached?"}
    I -->|"No"| J["Apply fungi exclusion and any unresolved form conflict"]
    I -->|"Yes"| K["Test endorsement causal chain and covered costs"]
    J --> L["Scope and price supported expenses"]
    K --> L
    L --> M{"Material or disputed exposure?"}
    M -->|"Yes"| G
    M -->|"No"| N["Document decision authority and communication"]
```

*This flow shows the internal handling sequence; it does not determine coverage or replace the applicable form wording.*

## 1. Intake and first contact

1. **Create a distinct mold-handling workstream.** Record the reported date of loss, discovery date, location, affected property, reporter, policy period, and what is actually observed versus merely alleged. H.6.1–H.6.3 require a separate file or workstream, prompt acknowledgment, and a neutral account of discovery, cause, and actions already taken ([mold guidance H.6.1–H.6.3](../../../guidelines/claims/mold-claim-handling.md#L601-L612)).
2. **Verify the policy and forms.** Confirm the policy under review, effective period, applicable HO-3 edition, and whether HO 04 81 or another fungi endorsement is attached. Do not assume that a “microbial remediation limit” supplies coverage when the base form excludes the loss.
3. **Use neutral language.** Tell the insured that investigation, inspection, vendor assignment, emergency work, or a request for records is not acceptance of coverage. Reserve the coverage position until cause and applicable provisions are evaluated ([manual 1.I–1.J](../../../manuals/claims/manual.md#L47-L59); [mold guidance H.6.23, H.6.26](../../../guidelines/claims/mold-claim-handling.md#L643-L650)).
4. **Ask for the chronology without leading the answer.** Establish when the condition was first noticed, when the water or moisture source began, whether the source stopped, when odor or growth appeared, what was done before notice, and whether the condition returned. Compare the account with inspection evidence, repair records, weather, occupancy, and communications ([manual 3.F–3.G](../../../manuals/claims/manual.md#L735-L752); [mold guidance H.6.22](../../../guidelines/claims/mold-claim-handling.md#L643-L646)).

## 2. Source and duration investigation

### Establish the source and route

Identify whether the reported moisture came from a plumbing, heating, air-conditioning, sprinkler, appliance, roof opening, wall or window, drain or sewer, sump, surface water, groundwater, flood, condensation, humidity, ventilation issue, construction condition, or another source. Determine whether water entered from inside or outside the insured location and map the route to each affected area. Inspect relevant components and obtain qualified findings when the source cannot be reliably identified ([manual 3.B–3.E, 3.H–3.Q](../../../manuals/claims/manual.md#L716-L789)).

Do not adopt a contractor’s label such as “flood,” “backup,” or “mold damage” without matching it to observed water movement and the form terms. Record competing explanations, access limitations, and the evidence supporting or weakening each explanation ([manual 20.V–20.X](../../../manuals/claims/manual.md#L6757-L6780)).

### Apply the duration test

The key factual question is whether the event was sudden and accidental or whether the evidence indicates constant or repeated seepage, leakage, progressive deterioration, humidity, condensation, or an unresolved source. Look for, and document, staining layers, decay, corrosion, material breakdown, old repairs, recurring leak locations, different moisture patterns, prior complaints, and the gap between discovery and reporting. A visible fungal condition does not establish the age or cause of the moisture.

The manual requires referral when duration is uncertain, leakage is repeated, or deterioration is progressive ([manual 3.F–3.G](../../../manuals/claims/manual.md#L735-L752)). Preserve conflicting accounts rather than resolving them by assumption. Prior loss information must be compared with the current location, source, component, repair history, and condition; a prior claim or payment does not automatically bar or establish the current claim ([mold guidance H.5.1–H.5.30](../../../guidelines/claims/mold-claim-handling.md#L479-L537)).

### Separate conditions and property categories

Document separately:

- the initiating water event and any failed component;
- direct physical water damage to covered property;
- fungi, wet rot, dry rot, bacteria, odor, staining, or contamination;
- preexisting, maintenance, wear, deterioration, construction, or repeated-moisture conditions;
- emergency extraction, drying, containment, access, and debris handling; and
- permanent repair, replacement, reconstruction, testing, and remediation.

The failed plumbing, appliance, or other source is not automatically the same as the resulting property damage. The manual requires that separation and also requires distinguishing water damage from the failed part, and emergency service from permanent repair ([manual 3.I, 3.X](../../../manuals/claims/manual.md#L778-L789); [mold guidance H.6.7, H.6.28–H.6.29](../../../guidelines/claims/mold-claim-handling.md#L605-L608)). Evaluate building property and personal property separately, including ownership and responsibility where a tenant, landlord, association, or other party is involved ([manual 9.Y–9.AC](../../../manuals/claims/manual.md#L3230-L3271)).

## 3. Mitigation, inspection, and evidence

### Give safe, limited mitigation direction

Advise the insured to protect property from further damage and to take reasonable emergency measures when safe. Do not direct unsafe entry, medical or environmental action, extensive demolition, permanent repairs, or a specific contractor unless authorized practices permit it. Emergency extraction, drying, temporary covering, containment, moving property, and debris handling must be identified separately from permanent repair, replacement, renovation, or remediation.

The manual requires prompt mitigation, reasonable emergency measures, and documentation of instructions, invoices, reports, and images. It also states that mitigation beginning before inspection is not, by itself, a reason to deny; assess whether the work was reasonable and what evidence remains ([manual 3.A–3.C](../../../manuals/claims/manual.md#L711-L727); [manual 9.AH–9.AJ](../../../manuals/claims/manual.md#L3343-L3370)). The HO-3 provides reasonable water-removal expenses when water results from a covered cause and removal is reasonably necessary to protect covered property, but it does not cover repair or replacement of the water source unless otherwise covered ([HO-3 E.28](../../../forms/HO/MS/HO-3/2024-03.md#L451-L485)). That is a form conclusion and must be applied only after the source is determined.

### Preserve the condition before work changes it

When safe and practical, inspect before demolition or removal. Obtain close and context photographs or video, moisture readings, drying logs, affected-material descriptions, samples or removed materials where relevant, invoices, estimates, repair records, environmental reports, and vendor communications. If emergency work already occurred, preserve representative evidence and identify what could not be inspected.

Do not authorize disposal of affected property before a reasonable opportunity to inspect, unless disposal is necessary to protect people or property. The HO 04 81 endorsement, if attached, expressly requires cooperation, inspection access, supporting records, preservation of fungi-affected property where reasonably possible, and retention of evidence ([HO 04 81 W.0 and W.17–W.21](../../../forms/HO/MS/HO-04-81/2018-09.md#L8-L42)). The manual likewise requires inspection before demolition when conditions permit and preservation of material evidence ([manual 3.E](../../../manuals/claims/manual.md#L729-L734)).

### Scope vendor work independently

Review every estimate and invoice by service: extraction, drying, containment, demolition, cleaning, disposal, testing, repair, replacement, and reconstruction. Match each charge to observed conditions, the documented moisture source, the approved scope, and the appropriate property category. Require itemization of labor, material, equipment, testing, disposal, and other charges. Do not approve work solely because a vendor recommends it, and do not pay for upgrades, unrelated renovation, routine cleaning, preventive monitoring, or unsupported broad scope ([manual 9.T–9.X and 9.AT](../../../manuals/claims/manual.md#L3171-L3204); [manual 9.AT](../../../manuals/claims/manual.md#L3311-L3320)).

Use qualified experts when source, duration, extent, contamination condition, or repair method cannot be resolved through ordinary inspection and records. Define a focused assignment, review the report against photographs and facts, and distinguish claim investigation testing from health, regulatory, or restoration testing ([manual 9.P–9.R](../../../manuals/claims/manual.md#L3134-L3164)). Do not provide medical, environmental, or legal advice; refer bodily-injury, illness, habitability, or safety allegations ([manual 9.AD–9.AG](../../../manuals/claims/manual.md#L3273-L3306)).

## 4. Coverage analysis: forms control

### Base HO-3 water analysis

Under the 2024-03 HO-3, the policy insures direct physical loss to covered property only when caused by a peril not excluded or limited, and the loss must be accidental and within the policy period ([HO-3 P.1–P.6](../../../forms/HO/MS/HO-3/2024-03.md#L469-L480)). The form separately states that accidental discharge or overflow from specified systems can cause covered direct physical loss, while excluding loss to the system or appliance from which the water escaped ([HO-3 P.29–P.33](../../../forms/HO/MS/HO-3/2024-03.md#L523-L533)).

Apply the source-specific exclusions and limitations after developing the facts. They include water backup and sump systems, flood and surface water, below-ground water, failure of sump or drainage systems, mold and fungi, repeated seepage or leakage, and discharge or leakage from systems ([HO-3 P.9–P.12, P.19, P.28–P.30 and X.7–X.11, X.28–X.35](../../../forms/HO/MS/HO-3/2024-03.md#L477-L491) and [same form](../../../forms/HO/MS/HO-3/2024-03.md#L593-L647)).

**Do not silently resolve the form’s internal tension.** P.30 states that accidental discharge or overflow from specified systems is covered, while X.35 states that loss caused by discharge, overflow, or leakage from those systems is not covered. The page must not treat the claims manual as authority to rewrite either provision. Preserve the ambiguity, identify the exact source and applicable provisions, and refer the coverage interpretation before a final denial, limitation, or approval when the conflict is material. The manual requires referral of unresolved coverage interpretation issues and of disputed causation or unusual remediation scope ([manual 9.AO and 9.O](../../../manuals/claims/manual.md#L3319-L3333); [HO-3 P.30 and X.35](../../../forms/HO/MS/HO-3/2024-03.md#L523-L527) and [same form](../../../forms/HO/MS/HO-3/2024-03.md#L643-L647)).

### Fungi exclusion and endorsement analysis

If HO 04 81 is **not** attached, the 2024-03 HO-3 states that loss caused by fungi, wet rot, dry rot, or bacteria is excluded and that a microbial-remediation limit does not create coverage for excluded loss ([HO-3 X.28–X.29](../../../forms/HO/MS/HO-3/2024-03.md#L634-L639)). Do not convert a covered water event into covered fungi loss merely because growth followed it; analyze the fungi exclusion and any other applicable water exclusion on the facts.

If HO 04 81 **is** attached, its express grant is narrower than a general mold promise. The covered-cause sequence requires: (1) a covered cause of loss; (2) direct physical loss to covered property caused by that event; (3) fungi resulting from that direct physical loss; and (4) fungi loss occurring after the covered cause ([HO 04 81 W.1–W.6](../../../forms/HO/MS/HO-04-81/2018-09.md#L32-L43)). Constant or repeated seepage or leakage, repeated discharge or overflow, and flood are expressly excluded from the fungi coverage ([HO 04 81 W.7–W.9](../../../forms/HO/MS/HO-04-81/2018-09.md#L43-L46)).

For a qualifying covered fungi loss, the endorsement may cover reasonable and necessary removal, access tear-out, repair-related tear-out, remediation, and post-remediation testing, but only within the stated causal and necessity requirements. It does not cover preventive monitoring, routine cleaning, unsupported fungi expense, preexisting conditions, wear, deterioration, neglect, or maintenance ([HO 04 81 W.10–W.16 and W.22–W.26](../../../forms/HO/MS/HO-04-81/2018-09.md#L46-L58)). Testing is not automatically covered: the endorsement requires a reason to believe fungi remain after covered removal, repair, replacement, restoration, or remediation and requires the testing to relate to affected covered property ([HO 04 81 W.13–W.14](../../../forms/HO/MS/HO-04-81/2018-09.md#L49-L51)).

The endorsement’s stated fungi aggregate is $10,000 for the total of covered loss involving fungi, wet or dry rot, or bacteria. Covered property damage and related covered expenses are included in that aggregate, and payments reduce the remaining amount; the limit is not additional insurance ([HO 04 81 W.2.1–W.2.4 and W.2.9–W.2.14](../../../forms/HO/MS/HO-04-81/2018-09.md#L144-L159)). Apply the actual attached endorsement and policy limits, not this guidance, to the calculation.

### Allocate, then decide

Build the decision in separate layers:

1. **Underlying cause:** Is the initiating event a covered cause under the issued form, or is it excluded or unresolved?
2. **Direct water damage:** What direct physical loss to covered property was caused by that event, excluding the failed source where the form so provides?
3. **Fungi connection:** If an endorsement applies, does the evidence establish the required sequence and exclude constant/repeated moisture, flood, preexisting conditions, or maintenance causes?
4. **Expense category:** Is each item emergency mitigation, covered direct damage, access, removal, remediation, testing, repair, replacement, or excluded maintenance/improvement?
5. **Limit and valuation:** Apply the applicable deductible, valuation, policy limits, fungi aggregate, prior payments, and authority controls only after covered scope is identified.

Every approval, limitation, or denial must identify the material facts and the exact form provisions applied. Claims guidance may tell the adjuster to investigate or refer; it cannot write an exclusion back into the policy or supply a missing grant of coverage.

## 5. Authority and referral controls

- **Claim role and investigation:** Work within assigned authority. Investigation, inspection, vendor assignment, or mitigation approval does not create coverage. The fungi guidance requires authority before approving work that may be characterized as fungi remediation and distinguishes emergency stabilization from remediation ([mold guidance H.7.1–H.7.8](../../../guidelines/claims/mold-claim-handling.md#L675-L696)).
- **Dollar authority:** Refer any loss with an evaluated amount above **$25,000** before committing the carrier to settlement or payment; do not split related activity to avoid referral ([manual 1.V–1.W](../../../manuals/claims/manual.md#L91-L99)).
- **Mandatory fungi amount referral:** Refer a mold-related loss whose claimed amount exceeds **$10,000** to claim leadership before making a coverage determination ([mold guidance H.5.31](../../../guidelines/claims/mold-claim-handling.md#L537-L543)). This internal threshold should not be presented as the endorsement’s coverage limit unless the attached form independently establishes that limit.
- **Technical and material referral:** Refer unresolved or disputed source/duration, long-term or repeated moisture, widespread migration, hidden damage, preexisting-condition evidence, unsupported remediation records, extensive demolition, material scope changes, bodily injury or habitability allegations, disputed expert conclusions, outside-party responsibility, or unusual remediation scope ([mold guidance H.5.32–H.5.60](../../../guidelines/claims/mold-claim-handling.md#L541-L597); [manual 9.O–9.R](../../../manuals/claims/manual.md#L3119-L3164)).
- **Coverage ambiguity:** Before issuing a final position where form provisions conflict or the facts do not support a reliable interpretation, refer to claim leadership and preserve the competing language. Do not deny, limit, or approve disputed fungi damage solely to avoid referral ([mold guidance H.5.55–H.5.60](../../../guidelines/claims/mold-claim-handling.md#L583-L597)).

A referral is not a coverage decision. Continue evidence preservation, document the issue and information needed, communicate that review is continuing, and record the final direction and facts considered.

## 6. File checklist and communication

The file should show:

- policy status, policy period, HO-3 edition, and attached fungi/water endorsements;
- reported discovery, source, route, duration, affected property, and chronology;
- photographs or video before, during, and after mitigation where available;
- inspection findings, moisture readings, drying logs, samples, removed materials, and access limitations;
- prior losses, repairs, maintenance, complaints, and the comparison with current damage;
- mitigation instructions, vendor scope, itemized invoices, approvals, and excluded or deferred work;
- separate evaluation of direct water damage, fungi damage, remediation, testing, source repair, betterment, and preexisting conditions;
- applicable form provisions, unresolved ambiguity, deductible, limits, prior payments, authority, and referral outcome; and
- clear written explanation of any payment, limitation, denial, reservation, or request for information.

Use factual, neutral communications. Do not state that visible mold proves a covered cause, that a vendor recommendation establishes necessity, that investigation accepts coverage, or that a health condition was caused by fungi. Explain that emergency protection may be appropriate while coverage remains under review, and identify the records or inspection needed to complete the evaluation. The final decision must rest on the controlling form language, documented facts, and applicable law—not on this guidance.
