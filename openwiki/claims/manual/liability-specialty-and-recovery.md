---
type: claims-guidance
title: Liability, Specialty Claims, and Recovery
description: Manual handling routes for liability, mold, condominium, scheduled and high-value property, ordinance or law, subrogation, salvage, and other specialist claims. Use this page to separate coverage analysis, responsibility for the property, recovery rights, and payment authority before committing the carrier.
tags: [claims, liability, specialty-claims, mold, condominium, scheduled-property, ordinance-or-law, subrogation, salvage]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-ca7a750da91cc1e96f01bfb9
    resource: repo://forms/HO/MS/HO-04-35/2023-02.md
  - id: openwiki-source-88c622c73b9f6c05a612e286
    resource: repo://forms/HO/MS/HO-04-61/2020-11.md
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
  - id: openwiki-source-826017f9c17ff1c446a5e4f6
    resource: repo://guidelines/claims/mold-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-2cf1b29512817bd0bdda6254
    resource: repo://training/condo-master-policy-gap.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Liability, Specialty Claims, and Recovery

Specialty handling begins with routing, not with a payment answer. The claims manual requires the adjuster to identify subrogation, salvage, contribution, and recovery opportunities; preserve evidence; and avoid actions that impair recovery rights. It also requires authority review before a claim above $25,000 is committed to payment or settlement. Those are handling controls, not coverage grants: the issued policy, endorsements, and applicable law control coverage.

Use this page with [Liability Claim Handling Guidance](../guidelines/liability-claim-handling.md), [Fungi and Mold Claim Handling Guidance](../guidelines/mold-claim-handling.md), [Loss Assessment Coverage](../../coverage/property/loss-assessment.md), and [Personal Property Limits and Scheduling](../../coverage/property/personal-property-limits-and-scheduling.md). The specialist guidance is internal operating material and does not replace the contract.

## Route the claim before you promise payment

The first decision is which interests and workstreams are present. A single event can contain direct property damage, a third-party liability allegation, an association assessment, a scheduled-item valuation issue, and a recovery opportunity. Open and document each applicable path instead of allowing one label, such as “water loss” or “condo claim,” to decide the outcome.

```mermaid
flowchart TD
    Start["Reported claim"] --> Facts["Identify cause, damaged property, parties, and policy"]
    Facts --> Liability{"Third party alleges injury or damage?"}
    Liability -->|Yes| LiabilityPath["Separate liability investigation and coverage review"]
    Liability -->|No| Property["Evaluate insured property and applicable coverage"]
    Facts --> Moisture{"Mold, microbial matter, or persistent moisture?"}
    Moisture -->|Yes| MoldPath["Mold file, mitigation, source and scope review"]
    Facts --> Shared{"Association or shared-property interest?"}
    Shared -->|Yes| CondoPath["Determine responsibility, master policy, and assessment"]
    Facts --> Scheduled{"Scheduled or high-value item?"}
    Scheduled -->|Yes| ValuePath["Match schedule, preserve custody, validate value"]
    Property --> Code{"Ordinance or law cost claimed?"}
    Code -->|Yes| CodePath["Confirm covered loss and enforced requirement"]
    Facts --> Recovery{"Outside party may have caused or contributed?"}
    Recovery -->|Yes| RecoveryPath["Preserve evidence and refer recovery"]
    LiabilityPath --> Authority["Check referral and payment authority"]
    MoldPath --> Authority
    CondoPath --> Authority
    ValuePath --> Authority
    CodePath --> Authority
    RecoveryPath --> Authority
    Authority --> Decision["Document supported coverage, responsibility, recovery, and payment decision"]
```

*This flow shows the parallel workstreams that may be required before a final claim decision.*

### Universal intake controls

1. **Identify the contract first.** Confirm the policy period, governing form edition, endorsements, schedules, insured interest, applicable limits and deductibles, and any other insurance. A guide or estimate cannot expand coverage.
2. **Separate four questions in the file.** Record (a) what happened and what property was damaged, (b) which policy provision may respond, (c) who owns or must repair the property, and (d) who may ultimately bear or recover the cost. Do not treat maintenance responsibility as proof of insurance responsibility, or an assessment as proof of covered loss.
3. **Preserve before altering.** Photograph the condition and suspected cause, retain relevant materials and records, and document mitigation, access limits, custody, and any work already performed. The manual requires preservation before repairs, cleanup, disposal, or salvage activity can alter evidence.
4. **Keep emergency protection distinct from permanent work.** Reasonable steps to prevent additional damage may be necessary while coverage remains under review. Emergency stabilization is not an approval of remediation, replacement, code upgrades, or other disputed work.
5. **Use neutral communications.** Explain what is being investigated, request targeted information, and avoid admissions, promises, unsupported health conclusions, or contractor-driven coverage conclusions.

