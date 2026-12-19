---
type: claims-guidance
title: Claim Conditions, Authority, and State Operations
description: Practical claim-handling guidance that separates internal adjuster authority from policy conditions and state requirements. Covers reservations, proof of loss, appraisal and suit, prompt payment, catastrophe operations, and escalation controls.
tags: [claims guidance, adjuster authority, policy conditions, prompt payment, catastrophe operations, state controls]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-3bd145be9dd2d256294b3e9a
    resource: repo://bulletins/NC/ncdoi-2021-06-claims-handling.md
  - id: openwiki-source-d2d0e0eee59ab93741467060
    resource: repo://bulletins/TX/b-2019-02-prompt-payment.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Claim Conditions, Authority, and State Operations

Claim handling has three different sources of control, and they must not be collapsed into one:

1. **Internal authority controls** determine what the handler may investigate, approve, communicate, settle, or pay for the carrier.
2. **Policy conditions** determine what the policy requires of the insured and carrier, including proof of loss, appraisal, payment, and legal-action provisions.
3. **State requirements** impose external duties and deadlines that may govern the carrier and its delegated service providers.

The [Property Claims Handling Manual](../../../manuals/claims/manual.md#L7-L21) is an internal operating standard. It expressly says that it does not alter coverage or create obligations to an insured. The applicable policy and state overlay control the legal position; the manual controls routing, documentation, authority, and escalation.

## Operating model

A handler should first identify the controlling policy provision and state requirement, then act only within the assigned internal authority. A reservation, payment, denial, settlement, or release is not safe merely because the handler can perform the task in a system.

```mermaid
flowchart TD
    A["Report or material claim event"] --> B["Identify policy condition and state requirement"]
    B --> C["Investigate and document facts"]
    C --> D{"Within delegated authority?"}
    D -->|Yes| E["Communicate or act using approved process"]
    D -->|No| F["Escalate with exposure and issue summary"]
    F --> G["Obtain documented authority direction"]
    G --> E
    E --> H["Track deadline, open issues, and next action"]
```

*This flow shows the control boundary between policy or regulatory requirements and the carrier’s internal delegation process.*

The manual limits adjuster authority to investigation, evaluation, negotiation, and payment activity within delegated authority; policy modification requires separate carrier approval ([manual, Chapter 1](../../../manuals/claims/manual.md#L45-L57)). The handler must document the assigned role and authority status, avoid statements beyond confirmed facts, and escalate when informed judgment cannot resolve the issue ([manual, Chapter 1](../../../manuals/claims/manual.md#L15-L19), [manual, Chapter 1](../../../manuals/claims/manual.md#L379-L383)).

### Authority thresholds and approval gates

- Refer a loss with an evaluated amount **above $25,000** before committing the carrier to settlement or payment. Do not issue payment beyond delegated authority ([manual rule 1.V](../../../manuals/claims/manual.md#L139-L145)).
- Obtain approval before an offer or payment exceeds assigned authority, and do not split activity to avoid referral. The relevant exposure is the claim exposure as evaluated, not merely one transaction ([manual rule 1.W](../../../manuals/claims/manual.md#L147-L151)).
- Do not issue payment, denial, settlement, or release communications without required authority; escalate any file that exceeds the handler’s authority ([manual rule 2.BQ](../../../manuals/claims/manual.md#L657-L665)).
- A reservation or denial is a formal coverage communication. It requires review and approval, and uncertainty, conflict, or material exposure must be referred ([manual rule 1.AA](../../../manuals/claims/manual.md#L167-L175)).

These are **internal thresholds**, not policy limits or state-law safe harbors. They do not authorize a result that the policy or applicable law does not support.

## Reservations and ongoing investigation

At intake, review facts that may require immediate reservation-of-rights consideration and refer uncertainty about coverage defenses or conditions to the coverage resource. The manual requires the reservation letter within **10 days**, using approved language tailored to known facts; the file must record issuance date, delivery method, recipient, and basis ([manual rules 2.X–2.Y](../../../manuals/claims/manual.md#L479-L487)).

The letter must not be vague, unsupported, or irrelevant. It must identify the known issue without asserting unestablished facts, go to every party entitled to claim communications, and protect representative-authority and confidentiality controls ([manual rules 2.Z–2.AA](../../../manuals/claims/manual.md#L489-L497)). A reservation preserves the ability to continue investigation; it is not a denial, acceptance, or payment commitment. Continue investigation and mitigation unless the coverage resource directs otherwise ([manual rules 2.AB–2.AC](../../../manuals/claims/manual.md#L497-L503)).

Use approved language for standard issues. Nonstandard reservation language requires claim-authority approval, and unresolved coverage, valuation, causation, or condition issues should remain expressly reserved in communications ([manual rules 11.AS–11.AT](../../../manuals/claims/manual.md#L3867-L3879)). Do not let a reservation become a substitute for a coverage decision or a reason to stop activity that can resolve undisputed matters.

## Proof of loss: condition, not coverage determination

A signed proof of loss is a formal statement of the insured’s claimed amount and supporting facts when the file requires it. Request it clearly, apply the period stated in the applicable coverage terms, and do not extend or shorten that period without documented claim authority ([manual rules 11.A–11.B](../../../manuals/claims/manual.md#L3603-L3613)). Send the request to the insured and authorized representative shown in the file, and request only information material to loss, amount, ownership, valuation, or coverage evaluation ([manual rules 11.C–11.D](../../../manuals/claims/manual.md#L3615-L3625)).

The 2024-03 Mississippi HO-3 form is a concrete policy example, not a universal deadline: it requires prompt notice, reasonable protection from further damage, retention of damaged property when reasonably possible, cooperation, and a signed sworn proof of loss **within 90 days after the request**. It also specifies the proof’s content, including time and cause, interested parties, actual cash value, amount of loss, liens, and supporting evidence ([HO-3 2024-03, Section I Conditions](../../../forms/HO/MS/HO-3/2024-03.md#L735-L769)). Check the issued form, endorsements, and state overlay before communicating a deadline.

Review a submission promptly for signature, claimed amount, completeness, and supporting facts. Acknowledge receipt without agreeing that the amount is owed; if missing information prevents meaningful evaluation, describe the deficiency specifically and request correction. Do not reject a submission only because it differs from a preferred carrier format ([manual rules 11.E–11.H](../../../manuals/claims/manual.md#L3627-L3649)).

Keep the insured’s presentation separate from the carrier’s determination. A proof of loss does not establish coverage, causation, or the amount payable. Compare it with inspection findings and other evidence; refer material inconsistencies, altered records, or unexplained valuation changes for appropriate investigation without accusing the insured of fraud without supporting facts and authority ([manual rules 11.K–11.O](../../../manuals/claims/manual.md#L3663-L3689)).

If an amount is undisputed and covered, issue it when authorized even if a broader proof remains disputed. State what remains open and do not delay the payable portion solely because another portion is contested ([manual rule 11.N](../../../manuals/claims/manual.md#L3675-L3685)). Preserve the proof, drafts, attachments, delivery evidence, and related correspondence.

## Appraisal and suit activity

Appraisal is a valuation process, not a shortcut around coverage analysis. Evaluate a demand promptly and refer disputes involving coverage, causation, or conditions for authority review. If appraisal proceeds, respond in writing and select a competent and impartial appraiser. The manual requires selection timing under the applicable coverage terms and requires the appraisers to agree on an umpire within **15 days** ([manual rules 11.S–11.Y](../../../manuals/claims/manual.md#L3711-L3765)).

The 2024-03 Mississippi HO-3 illustrates why the issued form controls: each party must select an appraiser within **30 days** after the written demand, while the appraisers select an umpire; an award agreed by an appraiser and the umpire is binding as to the stated amount-of-loss matters ([HO-3 2024-03, Section I Conditions](../../../forms/HO/MS/HO-3/2024-03.md#L785-L801)). Keep the award within its proper scope: the same form says appraisal does not determine coverage, policy interpretation, or compliance with policy conditions ([HO-3 2024-03, Section I Conditions](../../../forms/HO/MS/HO-3/2024-03.md#L799-L805)). Review an award for completeness and scope before payment, and refer an irregular award ([manual rules 11.AA–11.AF](../../../manuals/claims/manual.md#L3767-L3831)).

For that HO-3 form, loss becomes payable after agreement, final judgment, or filing of an appraisal award, with payment of the covered amount within **60 days** after the applicable event. That policy timing is distinct from a state prompt-payment clock and must be checked against the issued contract and applicable law ([HO-3 2024-03, Section I Conditions](../../../forms/HO/MS/HO-3/2024-03.md#L771-L785)).

When a demand, complaint, summons, or similar notice threatens action, refer it to designated claim authority. Apply the years allowed for suit as stated in the applicable coverage terms; the 2024-03 HO-3 example requires an action within **two years after the date of loss**, but do not treat that example as universal ([manual rules 11.AJ–11.AK](../../../manuals/claims/manual.md#L3815-L3825), [HO-3 2024-03, Section I Conditions](../../../forms/HO/MS/HO-3/2024-03.md#L801-L809)). Preserve potentially relevant records when suit is anticipated or filed, coordinate with authorized counsel, route post-suit examination, inspection, statement, and document-production requests to counsel, and continue appropriate investigation unless counsel or claim authority directs otherwise ([manual rules 11.AL–11.AP](../../../manuals/claims/manual.md#L3825-L3857)).

Maintain one chronology covering proof of loss, appraisal, payment, and suit events. Escalate allegations that the carrier improperly delayed any of those activities, and apply authority controls before compromising a dispute or making a binding suit-related commitment ([manual rules 11.AR–11.BE](../../../manuals/claims/manual.md#L3861-L3941)).

## Prompt payment and state controls: Texas example

Texas Bulletin B-2019-02 is an external requirement for an admitted insurer administering Texas claims, including activity performed by an adjuster, third-party administrator, managing general agent, or other representative. Delegation does not relieve the insurer of responsibility ([Texas Bulletin B-2019-02, B.1.1–B.1.5](../../../bulletins/TX/b-2019-02-prompt-payment.md#L11-L25)). The bulletin requires practices supporting prompt acknowledgment, investigation, evaluation, communication, and payment or denial without avoidable delay; requests must be reasonably necessary and clearly stated.

The Texas operational clock in section B.4 requires:

- acknowledgment **not later than 15 days after receipt**, identifying reasonably necessary information;
- acceptance or rejection **within 15 business days after all reasonably requested items are received**; and
- payment of an accepted claim **within 5 business days after acceptance**.

The bulletin also requires written, plain-language explanations for rejection, clear separation of accepted and rejected portions, and payment of an undisputed amount without conditioning it on a disputed amount ([Texas Bulletin B-2019-02, B.4.2–B.4.15](../../../bulletins/TX/b-2019-02-prompt-payment.md#L218-L249)). If payment information is unavailable or conflicting, notify the claimant promptly and identify what is needed. A reservation of rights may accompany payment when appropriate, but cannot be used to avoid an amount otherwise due.

The Texas rule is not replaced by internal approval queues. The insurer must maintain authority levels that permit appropriate decisions and may not impose internal practices that unreasonably delay a decision or payment ([Texas Bulletin B-2019-02, B.2.16–B.2.18](../../../bulletins/TX/b-2019-02-prompt-payment.md#L77-L85)). Maintain records sufficient for review, train and supervise handlers, and remember that the insurer remains responsible for vendors and delegated functions ([Texas Bulletin B-2019-02, B.1.15–B.1.18](../../../bulletins/TX/b-2019-02-prompt-payment.md#L39-L49), [Texas Bulletin B-2019-02, B.4.16–B.4.19](../../../bulletins/TX/b-2019-02-prompt-payment.md#L247-L267)).

## Catastrophe operations

A concentrated event changes routing and coordination, not the need for individual claim evaluation. Activate catastrophe handling when a reported event creates a concentrated volume of property claims, confirm the cause before assigning the event code, and use the approved identifier on every related claim activity ([manual rules 13.A–13.C](../../../manuals/claims/manual.md#L4323-L4341)).

Catastrophe-specific escalation is separate from the ordinary $25,000 referral: refer incurred exposure above **$50,000** to catastrophe leadership before committing carrier funds beyond delegated authority, and suspend settlement authority pending direction ([manual rule 13.D](../../../manuals/claims/manual.md#L4341-L4347)). Do not confuse the event designation with proof that every observed condition arose from the event; separate reported damage from preexisting deterioration where the evidence permits ([manual rule 13.T](../../../manuals/claims/manual.md#L4431-L4439)).

Use current assignment and safety instructions for field resources, approved catastrophe correspondence, and regular status communication when conditions delay normal progress. Explain the operational reason for delay without unsupported commitments ([manual rules 13.J, 13.P, 13.AR](../../../manuals/claims/manual.md#L4377-L4381), [manual rules 13.P and 13.AR](../../../manuals/claims/manual.md#L4413-L4417), [manual rules 13.AR–13.AU](../../../manuals/claims/manual.md#L4581-L4601)). Do not close a catastrophe claim while material mitigation, inspection, or coverage issues remain unresolved without supervisory approval.

North Carolina’s claims bulletin illustrates the same state-operations principle: procedures for widespread loss events must support consistent evaluations and clear communications, and a status notice cannot be used to delay a determination when the needed information is reasonably available. Continue activity on undisputed matters while awaiting information that does not prevent resolution ([North Carolina Bulletin NC-DOI-2021-06, B.2.37](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L121-L127), [North Carolina Bulletin NC-DOI-2021-06, B.3.29–B.3.30](../../../bulletins/NC/ncdoi-2021-06-claims-handling.md#L221-L229)). Apply the relevant state overlay rather than treating catastrophe status as a waiver of ordinary deadlines.

## Escalation checklist

Escalate before acting when any of these conditions is present:

- evaluated loss above **$25,000**, or catastrophe incurred exposure above **$50,000**;
- coverage uncertainty, a nonstandard reservation, a potential policy-condition defense, or a proposed denial;
- a proof of loss with material inconsistency, altered records, or unexplained valuation change;
- appraisal issues outside amount-of-loss valuation, an irregular award, or failure to meet an appraiser or umpire deadline;
- a demand, complaint, summons, threatened action, potential suit limitation, or post-suit request;
- an allegation of delay, extra-contractual exposure, or a conflict between proof, appraisal, payment, and litigation positions; or
- a state deadline that conflicts with an internal queue, system limitation, catastrophe process, or delegated authority.

For every escalation, record the issue, evaluated exposure, controlling policy or state rule, deadline, materials reviewed, requested decision, recipient, and response. Continue lawful mitigation, fact gathering, and payment of undisputed amounts while the escalated issue is being resolved unless authorized direction says otherwise.

## Related guidance

- [Water-loss handling](../guidelines/water-loss-handling.md)
- [North Carolina state overlay](../../state-overlays/north-carolina.md)
- [Texas state overlay](../../state-overlays/texas.md)
