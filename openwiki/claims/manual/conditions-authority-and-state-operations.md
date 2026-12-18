---
type: claims-guidance
title: Claims Conditions, Authority, and State Operations
description: Claims-manual guidance for opening and documenting property claims, controlling authority, handling proof of loss, appraisal, suit, payment, prompt-payment deadlines, catastrophe operations, and referrals. Use it to separate claim operations from coverage meaning and to identify when a state overlay changes the handling control.
tags: [claims, claim-handling, authority, prompt-payment, catastrophe-operations, referrals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-3e56fc05a722b22e22786e30
    resource: repo://bulletins/FL/oir-2023-04-roof-age-nonrenewal.md
  - id: openwiki-source-3bd145be9dd2d256294b3e9a
    resource: repo://bulletins/NC/ncdoi-2021-06-claims-handling.md
  - id: openwiki-source-d2d0e0eee59ab93741467060
    resource: repo://bulletins/TX/b-2019-02-prompt-payment.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---
# Claims Conditions, Authority, and State Operations

This page is an operational companion to the [Property Claims Handling Manual](../../../manuals/claims/manual.md). It explains how to control a property claim from notice through closure when the file involves authority limits, a proof of loss, appraisal, suit activity, prompt-payment duties, catastrophe conditions, or a required referral. It does **not** interpret coverage, amend a policy, or turn an internal handling step into a policy condition.

Use the [roof claim handling guide](../guidelines/roof-claim-handling.md) and [water loss handling guide](../guidelines/water-loss-handling.md) for subject-specific investigation. Use the [Florida](../../state-overlays/florida.md), [North Carolina](../../state-overlays/north-carolina.md), and [Texas](../../state-overlays/texas.md) overlays for jurisdiction-specific controls. When this page refers to a state bulletin, the bulletin constrains how the claim is handled; it does not by itself change the policy’s coverage grant, exclusions, valuation provisions, or limits.

## Control model

The manual’s chapter groups form a single control loop:

```mermaid
flowchart TD
    Intake["Receive loss notice and open claim file"] --> Setup["Identify parties policy and jurisdiction"]
    Setup --> Diary["Start prompt payment diary and record deadlines"]
    Diary --> Contact["Make prompt contact and request material information"]
    Contact --> Screen["Screen for catastrophe authority and referral triggers"]
    Screen --> Investigate["Investigate cause coverage and damage separately"]
    Investigate --> Ready{"Material information available"}
    Ready -->|"No"| Followup["Explain the gap and follow up without unnecessary delay"]
    Followup --> Investigate
    Ready -->|"Yes"| Decision["Issue supported acceptance denial or partial disposition"]
    Decision --> Payment["Verify authority payee deductible and issue supported payment"]
    Decision --> Special["Handle proof appraisal or suit when applicable"]
    Special --> Payment
    Payment --> Reassess["Reassess material new information and unresolved issues"]
    Reassess --> Close{"All obligations complete"}
    Close -->|"No"| Investigate
    Close -->|"Yes"| Closed["Complete final file review and close"]
```

*This flow shows the manual’s operational sequence and its return paths for referrals, new information, and unresolved obligations.*

### Chapter 1 and Chapter 2: establish the file and the handling boundary

At intake, open the claim record, capture the source and substance of the report, identify the policy and affected interests, and record what is still unverified. Make prompt contact, explain the adjuster’s role, request only information needed to evaluate the loss, and preserve material communications. The manual requires the handler to verify policy status before offering coverage guidance or authorizing payment, and to review applicable policy terms before stating a coverage position [Property Claims Handling Manual, Chapter 1, rules 1.A–1.M](../../../manuals/claims/manual.md#L9-L120).

Keep three questions distinct in the file:

1. **Coverage:** Does the policy respond to the reported cause, property, and conditions?
2. **Damage and valuation:** What physical damage, scope, condition, and amount are supported?
3. **Authority and payment:** Who may decide, communicate, compromise, or pay, and to whom?

An estimate is not a coverage decision. Investigation is not acceptance of coverage. A claim communication must not waive a policy condition, alter policy terms, create coverage, or promise a repair result. Record coverage issues and valuation issues in separate entries, and escalate unresolved policy status, causation, authority, or material ambiguity rather than resolving it through informal language [Property Claims Handling Manual, Chapter 1, rules 1.E–1.J](../../../manuals/claims/manual.md#L33-L75).

Chapter 2 adds the intake safeguards: identify the reporting party and authority, acknowledge the report without making a coverage conclusion, give reasonable mitigation and evidence-preservation guidance, verify representatives and interested parties, and route potential catastrophe, fraud, or specialized matters. A reservation of rights is not an acceptance or denial; the manual calls for approved, fact-specific language and continued investigation unless the coverage resource directs otherwise [Property Claims Handling Manual, Chapter 2, rules 2.K–2.AB](../../../manuals/claims/manual.md#L405-L525).

## Chapter 11: proof of loss, appraisal, and suit

### Proof of loss

Request a signed proof of loss only when the file requires the insured to state the claimed amount and supporting facts. Identify the controlling proof-of-loss period from the applicable coverage terms; do not shorten or extend it without documented claim authority. Send a clear request to the insured and any authorized representative, ask only for information material to loss, ownership, valuation, or coverage evaluation, and preserve the request, delivery evidence, submission, attachments, and drafts [Property Claims Handling Manual, Chapter 11, rules 11.A–11.D and 11.Q](../../../manuals/claims/manual.md#L3601-L3625).

Review a submission promptly for signature, claimed amount, completeness, and supporting facts. Acknowledge receipt without saying that the amount is owed or that coverage is established. If missing information prevents meaningful evaluation, identify the specific deficiency and request correction. Do not reject a submission merely because it differs from a preferred carrier format when it contains the material information needed to adjust the claim [Property Claims Handling Manual, Chapter 11, rules 11.E–11.H](../../../manuals/claims/manual.md#L3627-L3649).

Compare the proof against inspections, reported facts, and other evidence. Treat inconsistencies as issues for fact development, not as proof of fraud. A proof of loss is the insured’s claim presentation; it does not waive the right to dispute the carrier’s evaluation and does not itself establish coverage, causation, or the payable amount. Refer material misstatements, altered records, or unexplained valuation changes through the special-investigation process without accusing the insured absent supporting facts and authority [Property Claims Handling Manual, Chapter 11, rules 11.K–11.O](../../../manuals/claims/manual.md#L3661-L3691).

Pay an authorized, undisputed covered amount even when a broader proof remains disputed. State what the payment resolves and what remains open. If the insured withdraws or reduces the proof, obtain a clear statement of whether the change affects the whole claim or only a stated part [Property Claims Handling Manual, Chapter 11, rules 11.N–11.P](../../../manuals/claims/manual.md#L3677-L3699).

### Appraisal

Appraisal is a valuation process. It addresses the amount of loss and does not decide coverage, causation, policy conditions, or excluded property unless authorized direction and the controlling terms provide otherwise. When a demand arrives, record the date and analyze whether the dispute is genuinely about amount of loss. Refer mixed demands or unresolved coverage issues before responding [Property Claims Handling Manual, Chapter 11, rules 11.R–11.T and 11.AF](../../../manuals/claims/manual.md#L3701-L3719).

When appraisal proceeds, select a competent and impartial appraiser, check conflicts, follow the appraiser-selection period in the applicable coverage terms, and instruct the appraiser to value independently within the authorized scope. The appraisers must attempt to agree on an umpire within 15 days; refer failure to agree through the authorized appointment process. Preserve appointment records, disclosures, estimates, photographs, correspondence, and the award [Property Claims Handling Manual, Chapter 11, rules 11.U–11.Z and 11.AI](../../../manuals/claims/manual.md#L3721-L3759).

Review an award for facial completeness, signatures, stated loss items, and scope before payment. Do not describe an award as a coverage decision. If coverage and claim conditions support payment, pay the amount supported by a valid award rather than withholding it merely because the carrier dislikes the valuation. Apply any payment-after-agreement period only after confirming how the controlling terms and claim authority classify the event. Refer an irregular award or a dispute over causation, coverage, conditions, or excluded property [Property Claims Handling Manual, Chapter 11, rules 11.AA–11.AD and 11.AF](../../../manuals/claims/manual.md#L3761-L3793).

### Suit and litigation posture

On receipt of a demand, complaint, summons, or similar notice, refer it to designated claim authority. Apply any suit limitation period from the applicable coverage terms and refer potential time-bar issues before communicating a position. Preserve all potentially relevant claim materials when suit is anticipated or filed, coordinate with authorized counsel, route substantive communications about represented parties through the approved channel, and refer post-suit requests for examinations, statements, inspections, or production to counsel [Property Claims Handling Manual, Chapter 11, rules 11.AJ–11.AP](../../../manuals/claims/manual.md#L3813-L3853).

Suit does not automatically end claim investigation. Continue appropriate fact and payment work when counsel or claim authority permits, while keeping the chronology current. Evaluate settlement using supported value, coverage position, litigation posture, and authority limits rather than appraisal status alone. Record partial agreements and unresolved issues separately, and escalate conflicts among the proof, appraisal findings, and litigation allegations [Property Claims Handling Manual, Chapter 11, rules 11.AQ–11.AY](../../../manuals/claims/manual.md#L3855-L3907).

## Authority, payment, and prompt-payment operations

### Authority and payment controls

Authority follows the assigned claim role and delegated limit. Do not make a binding coverage, settlement, release, appraisal, or suit-related commitment outside that authority. The manual requires referral for losses above $25,000 and suspension of settlement authority pending direction; it also requires referral for disputed coverage and reservations of rights [Property Claims Handling Manual, Chapter 19, rules 19.A–19.C](../../../manuals/claims/manual.md#L6285-L6313).

Before issuing funds, verify the policy status, covered application, payee, mortgagee or lienholder, other affected interests, deductible, prior payments, and payment purpose. Use the approved payment process, do not duplicate prior payment, and explain any partial payment, deduction, limitation, or denial in clear language. A payment ledger and the claim chronology should make it possible to reconstruct what was paid, to whom, for which damage, under what authority, and what remains disputed [Property Claims Handling Manual, Chapter 12, rules 12.31–12.41](../../../manuals/claims/manual.md#L4139-L4210).

Do not hold an undisputed amount while awaiting an unrelated approval or while another part of the claim remains disputed. If a payment is returned, rejected, or not received, investigate and correct delivery promptly. After proof, appraisal, or suit activity, recheck payees, allocation, and stated purpose before releasing funds [Property Claims Handling Manual, Chapter 11, rules 11.AZ and 11.BD](../../../manuals/claims/manual.md#L3909-L3937).

### Prompt-payment diary and state selection

Open a prompt-payment diary at receipt, record the intake timestamp, determine the governing state standard, and preserve the basis for that jurisdiction decision. The manual’s internal control calls for acknowledgment within 15 days, a written accept-or-deny disposition within 30 days after requested items are received, and active monitoring of payment timing after acceptance. Treat these as diary controls, not as a substitute for checking the governing policy, law, bulletin, and state overlay [Property Claims Handling Manual, Chapter 12, rules 12.1–12.5](../../../manuals/claims/manual.md#L3951-L3983) and [rules 12.17–12.18](../../../manuals/claims/manual.md#L4023-L4031).

State overlays may impose different handling periods or required steps:

- **North Carolina:** The bulletin requires acknowledgment within 30 days after receipt. After all requested items necessary to evaluate the claim are received, the insurer must accept or deny within 30 business days and provide a clear written decision [North Carolina Bulletin NCDOI-2021-06, rules B.4.1–B.4.6](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L245-L260). The state rule constrains intake and decision timing; it does not decide whether the policy covers the loss.
- **Texas:** The bulletin requires acknowledgment not later than 15 days after receipt, accept-or-reject within 15 business days after all reasonably requested items are received, and payment of an accepted claim within 5 business days after acceptance. An undisputed amount cannot be conditioned on resolution of a disputed amount [Texas Bulletin B-2019-02, rules B.4.1–B.4.15](../../../bulletins/TX/b-2019-02-prompt-payment.md#L215-L250).
- **Florida roof claims:** For a roof-damage claim, the bulletin requires a fact-based investigation and prohibits denying, limiting, or delaying the claim solely because of roof age. It also requires the carrier to distinguish claim determination from underwriting determination and not use nonrenewal as a substitute for claim investigation [Florida Bulletin OIR-2023-04, rules B.4.1–B.4.5 and B.4.11–B.4.14](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md#L239-L269). Roof age, roof eligibility, and policy-authorized roof settlement treatment must therefore remain separate file issues.

For every state, record the received date, material requests, date the file became ready for decision, decision date, payment trigger, payment date, and any exception or escalation. Do not repeatedly request information already in the file, wait for immaterial items, or let a referral stop supported activity. If a deadline is at risk, escalate while continuing work that can proceed [Property Claims Handling Manual, Chapter 12, rules 12.13–12.24](../../../manuals/claims/manual.md#L4003-L4055) and [rules 12.60–12.69](../../../manuals/claims/manual.md#L4223-L4285).

## Catastrophe operations

Activate catastrophe handling when an event creates a concentrated volume of property claims. Assign the approved event identifier before routing the claim, confirm the reported cause before coding it, and use the identifier on every related activity. A loss with incurred exposure above $50,000 must be referred to catastrophe leadership before committing funds beyond delegated authority [Property Claims Handling Manual, Chapter 13, rules 13.A–13.D](../../../manuals/claims/manual.md#L4321-L4347).

Catastrophe status changes resource coordination, not the coverage standard. Establish contact as conditions permit, direct reasonable emergency measures, distinguish mitigation from permanent repair, use remote inspection when access is unsafe, preserve evidence before demolition or disposal, and maintain status communications when operations delay normal progress. Do not promise coverage or payment because an event is designated a catastrophe [Property Claims Handling Manual, Chapter 13, rules 13.E–13.U](../../../manuals/claims/manual.md#L4349-L4439) and [rule 13.AR](../../../manuals/claims/manual.md#L4577-L4591).

Prioritize unsafe conditions, severe damage, and vulnerable occupants without changing coverage analysis. Monitor unassigned or inactive files, control vendors and emergency scope, reconcile prior payments before additional funds, protect information during field or remote work, and do not close a catastrophe claim while material mitigation, inspection, or coverage issues remain unresolved [Property Claims Handling Manual, Chapter 13, rules 13.AA–13.BK](../../../manuals/claims/manual.md#L4529-L4661).

## Referral controls and closure

Referral is a control transfer, not a reason to stop ordinary claim work. Refer at minimum when the manual identifies: exposure above $25,000, disputed coverage, a reservation of rights, suspected misrepresentation or fraud, serious injury or fatality, governmental or code issues, contamination or mold, structural instability or collapse, flood or uncertain water origin, representation by an attorney or public adjuster, appraisal or other dispute demands, catastrophe or widespread events, unusual valuation, business income, contractor or construction-defect disputes, subrogation potential, theft or vandalism, ownership or payment-interest conflicts, or any unusual fact pattern or material uncertainty. Preserve the factual basis and route the issue through the designated channel rather than reaching an unsupported conclusion [Property Claims Handling Manual, Chapter 19, rules 19.A–19.T](../../../manuals/claims/manual.md#L6285-L6445) and [rules 19.Y–19.BE](../../../manuals/claims/manual.md#L6517-L6710).

When escalating, state the issue, known facts, affected deadline, requested decision, authority currently available, and work that can continue. Preserve the original inquiry or evidence, record the recipient and response, and restrict sensitive information to a legitimate claim-handling need. The manual requires authority before compromising proof-of-loss disputes, accepting an appraisal outcome outside ordinary handling, or resolving a suit-related issue; it also requires reporting developments that may alter exposure or create extra-contractual risk [Property Claims Handling Manual, Chapter 11, rules 11.AZ–11.BF](../../../manuals/claims/manual.md#L3909-L3949).

Close only after all material coverage, payment, recovery, complaint, proof, appraisal, suit, and prompt-payment tasks are complete or formally transferred. Confirm that approved payments were issued and received, the final disposition was communicated, the chronology is complete, and the file explains what happened, why, and when. Reopen when credible new information requires further handling, and preserve the original record when correcting an error [Property Claims Handling Manual, Chapter 12, rules 12.70–12.92](../../../manuals/claims/manual.md#L4287-L4320).

### Practical file checklist

- Claim source, receipt timestamp, policy, location, parties, representatives, and affected interests recorded.
- Prompt-payment jurisdiction, diary owner, applicable deadlines, and escalation dates identified.
- Coverage analysis, damage scope, valuation, and payment authority kept distinct.
- Requests limited to material information, with purpose and response status documented.
- Proof of loss, appraisal, suit, and reservation activity preserved with delivery evidence.
- Payee, mortgagee or lienholder, deductible, prior payment, allocation, and authority checked before payment.
- Catastrophe designation, event identifier, safety limits, mitigation scope, and operational delays recorded when applicable.
- Referral reason, recipient, authority decision, continuing work, and final disposition documented.
- Closure or reopening supported by a current chronology and final file review.