## Liability claims

A conventional negligence report can remain in ordinary handling when the claimant, insured, location, alleged conduct, and claimed bodily injury, property damage, or personal and advertising injury are reasonably identifiable. The liability guidance ties that handling to the applicable liability coverage grant and the Duties in the Event of Occurrence, Offense, Claim, or Suit condition. Analyze the insured’s alleged conduct and the claimant’s alleged harm separately from any first-party property adjustment.

For every liability matter, establish:

- the claimant’s status and the insured’s duty, control, or relationship to the location or operation;
- the accident or occurrence, claimed injury or damage, causation, notice, defenses, and damages;
- whether the allegation concerns ongoing operations, completed operations, rented premises, contractual liability, auto exposure, personal and advertising injury, or another distinct provision; and
- whether a suit, demand, release, tender, indemnity agreement, or additional-insured issue requires defense or legal review.

Do not use a first-party roof valuation schedule, coinsurance threshold, or property settlement concept to decide third-party fault or damages. The liability guidance expressly requires a separate liability analysis under the liability insuring agreement. Do not direct the insured to admit fault, promise payment, or accept responsibility; the no-voluntary-payment condition remains relevant.

### Liability referral boundaries

Refer for coverage or legal review when an exclusion, endorsement, condition, release, contractual allocation, conflict between insureds, or conflict between the defense and coverage positions may affect the matter. Refer when related allegations may affect limits, aggregates, notice, defense strategy, or recovery rights. A liability matter with evaluated exposure above $50,000 requires referral under the liability guidance, even though the general manual also requires authority review above $25,000. Never split related allegations or estimates to avoid review. Continue necessary defense and investigation activity unless the referral direction says otherwise.

When a third party may have caused or contributed to the insured’s covered damage, open the recovery path as well as the liability path. Do not concede liability for the carrier or insured to a potentially responsible party; forward correspondence, demands, and release proposals to the recovery or subrogation unit.

## Mold, fungi, and persistent moisture

Open the mold handling path as soon as the report suggests visible growth, odor, staining, moisture intrusion, concealed damage, or microbial matter. The mold guidance requires a separate mold handling file and a cause-based review. Visible mold does not itself establish a covered loss: distinguish direct physical loss from damage caused by fungi or mold, and evaluate whether the condition arose from a sudden covered water event, long-term seepage, humidity, condensation, maintenance, construction defect, or another excluded cause under the applicable policy provision.

At intake and inspection:

- identify when the condition was discovered, the reported moisture source, prior repairs or losses, occupancy, and actions taken before notice;
- photograph or video accessible affected areas before removal when safe and practicable; preserve samples, removed materials, environmental reports, and remediation records when they may establish cause or extent;
- separate emergency extraction, drying, containment, and debris handling from remediation, testing, repair, and replacement;
- inspect or obtain reliable inspection evidence, review mitigation invoices and affected locations, and do not treat a vendor’s conclusion as the coverage decision; and
- reserve the coverage determination until cause, scope, policy provisions, limitations, exclusions, and applicable authority are evaluated.

The mold guidance requires referral before a coverage determination when the claimed amount exceeds $10,000. It also requires referral for widespread or hidden moisture migration, an unidentified source, long-term or repeated leakage, conflicting inspection evidence, early demolition, unsupported remediation invoices, related prior losses, outside-party responsibility, laboratory or environmental findings beyond ordinary handling, health or habitability allegations, regulatory involvement, or a materially expanding scope. Extensive environmental testing, intrusive sampling, specialized analysis, and work that may materially affect coverage or settlement require appropriate authority.

The adjuster may authorize reasonable investigation and emergency protection within assigned authority, but must not communicate that inspection, mitigation, or vendor assignment means mold remediation is covered. A reservation, limitation, denial, or settlement involving disputed fungi or mold costs requires the appropriate review and approval.

See [Mold Claim Handling Guidance](../guidelines/mold-claim-handling.md) for the detailed moisture and microbial workflow. For a water loss that involves mold, use the water path for the initiating event and the mold path for microbial cause, scope, and remediation; do not collapse them into one coverage conclusion.

## Condominium and association claims

