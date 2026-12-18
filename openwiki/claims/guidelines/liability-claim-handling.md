---
type: claims handling guide
title: Liability Claim Handling
description: A practical workflow for investigating, evaluating, reserving, defending, settling, and closing bodily injury, property damage, and personal liability claims. It separates policy analysis from factual liability and damages evaluation while preserving authority and recovery controls.
tags: [claims, liability, bodily injury, property damage, defense, settlement]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---
# Liability Claim Handling

This guide is internal handling direction, not a coverage grant or policy amendment. Determine coverage from the policy in force, endorsements, verified facts, and applicable law; the guide itself cannot expand or restrict those terms. See the [liability guidance source](../../../guidelines/claims/liability-claim-handling.md#L5-L40) and the [HO-3 liability provisions](../../../forms/HO/MS/HO-3/2024-03.md#L933-L981).

## Operating model

A liability file should keep four questions distinct:

1. **Coverage:** Is there an occurrence during the policy period, involving qualifying bodily injury or property damage, within the applicable grant and not removed by an exclusion?
2. **Liability:** What did the insured do or fail to do, what duty and control existed, and what evidence supports causation and comparative responsibility?
3. **Damages:** What injury, property damage, loss of use, defense expense, and legally recoverable damages are supported?
4. **Resolution:** What defense, reservation, payment, settlement, recovery, and authority actions are permitted now?

For Coverage E, the policy pays damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence, and provides a defense against a claim or suit potentially seeking covered damages. Coverage applies to occurrences at an insured location or personal activities during the policy period; the duty to defend ends when payments exhaust the applicable limit. ([HO-3, E.1–E.6](../../../forms/HO/MS/HO-3/2024-03.md#L935-L945))

```mermaid
flowchart TD
    A["Receive occurrence claim or suit"] --> B["Open file and acknowledge receipt"]
    B --> C["Identify insureds claimant location policy and deadlines"]
    C --> D["Collect pleadings demand notice statements and evidence"]
    D --> E["Compare allegations with grant exclusions endorsements and conditions"]
    E --> F{"Potential coverage or defense?"}
    F -->|"Yes"| G["Assign defense and preserve any reservation"]
    F -->|"No or unclear"| H["Escalate coverage review and communicate approved position"]
    G --> I["Evaluate liability causation and damages"]
    H --> I
    I --> J{"Resolve or continue litigation?"}
    J -->|"Resolve"| K["Obtain authority execute release pay and protect recovery"]
    J -->|"Continue"| L["Monitor counsel discovery mediation trial and exposure"]
    L --> I
    K --> M["Confirm defense indemnity expense recovery and reporting are complete"]
    M --> N["Close and retain the file"]
```

*This flow shows the handling lifecycle from first notice through defense, resolution, recovery, and closure.*

## 1. Intake and file setup

Open a liability file when notice of an occurrence, offense, claim, or suit arrives. Record the source, date received, policy and policy period, named and additional insureds, claimant, location, alleged conduct, injury or damage, and all response deadlines. Obtain the complaint, summons, demand, correspondence, service information, photographs, recordings, contracts, invoices, reports, and witness details. Preserve the envelope or electronic service metadata for suit papers because it may affect defense deadlines. ([handling procedures](../../../guidelines/claims/liability-claim-handling.md#L540-L552))

Treat allegations, verified facts, and coverage positions as different categories in notes and communications. Do not let an estimate establish coverage, or a reported condition establish negligence. Document material discrepancies and identify what remains unverified. ([guidance on documentation](../../../guidelines/claims/liability-claim-handling.md#L5-L40); [claims manual](../../../manuals/claims/manual.md#L1-L48))

## 2. Coverage and defense analysis

Review the policy in force before assigning counsel or stating a position. Compare the allegations and known facts with:

- the bodily injury and property damage definitions and occurrence requirement;
- Coverage E’s grant, territory, policy-period, separate-insured, and defense terms;
- exclusions for expected or intended injury, business, motor vehicles, aircraft and watercraft, professional services, contractual liability, owned or controlled property, workers compensation, pollutants, communicable disease, abuse, employment-related practices, products, and other fact-specific hazards; and
- endorsements, limits, conditions, other insurance, and any applicable law.

The HO-3 form expressly excludes, among other things, business pursuits, motor-vehicle liability, professional services, contractual assumptions, owned/rented/controlled property, and intentional loss; do not apply an exclusion until the alleged mechanism and relevant facts are established. ([HO-3 exclusions](../../../forms/HO/MS/HO-3/2024-03.md#L945-L979))

When allegations potentially fall within the grant and no exclusion clearly eliminates the defense obligation, appoint counsel through the approved process. Provide counsel the pleadings, coverage correspondence, known facts, and litigation instructions; do not disclose privileged coverage analysis to adverse parties. A reservation of rights should identify the unresolved facts and policy provisions and be issued through required review. ([handling procedures](../../../guidelines/claims/liability-claim-handling.md#L546-L566))

## 3. Investigation and evaluation

Obtain the insured’s account, identify persons with relevant knowledge, and request focused evidence: photographs and video, incident reports, maintenance and inspection records, warnings and barriers, contracts and certificates, repair records, medical information as authorized, and documents identifying control of the location or activity. Consider weather, intervening events, pre-existing conditions, and the claimant’s comparative responsibility without treating any one fact as conclusive.

Evaluate bodily injury, physical injury to tangible property, loss of use, medical expenses, legal damages, and defense expense separately. Consider another insurer, employer, contractor, indemnitor, or responsible party; preserve contribution, indemnity, and subrogation opportunities before approving a release. Reassess the evaluation when new facts, estimates, pleadings, expert opinions, or policy information arrive. ([investigation procedures](../../../guidelines/claims/liability-claim-handling.md#L553-L579); [prior-loss review](../../../guidelines/claims/liability-claim-handling.md#L418-L475))

Medical Payments to Others is a separate path: it pays necessary medical expenses caused by an accident without requiring the insured’s legal liability, subject to its timing, person, location, activity, and exclusion requirements. Payment is not an admission of liability. ([HO-3 Coverage F](../../../forms/HO/MS/HO-3/2024-03.md#L983-L1023))

## 4. Communication, authority, and resolution

Tell the insured to forward every notice, demand, summons, complaint, and legal paper promptly; cooperate; preserve evidence; and avoid voluntary payments, assumed obligations, admissions, or settlements without consent. Reasonable emergency assistance to protect persons or property is treated separately under the policy. ([HO-3 duties](../../../forms/HO/MS/HO-3/2024-03.md#L979-L981); [HO-3 conditions](../../../forms/HO/MS/HO-3/2024-03.md#L1211-L1269))

Before an offer, settlement, counsel appointment, expert engagement, or material expense, confirm delegated authority. Evaluate total known exposure—not merely the demand—including indemnity, allocated expense, anticipated defense cost, and related obligations. Do not split payments or approvals to avoid referral. Update authority when facts, damages, venue, litigation posture, or settlement terms materially change, and document the approval, conditions, approver, and final result. ([authority controls](../../../guidelines/claims/liability-claim-handling.md#L617-L687))

Settlement review should address allegations, coverage, liability evidence, damages, offers and demands, release language, recovery rights, and response deadlines. Obtain a complete release unless counsel approves another resolution method. Continue monitoring discovery, motions, mediation, and trial preparation while litigation remains open.

## 5. Escalation and closure

Escalate unusual coverage, intentional-conduct, fraud, conflict, severe-injury, excess-exposure, reputational, regulatory, or disputed-limit issues. Review prior losses and related matters for common claimants, insureds, locations, projects, operations, policy terms, releases, aggregate or shared-limit effects, and recurring allegations—but do not treat claim coding or recurrence as proof of liability. Continue necessary defense and investigation during referral unless directed otherwise. ([prior-loss guidance](../../../guidelines/claims/liability-claim-handling.md#L418-L475))

Close only after confirming that defense, indemnity, expenses, payment, recovery, reporting, complaints, and coverage communications are resolved. Retain the coverage analysis, pleadings, litigation reports, payment ledger, releases, authority approvals, recovery record, and closing rationale. ([closure requirements](../../../guidelines/claims/liability-claim-handling.md#L571-L579))

> **Reminder:** This page is a handling framework. The applicable policy wording, endorsements, facts, law, and approved authority control every claim decision.
