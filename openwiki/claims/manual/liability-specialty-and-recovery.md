---
type: claims-guidance
title: Liability, Specialty Claims, and Recovery
description: Claims-manual handling for liability, condominium loss assessment, scheduled personal property, subrogation, salvage, and specialist referrals. Separates policy authority and coverage analysis from recovery controls and escalation decisions.
tags: [claims handling, liability, condominium, scheduled property, subrogation, salvage, referrals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-ca7a750da91cc1e96f01bfb9
    resource: repo://forms/HO/MS/HO-04-35/2023-02.md
  - id: openwiki-source-88c622c73b9f6c05a612e286
    resource: repo://forms/HO/MS/HO-04-61/2020-11.md
  - id: openwiki-source-48b56021dc3e482bccea702e
    resource: repo://forms/HO/MS/HO-24-71/2011-05.md
  - id: openwiki-source-f4fc59de1cb7591d8be379e1
    resource: repo://forms/HO/MS/HO-24-82/2011-05.md
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Liability, Specialty Claims, and Recovery

This page is an internal handling guide, not a coverage grant. Use the policy in force, its declarations, and attached endorsements to decide coverage; use the [Liability Claim Handling Guidance](../../../guidelines/claims/liability-claim-handling.md) for the liability workflow and the [Property Claims Handling Manual](../../../manuals/claims/manual.md) for authority, documentation, recovery, salvage, and referral controls. The guidance expressly says it does not create coverage or replace policy terms, and that the policy's insuring agreement and conditions govern ([Liability Claim Handling Guidance](../../../guidelines/claims/liability-claim-handling.md)#L10-L17). For policy-facing context, see [Incidental Business and Personal Injury](../../coverage/liability/incidental-business-and-personal-injury.md) and [Loss Assessment](../../coverage/property/loss-assessment.md).

## Operating model

Keep four decisions separate:

1. **Authority:** who may investigate, negotiate, approve, communicate, or commit payment, and when the matter must be escalated.
2. **Coverage:** whether the reported event, property, injury, assessment, or liability falls within the controlling policy and endorsement.
3. **Recovery:** whether another person, carrier, contractor, custodian, or vendor may owe reimbursement or whether paid property has residual salvage value.
4. **Referral:** whether seriousness, technical complexity, coverage uncertainty, legal exposure, or recovery potential requires leadership, counsel, defense, recovery, SIU, or a qualified specialist.

```mermaid
flowchart TD
    R["Report received"] --> A["Verify policy, parties, role, and authority"]
    A --> F["Preserve facts, property, records, and legal papers"]
    F --> C["Apply controlling policy and endorsement"]
    C --> D{"Coverage and handling path clear?"}
    D -->|"yes"| H["Handle within assigned authority"]
    D -->|"no"| Q["Refer coverage or specialist issue"]
    H --> X{"Recovery or salvage potential?"}
    Q --> X
    X -->|"yes"| Y["Protect rights and notify recovery resource"]
    X -->|"no"| Z["Document basis and continue handling"]
    Y --> Z
    Z --> K{"Material disposition approved?"}
    K -->|"yes"| L["Communicate, pay, settle, or close"]
    K -->|"no"| M["Escalate before commitment"]
```

*This flow summarizes the verified separation between policy analysis, delegated authority, preservation, recovery, and escalation.*

## Authority and file discipline

Before extending coverage guidance or authorizing payment, verify policy status, identify the policyholder and claimant, and review the applicable policy terms. Keep coverage analysis distinct from damage evaluation: an estimate measures a claimed loss but does not establish that the policy responds ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L26-L40). Do not waive conditions, alter policy terms, or create coverage through correspondence; policy modification requires authorized approval ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L34-L40).

Create and maintain a factual claim file. Record the report source, date, location, affected interest, known versus unverified facts, material communications, requested records, inspections, decisions, pending actions, and authority restrictions. Use qualified resources when conditions exceed assigned expertise, and preserve evidence before disposal or repair when it may affect cause, extent, coverage, or recovery ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L42-L64).

