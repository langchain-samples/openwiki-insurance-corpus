---
type: claims-guidance
title: Liability Claim Handling
description: Internal workflow for receiving, investigating, defending, settling, escalating, and recovering bodily-injury, property-damage, and related liability claims. Keeps operational guidance separate from the controlling Coverage E/F policy terms.
tags: [claims, liability, bodily injury, property damage, defense, settlement, recovery]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-48b56021dc3e482bccea702e
    resource: repo://forms/HO/MS/HO-24-71/2011-05.md
  - id: openwiki-source-914d8ff237a5543166c6b70c
    resource: repo://forms/HO/MS/HO-24-73/2011-05.md
  - id: openwiki-source-f4fc59de1cb7591d8be379e1
    resource: repo://forms/HO/MS/HO-24-82/2011-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---
# Liability Claim Handling

## Purpose and status

This page is internal claims-handling guidance, not contract authority. It organizes the work needed to evaluate a liability report, but it does not create coverage, change a policy term, or promise a defense or payment. The applicable policy, declarations, endorsements, claim facts, and applicable law control the insured’s rights and the carrier’s obligations.

Use the workflow with the policy in force for the reported occurrence or offense. Keep three questions separate in the file:

1. **What was reported?** Record allegations, known facts, disputed facts, and evidence sources without converting an allegation into a finding.
2. **What does the policy require or allow?** Compare the occurrence, bodily injury, property damage, personal and advertising injury, defense, exclusions, conditions, limits, and endorsements to the facts.
3. **What operational action is authorized?** Investigate, appoint counsel, reserve rights, negotiate, settle, pay, refer, or pursue recovery only within the assigned role and authority.

The [liability claim-handling guideline](../../../guidelines/claims/liability-claim-handling.md) is the primary operational source. The [claims manual](../../../manuals/claims/manual.md) supplies the broader file, authority, defense, and recovery controls. The policy forms below are controlling contract sources for the Coverage E/F distinction; they are not replaced by this page.

## End-to-end handling flow

```mermaid
flowchart TD
    intake["Receive occurrence, offense, claim, or suit notice"] --> file["Open liability file and record source"]
    file --> identify["Identify insureds, claimant, location, service, and deadlines"]
    identify --> evidence["Collect allegations, policy, statements, records, and physical evidence"]
    evidence --> coverage["Compare facts with Coverage E or F, exclusions, endorsements, and conditions"]
    coverage --> issue{"Material coverage defense or unusual exposure?"}
    issue -->|"Yes"| reserve["Refer and issue approved reservation within 15 days"]
    issue -->|"No"| defense{"Potentially covered suit or defense need?"}
    reserve --> defense
    defense -->|"Yes"| counsel["Assign and coordinate defense counsel"]
    defense -->|"No"| evaluate["Evaluate liability, damages, and recovery"]
    counsel --> evaluate
    evaluate --> threshold{"Evaluated exposure above $50,000 or other referral trigger?"}
    threshold -->|"Yes"| escalate["Refer before material disposition; continue necessary handling"]
    threshold -->|"No"| resolve{"Settlement or other resolution supported?"}
    escalate --> resolve
    resolve -->|"Yes"| authority["Obtain assigned settlement authority and required release"]
    resolve -->|"No"| monitor["Update diary, investigate, and reassess"]
    authority --> recovery["Protect contribution, indemnity, and recovery rights"]
    recovery --> close["Close only after defense, indemnity, expense, recovery, and reporting are resolved"]
    monitor --> evaluate
```

*This flow shows the operational sequence; the applicable policy controls whether a defense, payment, or indemnity obligation exists.*

## 1. Intake, identification, and file setup

