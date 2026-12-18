---
type: claims-guidance
title: Liability Claim Handling
description: Internal guidance for opening, investigating, communicating, escalating, defending, resolving, and recovering liability claims involving bodily injury, property damage, and applicable personal and advertising injury allegations.
tags: [claims, liability, bodily injury, property damage, defense, recovery]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---
# Liability Claim Handling

> **Internal guidance, not contract language.** This page directs claim handling only. It does not create coverage, modify a policy, expand or restrict a liability grant, or create a contractual obligation. Apply the policy in force for the occurrence, its endorsements, the claim facts, and applicable law. The claims guideline expressly preserves that hierarchy. ([claims guideline, H.0.1–H.0.7](../../../guidelines/claims/liability-claim-handling.md#L15-L27))

## Operating model

Use the following sequence for every reported liability matter. A branch into specialized review does not suspend necessary evidence preservation, mitigation, or deadline monitoring.

```mermaid
flowchart TD
    intake["Receive occurrence offense claim or suit"] --> open["Open file and acknowledge"]
    open --> triage["Identify parties allegations policy and urgency"]
    triage --> coverage["Compare grant exclusions endorsements and conditions"]
    coverage --> trigger{"Potential coverage or defense issue"}
    trigger -->|"No clear issue"| investigate["Investigate liability damages and recovery"]
    trigger -->|"Yes"| refer["Reserve rights or refer for coverage and supervisory review"]
    refer --> investigate
    investigate --> suit{"Suit or defense obligation"}
    suit -->|"Yes"| defend["Assign and monitor defense"]
    suit -->|"No"| resolve["Evaluate position and resolution"]
    defend --> resolve
    resolve --> authority{"Within assigned authority"}
    authority -->|"Yes"| settle["Resolve document release and payment"]
    authority -->|"No"| approval["Obtain approval before commitment"]
    approval --> settle
    settle --> recovery["Preserve and pursue recovery"]
    recovery --> close["Close only after obligations are resolved"]
```

*This flow shows the internal handling lifecycle from intake through defense, resolution, recovery, and supported closure.*

## 1. Open the file and control the first communication

### At intake

- Open a liability claim file when notice of an occurrence, offense, claim, or suit is received. Record the receipt source, reported date, location, parties, alleged conduct, alleged injury or damage, and the assigned handler. ([claims guideline, H.6.1–H.6.5](../../../guidelines/claims/liability-claim-handling.md#L541-L551); [claims manual, Chapter 8, 8.A–8.D](../../../manuals/claims/manual.md#L2525-L2540))
- Confirm the identity and authority of the reporting party before discussing claim information. Identify every named insured, additional insured, claimant, representative, and potentially responsible party. ([claims manual, Chapter 8, 8.B and 8.AB](../../../manuals/claims/manual.md#L2530-L2534); [claims guideline, H.6.3](../../../guidelines/claims/liability-claim-handling.md#L545-L547))
- Preserve the earliest reported date and any conflicting date information. The claims manual treats notice received within **30 days** as timely and requires escalation of delayed notice when the delay may affect investigation. This is an internal handling standard, not a replacement for the policy's notice condition. ([claims manual, Chapter 8, 8.C–8.E](../../../manuals/claims/manual.md#L2535-L2548))
- Acknowledge receipt within **15 days** using the approved acknowledgement communication, identify the handling contact, and document delivery. Also identify the governing jurisdiction's prompt-payment standard at intake. ([claims manual, Chapter 12, 12.2–12.5](../../../manuals/claims/manual.md#L3956-L3979))
- Once the requested material items are received, monitor the **30-day** accept-or-reject deadline and issue a clear written disposition; escalate if the deadline is at risk. Apply the controlling jurisdictional standard when it differs. ([claims manual, Chapter 12, 12.16–12.20](../../../manuals/claims/manual.md#L4010-L4030))
- Obtain the complaint, demand, summons, correspondence, service information, and supporting material. Preserve envelopes, electronic transmission details, and service dates because they may affect defense deadlines. ([claims guideline, H.6.4–H.6.5](../../../guidelines/claims/liability-claim-handling.md#L545-L551))

### First-contact rules

Use neutral, factual language. Separate an allegation, a verified fact, and the current coverage position. Do not admit liability, promise payment, imply that coverage is available, or state that a denial is final before the required review and authority are complete. ([claims guideline, H.0.6, H.0.13–H.0.14, H.6.10](../../../guidelines/claims/liability-claim-handling.md#L25-L27); [claims manual, Chapter 8, 8.K–8.L](../../../manuals/claims/manual.md#L2587-L2600))

An insured must promptly report the occurrence, claim, and suit papers, cooperate, preserve evidence, avoid voluntary payment or assumption of an obligation without consent, and avoid admitting liability without consent. The sample HO-3 policy states those duties separately from the grant of coverage. ([HO-3 2024-03, Coverage E, E.21–E.24](../../../forms/HO/MS/HO-3/2024-03.md#L971-L985); [HO-3 2024-03, Conditions, S.3–S.20](../../../forms/HO/MS/HO-3/2024-03.md#L1216-L1255))

## 2. Triage the alleged harm and coverage path

### Liability grant and policy review

Start with the policy's actual liability grant, not with a claim label or a deductible. For the sample HO-3 form, Coverage E pays damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence, applies to an occurrence at an insured location or arising from an insured's personal activities during the policy period, and provides a defense against a claim or suit seeking covered damages. ([HO-3 2024-03, Coverage E, E.1–E.6](../../../forms/HO/MS/HO-3/2024-03.md#L933-L945))

Review, at minimum:

1. **Who and what:** named insured, additional insured status if an endorsement is tendered, claimant status, location, custody or control, and the insured's alleged conduct.
2. **What harm:** bodily injury, property damage, loss of use, medical expense, or a claimed personal and advertising injury offense.
3. **When and where:** occurrence date or period, policy period, coverage territory, and whether the allegation concerns ongoing, completed, or personal activity.
4. **What limits coverage:** applicable exclusions, endorsements, conditions, other insurance, contractual assumptions, and the policy limit.

The sample HO-3 Coverage E exclusions include expected or intended injury, business, motor vehicle, aircraft, watercraft, professional services, contractual liability, property owned or controlled by the insured, intentional loss, communicable disease, abuse, war, and nuclear hazard. Treat those as policy issues to analyze, not as automatic conclusions from an allegation. ([HO-3 2024-03, Coverage E, E.7–E.20](../../../forms/HO/MS/HO-3/2024-03.md#L945-L971))

Do not use a property coinsurance threshold or a binding underwriting authority limit to decide liability coverage. Confirm the policy terms and the assigned **claim** authority. ([claims guideline, H.0.8–H.0.12](../../../guidelines/claims/liability-claim-handling.md#L29-L39))

### Personal and advertising injury

Handle personal and advertising injury only when the applicable policy or endorsement contains that grant. Verify the specific listed offense, the communication or conduct, the insured's role, the alleged harm, and all applicable exclusions. General reputational harm or a business dispute is not enough. The claims guideline identifies defamation, privacy, wrongful eviction or entry, and advertising-content allegations as offense-specific review paths; it does not create that coverage. ([claims guideline, H.1.36–H.1.42](../../../guidelines/claims/liability-claim-handling.md#L109-L123))

### Medical payments

Keep no-fault medical payments distinct from Coverage E liability. Under the sample HO-3, necessary medical expenses arise from bodily injury caused by an accident and do not depend on the insured's legal liability; expenses must be incurred or medically ascertained within **three years** after the accident. ([HO-3 2024-03, Coverage F, F.1–F.3](../../../forms/HO/MS/HO-3/2024-03.md#L981-L990)) The claims manual requires bodily injury to be identified at opening and medical information to be handled through the appropriate channel. ([claims manual, Chapter 8, 8.M](../../../manuals/claims/manual.md#L2605-L2614))

### Reservation and coverage referral

Refer or reserve when the facts may implicate an exclusion, endorsement, condition, fraud, intentional conduct, contractual liability, professional services, pollution, employment practices, vehicle or watercraft exposure, abuse, criminal conduct, or another material coverage issue. The file must compare the allegations with the grant, exclusions, endorsements, and conditions before a position is issued. ([claims guideline, H.6.6–H.6.8 and H.6.27](../../../guidelines/claims/liability-claim-handling.md#L551-L559); [claims manual, Chapter 8, 8.Q–8.Z](../../../manuals/claims/manual.md#L2615-L2670))

There are two source timing instructions for a reservation of rights: the liability claims guideline says **within 15 days** after information identifies a potential coverage defense, while the claims manual's general workflow says **within 10 days** when coverage remains unresolved. Use the earlier **10-day** operational deadline unless the responsible coverage resource confirms a controlling current standard, and document the decision. Continue necessary investigation after the reservation unless directed otherwise. ([claims guideline, H.6.8](../../../guidelines/claims/liability-claim-handling.md#L553-L555); [claims manual, Chapter 2, 2.X–2.AC](../../../manuals/claims/manual.md#L481-L501))

Refer immediately for serious injury, fatality, permanent impairment, emotional injury or mental anguish, abuse or harassment, intentional or criminal conduct, governmental or public-authority involvement, employment-related allegations, professional services, pollution or contamination, structural failure or collapse, products or completed work, weapons, aircraft, watercraft, vehicles, or other specialized exposures. Do not make a material disposition before supervisory direction when the manual requires it. ([claims manual, Chapter 8, 8.Q–8.Z and 8.BC–8.BO](../../../manuals/claims/manual.md#L2615-L2670); [claims manual, Chapter 8, 8.BC–8.BO](../../../manuals/claims/manual.md#L2820-L2900))

## 3. Investigate liability, damages, and causation

Build the file from independent, time-linked facts rather than the claimant's or insured's conclusion about fault.

- Obtain the insured's account, claimant account, witness information, photographs, video, messages, incident reports, contracts, invoices, repair information, and available physical evidence. Use open questions and record material discrepancies. ([claims guideline, H.6.14–H.6.16](../../../guidelines/claims/liability-claim-handling.md#L567-L573); [claims manual, Chapter 8, 8.H–8.N and 8.AM–8.AN](../../../manuals/claims/manual.md#L2560-L2586))
- Inspect the scene or damaged property when inspection will assist liability or damage evaluation. Preserve the original condition and do not authorize repairs, demolition, or disposal without appropriate authority. ([claims manual, Chapter 8, 8.O–8.P and 8.AK–8.AV](../../../manuals/claims/manual.md#L2610-L2620); [claims manual, Chapter 8, 8.AK–8.AV](../../../manuals/claims/manual.md#L2740-L2815))
- Classify claimed harm separately. For bodily injury, identify the allegation, treatment information, medical expense support, impairment or future exposure, and privacy-sensitive material. For property damage, identify ownership, custody, control, physical injury, loss of use, causation, repair scope, preexisting damage, and unsupported amounts. ([claims manual, Chapter 8, 8.M–8.P and 8.AH](../../../manuals/claims/manual.md#L2605-L2630); [claims guideline, H.6.28](../../../guidelines/claims/liability-claim-handling.md#L583-L585))
- Evaluate comparative fault when evidence supports shared responsibility, but do not assign fault solely from an allegation. Identify every potentially responsible party and preserve facts supporting contribution, indemnity, or recovery. ([claims manual, Chapter 8, 8.AA–8.AB](../../../manuals/claims/manual.md#L2680-L2695))
- Review contractual, indemnity, hold-harmless, waiver, release, and settlement documents without interpreting their legal effect outside assigned authority. ([claims manual, Chapter 8, 8.AP–8.AR](../../../manuals/claims/manual.md#L2725-L2745))
- When conditions may increase covered damages, begin reasonable mitigation within **3 days** after discovery. Distinguish reasonable mitigation from an admission of liability, preserve evidence obtained during mitigation, and do not direct unnecessary work. ([claims guideline, H.6.30–H.6.32](../../../guidelines/claims/liability-claim-handling.md#L597-L603))

Update the chronology and evaluation whenever material information arrives. Do not let a preliminary reserve, fault view, or coverage view control after the facts change. ([claims manual, Chapter 8, 8.BS–8.BU](../../../manuals/claims/manual.md#L2925-L2955))

## 4. Defend and communicate without conceding

Begin defense review when the pleading alleges facts that potentially fall within the liability grant. The internal guideline recognizes that the duty to defend is broader than the duty to indemnify; under the sample HO-3, the defense ends when payments exhaust the applicable limit and does not extend to damages not covered by the policy. ([claims guideline, H.1.43–H.1.47 and H.6.11–H.6.13](../../../guidelines/claims/liability-claim-handling.md#L127-L137); [HO-3 2024-03, Coverage E, E.1–E.4](../../../forms/HO/MS/HO-3/2024-03.md#L933-L943))

When counsel is authorized:

- Provide the complaint, service details, policy and endorsements, coverage correspondence, known facts, evidence, and litigation instructions.
- Protect privileged coverage analysis and limit defense-related distribution to persons with a claim need. Do not direct legal strategy or provide legal advice to the insured, claimant, or vendor. ([claims guideline, H.6.12–H.6.13](../../../guidelines/claims/liability-claim-handling.md#L557-L565); [claims manual, Chapter 8, 8.CA–8.CC and 8.AF](../../../manuals/claims/manual.md#L3020-L3040))
- Monitor discovery, motions, mediation, trial preparation, counsel spending, changing damages, and recommended strategy. Refer a material change in expected cost, duration, or settlement posture. ([claims guideline, H.6.25 and H.7.22–H.7.24](../../../guidelines/claims/liability-claim-handling.md#L579-L583); [claims guideline, H.7.22–H.7.24](../../../guidelines/claims/liability-claim-handling.md#L659-L667))
- Communicate with a represented claimant through the authorized representative. With an unrepresented claimant, limit communication to factual investigation and authorized resolution; do not make an unauthorized commitment. ([claims guideline, H.1.53–H.1.54](../../../guidelines/claims/liability-claim-handling.md#L147-L151); [claims manual, Chapter 8, 8.AC–8.AF](../../../manuals/claims/manual.md#L2695-L2720))

The insured must not voluntarily pay, assume an obligation, incur expense, admit liability, settle, or impair recovery rights without the consent required by the policy. Reasonable emergency assistance is distinct from an admission or settlement. ([HO-3 2024-03, Conditions, S.14–S.19](../../../forms/HO/MS/HO-3/2024-03.md#L1237-L1251))

## 5. Apply authority and settlement controls

Authority is a claims-control boundary, not a coverage rule. Handle only within the authority assigned to the role and current claim designation. Confirm authority before making a settlement offer, accepting a demand, authorizing counsel, approving an expense, or communicating that the insurer will contribute to a resolution. ([claims guideline, H.0.12 and H.7.1–H.7.8](../../../guidelines/claims/liability-claim-handling.md#L37-L39); [claims manual, Chapter 8, 8.BV–8.BZ](../../../manuals/claims/manual.md#L2960-L3005))

Apply these controls:

- Evaluate total known exposure, not merely the demand. Include indemnity, allocated expense, anticipated defense cost, contribution exposure, and related obligations.
- Do not split payments or expense approvals to avoid referral. The claims manual requires referral before committing the carrier to settlement or payment when the evaluated amount exceeds **$25,000**; document the amount, referral date, and authority response. ([claims manual, 1.V–1.W](../../../manuals/claims/manual.md#L135-L151))
- Refer potential excess exposure, disputed limits, severe injury findings, reputational or public allegations, sensitive claimants, nonstandard confidentiality or indemnity terms, and any settlement affecting another insurer's contribution or subrogation rights. ([claims guideline, H.7.14–H.7.20](../../../guidelines/claims/liability-claim-handling.md#L645-L659))
- Obtain approval before retaining counsel, experts, investigators, or consultants that may materially increase expense. Monitor spending against the approved strategy. ([claims guideline, H.7.21–H.7.24](../../../guidelines/claims/liability-claim-handling.md#L659-L667))
- Document the authority request, full exposure, coverage issues, defense posture, known offers and deadlines, approval conditions, approving person, and any changed settlement terms. Renew approval when the terms or factual basis materially changes. ([claims guideline, H.7.9–H.7.15 and H.7.26–H.7.34](../../../guidelines/claims/liability-claim-handling.md#L635-L653); [claims guideline, H.7.26–H.7.34](../../../guidelines/claims/liability-claim-handling.md#L669-L687))

Review every demand for allegations, damages, release language, response requirements, and effect on recovery. Obtain a complete release before payment unless counsel approves another resolution method. Do not condition undisputed handling on resolution of a separate disputed issue. ([claims guideline, H.6.20–H.6.23](../../../guidelines/claims/liability-claim-handling.md#L577-L585); [claims manual, Chapter 8, 8.BX](../../../manuals/claims/manual.md#L2980-L2990))

## 6. Protect recovery and close the file

Identify other insurers, employers, contractors, indemnitors, and responsible parties throughout handling. Before approving a release or settlement, preserve subrogation, contribution, indemnity, and apportionment rights. Notify the recovery or subrogation resource within **10 days** after identifying a recoverable loss. ([claims guideline, H.6.17–H.6.18](../../../guidelines/claims/liability-claim-handling.md#L573-L577); [claims manual, Chapter 18, 18.A–18.D](../../../manuals/claims/manual.md#L5985-L6005))

The sample HO-3 transfers the insured's recovery rights to the insurer to the extent of payment and requires cooperation; it also requires notice of contribution, indemnity, or apportionment requests. Apply the actual policy wording for the claim. ([HO-3 2024-03, Coverage E, E.24](../../../forms/HO/MS/HO-3/2024-03.md#L977-L985); [HO-3 2024-03, Conditions, G.52–G.53](../../../forms/HO/MS/HO-3/2024-03.md#L1393-L1400))

Close only after confirming that coverage communications, defense, indemnity, expenses, releases, recovery, reporting, and authority records are complete. Retain the coverage analysis, payments, releases, litigation reports, recovery record, and closing rationale. Reopen when material new information is received after closure. ([claims guideline, H.6.36–H.6.38](../../../guidelines/claims/liability-claim-handling.md#L607-L617); [claims manual, Chapter 8, 8.CD–8.CH](../../../manuals/claims/manual.md#L3040-L3044))

## Related guidance

- [Liability specialty and recovery](../manual/liability-specialty-and-recovery.md)
- [Incidental business and personal injury](../../coverage/liability/incidental-business-and-personal-injury.md)
- [Liability E–F parts](../../coverage/parts/liability-e-f.md)
- [Liability losses and occupancy](../../underwriting/manual/liability-losses-and-occupancy.md)
