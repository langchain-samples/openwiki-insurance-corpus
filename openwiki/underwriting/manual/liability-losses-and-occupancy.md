---
type: underwriting-guidance
title: "Liability Hazards, Loss History, and Occupancy"
description: "Pre-bind and continuation guidance for premises liability hazards, prior losses, occupancy, vacancy, and rental use. Covers Rules 230, 240, and 250, including referral triggers, thresholds, documentation, and policy-form dependencies."
tags: [underwriting, liability, loss history, occupancy, vacancy, rental use, referrals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-b238688fb17199907b043689
    resource: repo://forms/HO/MS/HO-17-32/2014-04.md
  - id: openwiki-source-48b56021dc3e482bccea702e
    resource: repo://forms/HO/MS/HO-24-71/2011-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---
# Liability Hazards, Loss History, and Occupancy

This page translates Rules 230, 240, and 250 of the [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md) into a single underwriting workflow. It applies to acceptance, renewal, and material risk changes where the facts involve premises liability, prior losses, occupancy, vacancy, or rental use.

The Manual is internal carrier direction: use it before binding, document the action, and refer anything outside delegated authority. It does not grant, remove, or interpret coverage. The [Florida Homeowners Appetite Guide](../../../guidelines/appetite/fl-homeowners.md) adds Florida-specific selection guidance, while the [Underwriting Referral and Authority Matrix](../../../guidelines/authority/referral-matrix.md) requires sufficient facts, documented referral reasons, and express authority before action. The policy forms and endorsements cited below are dependencies for describing the exposure and checking coverage treatment; they are not underwriting authority.

## Decision path

```mermaid
flowchart TD
    Start["Collect current risk facts"] --> Hazard{"Rule 230 hazard or unclear control?"}
    Hazard -->|"Yes"| HazardReview["Refer and document hazard and correction"]
    Hazard -->|"No"| Loss{"Rule 240 loss trigger or discrepancy?"}
    Loss -->|"Yes"| LossReview["Refer and document cause repair and status"]
    Loss -->|"No"| Occupancy{"Rule 250 occupancy vacancy or rental issue?"}
    Occupancy -->|"Yes"| OccupancyReview["Refer and verify classification and responsibility"]
    Occupancy -->|"No"| Bind["Complete authority and eligibility review"]
    HazardReview --> Approval["Do not bind until authorized direction"]
    LossReview --> Approval
    OccupancyReview --> Approval
    Approval --> Bind
```

*This flow shows the required escalation sequence; a referral is not an approval or a coverage decision.*

## 1. Operating rules and documentation

- Apply the Manual before binding and do not bind a risk that requires referral. Use current, reliable information; resolve material contradictions rather than assuming a favorable fact. Record the facts reviewed, the rule used, the referral reason, the requested action, and the approval or corrective action in the account file ([Manual](../../../manuals/underwriting/manual.md#rule-100--purpose-authority-and-use-of-this-manual)).
- Treat a referral as a request for direction, not as a transfer of responsibility. Preserve supporting photographs, inspection material, loss reports, applicant explanations, repair records, lease information, and referral communications when material ([Referral Matrix](../../../guidelines/authority/referral-matrix.md#h0--purpose-and-status)).
- Do not promise approval, declination, coverage, payment, or a particular referral outcome. The Florida guide is internal guidance and says the policy form controls insurance provided ([Florida guide](../../../guidelines/appetite/fl-homeowners.md#h0--purpose-and-status)).
- Re-review a risk when a material fact changes after submission or after a prior approval. Occupancy, use, loss information, and hazard controls must describe the risk as it exists when the underwriting action is taken.

## 2. Rule 230 — Liability hazards

### Pool and recreational-water controls

Refer any risk with a swimming pool unless the hazard controls are acceptable, and require a barrier at least **4 feet** high. Refer damaged, gapped, or unsecured barriers and gates that do not close and latch securely. Diving features, slides, elevated pool access, unfenced natural ponds used for swimming or recreation, and hot tubs or spas without adequate access control also require referral and evaluation of design, maintenance, supervision, visibility, and access controls ([Manual Rule 230.A–230.F](../../../manuals/underwriting/manual.md#rule-230--liability-hazards)).

### Recreational and elevated fall hazards

Refer trampolines and evaluate anchoring, placement, condition, and access. Refer a trampoline near structures, fencing, trees, or hard surfaces and require relocation or removal when placement is unacceptable. Refer deteriorated, unstable, sharp, or inadequately protected playground equipment; tree houses, platforms, and similar elevated structures; and damaged decking, balconies, railings, or elevated porches. Require correction, removal, replacement, or acceptable construction and guard protection before acceptance where the condition is material ([Manual Rule 230.G–230.K and 230.Q](../../../manuals/underwriting/manual.md#rule-230--liability-hazards)).

### Premises condition and access

Refer unsecured construction materials, tools, debris, open excavations, unprotected openings, damaged walkways, driveways, stairs, porches, missing or loose handrails, unsecured ladders, and roofs accessible by climbing features. Require removal, secure storage, repair, or other acceptable protection before binding when the condition presents a material trip, fall, access, or trespass hazard. Also refer fences, gates, walls, shared access areas, poor exterior lighting, and unsafe vehicle access routes when they may collapse, obstruct access, injure visitors, or create unclear maintenance responsibility ([Manual Rule 230.L–230.S and 230.AZ–230.BC](../../../manuals/underwriting/manual.md#rule-230--liability-hazards)).

### Animals and hazardous activities

Refer aggressive, threatening, poorly controlled, roaming, security, livestock, or farm-animal exposures. Refer an animal that has injured or threatened a person or damaged property, and require satisfactory evidence that the hazard is controlled. Evaluate confinement, handling, warning, and public access.

Refer firearm ranges or target practice, explosives, fireworks, pyrotechnics, recreational vehicles, off-road trails, jumps, ramps, hazardous repair activity, accessible chemicals, fuel or flammable materials, and guest-accessible wood stoves, fire pits, outdoor fireplaces, or open flames. The review must identify the activity, location, responsible party, access, storage, supervision, and corrective action; do not accept ongoing hazardous activity without required underwriting approval ([Manual Rule 230.T–230.AV](../../../manuals/underwriting/manual.md#rule-230--liability-hazards)).

### Business, visitor, rental, and other unusual exposures

Refer business operations at the residence, regular clients or customers, daycare or child care, tutoring, elder or assisted care, rental occupancy, guest lodging, home-sharing, and other visitor activity. Evaluate customer or guest access, turnover, supervision, premises condition, and whether the exposure remains within the intended personal-lines use. Rental and lodging are not ordinary owner occupancy merely because the occupants live in the dwelling.

Refer vacant or unoccupied dwellings, unsecured doors, windows, gates, or other access points, nuisance conditions, excessive debris or unsanitary exterior conditions, unstable ground or retaining walls, bridges, docks, piers, boat launches, private water access, and other hazards that cannot be adequately evaluated. A history of premises liability claims, complaints, reported injuries, neighbor disputes, or unresolved shared-access issues also requires review. Rule 230.BF prohibits binding until an inadequately evaluated hazard, its controls, and the responsible party are understood ([Manual Rule 230.AA–230.BF](../../../manuals/underwriting/manual.md#rule-230--liability-hazards)).

The Florida guide permits ordinary pools, pets, landscaping, walkways, steps, docks, watercraft, recreational equipment, and trampolines only when the stated maintenance, control, disclosure, and use conditions are met. It specifically directs referral of premises, animal, recreational-feature, and maintenance-related liability losses ([Florida guide](../../../guidelines/appetite/fl-homeowners.md#h1--in-appetite) and [Florida prior-loss guidance](../../../guidelines/appetite/fl-homeowners.md#h5--prior-losses-and-referral)). Use those provisions as Florida appetite context; the exact four-foot barrier and Rule 230 referral requirements remain Manual controls.

## 3. Rule 240 — Prior loss history

### Required review and thresholds

Obtain prior loss history before accepting, renewing, or changing a risk, using carrier-approved sources and applicant disclosures. Compare the sources and refer material discrepancies. Rule 240.C requires review of **reported, paid, denied, and open property claims during the prior 3 years**, including claims involving the applicant, household members, and insured location where available. Rule 240.D requires referral when the applicable history contains **2 paid property claims**, and the risk must not be bound without underwriting authority ([Manual Rule 240.A–240.D](../../../manuals/underwriting/manual.md#rule-240--prior-loss-history)).

For Florida homeowners, the state appetite guide separately directs review of loss history during the preceding **5 years** and repeats the **2 paid property claims** referral threshold ([Florida guide H.5.1–H.5.3](../../../guidelines/appetite/fl-homeowners.md#h5--prior-losses-and-referral)). Apply the broader Florida review window for Florida appetite decisions while preserving the Manual’s mandatory two-paid-claims referral. Claims outside a review window must not be treated as irrelevant when current facts, recurrence, repair quality, occupancy, or a material discrepancy makes them relevant.

Review reported claims even when denied, withdrawn, closed without payment, or considered minor by the applicant. A nonpaid or closed event may still identify a continuing hazard. Document the source, review date, claim status, cause, location, affected property, repairs, mitigation, and final disposition ([Manual Rule 240.E–240.F and 240.AO](../../../manuals/underwriting/manual.md#rule-240--prior-loss-history); [Florida guide H.5.4–H.5.9](../../../guidelines/appetite/fl-homeowners.md#h5--prior-losses-and-referral)).

### Cause, repair, and recurrence

Identify and classify the cause of every prior property claim. Distinguish weather-related events from maintenance-related events and refer unclear or conflicting cause information. Review water losses for source, location, duration, remediation, and repair status; refer seepage, leakage, backup, overflow, or drainage failures when remediation is unclear. Review fire losses for origin, extent, electrical, heating, cooking, intentional-act concerns, and repair quality. Review theft and vandalism for forced entry, occupancy, security, vacancy, and recurring criminal-activity indicators. Review wind, hail, and storm claims for present roof condition and unrepaired exterior damage ([Manual Rule 240.E–240.N](../../../manuals/underwriting/manual.md#rule-240--prior-loss-history)).

Refer when a loss has an unresolved cause, incomplete or cosmetic repair, uncertain mitigation, recurring damage to the same feature or system, or a repeated cause pattern. Verify material repairs with reliable evidence such as photographs, inspection findings, contractor records, or comparable documentation; a claim payment or a statement that repairs are complete does not establish that the underlying cause was corrected. The Florida guide likewise requires cause, damaged property, repairs, final disposition, and supporting explanations and directs referral when those facts cannot be confirmed ([Florida guide H.5.5–H.5.7 and H.5.20–H.5.23](../../../guidelines/appetite/fl-homeowners.md#h5--prior-losses-and-referral)).

### Liability and occupancy-related losses

Review prior liability claims for allegation, injury severity, location, and disposition. Refer claims involving hazardous premises conditions, animals, stairs, walkways, decks, pools, playground equipment, or personal-conduct concerns. Verify whether the condition was repaired or removed and whether the animal or other exposure remains. A closed claim does not establish that the hazard no longer exists ([Manual Rule 240.O–240.R](../../../manuals/underwriting/manual.md#rule-240--prior-loss-history)).

Review claims involving vacant, seasonal, rented, or unoccupied property; business activity or commercial use; short-term rental or hosted occupancy; renovations; and construction defects. Verify current occupancy, supervision, maintenance, security, and completion status. Refer a prior loss occurring during vacancy or unoccupancy and obtain facts about supervision, utilities, maintenance, and repairs ([Manual Rule 240.Y–240.AD](../../../manuals/underwriting/manual.md#rule-240--prior-loss-history)).

Submit a complete referral with the loss description, cause, repair status, supporting information, and applicant explanation. Do not bind a referred risk until underwriting communicates approval to proceed, and apply approval conditions exactly as authorized ([Florida guide H.5.28–H.5.42](../../../guidelines/appetite/fl-homeowners.md#h5--prior-losses-and-referral)).

## 4. Rule 250 — Occupancy, vacancy, and rental

### Establish the actual occupancy

Before binding or continuing the risk, verify the stated occupancy and refer any difference from the application. Confirm the applicant’s insurable interest, whether a named insured resides at the premises, who maintains the property, and who can access it. Rule 250.D requires referral of a seasonal or intermittent residence and prohibits classifying it as continuous resident occupancy. Rule 250.E requires referral of a nonprincipal residence that the insured does not regularly occupy, with confirmation of care and maintenance responsibility ([Manual Rule 250.A–250.E](../../../manuals/underwriting/manual.md#rule-250--occupancy-vacancy-and-rental)).

Refer construction, substantial repair, rehabilitation, repairs that prevent normal habitation, sale-related occupancy changes, unclear estate or trust occupancy, household displacement, abandonment indicators, impaired locks or openings, and any occupancy fact that remains unresolved after reasonable inquiry. Confirm essential heat, water, and electrical service where required for safe occupancy, ongoing maintenance, caretaker access, monitored mail and notices, and emergency access to an unattended dwelling ([Manual Rule 250.K–250.T and 250.AL–250.BD](../../../manuals/underwriting/manual.md#rule-250--occupancy-vacancy-and-rental)).

### Vacancy and unoccupancy

Apply the Rule 250 vacancy condition when the dwelling lacks the customary presence of occupants and personal property. Rule 250.F directs that vandalism is treated as excluded after **60 days of vacancy** and requires documentation of vacancy status and the date reported or discovered. Refer vacant dwellings with vandalism, theft, unlawful entry, inadequate preservation, or impaired security, and refer uncertain classifications rather than treating temporary absence, vacancy, and abandonment as interchangeable ([Manual Rule 250.F–250.J and 250.G](../../../manuals/underwriting/manual.md#rule-250--occupancy-vacancy-and-rental)).

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-3/2024-03.md#x--exclusions] heading anchor "x--exclusions" does not exist in "../../../forms/HO/MS/HO-3/2024-03.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-3/2024-03.md#g--general-conditions] heading anchor "g--general-conditions" does not exist in "../../../forms/HO/MS/HO-3/2024-03.md". Fix the href or restore the target, then delete this comment. -->
This is an underwriting instruction, not a policy interpretation. The current HO-3 form defines “vacant” by the absence of customary occupants and furnishings, requires notice of a material vacancy or unoccupancy, and contains its own vandalism limitation of **30 days**. Use the applicable issued form for coverage and claim decisions; do not represent Rule 250’s 60-day underwriting threshold as the policy’s coverage threshold ([HO-3 definitions](../../../forms/HO/MS/HO-3/2024-03.md#def--definitions), [HO-3 vacancy provisions](../../../forms/HO/MS/HO-3/2024-03.md#x--exclusions), [HO-3 notice provision](../../../forms/HO/MS/HO-3/2024-03.md#g--general-conditions)).

### Rental, mixed, and nonroutine occupancy

Refer any dwelling occupied by a tenant, any rental use not disclosed at application or renewal, short-term rental or home-sharing, rooming or boarding, employee or work-crew housing, subleasing, unauthorized occupants, unclear possession, or mixed occupancy that is not fully described. Confirm the insured’s role, insurable interest, lease or possession arrangement, tenant selection and management, lawful access to inspect and maintain, maintenance responsibility, and who controls common areas. Rule 250.U–250.AJ requires these distinctions and referrals ([Manual rental provisions](../../../manuals/underwriting/manual.md#rule-250--occupancy-vacancy-and-rental)).

The Florida guide allows a tenant only when the requested form is intended for the disclosed occupancy, allows incidental room rental to a resident relative when household use remains primary, and does not treat short-term lodging as ordinary homeowners occupancy ([Florida guide H.1.48–H.1.52](../../../guidelines/appetite/fl-homeowners.md#h1--in-appetite)). Apply the Manual referral requirements to any undisclosed, mixed, platform-based, lodging, or otherwise nonroutine rental use.

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-3/2024-03.md#x--exclusions] heading anchor "x--exclusions" does not exist in "../../../forms/HO/MS/HO-3/2024-03.md". Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-3/2024-03.md#g--general-conditions] heading anchor "g--general-conditions" does not exist in "../../../forms/HO/MS/HO-3/2024-03.md". Fix the href or restore the target, then delete this comment. -->
The forms explain why the classification matters but do not decide eligibility. The HO-3 form defines business to include rental for economic gain and requires notice of material changes including business or rental use; its limited occasional-rental exception is **15 days** ([HO-3 definitions and change-in-use provision](../../../forms/HO/MS/HO-3/2024-03.md#def--definitions), [HO-3 rental exception](../../../forms/HO/MS/HO-3/2024-03.md#x--exclusions), [HO-3 material-change notice](../../../forms/HO/MS/HO-3/2024-03.md#g--general-conditions)). HO 17 32 describes a rental unit, rental occupancy, rental agreement, and tenant and requires prompt notice of a change in rental use ([HO 17 32](../../../forms/HO/MS/HO-17-32/2014-04.md#w0--preamble-and-attachment)). HO 24 71 treats business pursuits as a distinct liability exposure and provides coverage only as that endorsement states ([HO 24 71](../../../forms/HO/MS/HO-24-71/2011-05.md#w1--coverage-provided)). Refer rather than infer that a form, endorsement, or occasional-rental provision resolves an underwriting concern.

## 5. Related underwriting and coverage references

- [Eligibility and Product Lines](eligibility-and-product-lines.md) for product and eligibility boundaries.
- [Authority, Referrals, and Clearance](authority-referrals-and-clearance.md) for referral completion and approval handling.
- [Incidental Business and Personal Injury](../../coverage/liability/incidental-business-and-personal-injury.md) for the coverage-side treatment of business and personal-injury exposures.
- [Additional Structures and Insured Interests](../../coverage/property/additional-structures-and-insured-interests.md) for structures, rental interests, and property ownership dependencies.

## Source boundary

Use the Manual Rules 230, 240, and 250 and applicable state appetite guidance for underwriting action. Use the issued policy form and attached endorsements for coverage interpretation. If facts, authority, or source terms conflict or remain unclear, document the conflict and refer it through the authorized underwriting channel before binding or continuing the risk.
