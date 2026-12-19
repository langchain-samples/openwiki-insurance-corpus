---
type: claims-guidance
title: Claim Intake, Investigation, and Mitigation
description: Operational control flow for handling a property claim from first notice through acknowledgment, inspection, evidence preservation, mitigation, coverage evaluation, and resolution. Separates policy duties from internal claims guidance and identifies escalation points.
tags: [claims, intake, investigation, mitigation, coverage-evaluation, resolution]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
  - id: openwiki-source-fe5cf28f9b15285dd496cba1
    resource: repo://guidelines/claims/water-loss-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Claim Intake, Investigation, and Mitigation

## Scope and authority

This page describes the operating flow for a reported property claim: recognize the notice, establish ownership and facts, communicate without prematurely deciding coverage, protect the property and evidence, investigate cause and scope, evaluate the policy, and resolve or escalate the matter. It is a claims-guidance summary, not a policy provision. The [claims manual](../../../manuals/claims/manual.md) supplies internal handling controls; the [HO-3 2024-03 form](../../../forms/HO/MS/HO-3/2024-03.md) supplies the policy terms; and the linked roof and water materials are operational guidance. The policy, endorsements, declarations, applicable law, and state operations control the actual coverage obligation.

The policy says that coverage is determined from facts, policy terms, and applicable law, and that investigation, defense, or payment does not waive a policy term ([HO-3 AGR.9](../../../forms/HO/MS/HO-3/2024-03.md#L16-L16)). Internal guidance likewise says that investigation is not acceptance of coverage and that fact gathering continues until the record supports a coverage determination ([claims manual 1.I](../../../manuals/claims/manual.md#L50-L54)). An inspection, estimate, mitigation assignment, advance, or vendor referral is therefore an investigative or service action—not, by itself, an acceptance of coverage.

## End-to-end control flow

```mermaid
flowchart TD
    notice["Loss information received"] --> open["Open claim record and capture source"]
    open --> intake["Record parties, location, date, facts, access, work, and related interests"]
    intake --> urgent{"Immediate safety, escalation, or mitigation issue?"}
    urgent -->|"yes"| protect["Give reasonable protective guidance and escalate specialized conditions"]
    urgent -->|"no"| acknowledge["Acknowledge receipt without a coverage conclusion"]
    protect --> acknowledge
    acknowledge --> preserve["Preserve damaged property, records, images, and communications"]
    preserve --> inspect{"Is inspection or specialist evidence needed?"}
    inspect -->|"yes"| arrange["Arrange safe inspection and provide reported facts"]
    inspect -->|"no"| investigate["Investigate cause, scope, ownership, value, and responsibility"]
    arrange --> investigate
    investigate --> rights{"Does a known issue require reservation review?"}
    rights -->|"yes"| reserve["Issue approved, fact-specific reservation and continue investigation"]
    rights -->|"no"| evaluate["Evaluate policy, facts, coverage, exclusions, limits, and valuation"]
    reserve --> evaluate
    evaluate --> gap{"Are material facts or authority still missing?"}
    gap -->|"yes"| followup["Request focused information, refer, and follow up"]
    followup --> investigate
    gap -->|"no"| decision["Communicate approved payment, partial payment, denial, or other position"]
    decision --> resolve["Resolve, transfer, or close after file and action review"]
```

*This flow shows the controlled sequence and the feedback loop when investigation or authority gaps remain.*

## 1. First notice and controlled intake

Open a claim record as soon as loss information is received. The manual treats any communication asserting property damage, loss, or a request for benefits as notice; formal wording is not required. Record the source, assigned claim identifier, handler, reporting party and relationship to the property, exact location, reported date and circumstances, damaged property, immediate conditions, access, repairs or cleanup already begun, other potentially involved parties, and any related or duplicate loss records ([claims manual Chapter 2, 2.A–2.J](../../../manuals/claims/manual.md#L389-L425)). Keep the claimant’s account separate from observations and unverified allegations.

At intake:

- Ask neutral questions needed to understand the reported event; do not label the cause or characterize coverage prematurely.
- Identify safety, structural, fire-origin, criminal, hazardous, environmental, water, mold, or other conditions requiring immediate specialist routing.
- Identify representatives, contractors, public adjusters, mortgagees, other insurers, warranties, service plans, or potentially responsible parties, but do not decide responsibility during intake.
- Confirm the communication method, language or accessibility needs, authority to receive information, and any access restriction.
- Close the intake activity only after recording the reported facts, acknowledgment status, assigned handler, outstanding actions, and required referrals ([claims manual 2.CA–2.CB](../../../manuals/claims/manual.md#L699-L707)).

The policy’s claim conditions require prompt notice stating known facts, damaged property, and location; reasonable protection from further damage; an accurate record of repair expenses; reasonable access for inspection; and cooperation with investigation, adjustment, and settlement ([HO-3 P.50–P.55](../../../forms/HO/MS/HO-3/2024-03.md#L609-L617)). Those are policy duties. The manual’s intake steps are internal controls for collecting and routing the information needed to administer those duties.

## 2. Acknowledgment and early communications

Acknowledge receipt clearly, identify the next practical steps, and avoid promising payment, repair approval, or coverage. Document the recipient, method, date, and communication record. The policy’s acknowledgment condition defers the receipt-acknowledgment period to applicable law ([HO-3 S.63–S.67](../../../forms/HO/MS/HO-3/2024-03.md#L852-L856)); use the applicable state or regulatory deadline rather than assuming that an internal practice changes the policy or law.

Keep early communications factual and accessible. Explain what information or access is needed and why it relates to the investigation. Confirm material verbal and electronic communications in the claim file. Do not describe a reservation as a denial or acceptance, and do not treat a request for information as evidence that coverage has been accepted or rejected.

## 3. Immediate protection, mitigation, and preservation

Separate emergency protection from permanent repair. The policy requires reasonable and necessary repairs to protect covered property from further damage, reasonable protective measures, an accurate expense record, and consent for other restoration expenses except reasonable expenses necessary to prevent further damage ([HO-3 P.50–P.54](../../../forms/HO/MS/HO-3/2024-03.md#L609-L615); [HO-3 S.70–S.72](../../../forms/HO/MS/HO-3/2024-03.md#L864-L866)). Internal guidance requires mitigation to be related to preventing further damage and within assigned authority, without directing work beyond that authority ([claims manual 1.O](../../../manuals/claims/manual.md#L98-L102)).

Give practical protective guidance when circumstances support it, but do not direct unsafe entry or unnecessary repairs. Record the reported condition, instructions, response, emergency work, invoices, and any inability to protect the property. Explain that permanent repair may alter evidence and that inspection or documentation may be needed first. This does not prevent reasonable emergency work required for safety or to stop additional damage.

Request preservation of damaged property, failed components, photographs, records, estimates, invoices, and other loss evidence when practical. Do not require preservation when safety or lawful disposal controls. The manual identifies evidence preservation as necessary to evaluate cause, scope, and recovery, and requires the instruction and recipient response to be documented ([claims manual 2.N–2.O](../../../manuals/claims/manual.md#L445-L451)).

## 4. Inspection and evidence development

Inspect when necessary to evaluate cause, extent, condition, or mitigation, using a qualified resource when the issue exceeds assigned expertise. Document photographs, observations, sources, access limitations, unavailable or altered evidence, and the reason for any specialist referral ([claims manual 1.K–1.N](../../../manuals/claims/manual.md#L62-L78)). Provide the inspector with reported facts and access information, but do not instruct the inspector to reach a coverage conclusion ([claims manual 2.AN–2.AP](../../../manuals/claims/manual.md#L541-L549)).

Request only information reasonably related to cause, extent, ownership, value, and known coverage issues. Review it for consistency; resolve contradictions through additional inquiry or referral rather than assumption ([claims manual 1.M–1.N](../../../manuals/claims/manual.md#L68-L78); [claims manual 2.AF–2.AH](../../../manuals/claims/manual.md#L481-L494)). Maintain separate file entries for reported facts, observations, coverage issues, valuation, and outstanding questions.

### Applying the flow to roof and water losses

The roof guidance directs the handler to evaluate each claim from reported facts, inspection findings, and policy terms; obtain sufficient information on cause, scope, and location; document visible damage, repair history, weather information, and communications; and refer unusual facts, competing causes, interpretation questions, or disputes ([roof claim guidance H.0.1–H.0.16](../../../guidelines/claims/roof-claim-handling.md#L11-L41)). It specifically calls for inspection when the source, extent, or character of damage is unclear, and for review of prior repairs, deterioration, workmanship, and pre-existing conditions ([roof claim guidance H.1.3–H.1.16](../../../guidelines/claims/roof-claim-handling.md#L47-L78)).

The water-loss guidance follows the same control pattern: confirm source, duration, and extent; distinguish water damage from wear, deterioration, faulty maintenance, or other excluded causes; acknowledge and explain needed information; inspect promptly when useful; preserve photographs, estimates, invoices, statements, and expert opinions; and escalate unresolved coverage, causation, valuation, or regulatory issues ([water-loss guidance H.0.1–H.0.10 and H.0.21–H.0.22](../../../guidelines/claims/water-loss-handling.md#L11-L31)). For water losses, source and path matter: the guidance calls for a clear account of where water began, how it traveled, and what property it contacted, with preservation of accessible failed components when practical ([water-loss guidance H.1.2–H.1.9](../../../guidelines/claims/water-loss-handling.md#L35-L51)).

These examples are handling directions, not independent grants or exclusions. The applicable policy form, endorsement, declarations, and law determine whether the investigated cause and resulting damage are covered.

## 5. Coverage issue spotting and reservation of rights

Review the notice for facts that may require immediate coverage-resource review. If a known issue may affect a coverage defense or condition, refer it and document the facts prompting the referral. The manual directs that a reservation be issued within 10 days, using approved, fact-specific language, with the issuance date, method, recipients, and basis preserved ([claims manual 2.X–2.Z](../../../manuals/claims/manual.md#L477-L491)). Apply any state-specific or other controlling requirement that governs the communication.

A reservation must identify the actual unresolved issue and must not assert facts that investigation has not established. Send it to every party entitled to claim communications after confirming representative authority. Most importantly, a reservation preserves the position while facts are developed: continue necessary mitigation and investigation unless the coverage resource directs otherwise ([claims manual 2.AA–2.AC](../../../manuals/claims/manual.md#L493-L503)). Do not describe it as a final denial, acceptance, or payment commitment.

## 6. Coverage, scope, valuation, and authority

Only evaluate coverage after assembling a reliable factual record and reviewing the applicable policy terms. The manual requires a clear distinction between coverage analysis and damage evaluation: an estimate measures claimed damage but does not establish that the policy responds ([claims manual 1.F and 1.I–1.J](../../../manuals/claims/manual.md#L41-L58)). Evaluate cause, direct physical damage, covered property, exclusions and limitations, endorsements, deductible, limits, valuation method, prior damage, mitigation expense, and potential recovery in the order relevant to the claim.

For an HO-3 property claim, the form requires policy-based adjustment of covered loss and excludes portions not supported by evidence of direct physical damage ([HO-3 P.55](../../../forms/HO/MS/HO-3/2024-03.md#L615-L617)). The form also requires truthful cooperation, records, inspection access, and information reasonably requested ([HO-3 P.52–P.53](../../../forms/HO/MS/HO-3/2024-03.md#L611-L613)). Apply those provisions with any applicable endorsement rather than treating a general roof or water workflow as a coverage rule.

Keep information requests focused and explain their claim purpose. Escalate when material facts conflict, access is refused, specialized cause or valuation is unresolved, a requested decision cannot be supported, or the evaluated amount exceeds delegated authority. The manual requires referral above $25,000 before committing the carrier to settlement or payment and prohibits issuing payment, denial, settlement, or release communications without required authority ([claims manual 1.V–1.W and 2.AD–2.AF](../../../manuals/claims/manual.md#L130-L141); [claims manual 2.BQ](../../../manuals/claims/manual.md#L653-L657)).

## 7. Resolution, communication, and file control

When the material facts and authority are complete, communicate the approved position clearly: payment, partial payment, denial, settlement, or another authorized resolution. Explain the factual and policy basis, distinguish covered damage from excluded or unsupported items, and preserve calculations and supporting evidence. A payment or advance must not be described as final resolution unless authorized; an inspection, estimate, or payment may not resolve every cause, scope, valuation, or coverage question ([claims manual 2.BP and 2.BR](../../../manuals/claims/manual.md#L637-L645)).

Before closure or transfer, review the chronological activity record, acknowledgment, inspection and evidence record, mitigation and expense information, coverage communications, approvals, outstanding actions, interested-party handling, and recovery referrals. Correct material record errors transparently; do not delete or obscure the prior entry. Transfer only with a complete summary of material facts, reservations, communications, and pending activity ([claims manual 2.AI–2.AK and 2.BT](../../../manuals/claims/manual.md#L511-L525); [claims manual 2.CA–2.CB](../../../manuals/claims/manual.md#L699-L707)).

Do not close until the reviews appropriate to the reported facts cover coverage, causation, damage, mitigation, and payment, and the file records the loss facts, payment status, final communications, evidence and damaged-property disposition, recovery activity, and any unresolved matter or remaining responsibility. The manual also requires all approved payments to be issued or delivery concerns resolved before closure, and requires prompt reopening when credible new information may materially affect coverage, scope, valuation, payment, damages, or recovery rights ([claims manual 9.BD–9.BE](../../../manuals/claims/manual.md#L3375-L3388); [claims manual 12.70–12.72](../../../manuals/claims/manual.md#L4229-L4240); [claims manual 5.54](../../../manuals/claims/manual.md#L1819-L1827)). The roof and water guidance states the same operational checkpoint: close only when the coverage or covered-cause decision, payment basis or status, communications, outstanding issues, and recovery action are documented; reopen when material new information changes the evaluation ([roof claim guidance H.1.45–H.1.46](../../../guidelines/claims/roof-claim-handling.md#L137-L142); [water-loss guidance H.1.46 and H.6.53–H.6.54](../../../guidelines/claims/water-loss-handling.md#L151-L154)).

## Related pages

- [Conditions, Authority, and State Operations](conditions-authority-and-state-operations.md)
- [Property Perils and Loss Types](property-perils-and-loss-types.md)
- [Water Damage](../../coverage/perils/water-damage.md)