Open a liability file when notice of an occurrence, offense, claim, or suit is received. Capture the source and substance of the report, reported date and location, the named insured and every additional insured, the claimant and representatives, and whether the communication is a demand, pleading, summons, or other notice. The [liability chapter of the claims manual](../../../manuals/claims/manual.md#chapter-8--liability-claims) treats notice received within 30 days as timely and requires escalation when delayed notice may affect investigation; record the reported notice date rather than assuming timeliness. Preserve service information and transmission details for a suit or demand because they may affect a defense response.

Obtain the complaint, demand, summons, correspondence, photographs, recordings, contracts, invoices, reports, and other available materials relevant to liability or damages. Ask for the insured’s account and identify witnesses or other persons with relevant knowledge. Keep the claimant’s account, the insured’s account, observed conditions, and verified facts distinct. Record material differences rather than resolving them by assumption.

Confirm the policy in force for the reported event before making a coverage statement or assigning counsel. Identify the applicable policy form, declarations, endorsements, limits, and conditions. Claim investigation is not an acceptance of coverage. Preserve damaged property and other evidence when practical, while allowing reasonable safety and mitigation measures.

## 2. Coverage boundary: Coverage E and Coverage F

The handling file should identify whether the reported matter is being evaluated under **Coverage E — Personal Liability**, **Coverage F — Medical Payments to Others**, another endorsement, or no applicable liability coverage. Do not use a Coverage F medical-payment workflow to decide legal liability under Coverage E, and do not treat a Coverage E defense or indemnity evaluation as proof that Coverage F benefits are due.

### Coverage E: liability, defense, and settlement

Coverage E analysis starts with the policy’s liability insuring agreement and defined terms. In the HO-3 2024-03 form, Coverage E pays damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence, and it provides a defense for a claim or suit seeking covered damages. The form also states that the duty to defend ends when applicable damages exhaust the limit and does not extend to a claim or suit for uncovered damages ([HO-3, Coverage E](../../../forms/HO/MS/HO-3/2024-03.md#L933-L950)). Determine whether the insured is legally obligated to pay, whether the injury or damage results from an occurrence as the policy defines it, and whether an exclusion, endorsement, condition, or limit changes the result. Review personal and advertising injury separately when the allegation concerns a listed offense rather than bodily injury or property damage.

When the allegations potentially fall within the liability coverage grant and no exclusion clearly eliminates the defense obligation, the operational guidance permits appointment of defense counsel. The duty to defend is broader than the duty to indemnify: assigning counsel protects the insured while the allegations and facts continue to develop; it does not decide that indemnity is owed. Provide counsel the complaint, coverage correspondence, known facts, and litigation instructions, and keep privileged coverage analysis controlled.

### Coverage F: medical payments is a separate question

Coverage F is not a liability finding. The HO-3 2024-03 form pays necessary medical expenses caused by bodily injury from an accident, expressly stating that payment does not depend on the insured’s legal liability. It also defines the covered injured-person and location/activity pathways, requires expenses to be incurred or medically ascertained within three years, and separately states that payment is not an admission of liability ([HO-3, Coverage F](../../../forms/HO/MS/HO-3/2024-03.md#L983-L1020)). Evaluate medical-payments handling under that wording and applicable conditions, not by assuming that the insured is legally liable. Confirm claimant status, location, timing, exclusions, limits, and other Coverage F requirements before communicating or authorizing payment.

### Endorsements can change the path

An endorsement must be read with the base form rather than treated as a generic expansion. For example, HO-24-71 provides business-pursuit personal liability and medical-payments coverage, but its business-pursuits limit is $100,000 and is part of, rather than added to, the applicable limit; it also preserves consent and no-admission controls ([HO-24-71](../../../forms/HO/MS/HO-24-71/2011-05.md#L59-L97), [business-pursuits limit and duties](../../../forms/HO/MS/HO-24-71/2011-05.md#L165-L203)). HO-24-73 uses a farm/personal-activities liability and medical-payments path and includes its own notice, consent, and deductible wording ([HO-24-73](../../../forms/HO/MS/HO-24-73/2011-05.md#L53-L77), [farm claim duties](../../../forms/HO/MS/HO-24-73/2011-05.md#L375-L387)). HO-24-82 is a personal-injury endorsement: it pays legally responsible damages for covered offenses and provides a defense, subject to its exclusions and limits; it is not a substitute for the bodily-injury/property-damage Coverage E analysis ([HO-24-82](../../../forms/HO/MS/HO-24-82/2011-05.md#L21-L53)).

### Policy source map

Use these policy sources for the contract analysis and cite the relevant provision in the file rather than citing this guidance as authority:

- [HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md) for the base homeowners liability coverages and conditions.
- [HO-24-71 2011-05](../../../forms/HO/MS/HO-24-71/2011-05.md) when the business-pursuit endorsement applies.
- [HO-24-73 2011-05](../../../forms/HO/MS/HO-24-73/2011-05.md) when the farm/personal-activities endorsement applies.
- [HO-24-82 2011-05](../../../forms/HO/MS/HO-24-82/2011-05.md) when the personal-injury endorsement applies.

Do not import a deductible, coinsurance rule, property sublimit, roof settlement rule, or underwriting requirement into a liability decision unless the applicable liability wording makes it relevant. A limit or sublimit is applied only after determining that the policy provision responds to the reported matter.

## 3. Investigation and evidence

Investigate liability, causation, damages, coverage, and recovery as related but distinct workstreams. Request information proportionate to the issue: statements, photographs, video, incident reports, inspection findings, medical or damage documentation as appropriate, contracts, maintenance and repair records, warnings, access controls, and communications about prior complaints. Use qualified experts when causation, condition, injury, or damages exceed ordinary handling expertise.

For premises and operations allegations, establish the location, the insured’s relationship to it, control and responsibility, the claimed condition, notice of the condition, precautions or warnings, the occurrence mechanism, and the resulting injury or damage. For completed operations, identify the work performed, completion timing, the claimed defect or conduct, and the connection to the alleged loss. For property damage, identify the tangible property, physical injury or loss of use alleged, cause, scope, and ownership or control.

Treat prior losses as investigation leads, not proof of current liability. Compare allegations and preserve prior notices, pleadings, demands, releases, settlements, judgments, and material correspondence. Refer when prior matters may affect limits, coverage, defense, allocation, recovery, or the current occurrence. Do not accuse an insured of concealment or misrepresentation solely because history was incomplete at intake.

Document material communications and maintain a current diary for unanswered questions, deadlines, inspections, counsel reports, authority requests, and recovery activity. Keep claim information confidential and disclose it only through an authorized claim purpose and channel.

## 4. Referral triggers and time limits

The following triggers are narrow operational controls from the liability guidance and manual:

| Trigger | Required handling |
| --- | --- |
| Potential coverage defense identified | The liability guideline requires referral for coverage review and an approved reservation of rights within **15 days** after receiving information identifying the potential defense. Continue necessary investigation unless directed otherwise. |
| Evaluated exposure above **$50,000** | Refer the loss before material disposition; do not divide related allegations or expense estimates to avoid referral. Continue ordinary handling while awaiting direction. |
| Notice received within 30 days or delayed notice | The claims manual treats notice within 30 days as timely; escalate delayed notice when it may affect investigation, and document the source and receipt date. |
| Serious injury, unusual liability, complex causation, professional-services allegations, intentional-conduct allegations, excess exposure, disputed limits, conflict, complaint, regulatory inquiry, or bad-faith concern | Escalate to the designated claim, coverage, legal, or leadership resource before a material disposition. |
| Suit, summons, or service received | Preserve service details, acknowledge the papers, and secure defense counsel when the applicable policy requires a defense, subject to any preserved coverage position. |
| Potential other insurer, indemnitor, contractor, employer, or responsible party | Evaluate contribution, indemnity, other-insurance, and recovery implications before release or settlement. Notify the recovery resource within **10 days** after identifying a recoverable loss. |

The $50,000 trigger is the liability guideline’s referral threshold. Do not substitute a property-claims threshold or a personal authority limit for it. The liability guideline states a 15-day reservation deadline, while the [claims manual’s general referral chapter](../../../manuals/claims/manual.md#chapter-19--referral-triggers) states that a reservation-of-rights matter is referred and the letter issued within 10 days. Because those source instructions differ, refer the issue immediately, preserve the earliest applicable deadline, and follow the approved current coverage procedure; this page does not override either source. In every case, the handler must also follow the authority assigned to the role and any more restrictive current procedure.

## 5. Defense and litigation handling

After confirming the applicable policy and allegations, appoint defense counsel when the matter potentially falls within the coverage grant and no exclusion clearly eliminates the defense obligation. Send counsel the pleadings, known facts, relevant policy and coverage correspondence, and handling instructions. Do not disclose privileged coverage analysis to adverse parties.

Coordinate without directing legal strategy. Monitor pleadings, discovery, motions, mediation, trial preparation, counsel reports, defense expense, and changes in liability, damages, coverage, and settlement posture. Preserve the insured’s cooperation and tell the insured not to make voluntary payments, assume obligations, or settle without consent when the applicable policy condition requires consent. Practical mitigation is not an admission of liability.

Separate covered defense expense from uncovered exposure when allegations are mixed, while following the controlling policy and counsel’s advice. A reservation of rights preserves the carrier’s coverage position; it does not justify delaying necessary defense activity or mitigation.

## 6. Settlement and authority

Evaluate settlement using supported liability and damages evidence, the coverage position, defense posture, venue and litigation risk, total known exposure, defense expense, other parties’ responsibility, and the requested release. Do not treat a demand as the full exposure. Include indemnity, allocated expense, anticipated defense cost, and related obligations in the authority assessment.

Before making an offer, accepting a demand, communicating that the carrier will contribute, retaining materially expensive outside resources, or issuing payment, confirm authority for the assigned role. Do not split payments or approvals to avoid referral. An authority request should state the material facts supporting and weakening the defense, known coverage issues, offers and demands, urgency, recommended terms, and recovery implications. Renew authority when facts, exposure, or release terms materially change.

Do not represent that approval is assured or that preliminary discussions are a commitment. Record the approval, conditions, approving person, and final terms. Obtain a complete release before payment on behalf of the insured unless counsel approves another resolution method. Refer nonstandard confidentiality, indemnity, admission, future-performance, or other obligations for review.

## 7. Recovery and closing

Identify potential subrogation, contribution, indemnity, and other recovery opportunities early. The [claims manual’s subrogation chapter](../../../manuals/claims/manual.md#chapter-18--subrogation-and-salvage) requires notice to the subrogation unit within 10 days after identifying a recoverable loss. Preserve photographs, physical evidence, records, contracts, notices, and communications before repair, disposal, destructive testing, or settlement can impair them. Do not release a responsible party or compromise recovery rights without authorized review. Coordinate with the appropriate recovery resource while continuing ordinary liability handling unless directed otherwise.

Before closing, confirm that coverage communications, defense, indemnity, expense, payment, authority, recovery, reporting, and complaint obligations are resolved. Retain the coverage analysis, pleadings, correspondence, litigation reports, settlement authority, payment records, release, recovery status, and closing rationale. Reopen the matter when material new information requires carrier action.

## Source distinction

This page intentionally summarizes internal handling direction rather than reproducing contract terms. For a coverage position, quote or identify the controlling provision in the policy in force and the applicable endorsement. For operational direction, use the [liability guideline](../../../guidelines/claims/liability-claim-handling.md) and [claims manual](../../../manuals/claims/manual.md). For the related recovery specialty path, see [Liability Specialty and Recovery](../manual/liability-specialty-and-recovery.md); for coverage-specific business and personal-injury analysis, see [Incidental Business and Personal Injury](../../coverage/liability/incidental-business-and-personal-injury.md) and [Liability E/F](../../coverage/parts/liability-e-f.md).
