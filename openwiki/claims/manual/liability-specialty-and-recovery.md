---
type: claims-guidance
title: Liability, Specialty Claims, and Recovery
description: Internal handling guidance for liability claims, condominium and association losses, scheduled or high-value property, and recovery activity. Separates policy coverage decisions from claims authority, evidence preservation, payment control, salvage, subrogation, and contribution work.
tags: [claims handling, liability, condominium losses, scheduled property, subrogation, salvage]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-ca7a750da91cc1e96f01bfb9
    resource: repo://forms/HO/MS/HO-04-35/2023-02.md
  - id: openwiki-source-88c622c73b9f6c05a612e286
    resource: repo://forms/HO/MS/HO-04-61/2020-11.md
  - id: openwiki-source-f4ebd2ece3eaf490178dfc41
    resource: repo://forms/HO/MS/HO-3/2018-09.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Liability, Specialty Claims, and Recovery

This page is internal claims guidance. It does not create coverage, amend a policy, or replace the policy in force. The claims manual requires the adjuster to review the applicable policy terms before stating a coverage position, to keep coverage analysis separate from damage evaluation, and to work only within assigned authority ([Chapter 1, rules 1.A–1.J](../../../manuals/claims/manual.md#L13-L90)). The liability guide likewise says that it supports handling only and does not alter the Insuring Agreement or policy conditions ([liability guidance, H.0.1–H.0.8](../guidelines/liability-claim-handling.md#L9-L31)).

> **Operating rule:** coverage authority comes from the issued policy, Declarations, and endorsements; handling authority comes from the claims assignment and the manual. A claim may be investigated while coverage, liability, payment, or recovery remains unresolved.

## Handling path

```mermaid
flowchart TD
    intake["Open claim and verify reporting party"] --> classify["Classify liability or specialty interest"]
    classify --> evidence["Preserve scene property records and communications"]
    evidence --> coverage["Review issued policy and endorsements"]
    coverage --> referral{"Referral trigger or material uncertainty"}
    referral -->|"Yes"| escalate["Refer and record direction"]
    referral -->|"No"| evaluate["Evaluate cause scope liability and value"]
    escalate --> evaluate
    evaluate --> recovery{"Responsible party or salvage opportunity"}
    recovery -->|"Yes"| protect["Protect rights and notify recovery resource"]
    recovery -->|"No"| authority["Confirm payment or settlement authority"]
    protect --> authority
    authority --> close["Document disposition and close only when material issues are resolved"]
```

*This flow shows the common control path; it does not turn a manual referral rule into policy language.*

## 1. First notice, facts, and authority

At intake, open the appropriate claim file, verify the reporting party, establish the reported date and occurrence, and record what is alleged separately from what is verified. For liability matters, the manual requires prompt contact with the claimant and insured, identification of witnesses, preservation of photographs, recordings, messages, and physical evidence, and focused information requests (Chapter 8, rules **8.A–8.J**, [manual lines 2525–2600](../../../manuals/claims/manual.md#L2525-L2600)).

Do not admit fault, adopt a claimant’s causation theory, or treat an estimate as proof of coverage. Evaluate reported fault only after facts are developed, distinguish alleged from confirmed fault, and document the facts that could change the evaluation (Chapter 8, rules **8.K–8.L** and **8.AW–8.AX**, [manual lines 2601–2620](../../../manuals/claims/manual.md#L2601-L2620), [manual lines 2750–2790](../../../manuals/claims/manual.md#L2750-L2790)). For property damage in a liability claim, inspect when inspection will assist the evaluation, obtain repair information, and separate claimed amounts from supported amounts.

Obtain authority before a material disposition. Serious injury, fatality, intentional or criminal conduct, governmental involvement, professional services, pollution, structural failure, products or completed work, and other specialized allegations are referral matters (Chapter 8, rules **8.Q–8.Z**, [manual lines 2633–2684](../../../manuals/claims/manual.md#L2633-L2684)). A settlement offer or accepted demand also requires settlement authority; a demand above available authority or a time-sensitive demand must be referred promptly (rules **8.BV–8.BZ**, [manual lines 2920–2955](../../../manuals/claims/manual.md#L2920-L2955)). Preserve the demand and supporting materials.

For every referral, record the trigger, recipient, date, authority status, direction received, and action taken. Chapter 19 separately requires referral for disputed coverage, reservations of rights, serious injury, attorney representation, unusual valuation, contractor disputes, subrogation potential, product failure, disputed cause, inconsistent statements, unavailable inspection, and material salvage; do not communicate a final or irreversible position before the required direction (Chapter 19, rules **19.A–19.BE**, [manual lines 6285–6654](../../../manuals/claims/manual.md#L6285-L6654)).

## 2. Liability claims: investigation and resolution

A liability file should answer, in an auditable sequence:

1. **Who and what:** identify the insured, claimant, location, occurrence, alleged injury or property damage, witnesses, ownership, custody, and control.
2. **What happened:** preserve the scene and original evidence; obtain incident reports, neutral statements, weather or access information when material, and relevant contracts, indemnities, releases, or other agreements.
3. **What is supported:** inspect damaged property when useful, compare estimates and invoices to the occurrence, and separate alleged fault, confirmed fault, causation, and damages.
4. **What requires escalation:** refer serious injury, fatality, intentional or criminal allegations, structural or environmental issues, products or completed work, professional services, governmental parties, and material disputes.
5. **What may be resolved:** obtain authority before settlement, communicate the scope of authority accurately, and document the evaluation and terms.

The manual specifically requires identification of potentially responsible parties and preservation of information supporting contribution or recovery (Chapter 8, rules **8.AA–8.AB**, [manual lines 2677–2694](../../../manuals/claims/manual.md#L2677-L2694)). It also requires continued evaluation as new information arrives and prohibits closing until material handling activity is complete (rules **8.BU–8.CH**, [manual lines 2895–3042](../../../manuals/claims/manual.md#L2895-L3042)).

The policy position remains separate. For example, the HO-3 base form permits the insurer to investigate and settle, appoint defense counsel, and require consent to a settlement that could affect coverage, defense obligations, or recovery rights; it also transfers recovery rights to the insurer to the extent of payment ([HO-3 2018-09, S.15–S.22](../../../forms/HO/MS/HO-3/2018-09.md#L1281-L1303)). The form controls the coverage and contractual consequences; the manual controls the adjuster’s process and authority.

## 3. Condominium and association losses

### Classify the interest before scoping or paying

Identify whether the damaged interest is an individual unit, a common element, or association property. Keep unit-owner, association, and vendor submissions on separate handling paths. Identify the association and its authorized contact, the occupant’s status, every affected location, and who controls access and repairs (Chapter 14, rules **14.A–14.L**, [manual lines 4719–4820](../../../manuals/claims/manual.md#L4719-L4820)).

Do not accept an association’s or contractor’s cause description without independent support. Preserve the source area before mitigation or repairs alter it; inspect beyond visible finishes when damage may have migrated through walls, ceilings, floors, or shared systems. Separate direct physical damage from maintenance, deterioration, prior damage, betterment, and unrelated conditions (rules **14.G–14.N**, [manual lines 4757–4798](../../../manuals/claims/manual.md#L4757-L4798)).

Keep scopes and interests separate even when one event affects several units. Compare unit and association estimates for duplicate items, require a defined scope, verify who is authorized to receive payment, and resolve competing payment instructions before funds are released (rules **14.S–14.W**, [manual lines 4813–4861](../../../manuals/claims/manual.md#L4813-L4861)). Payment to an invoice recipient is not enough to establish payment authority.

### Loss assessments are a coverage question, not a payment shortcut

Before discussing an assessment-based payment, obtain the assessment notice, governing documents, stated purpose, allocation, affected property interest, repair scope, and records supporting the charge. The manual requires review of the assessment’s basis and purpose and confirmation of the applicable loss-assessment limit or endorsement amount (rules **14.Y–14.AA**, [manual lines 4865–4890](../../../manuals/claims/manual.md#L4865-L4890)). Do not treat a general reserve, maintenance charge, improvement, or unsupported association invoice as a covered assessment.

When the issued policy is an HO-6 with the HO 04 35 endorsement, read the endorsement together with the applicable HO-6 base form. HO 04 35 defines the covered assessment, collective property, covered cause of loss, allocation, legal enforceability, notice, records, cooperation, inspection, and consent-to-payment duties ([HO 04 35 2023-02, W.1–W.17 and W.34–W.38](../../../forms/HO/MS/HO-04-35/2023-02.md#L47-L112)). The HO-6 base form separately addresses loss assessments, prompt notice, supporting records, cooperation, exclusions, and preservation of recovery rights ([HO-6 2023-02, II.23–II.36](../../../forms/HO/MS/HO-6/2023-02.md#L1268-L1305)). Apply the endorsement when it changes or controls a conflicting base-form provision; do not use the manual as if it were policy wording.

Continue to keep the association’s demand, unit-owner demand, and vendor submission distinct. Obtain complete damage statements, review contractor communications without adopting unsupported opinions, and refer responsibility disputes, suspected misrepresentation, or intentional-loss concerns rather than resolving them through compromise (Chapter 14, rules **14.AC–14.AF**, [manual lines 4887–4925](../../../manuals/claims/manual.md#L4887-L4925)).

## 4. Scheduled and high-value property

At intake, identify each scheduled item and separate it from unscheduled personal property. Match the claim to the Schedule using item-specific descriptions, serial numbers, markings, inscriptions, provenance, and other identifiers. Refer disputed ownership, conflicting descriptions, material differences from the Schedule, suspected alteration or substitution, unmatched inventories, theft-account inconsistencies, authenticity disputes, and custody gaps (Chapter 17, rules **17.A–17.M**, **17.S–17.Y**, and **17.AL–17.AH**, [manual lines 5781–5860](../../../manuals/claims/manual.md#L5781-L5860), [manual lines 5910–5952](../../../manuals/claims/manual.md#L5910-L5952)).

Preserve condition before repair, cleaning, restoration, disposal, or transfer. Obtain proof of ownership, prior condition, and value; use a qualified evaluator when identification, authentication, restoration, or valuation requires specialized knowledge. Do not treat a repair estimate or internet listing as proof of pre-loss market value. Maintain a clear item-by-item valuation rationale and distinguish sentimental value from supported market value (rules **17.E**, **17.J–17.Q**, **17.AB–17.AN**, [manual lines 5799–5845](../../../manuals/claims/manual.md#L5799-L5845), [manual lines 5887–5940](../../../manuals/claims/manual.md#L5887-L5940)).

When the policy includes HO 04 61, the endorsement applies only to property specifically described in its Schedule, requires an insurable interest, and provides its own rules for identity, location, custody, theft, disappearance, breakage, accidental damage, limits, pair/set or collection treatment, and repair, restoration, replacement, or payment ([HO 04 61 2020-11, W.0–W.35](../../../forms/HO/MS/HO-04-61/2020-11.md#L9-L241)). Read those provisions with the applicable base form and policy conditions; for an HO-3 risk, the base form supplies the policy-wide duties to provide records, show damaged property, preserve recovery rights, and support ownership and value ([HO-3 2018-09, S.19–S.26](../../../forms/HO/MS/HO-3/2018-09.md#L853-L875)). Verify the actual base-form edition before taking a coverage position.

Retain control of residual-value property and verify custody before releasing high-value property to a vendor. Record the vendor, transfer details, receiving person, storage, condition, and final disposition. For scheduled-property claims, the manual requires an item-specific final disposition, including payment status, retained property, and unresolved issues before closure (Chapter 17, rules **17.AE–17.AF** and **17.AX**, [manual lines 5903–5912](../../../manuals/claims/manual.md#L5903-L5912), [manual lines 5975–5979](../../../manuals/claims/manual.md#L5975-L5979)).

## 5. Recovery, subrogation, contribution, and salvage

These are related but distinct handling tracks:

- **Subrogation** is the carrier’s pursuit, after payment, of rights against a person or organization responsible for the covered loss.
- **Contribution** is allocation of responsibility or payment among potentially responsible parties or insurers. Identify all parties and preserve the facts; do not promise an allocation without authority.
- **Salvage** is the residual-value or recovered-property issue. It can reduce net loss, but potentially material salvage may also be physical evidence for subrogation.
- **Responsible-party evidence** includes the scene, failed component, packaging and labels, photographs, video, access records, witnesses, contracts, work orders, invoices, warranties, mitigation records, and an unbroken chronology.

Open a subrogation review when an outside party may have caused or contributed to covered damage, notify the subrogation unit within 10 days after identifying a recoverable loss, and identify every potentially responsible owner, contractor, manufacturer, operator, utility, service provider, custodian, neighboring property owner, or other party (Chapter 18, rules **18.A–18.F**, [manual lines 5983–6020](../../../manuals/claims/manual.md#L5983-L6020)). Liability handling continues, but the file must record the recovery referral and all material changes.

Preserve evidence before repair, cleanup, disposal, destructive testing, or salvage transfer. Secure photographs, video, witness information, contracts, work orders, invoices, warranties, mitigation records, prior-condition information, and original communications. Refer product, contractor, utility, vehicle, water, fire, electrical, theft, vandalism, common-area, shared-system, neighboring-property, service-provider, and product-chain losses when the facts may support recovery (rules **18.G–18.S**, [manual lines 6021–6100](../../../manuals/claims/manual.md#L6021-L6100)).

Do not concede liability, accept payment, execute a release, settle a recovery demand, or authorize the insured to release a potentially responsible party without subrogation direction. Forward correspondence from a responsible party, insurer, representative, or attorney to the recovery resource and preserve the insured’s deductible recovery interest (rules **18.C–18.D**, **18.T–18.W**, [manual lines 6000–6010](../../../manuals/claims/manual.md#L6000-L6010), [manual lines 6101–6120](../../../manuals/claims/manual.md#L6101-L6120)).

For potentially material salvage, advise the insured to preserve the property, retain it for 60 days when salvage inspection may be needed, segregate it from routine disposal, protect it from weather and contamination, record custody and vendor information, and obtain approval before disposal, return, or destructive testing (rules **18.X–18.AF**, [manual lines 6121–6178](../../../manuals/claims/manual.md#L6121-L6178)). Record recovery-related storage, inspection, testing, and preservation expenses separately (rule **18.AU**, [manual lines 6240–6250](../../../manuals/claims/manual.md#L6240-L6250)).

The policy supplies the contractual recovery mechanism, while the manual supplies the operational controls. The HO-6 base form transfers recovery rights to the insurer to the extent of payment, restricts post-loss waivers, requires notice of recovery, and protects against duplicate recovery ([HO-6 2023-02, S.24–S.30](../../../forms/HO/MS/HO-6/2023-02.md#L904-L914)). The HO-3 base form imposes parallel preservation, transfer, cooperation, and reimbursement duties ([HO-3 2018-09, S.20–S.22](../../../forms/HO/MS/HO-3/2018-09.md#L1293-L1303)). Apply the form issued for the risk and coordinate any deductible or other-source recovery under the applicable policy terms.

## 6. File and closure checklist

Before payment, settlement, disposal, or closure, confirm that the file shows:

- the applicable policy and endorsement edition, coverage issue, and any reservation or referral;
- the parties, property interest, ownership, custody, access, and payment authority;
- the reported cause, observed condition, competing explanations, and evidence source;
- photographs, video, statements, records, estimates, invoices, inspections, expert work, and preservation instructions;
- the authority requested and received for payment, settlement, repair, disposal, release, testing, or salvage transfer;
- every responsible party, recovery or contribution issue, subrogation referral date, deductible interest, salvage status, and recovery-related expense; and
- the final disposition of each liability or scheduled item, unresolved issue, and reason the claim may close.

Do not close while material coverage, payment, recovery, complaint, responsibility, or evidence issues remain unresolved. Chapter 1 rule **1.AT** and Chapter 18 rules **18.AX–18.AW** require a supported closure record and continued handling or reopening when material facts change ([manual Chapter 1](../../../manuals/claims/manual.md#L13-L190), [manual lines 6255–6283](../../../manuals/claims/manual.md#L6255-L6283)).

### Related guidance

- [Liability Claim Handling Guidance](../guidelines/liability-claim-handling.md)
- [Incidental Business and Personal Injury](../../coverage/liability/incidental-business-and-personal-injury.md)
- [Loss Assessment](../../coverage/property/loss-assessment.md)
- [Personal Property Limits and Scheduling](../../coverage/property/personal-property-limits-and-scheduling.md)
