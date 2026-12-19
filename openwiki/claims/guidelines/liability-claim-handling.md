---
type: claims-guidance
title: Liability Claim Handling
description: Internal workflow for opening, investigating, referring, defending, resolving, and closing liability claims. Use it with the policy in force, endorsements, claim facts, and assigned authority; it does not create or change coverage.
tags: [claims, liability, investigation, referral, authority]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-48b56021dc3e482bccea702e
    resource: repo://forms/HO/MS/HO-24-71/2011-05.md
  - id: openwiki-source-f4fc59de1cb7591d8be379e1
    resource: repo://forms/HO/MS/HO-24-82/2011-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Liability Claim Handling

This page is internal claims guidance, not contract language. It organizes the handling sequence in [Liability Claim Handling Guidance](../../../guidelines/claims/liability-claim-handling.md), [Claims Manual](../../../manuals/claims/manual.md), and the applicable policy form. The policy in force for the reported occurrence or offense, its Declarations and endorsements, and the verified claim facts control coverage, defense, indemnity, and other rights. The internal procedure cannot expand, restrict, or replace those terms.

## Operating model

The handler should keep three things separate throughout the file:

- **Allegation:** what the claimant, insured, pleading, demand, or other source reports.
- **Verified fact:** what the available records, inspection, statements, witnesses, or experts support.
- **Coverage or liability position:** the conclusion reached under the applicable policy wording and facts.

Use the applicable policy’s liability coverage grant, definitions, exclusions, endorsements, conditions, defense and settlement provisions, limits, other-insurance terms, and transfer-of-rights provisions. Do not use a property deductible, sublimit, coinsurance threshold, underwriting binding limit, or other administrative concept to decide a liability claim unless the applicable policy expressly makes it relevant. A binding authority limit is internal decision authority; it is not a coverage determination.

```mermaid
flowchart TD
    A["Receive occurrence, offense, claim, or suit notice"] --> B["Open file and verify reporting party"]
    B --> C["Record date, injury or damage, parties, and source"]
    C --> D["Preserve evidence and contact insured and claimant"]
    D --> E["Review policy in force, endorsements, allegations, and conditions"]
    E --> F{"Referral or specialized handling needed?"}
    F -->|Yes| G["Refer and document direction"]
    F -->|No| H["Investigate liability, damages, coverage, and recovery"]
    G --> H
    H --> I{"Defense or settlement action?"}
    I -->|Defense| J["Coordinate authorized counsel and monitor litigation"]
    I -->|Settlement| K["Confirm coverage, full exposure, release, and authority"]
    I -->|Neither yet| L["Maintain factual evaluation and communicate"]
    J --> M["Update evaluation and authority"]
    K --> M
    L --> M
    M --> N{"Material obligations complete?"}
    N -->|No| H
    N -->|Yes| O["Document disposition and close; reopen for material new information"]
```

*This flow shows the internal handling sequence; it does not determine coverage or grant settlement authority.*

## 1. Open and triage the file

