---
type: claims-guidance
title: Liability Claim Handling
description: Internal workflow for opening, investigating, evaluating, escalating, defending, resolving, and closing liability claims. Use it with the policy in force, its definitions, exclusions, conditions, limits, and attached endorsements; it does not create or change coverage.
tags: [claims, liability, bodily injury, property damage, defense, settlement, escalation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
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
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---
# Liability Claim Handling

This page is internal handling guidance, not a liability contract. The policy in force for the occurrence or offense, together with its attached endorsements, controls coverage, defense, limits, conditions, and exclusions. Use this page to organize the work and the file; do not use it to expand, restrict, or replace policy language. The source guidance likewise requires the handler to distinguish allegations, verified facts, and coverage positions, and to document material questions and communications ([liability guidance](../../../guidelines/claims/liability-claim-handling.md#L13-L41)).

## Workflow at a glance

```mermaid
flowchart TD
    A["Notice of occurrence, offense, claim, or suit"] --> B["Open file and assign handler"]
    B --> C["Verify parties, dates, policy, and source"]
    C --> D["Preserve scene, documents, and evidence"]
    D --> E["Triage coverage, defense, injury, and damage"]
    E --> F{"Referral trigger or authority issue?"}
    F -->|"Yes"| G["Escalate and record direction"]
    F -->|"No"| H["Investigate liability and damages"]
    G --> H
    H --> I["Update evaluation and protect recovery"]
    I --> J{"Defense or settlement action?"}
    J -->|"Defense"| K["Coordinate counsel and monitor litigation"]
    J -->|"Settlement"| L["Obtain authority and document terms"]
    J -->|"Neither"| M["Continue claim handling"]
    K --> N["Resolve defense, indemnity, expense, and recovery"]
    L --> N
    M --> N
    N --> O["Review file and close"]
    O --> P["Reopen if material new information arrives"]
```

*This flow shows the internal liability-claim lifecycle; a referral does not by itself stop necessary investigation or defense activity.*

## 1. Open the file and establish control

Open a liability file when notice of an occurrence, offense, claim, or suit is received, assign it to the appropriate queue, and record the receipt source and reported facts. Confirm the reporting party before discussing claim information. Establish the earliest reported date of loss, preserve conflicting dates rather than silently choosing one, and record the policy and policy period under review ([claims manual, Chapter 8](../../../manuals/claims/manual.md#L2527-L2563)).

At opening:

1. Identify every named insured, additional insured, claimant, representative, and other person whose status may affect handling. Confirm representation before substantive communication.
2. Obtain the complaint, demand, summons, correspondence, incident report, and available supporting material. Preserve service information, transmission details, and the original wording of material allegations.
3. Record whether the report alleges bodily injury, property damage, personal injury, or more than one category. Treat each as an allegation until supported by evidence.
4. Contact the insured and claimant promptly when contact information is available. Explain the need for cooperation and accurate information without admitting coverage, fault, or damages.
5. Preserve photographs, recordings, messages, physical evidence, and scene information. Do not direct repair, demolition, disposal, or other irreversible activity before necessary inspection and authority review.

The internal manual treats notice received within 30 days as timely and requires escalation of delayed notice when the facts may affect investigation. That is a handling benchmark, not a substitute for the policy’s notice condition or applicable law ([claims manual](../../../manuals/claims/manual.md#L2539-L2551)).

## 2. Separate the coverage question from the liability question

Use two parallel workstreams:

- **Coverage and defense:** Which policy and endorsement apply, what is alleged, and do the grant, definitions, exclusions, conditions, and limits leave a potential defense or indemnity obligation?
- **Liability and damages:** What happened, who controlled the condition or activity, what injury or damage is supported, and what defenses, comparative responsibility, mitigation, or recovery evidence exists?

Investigation is not acceptance of coverage. Do not express a liability position before developing the facts, and do not treat an estimate, medical record, demand, or inspection finding as a coverage decision. Keep the file clear about what is alleged, what is verified, what remains disputed, and what position has been authorized ([claims manual](../../../manuals/claims/manual.md#L2563-L2591)).

### Contract checkpoints for an HO-3 baseline

For an HO-3 2024-03 policy, review the applicable form rather than relying on this summary:

- **Coverage E — Personal Liability:** the form provides payment for damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence to which the coverage applies; it also provides a defense against a claim or suit seeking covered damages. The form states that the duty to defend ends when the applicable damages limit is exhausted and that there is no duty to defend a claim or suit for damages not covered ([HO-3 2024-03, Coverage E](../../../forms/HO/MS/HO-3/2024-03.md#L933-L955)).
- **Coverage E conditions and exclusions:** test the reported facts against the form’s occurrence, policy-period, insured-location or personal-activities requirements and its exclusions, including expected or intended injury, business, motor vehicle, aircraft, watercraft, professional services, assumed contractual liability, ownership or control of property, intentional loss, and other applicable exclusions. Do not conclude that an exclusion applies merely because an allegation uses a matching word; preserve factual and policy ambiguity for review ([HO-3 2024-03, Coverage E](../../../forms/HO/MS/HO-3/2024-03.md#L947-L980)).
- **Coverage F — Medical Payments to Others:** the form describes necessary medical expenses caused by bodily injury from an accident and states that payment is not dependent on the insured’s legal liability. Check the eligible person, location or activity, exclusions, and the requirement that expenses be incurred or medically ascertained within three years; payment is not an admission of liability ([HO-3 2024-03, Coverage F](../../../forms/HO/MS/HO-3/2024-03.md#L983-L1020)).

The policy’s exact definitions, declarations, limits, conditions, and effective wording control. A claim may require review of a different edition or another attached endorsement, so confirm the policy record before assigning counsel, issuing a reservation, denying, or settling.

### Endorsement checkpoints

- **HO 24 71 Business Pursuits (2011-05):** if attached to the applicable policy, it modifies the policy and provides personal liability and medical-payments coverage for qualifying business-pursuit exposure, including covered acts or omissions and premises used for the pursuit. It retains policy duties and exclusions, makes defense conditional on the endorsement’s coverage, and states that its limits are subject to the applicable personal-liability and medical-payments limits rather than automatically increasing them ([HO 24 71](../../../forms/HO/MS/HO-24-71/2011-05.md#L1-L18), [coverage and duties](../../../forms/HO/MS/HO-24-71/2011-05.md#L24-L125)). Confirm attachment, the business pursuit, the insured status, and the applicable limit before treating a business allegation as covered.
- **HO 24 82 Personal Injury Coverage (2011-05):** if attached, review its definition of personal injury and listed offenses, including false arrest or detention, malicious prosecution, wrongful eviction or entry, and qualifying defamation or privacy offenses. The endorsement provides a defense for a potentially covered claim or suit, but applies its own exclusions, conditions, and limits; it does not turn every reputational, privacy, employment, advertising, or electronic-data allegation into a covered offense ([HO 24 82](../../../forms/HO/MS/HO-24-82/2011-05.md#L1-L18), [coverage and exclusions](../../../forms/HO/MS/HO-24-82/2011-05.md#L24-L83)). Preserve unresolved questions about the offense, publication, timing, intent, business connection, and applicable exclusion.

## 3. Investigate bodily injury, property damage, and personal injury

### Bodily injury

Record the allegation at opening and route medical information through the appropriate handling channel. Obtain the incident account, witnesses, photographs, scene information, incident reports, treatment support, and other facts needed to evaluate causation and damages. Do not speculate about diagnosis, prognosis, permanence, emotional injury, or mental anguish. Refer allegations of serious or fatal injury, permanent impairment, emotional injury, abuse, molestation, or other sensitive injury for heightened review ([claims manual](../../../manuals/claims/manual.md#L2569-L2635)).

For a Coverage F request, separately evaluate eligibility, accident, relationship to an insured location or activity, necessary expense, and the three-year accrual requirement in the applicable form. A medical-payment decision must not be presented as an admission of legal liability ([HO-3 Coverage F](../../../forms/HO/MS/HO-3/2024-03.md#L983-L1020)).

### Property damage

Identify the damaged property, owner, custody, control, location, claimed mechanism, timing, mitigation, repair history, and claimed amount. Inspect when inspection will assist liability or damage evaluation; obtain repair information, invoices, estimates, photographs, and other support; and compare the claimed scope with the reported occurrence. Separate observed damage from reported damage, and damage valuation from the question whether the insured is legally responsible ([claims manual](../../../manuals/claims/manual.md#L2591-L2607), [damage evaluation](../../../manuals/claims/manual.md#L2695-L2737)).

Pay particular attention to property owned by, rented to, occupied by, used by, or in the care, custody, or control of an insured. Those facts are both liability facts and potential Coverage E exclusion facts under the applicable HO-3 wording ([HO-3 Coverage E](../../../forms/HO/MS/HO-3/2024-03.md#L959-L975)). Do not infer ownership or control from a claimant’s label; verify it from records, contracts, possession, and witness evidence.

### Personal injury and mixed allegations

When the claimant alleges defamation, privacy invasion, wrongful entry, eviction, false arrest, or another personal-injury offense, preserve the exact statement or publication, audience, date, medium, speaker, recipient, alleged harm, and insured’s role. Then determine whether the attached endorsement actually lists the alleged offense and whether its timing, business, knowledge, criminal-act, employment, electronic-data, or other exclusions are implicated ([HO 24 82](../../../forms/HO/MS/HO-24-82/2011-05.md#L24-L83)). Handle bodily injury, property damage, personal injury, and uncovered allegations separately when one matter contains more than one theory.

## 4. Liability investigation and evidence discipline

Develop facts without directing witnesses or asking an insured or claimant to admit fault. Obtain open-ended statements, identify witnesses, correlate weather or scene conditions where relevant, and document material differences between accounts. Evaluate comparative responsibility only when supported by evidence, and identify other insurers, employers, contractors, indemnitors, vendors, or responsible parties that may share responsibility ([claims manual](../../../manuals/claims/manual.md#L2563-L2591), [claims manual](../../../manuals/claims/manual.md#L2635-L2695)).

For each material conclusion, record:

- the source and date of the information;
- whether it is an allegation, observation, document, opinion, or verified fact;
- facts supporting and weakening the current liability or damages evaluation;
- unresolved questions and the next action or owner; and
- the effect, if any, on coverage, defense, reserve, authority, settlement, or recovery.

Preserve evidence before mitigation, repair, cleanup, or disposal changes the condition. Reasonable mitigation and emergency safety action may be necessary, but they are not an admission of liability. Do not authorize irreversible work beyond assigned authority ([claims manual](../../../manuals/claims/manual.md#L2675-L2705)).

## 5. Referral and escalation triggers

Refer early and document both the reason and the direction received. The following are minimum triggers from the internal handling sources; they do not replace judgment about other unusual facts:

| Trigger | Required handling |
| --- | --- |
| Serious injury, fatality, permanent impairment, emotional injury, abuse, molestation, or other sensitive injury | Preserve information and obtain supervisory or specialized direction before a material disposition. |
| Intentional, criminal, fraud, concealment, or collusion allegations | Keep the description neutral, preserve the allegation’s source, and refer for coverage and handling review. |
| Governmental entity, public authority, employment, professional services, pollution, contamination, structural failure, collapse, product, completed work, installation, vehicle, aircraft, watercraft, weapon, or explosive involvement | Use the specialized handling path and obtain authority before discussing fault or settlement where the manual requires it. |
| Contractual, indemnity, hold-harmless, waiver, release, or settlement language | Preserve the exact document or allegation; do not interpret its effect without the appropriate coverage or legal review. |
| Exposure over $50,000, a demand above assigned authority, a time-sensitive demand, disputed limits, likely excess exposure, or severe-injury findings | Escalate promptly; do not split related allegations, payments, or expenses to avoid referral. |
| Repeated or related prior losses, common claimants or operations, different policy terms, aggregate or shared-limit concerns, or a prior judgment or release | Build a chronology, obtain the underlying documents, coordinate related files, and reassess coverage, limits, defense, and recovery. |

The liability guidance specifically calls for referral above $50,000 and for patterns, related occurrences, differing policy terms, unresolved coverage or defense disputes, and potentially applicable exclusions ([liability guidance](../../../guidelines/claims/liability-claim-handling.md#L427-L467)). The claims manual separately requires referral for serious or fatal injury, specialized allegations, demands beyond authority, and time-sensitive responses ([claims manual](../../../manuals/claims/manual.md#L2623-L2659), [claims manual](../../../manuals/claims/manual.md#L2827-L2847)). Continue necessary ordinary handling after referral unless the receiving direction says otherwise.

## 6. Defense, authority, and resolution

### Defense handling

After reviewing the applicable policy and allegations, counsel may be appointed when the allegations potentially fall within the coverage grant and no exclusion clearly eliminates the defense obligation. Provide counsel the complaint or demand, coverage correspondence, known facts, relevant evidence, and litigation instructions. Do not disclose privileged coverage analysis to adverse parties, give legal advice to claimants or insureds, or direct counsel’s legal strategy. Request status information needed for evaluation while avoiding interference with the defense ([claims manual](../../../manuals/claims/manual.md#L2783-L2815), [claims manual](../../../manuals/claims/manual.md#L2871-L2891)).

The applicable policy and endorsement control whether a defense exists and when it ends. For example, HO-3 Coverage E describes a defense for a claim or suit seeking covered damages and ends the duty when the applicable damages limit is exhausted ([HO-3 Coverage E](../../../forms/HO/MS/HO-3/2024-03.md#L947-L955)); HO 24 71 and HO 24 82 contain their own defense language and limitations when attached ([HO 24 71](../../../forms/HO/MS/HO-24-71/2011-05.md#L34-L52), [HO 24 82](../../../forms/HO/MS/HO-24-82/2011-05.md#L24-L33)). Do not treat appointment, investigation, or settlement activity as a final coverage concession.

### Authority and settlement

Confirm assigned authority before appointing materially costly resources, making an offer, accepting a demand, authorizing an expense, or communicating that the insurer will contribute. Evaluate the full known exposure, including indemnity, allocated expense, anticipated defense cost, and related obligations—not merely the claimant’s demand. Do not divide a claim into transactions to avoid referral. Update the request when facts, damages, venue, litigation posture, demand, or terms change ([claims manual, authority controls](../../../manuals/claims/manual.md#L3048-L3118)).

An authority request should state the coverage posture, material liability facts for and against the insured, damages and defense exposure, offers and demands, recovery issues, urgency, recommended action, and any nonstandard release, confidentiality, indemnity, admission, consent, or future-performance term. Record the approval, conditions, approver, and final terms. Preliminary discussions must state that no commitment is approved until authority is granted.

Do not advise an insured to make a voluntary payment, assume an obligation, or incur expense without consent where the applicable policy condition applies. The HO-3 Coverage E condition requires prompt forwarding of legal papers, cooperation, and consent for voluntary payments or assumed obligations, subject to its stated exception for reasonable expenses to protect persons or property ([HO-3 Coverage E](../../../forms/HO/MS/HO-3/2024-03.md#L1003-L1015)).

Before payment, review the demand, allegations, damages, release, response deadline, coverage posture, and recovery effect. Obtain a complete release unless counsel approves another resolution method, and preserve the settlement agreement and payment record. A settlement must not silently resolve a disputed coverage issue or impair another insurer’s contribution or the carrier’s recovery rights.

## 7. Recovery, closure, and reopening

Identify subrogation, contribution, indemnity, and other recovery opportunities throughout the investigation. Preserve evidence and notify the appropriate recovery resource when a viable opportunity appears; continue liability handling while recovery review proceeds. Do not release a responsible party or approve settlement language that impairs recovery without the required review ([claims manual](../../../manuals/claims/manual.md#L2877-L2891), [liability guidance](../../../guidelines/claims/liability-claim-handling.md#L463-L467)).

Close only after material defense, indemnity, expense, coverage, recovery, reporting, and authority activity is complete and the file supports the disposition. Retain the coverage analysis, evidence, communications, payments, releases, litigation reports, approvals, and closing rationale. Reopen when material new information arrives and record the reason, information, assigned handler, and resulting review ([claims manual](../../../manuals/claims/manual.md#L2995-L3037)).

## 8. Minimum file record

At a minimum, the electronic file should make it possible for a later reviewer to answer:

- What was reported, by whom, when, and under which policy and endorsement?
- Who are the insureds, claimants, representatives, witnesses, and potentially responsible parties?
- What bodily injury, property damage, personal injury offense, defense, and damages are alleged?
- Which facts are verified, which are disputed, and what evidence supports each material conclusion?
- Which coverage grant, definition, exclusion, condition, limit, and endorsement was applied—or remains unresolved?
- What referral or authority decision was made, by whom, under what facts, and with what conditions?
- How were defense, settlement, payment, release, mitigation, and recovery handled?
- Why was the claim closed, and what would require reopening?

For related internal guidance, see [Conditions, Authority, and State Operations](../manual/conditions-authority-and-state-operations.md), [Liability Specialty and Recovery](../manual/liability-specialty-and-recovery.md), and [Incidental Business and Personal Injury](../../coverage/liability/incidental-business-and-personal-injury.md).