The manual requires referral before committing to a settlement or payment when the evaluated loss exceeds $25,000, and prohibits dividing activity to avoid an authority referral ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L126-L144). It also requires approval for formal reservation or denial communications and referral of coverage ambiguity, unusual facts, or significant dispute ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L162-L172). These are authority controls, not coverage conclusions.

## Liability claims

### Coverage and defense review

Start with the policy in force for the alleged event and every applicable endorsement. The business-pursuits endorsement provides personal-liability coverage for damages because of bodily injury or property damage for which an insured is legally liable when the injury or damage arises out of the insured's business pursuit; it separately provides medical-payments coverage for necessary bodily-injury expenses caused by an applicable occurrence ([HO 24 71 Business Pursuits](../../../forms/HO/MS/HO-24-71/2011-05.md)#L27-L31). It also covers premises used for the pursuit and acts or omissions within its scope, but does not make another person an insured ([HO 24 71 Business Pursuits](../../../forms/HO/MS/HO-24-71/2011-05.md)#L31-L35).

The business-pursuits endorsement requires a prompt occurrence report, forwarding of demands and legal papers, cooperation, evidence preservation, and consent before voluntary payment, assumption of an obligation, or expense other than reasonable emergency care ([HO 24 71 Business Pursuits](../../../forms/HO/MS/HO-24-71/2011-05.md)#L43-L47). Its defense provision applies to a claim or suit seeking covered damages; the duty ends when the applicable damages limit is paid, and investigation, defense, and settlement remain insurer-controlled within the endorsement ([HO 24 71 Business Pursuits](../../../forms/HO/MS/HO-24-71/2011-05.md)#L37-L43).

Personal-injury handling is a separate endorsement analysis. HO 24 82 covers an insured's legal liability for damages because of personal injury arising from a listed offense committed during the policy period, including false arrest, malicious prosecution, wrongful entry or eviction, defamation, and specified privacy offenses ([HO 24 82 Personal Injury Coverage](../../../forms/HO/MS/HO-24-82/2011-05.md)#L19-L27). It provides a defense even when allegations are groundless, false, or fraudulent, but only for a claim or suit seeking damages within that coverage ([HO 24 82 Personal Injury Coverage](../../../forms/HO/MS/HO-24-82/2011-05.md)#L27-L31).

Do not treat an allegation as a verified fact or a defense as an admission of coverage. Apply exclusions and limits after identifying the alleged offense, insured, location or personal activity, policy period, legally imposed damages, and any applicable business, professional-services, intentional-conduct, criminal, vehicle, watercraft, aircraft, pollution, employment, or other exclusion ([HO 24 82 Personal Injury Coverage](../../../forms/HO/MS/HO-24-82/2011-05.md)#L31-L45). The liability guidance likewise requires documentation of material coverage questions, factual disputes, and communications, and permits assistance from leadership, legal, or underwriting for unusual exposure or material coverage issues ([Liability Claim Handling Guidance](../../../guidelines/claims/liability-claim-handling.md)#L10-L17).

### Handling path

Open the liability file promptly, contact the insured, identify the claimant and alleged conduct, preserve scene and damaged-property evidence, and avoid admissions of liability. The manual calls for referral of serious-injury allegations or complex liability facts before material disposition ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L2520-L2625). Continue ordinary factual investigation while a coverage, defense, or recovery referral is pending unless directed otherwise.

For a demand or suit, secure the complete legal papers, identify the relief sought, compare the allegations and known facts with the policy and endorsements, and obtain required review before issuing a reservation, denial, settlement, or other material position. Do not promise payment or accept responsibility beyond assigned authority. A liability claim may be within routine handling only when the insured, claimant, occurrence location, alleged conduct, and requested relief are sufficiently identifiable and no specialized issue controls ([Liability Claim Handling Guidance](../../../guidelines/claims/liability-claim-handling.md)#L21-L29).

## Condominium and loss-assessment claims

### Coverage decision

Use the controlling loss-assessment endorsement attached to the policy. HO 04 35 covers a loss assessment charged against the insured by an association when it arises from a covered cause of loss or covered liability. The assessment must be legally chargeable to the insured as an owner or tenant; covered property assessments concern collective property or a master-policy deductible, while liability assessments concern property damage for which the association is legally liable ([HO 04 35 Loss Assessment Coverage](../../../forms/HO/MS/HO-04-35/2023-02.md)#L15-L31).

The endorsement covers only the portion properly allocated to the insured and excludes an assessment that is not legally enforceable, concerns property owned solely by the insured, or reflects ordinary maintenance, betterment, enhancement, non-covered planning or workmanship, fines, penalties, intentional or dishonest acts, business activity, contractual or purely economic loss, or other stated exclusions ([HO 04 35 Loss Assessment Coverage](../../../forms/HO/MS/HO-04-35/2023-02.md)#L31-L49). Therefore, obtain the association's assessment, governing instrument, allocation calculation, master-policy information, cause-of-loss evidence, judgment or settlement materials, and proof of legal enforceability before deciding the covered portion.

### Handling and authority

The insured must give prompt notice, send assessment notices and related records, preserve evidence, cooperate with association and other investigations, and avoid voluntary payment, assumed obligation, expense, or settlement without insurer consent except reasonable protective expenses ([HO 04 35 Loss Assessment Coverage](../../../forms/HO/MS/HO-04-35/2023-02.md)#L49-L55). The insured must establish both the legal basis and proper allocation of the assessment and that it arises from a covered cause or covered liability; the insurer may investigate and settle and may pay the association, insured, or another legally entitled person ([HO 04 35 Loss Assessment Coverage](../../../forms/HO/MS/HO-04-35/2023-02.md)#L55-L61).

Coordinate with the association, landlord, tenant, property manager, lender, or other interested party only for claim-relevant information. Confirm any condominium dwelling default limit or other applicable limit before communicating a definitive amount; escalate uncertainty rather than treating a default handling position as a coverage determination ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L4877-L4889).

## Scheduled personal property

### Identity and coverage

HO 04 61 applies only to property described in the Schedule. The Schedule identifies the insured property; an insured must have an ownership interest or legal responsibility and an insurable interest at the time of loss. An entry in the Schedule does not create coverage for different, newly acquired, or non-insured property ([HO 04 61 Scheduled Personal Property](../../../forms/HO/MS/HO-04-61/2020-11.md)#L8-L20).

The endorsement covers scheduled property for accidental direct physical loss, including specified theft, mysterious disappearance, breakage, accidental damage, and listed causes, wherever located subject to the endorsement and policy exclusions ([HO 04 61 Scheduled Personal Property](../../../forms/HO/MS/HO-04-61/2020-11.md)#L22-L40). Apply the schedule description to determine item identity, collection, pair, set, or group scope; do not combine separate limits for the same loss, and do not treat sentimental value as proof of the payable amount ([HO 04 61 Scheduled Personal Property](../../../forms/HO/MS/HO-04-61/2020-11.md)#L42-L65).

### Evidence, settlement, and salvage

Ask for the schedule, ownership and insurable-interest evidence, identifying records, location and custody history, police report where theft is alleged, photographs, repair or appraisal records, and proof of loss. The insured must protect property from further loss, permit inspection, retain damaged property until a reasonable inspection opportunity, and not dispose of potentially material property without agreement ([HO 04 61 Scheduled Personal Property](../../../forms/HO/MS/HO-04-61/2020-11.md)#L8-L20).

The insurer may repair, restore, replace, or pay within the scheduled limit; may require title or surrender of damaged or recovered property after full-value payment; and must be notified if lost property is recovered so it can determine whether to retain it or return it against repayment ([HO 04 61 Scheduled Personal Property](../../../forms/HO/MS/HO-04-61/2020-11.md)#L62-L75). Preserve carrier recovery and salvage interests before releasing, replacing, or disposing of an item.

## Recovery, subrogation, contribution, and salvage

Identify possible subrogation, contribution, salvage, or other recovery as soon as the cause, responsible party, custodian, contractor, manufacturer, carrier, tenant, vendor, or other insurer becomes apparent. Preserve evidence and do not release a responsible party or compromise recovery rights without authorized review ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L180-L192). The manual requires notice to the subrogation unit within 10 days after identifying a recoverable loss, and requires the handler to continue liability work while recovery review proceeds ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L5985-L6003, [Property Claims Handling Manual](../../../manuals/claims/manual.md)#L3013-L3023).

For liability payments, the business-pursuits endorsement preserves the insurer's right to pursue the person responsible for paid damages, requires the insured to preserve and assist with recovery, and provides for sharing recovery when required by law or policy terms ([HO 24 71 Business Pursuits](../../../forms/HO/MS/HO-24-71/2011-05.md)#L237-L240). The personal-injury endorsement likewise permits the insurer to exercise the insured's recovery rights and transfers those rights to the insurer to the extent of payment, with an insured cooperation duty ([HO 24 82 Personal Injury Coverage](../../../forms/HO/MS/HO-24-82/2011-05.md)#L197-L200).

For scheduled property, preserve rights against a carrier or other responsible person after transportation loss, and retain control of paid or recovered property as the endorsement requires ([HO 04 61 Scheduled Personal Property](../../../forms/HO/MS/HO-04-61/2020-11.md)#L34-L40, [HO 04 61 Scheduled Personal Property](../../../forms/HO/MS/HO-04-61/2020-11.md)#L62-L75). For all property claims, reconcile prior payments, advances, recoveries, and residual value before authorizing additional payment or final disposition ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L106-L116).

Before repair, cleanup, disposal, or salvage activity changes the condition, secure available evidence. The manual requires retaining damaged property for 60 days when salvage inspection may be needed, completing subrogation review or obtaining release authority before disposal, segregating material salvage where practical, protecting it from further damage, and documenting any vendor transfer ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L6017-L6023, [Property Claims Handling Manual](../../../manuals/claims/manual.md)#L6129-L6157). Refer salvage with material value and do not release it without direction ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L6585-L6593).

## Referral matrix

Specialist referral is mandatory when the issue exceeds routine adjustment, not merely when a claim is inconvenient. The manual specifically requires referral for serious bodily injury and says not to evaluate liability exposure without direction; it also requires referral for fine arts, collectibles, unique property, electronic data or specialized equipment, contractor disputes, and alleged defective construction or workmanship ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L6325-L6348, [Property Claims Handling Manual](../../../manuals/claims/manual.md)#L6490-L6553). Preserve the item or condition, keep communications neutral, and document the referral recipient and instructions.

| Trigger | Immediate handling | Referral / decision owner |
|---|---|---|
| Serious bodily injury or complex liability facts | Preserve scene, records, statements, and legal papers; make no liability admission | Claim leadership and appropriate liability, defense, or legal resource |
| Coverage ambiguity, unusual facts, significant dispute, or mixed covered and excluded allegations | Continue neutral fact development; document the issue and policy language | Claim leadership, legal, or underwriting as appropriate |
| Evaluated loss above $25,000 or settlement/payment above assigned authority | Do not commit or split transactions to avoid referral | Designated authority |
| Viable subrogation, contribution, or recovery opportunity | Preserve evidence and rights; do not release responsible parties | Recovery/subrogation resource |
| Material salvage value or potentially material evidence | Secure, segregate, protect, and document custody; do not dispose or release | Recovery/salvage resource |
| Technical causation, valuation, roof, engineering, appraisal, or other issue outside assigned expertise | Preserve the condition and use neutral descriptions | Qualified specialist through authorized vendor process |
| Formal reservation, denial, or other material coverage position | Complete factual and policy review; do not issue without required approval | Authorized coverage reviewer / claim leadership |

These triggers are handling and ownership rules. They do not decide whether a claim is covered. The file must show the trigger, information supplied, direction received, and action taken.

## Closeout checklist

Before payment, settlement, or closure, confirm: the applicable policy and endorsement were reviewed; party, ownership, insured status, limits, deductibles, and allocation were verified; legal papers and material evidence were preserved; coverage and valuation analyses are separate; authority approvals are documented; recovery and salvage were reviewed; specialist findings are in the file; communications are factual and approved; and no open referral or diary item is being closed prematurely. Reopen when material new information arrives after closure ([Property Claims Handling Manual](../../../manuals/claims/manual.md)#L3019-L3031).