A condominium loss can involve at least three distinct interests: association or common property, the unit owner’s insured property and improvements, and an assessment charged to the unit owner. Determine ownership and repair responsibility from the declaration, association governing documents, master policy, unit-owner policy, inspection, and repair scope. A visible location inside a unit does not by itself establish who owns the damaged component or which policy must pay. Maintenance responsibility likewise does not automatically decide insurance responsibility.

For a unit or association report, obtain separate damage statements from the unit owner and association when both seek payment. Identify the damaged component, the source of loss, the party responsible for repair, the applicable master-policy treatment, unit improvements or betterments, personal property, loss of use, deductibles, and any assessment notice. Analyze the cause of loss and the damaged property separately: a common pipe may cause damage to unit-owner property without making the association responsible for every item, and association responsibility for a repair does not automatically create unit-owner coverage.

### Loss assessment is not a shortcut around the gap

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-04-35/2023-02.md] file "../../forms/HO/MS/HO-04-35/2023-02.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The governing endorsement edition matters. The 2023-02 [HO 04 35 Loss Assessment Coverage form](../../forms/HO/MS/HO-04-35/2023-02.md) states that it supersedes the 2014-04 edition for policies effective on or after 2023-02-01; use the edition attached to the policy.

Under the 2023-02 form, loss assessment coverage applies to an assessment charged against the insured by an association. The assessment must be legally chargeable to the insured as owner or tenant and must arise from either:

- direct physical loss to collective property caused by a covered cause of loss, including an assessment for a deductible under a master policy; or
- property damage for which the association is legally liable, resulting from an occurrence to which the coverage applies.

The form defines collective property to include property owned collectively or property the association is responsible for under an agreement or governing instrument. It pays only the insured’s properly allocated share, not another member’s share, and does not cover an assessment for property owned solely by the insured. An assessment is not covered merely because the association issued it: obtain the assessment notice, governing authority, loss facts, master-policy or association records, allocation, and any recovery or other-insurance information. Separate covered and excluded amounts rather than paying an unallocated demand.

Payment authority and coverage authority remain separate. Confirm the endorsement limit, deductible, policy terms, and required approval before communicating a payment position. If the assessment includes covered and uncovered charges, or the association’s allocation, responsibility, or authority is disputed, refer before finalizing the position.

## Scheduled and high-value property

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-04-61/2020-11.md] file "../../forms/HO/MS/HO-04-61/2020-11.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Treat the schedule as an identity and coverage boundary, not as a generic description of valuable property. The claims manual requires the adjuster to identify each scheduled item, separate it from unscheduled personal property, compare the claim to the schedule, and record identifying marks, inscriptions, serial information, ownership, prior condition, and value. The 2020-11 [HO 04 61 Scheduled Personal Property form](../../forms/HO/MS/HO-04-61/2020-11.md) covers only property specifically described in the Schedule and requires the insured to have an ownership interest or legal responsibility and an insurable interest at the time of loss. Its coverage can follow the described property away from the residence, but it does not extend to similar property that is not described.

Before settlement or disposition:

- obtain the schedule, policy edition, item description, claimed cause, proof of ownership, prior-condition evidence, and value support;
- preserve the damaged item and its condition; do not authorize repair, cleaning, restoration, or disposal before necessary inspection;
- preserve theft reports, custody records, shipping or entrusted-possession records, and recovery information;
- apply the correct scheduled-item deductible, sublimit, and applicable valuation terms; and
- keep item-specific payment and final-disposition notes so scheduled and unscheduled property are not combined.

Use a qualified evaluator when authentication, provenance, restoration, collectible value, or specialized valuation cannot be resolved from ordinary market evidence. Refer ownership disputes, conflicting schedule descriptions, suspected alteration or substitution, authenticity disputes, missing or disputed custody, inadequate value support for antiques or collectibles, repeated similar losses, shipment or entrusted-possession losses, and disputed vendor, dealer, repairer, appraiser, or custodian roles. Do not treat a repair estimate as proof of pre-loss value, or an internet listing as proof of a completed market transaction.

## Ordinance or law

Ordinance or law is an additional-cost analysis attached to a covered property loss; it is not a way to turn maintenance, deterioration, voluntary improvement, or an authority’s general requirement into covered damage. The manual requires confirmation of covered direct physical loss before opening ordinance-or-law handling, identification of the damaged component, and separation of damaged from undamaged property.

Use this sequence:

1. Establish the covered direct physical loss and the baseline repair or replacement scope without the claimed requirement.
2. Obtain the applicable authority’s requirement, confirm that it applies to this location, occupancy, repair scope, and time of enforcement, and distinguish mandatory work from contractor preference.
3. Obtain separate estimates for baseline restoration and required compliant work. Allocate demolition, professional services, permits, testing, temporary measures, environmental handling, and debris rather than combining them.
4. Exclude elective improvements in appearance, capacity, efficiency, utility, marketability, or redesign unless the authority requires them. Do not presume a whole-building scope from a partial loss.
5. Inspect or document completed work when the compliance amount is material, reconcile change orders and estimate revisions, and identify the ordinance-or-law amount separately from direct repair cost.

Do not authorize code-related work before the coverage position is supported, except necessary emergency protection within authority. The manual permits emergency repair expense without prior approval up to $2,500, subject to preserving invoices, photographs, and damaged materials when practicable. Refer condemnation, unsafe-structure determinations, occupancy restrictions, unclear authority requirements, structural disputes, and unresolved coverage questions. The controlling policy’s Ordinance or Law provision—not the contractor’s estimate—determines what additional amount is payable.

## Subrogation, contribution, and salvage

Recovery is a parallel workstream, not a post-claim cleanup task. Open a subrogation review when a party outside the insured may have caused or contributed to covered damage. The manual requires notice to the subrogation unit within 10 days after identifying a recoverable loss. Record the responsible party, chronology, cause facts, evidence, contracts, warranties, invoices, photographs, witnesses, and preservation steps.

Before repair, cleanup, disposal, salvage transfer, or destructive testing:

- secure photographs, video, access records, witness information, contracts, work orders, invoices, warranties, mitigation records, product packaging, labels, and affected components;
- refer product, contractor, utility, vehicle, water, fire, electrical, theft, or vandalism causes when another party may be responsible;
- preserve the insured’s deductible recovery interest and do not permit the insured to release a potentially responsible party without subrogation review;
- do not accept recovery payment, execute a release, settle a recovery demand, or concede responsibility without subrogation-unit direction; and
- forward correspondence from a responsible party, insurer, representative, or attorney to the subrogation unit.

The manual requires damaged property to be retained for 60 days when salvage inspection may be needed. Segregate potentially material salvage from routine disposal, protect it from weather, contamination, theft, and further damage, identify any salvage vendor and custody transfer, and do not dispose of it until subrogation review is complete or release authority is documented. Salvage evaluation does not reduce a separately supported ordinance-or-law demolition requirement.

The scheduled-property form also requires the insured to preserve rights of recovery against a carrier or other responsible person for covered transportation loss. The 2023-02 loss-assessment form provides for subrogation after payment and requires the insured not to impair those rights. These contract duties reinforce the manual’s recovery controls; they do not authorize an adjuster to make a recovery settlement outside assigned authority.

## Other specialist paths and authority boundaries

Refer rather than force a routine answer when the issue cannot be reliably resolved from ordinary inspection and the applicable contract. Typical triggers include:

- **Coverage or legal:** an exclusion, endorsement, condition, reservation, release, suit, contractual tender, additional-insured issue, conflict, or unclear policy edition;
- **Technical or safety:** structural instability, unsafe access, concealed damage, competing expert opinions, destructive testing, authenticity or provenance questions, or a repair method requiring specialized expertise;
- **Fraud or document integrity:** altered evidence, inconsistent accounts, duplicate invoices, unsupported charges, staged damage, suspected substitution, or misrepresentation indicators; and
- **Shared responsibility or recovery:** association, landlord, tenant, neighbor, contractor, vendor, utility, manufacturer, carrier, custodian, or other outside party may own, control, have caused, or be responsible for the damaged property.

Apply the most specific referral rule when multiple paths overlap. Examples include mold over $10,000, liability exposure over $50,000, and the general claims-manual authority referral for evaluated amounts above $25,000. Do not treat a threshold as a coverage decision, and do not avoid a threshold by fragmenting a related claim. Document the trigger, evidence provided, requested decision, authority response, and interim actions.

### Final file checklist

Before a final payment, denial, limitation, settlement, or closure, the file should show:

- the governing policy and endorsement edition and the coverage provision applied;
- the cause, damaged property, ownership or repair responsibility, and allocation of any shared or assessed amount;
- evidence preserved before repair, disposal, salvage, demolition, or destructive testing;
- specialist, legal, recovery, or authority referrals and their outcomes;
- separate treatment of direct damage, remediation, code compliance, betterment, deductible, salvage, and recovery; and
- the payment authority, payee, amount, prior payments, recoveries, and clear explanation given to the insured or claimant.

A referral is a control point, not a coverage answer. Continue necessary mitigation, investigation, defense, communication, and evidence preservation while the referred issue is resolved, unless the assigned authority directs otherwise.