Open a liability file when notice of an occurrence, offense, claim, or suit is received, assign it to the appropriate queue, and record the receipt source and reported occurrence. Confirm the reporting party before discussing claim information. Establish the reported loss date from the earliest available information while preserving conflicting dates for review. The Claims Manual treats notice received within 30 days as timely and calls for escalation of delayed notice when investigation may be affected ([Claims Manual, Chapter 8](../../../manuals/claims/manual.md#L2527-L2563)). The policy’s notice and claim conditions still govern the contractual analysis.

At opening, record:

- every named insured, additional insured, claimant, and other relevant party;
- the location, operation, alleged conduct, and whether the matter is an occurrence, offense, claim, or suit;
- the alleged bodily injury, property damage, personal and advertising injury, or other harm;
- the source and wording of material allegations, including the complaint, demand, summons, correspondence, and service information; and
- urgent deadlines, representation, medical or privacy-sensitive information, and any immediate mitigation need.

Contact the insured promptly, explain the need for cooperation and accurate information, and contact an available claimant with neutral language. Do not direct witness testimony, and do not characterize an allegation as established fault.

A matter may remain within routine appetite when the alleged conduct presents a conventional negligence theory, the insured’s operations are identifiable, and the alleged bodily injury or property damage can be connected to a plausible occurrence. That is a handling gate, not a coverage conclusion: keep investigating and escalate when the facts develop an unusual exposure, a material coverage issue, or a specialized theory.

## 2. Investigate before taking a position

Preserve photographs, recordings, messages, documents, physical evidence, and original transmission or service information. Request focused information relevant to the occurrence, liability, damages, and coverage. Obtain witness identities and contact information, the insured’s account, contracts, invoices, reports, repair information, and other records that can test the alleged mechanism of injury or damage. Inspect damaged property when inspection will assist the evaluation and coordinate access with the appropriate party. Record the source of each material item and any limitation on its reliability.

Compare the insured’s and claimant’s accounts without resolving discrepancies by assumption. Keep alleged fault separate from confirmed fault. Evaluate duty, control, notice, conduct, causation, damages, comparative responsibility, and intervening causes as the facts develop. Preserve recovery evidence and identify possible contribution, indemnity, subrogation, employer, contractor, vendor, or other responsible-party opportunities.

The handling standard is factual and neutral: evaluate the reported facts before expressing a liability position, do not admit liability without authority, and do not direct the insured to make a voluntary payment, assume an obligation, or settle where the policy’s consent condition applies. Mitigation does not itself admit liability; preserve evidence while reasonable mitigation proceeds.

## 3. Apply the policy, not the workflow, to coverage

Review the policy in effect for the reported event before assigning counsel or communicating a coverage position. The 2024-03 HO-3’s [Agreement provisions](../../../forms/HO/MS/HO-3/2024-03.md#L1-L13) state that Coverage E pays damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence, provides a defense for a potentially covered suit, and requires compliance with policy duties. Its [Coverage E provisions](../../../forms/HO/MS/HO-3/2024-03.md#L933-L977) then define the grant, defense, policy-period and location requirements, exclusions, and prompt-notice, cooperation, evidence, consent, and recovery duties. Its [Section II Conditions](../../../forms/HO/MS/HO-3/2024-03.md#L1206-L1245) separately require notice, cooperation, inspection, preservation, no unauthorized payment or admission, written consent to settlement, and protection of recovery rights.

Apply the form actually in force, including its Declarations and endorsements:

- For ordinary Coverage E handling, compare the alleged bodily injury or property damage with II.E.1 and II.E.5, then test the exclusions in II.E.7–II.E.20 and the duties in II.E.21–II.E.24 and II.S.1–II.S.40.
- For business-pursuit allegations, check [HO 24 71 Business Pursuits](../../../forms/HO/MS/HO-24-71/2011-05.md#L56-L109). It covers qualifying bodily injury or property damage arising out of an insured’s business pursuit, provides a defense, and requires prompt notice, cooperation, preservation, and consent. Its [W.2 limit provisions](../../../forms/HO/MS/HO-24-71/2011-05.md#L165-L181) make the most payable for covered business-pursuits liability **$100,000**, part of rather than an addition to the applicable limit. That number is an endorsement limit, not internal claim authority and not a substitute for coverage analysis.
- For personal-injury allegations, check [HO 24 82 Personal Injury Coverage](../../../forms/HO/MS/HO-24-82/2011-05.md#L1-L16). Its W.1–W.8 provisions cover legally imposed damages arising from enumerated offenses during the policy period and provide a defense for a covered claim or suit; W.9–W.69 contain exclusions, including knowing violations, business, professional-services, motor-vehicle, and electronic-information issues. Its W.70–W.78 provisions require cooperation, prompt offense notice, forwarding legal papers, no unauthorized payment, evidence assistance, and protection of recovery rights.

The initial review should compare the allegations and known facts with the applicable grant, definitions, exclusions, endorsements, conditions, and limits. The relevant provisions depend on the form and endorsement actually in force:

- the Coverage E grant, occurrence and policy-period requirements, applicable bodily-injury or property-damage definitions, and the defense wording;
- the named-insured and insured-status provisions, separation of insureds, insured-location or personal-activity requirements, and any endorsement that changes them;
- notice, cooperation, evidence, inspection, no-admission, no-voluntary-payment, settlement-consent, other-insurance, and recovery duties; and
- every exclusion, limit, aggregate, endorsement, and damages provision implicated by the alleged conduct or injury.

Do not treat a cash sublimit as a substitute for the threshold coverage analysis. Do not apply coinsurance or a property deductible to liability handling unless the controlling policy language expressly makes it relevant. Keep coverage analysis separate from internal appetite, claim coding, reserve, and settlement authority.

When the allegations potentially fall within the grant and no exclusion clearly eliminates a defense obligation, defense counsel may be appointed under the applicable Defense and Settlement provision. Defense may require action before indemnity or final coverage is resolved. Give authorized counsel the complaint, coverage correspondence, known facts, and litigation instructions, while keeping privileged coverage analysis controlled. Monitor status, discovery, motions, mediation, trial preparation, and expense without directing legal strategy.

## 4. Timing and communications

The internal timing rules are handling controls, not policy amendments:

| Trigger | Internal action |
| --- | --- |
| Notice of an occurrence, offense, claim, or suit | Open and assign the file promptly. |
| Notice received within 30 days | Treat it as timely for the manual’s initial handling rule; record the notice date and source. |
| Delayed notice | Escalate when the delay may affect evidence or investigation; do not infer a coverage result from delay alone. |
| Information identifying a potential coverage defense | Issue a reservation of rights within 15 days under H.6.8, subject to the applicable policy and approved coverage direction. |
| A condition that may increase covered damages is discovered | Begin reasonable mitigation within 3 days under H.6.30 and preserve the condition and evidence. |
| A demand, suit, or representation is received | Preserve service details, review defense obligations, and coordinate authorized defense handling without delaying necessary response. |
| Material new information after closure | Reopen and assign the file for review. |

Communications must be timely, clear, factual, and proportionate to what is known. Explain requests for records or statements without implying acceptance or denial. Do not promise coverage, liability, payment, or authority before the responsible review is complete. Document material communications and the distinction between reported information, investigation, and the current position.

## 5. Referral and specialty handling

Refer before a material disposition when the matter presents serious injury, fatality, intentional-conduct, fraud, unusual coverage, complex liability, governmental, environmental, or other specialized concerns. The Claims Manual specifically calls for referral of serious injury or complex liability facts, fatalities, and intentional-conduct allegations ([Claims Manual, Chapter 8](../../../manuals/claims/manual.md#L2563-L2595)); the manual also requires referral of serious bodily injury and fatalities for controlled review ([Claims Manual, referral rules](../../../manuals/claims/manual.md#L6329-L6348)). Preserve evidence and use the reported wording without making unsupported accusations.

Review prior losses, allegations, demands, notices, suits, releases, and related incidents. Record whether an earlier matter was an occurrence, offense, claim, suit, or circumstance, identify the source, and compare the current allegations with the prior record. Do not treat claim coding or the absence of known prior losses as conclusive. Refer when prior matters suggest repeated or connected allegations, different policies or insured entities, unresolved coverage or defense disputes, an aggregate or shared-limit issue, a release or judgment that may affect the current matter, or a conflict among insureds or between defense and coverage positions. Continue necessary ordinary handling after referral unless the direction says otherwise.

The liability guideline’s specialized fact sections should be used only when their facts are implicated, and always as internal investigation aids rather than coverage rules:

- **Roof condition (H.2):** separate observable condition, notice, control, causation, and claimed third-party harm; do not equate roof age or deterioration with negligence. Preserve inspection, repair, maintenance, warning, and control evidence.
- **Wind and hail (H.3):** distinguish the event and competing causes, preserve weather and physical evidence, and investigate third-party responsibility. Property deductible and named-storm analysis does not replace the liability analysis.
- **Water backup (H.4):** identify the water source, parties’ control, prior complaints, mitigation, access, and possible responsible utilities, contractors, or neighboring properties. Do not infer fault from a backwater device’s presence or absence; refer complex causation and suspected microbial conditions as appropriate.

For recovery, notify the appropriate recovery resource when a viable opportunity is identified, preserve the supporting facts, and continue liability handling while recovery review proceeds ([Claims Manual, Chapter 8](../../../manuals/claims/manual.md#L2995-L3028)).

## 6. Settlement and authority

Authority is an internal control, not contractual coverage. Handle only within the authority assigned to the role and current claim designation. Confirm authority before making a settlement offer, accepting a demand, authorizing counsel, approving an expense, or communicating that the insurer will contribute. Evaluate the full known exposure, including indemnity, allocated expense, anticipated defense cost, contribution, and related obligations—not merely the claimant’s demand.

Do not split payments or expenses to avoid referral. Before requesting authority, state the material liability facts, defenses, damages, coverage issues, offers, demands, deadlines, litigation posture, recovery issues, and recommended action. Update the request when material facts, damages, venue, terms, or strategy change. Approved authority applies only to the purpose and factual basis submitted; obtain renewed approval for materially different terms or a changed release. Refer nonstandard confidentiality, indemnity, consent, admission, future-performance, contribution, or recovery language.

Preliminary discussions with counsel or an authorized representative must state that no commitment is approved. Do not represent that approval is assured. Record the approving person, approval conditions, authority used, and final terms. Coordinate settlement activity with the responsible coverage professional when a reservation, denial, or coverage investigation remains relevant. Protect confidential internal authority and coverage discussions.

## 7. Close, retain, and reopen

Do not close until defense, indemnity, expense, recovery, reporting, and material coverage obligations are resolved or a documented plan addresses what remains. Before final disposition, review the file for completeness; retain the coverage analysis, payments, releases, litigation reports, communications, authority approvals, recovery status, and closing rationale. Record unresolved matters and the basis for the final evaluation. Reopen when material new information is received after closure and document the reason, new information, and assigned handler.

## Related pages

- [Liability Specialty and Recovery](../manual/liability-specialty-and-recovery.md) for specialty referral and recovery coordination.
- [Incidental Business and Personal Injury](../../coverage/liability/incidental-business-and-personal-injury.md) for related liability coverage context.
- [Liability E–F](../../coverage/parts/liability-e-f.md) for the liability and medical-payments coverage parts.

## Controlling sources

- [Liability Claim Handling Guidance](../../../guidelines/claims/liability-claim-handling.md) — H.0 Purpose and Status; H.1 In Appetite; H.2 Roof Age and Condition; H.3 Wind and Hail; H.4 Water Backup; H.5 Prior Losses and Referral; H.6 Handling Procedures; H.7 Authority Limits.
- [Claims Manual](../../../manuals/claims/manual.md#chapter-8--liability-claims) — Chapter 8, Liability Claims, especially 8.A–8.S and 8.CA–8.CH.
- [HO-24-71](../../../forms/HO/MS/HO-24-71/2011-05.md) and [HO-24-82](../../../forms/HO/MS/HO-24-82/2011-05.md) — endorsements to check when applicable.
- [HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md) — policy form to check when it is the policy in force.

Always read the applicable form and endorsement text rather than treating the source list or this workflow as a substitute for the contract.
