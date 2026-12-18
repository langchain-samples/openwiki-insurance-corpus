---
type: underwriting-guidance
title: Liability Hazards, Loss History, and Occupancy
description: Underwriting guidance for evaluating premises liability hazards, prior losses, occupancy and vacancy, rental use, business activity, and material changes. Separates internal referral and eligibility decisions from Coverage E contract analysis.
tags: [underwriting, liability, loss-history, occupancy, vacancy, rental-use, business-use]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Liability Hazards, Loss History, and Occupancy

## Scope and decision rule

This page applies when a homeowners risk presents a liability hazard, prior loss, unusual occupancy, vacancy or rental use, business activity, or a material change in use. The controlling internal framework is:

- **Rule 230 — Liability Hazards:** identify the hazard, evaluate controls, and refer unusual or uncontrolled exposure before acceptance.
- **Rule 240 — Prior Loss History:** obtain and reconcile loss information, evaluate cause and remediation, and refer the patterns or unresolved conditions that may recur.
- **Rule 250 — Occupancy, Vacancy and Rental:** verify who occupies and controls the premises, distinguish vacancy from temporary absence, and refer nonstandard or undisclosed use.

The [underwriting manual](../../../manuals/underwriting/manual.md) is the source of these internal rules. The [Florida Homeowners Appetite Guide](../../../guidelines/appetite/fl-homeowners.md) illustrates how a state appetite guide adds jurisdiction-specific acceptance and referral detail. A state guide, approved form, endorsement, and applicable law control where they differ from this general summary.

<!-- openwiki: broken internal link [../../../claims/guidelines/liability-claim-handling.md] file "../../../claims/guidelines/liability-claim-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
These are underwriting controls, not coverage grants. Coverage E—Personal Liability may pay covered damages and provide a defense for bodily injury or property damage caused by a covered occurrence, but the policy also contains exclusions and conditions. See [Coverage E and related exclusions in the 2024 HO-3](../../../forms/HO/MS/HO-3/2024-03.md) and do not use an underwriting referral as a coverage determination. For claim handling, use the [liability claim-handling guidance](../../../claims/guidelines/liability-claim-handling.md), which expressly says that internal guidance does not alter policy terms.

## Triage flow

```mermaid
flowchart TD
    Start["Review application, inspection, disclosures, and loss sources"] --> Hazard{"Material liability hazard?"}
    Hazard -- "Yes" --> Controls["Identify control, responsible party, and correction"]
    Controls --> HazardDecision{"Controlled and within appetite?"}
    HazardDecision -- "No or unknown" --> Refer["Refer before binding or continuing"]
    HazardDecision -- "Yes" --> Losses["Review prior loss history"]
    Hazard -- "No" --> Losses
    Losses --> LossDecision{"Unresolved cause, repair, pattern, or threshold?"}
    LossDecision -- "Yes" --> Refer
    LossDecision -- "No" --> Occupancy["Verify occupancy, vacancy, rental, and business use"]
    Occupancy --> UseDecision{"Use differs, is nonroutine, or is undisclosed?"}
    UseDecision -- "Yes" --> Refer
    UseDecision -- "No" --> Bind["Document classification and bind or continue if eligible"]
    Refer --> Approval["Obtain required correction or underwriting approval"]
    Approval --> FinalDecision{"Approved and supported?"}
    FinalDecision -- "No" --> Decline["Do not bind or continue"]
    FinalDecision -- "Yes" --> Bind
```

*This flow summarizes the referral path in Rules 230–250; it does not decide whether a particular claim is covered.*

## Liability hazards: refer the exposure, then evaluate controls

Rule 230 treats a liability hazard as an underwriting fact requiring evaluation, not as an automatic declination in every case. The file should identify the condition, its location, who controls it, the people who may encounter it, and the corrective action or protective control. Do not bind a referred risk until the required correction or approval is documented. The rule set includes these recurring categories:

- **Water and elevated recreation:** swimming pools, spas, ponds, docks, piers, boat access, diving features, slides, and elevated access. Evaluate barriers, gates, access control, maintenance, warning conditions, and guest use. In Florida, a pool may remain in appetite when maintained and secured against unauthorized access; the state guide also requires ordinary personal recreation for a dock or similar waterfront feature. These are acceptance conditions, not promises that Coverage E responds to every water-related event. ([Rule 230](../../../manuals/underwriting/manual.md#L2971-L2989); [Florida H.1.16 and H.1.57](../../../guidelines/appetite/fl-homeowners.md#L159-L166))
- **Play and fall hazards:** trampolines, playgrounds, tree houses, platforms, damaged walkways, stairs, porches, decks, balconies, railings, handrails, ladders, and accessible roofs. Refer when placement, condition, fall protection, or access creates an uncontrolled injury hazard; require relocation, repair, removal, or other acceptable control when the rule calls for it. Florida permits a trampoline only when responsible maintenance and safe use are confirmed. ([Rule 230](../../../manuals/underwriting/manual.md#L3009-L3087); [Florida H.1.55, H.1.56, and H.1.60](../../../guidelines/appetite/fl-homeowners.md#L323-L326))
- **Animals:** aggressive or poorly controlled animals, prior injury or property-damage incidents, roaming animals, livestock, farm animals, and dogs kept for security. Verify current ownership, animal purpose, confinement, warnings, and control measures. A prior animal incident is a referral fact even when the prior claim paid nothing; the current exposure and corrective action still need review. ([Rule 230](../../../manuals/underwriting/manual.md#L3087-L3120); [Florida H.1.19 and H.5.16](../../../guidelines/appetite/fl-homeowners.md#L179-L183))
- **Hazardous activity or conditions:** firearms or ranges, explosives and fireworks, hazardous repair work, chemicals or fuel, open flames, construction or substantial renovation, excavations, unstable ground, retaining walls, private bridges, and similar structures. Evaluate public access, supervision, storage, ventilation, site security, and contractor involvement. Active work is not ordinary residential occupancy for underwriting purposes. ([Rule 230](../../../manuals/underwriting/manual.md#L3121-L3320); [Florida H.1.11–H.1.12](../../../guidelines/appetite/fl-homeowners.md#L205-L216))
- **Business-related visitors and care activities:** a business operated from the residence, customers, clients, patients, students, daycare, tutoring, elder care, or similar personal-care activity. Refer the activity and evaluate visitor access, supervision, equipment, deliveries, and the areas used. Florida allows only limited remote or clerical home work that does not introduce customers, employees, inventory, hazardous operations, or a material change to the residential character. ([Rule 230](../../../manuals/underwriting/manual.md#L3129-L3165); [Florida H.1.20–H.1.22](../../../guidelines/appetite/fl-homeowners.md#L217-L230))
- **Premises management and neighboring exposure:** vacancy, unsecured access, nuisance conditions, excessive debris, unsafe shared access, poor lighting, unsafe vehicle routes, and disputes involving animals, access, noise, runoff, or alleged damage. Establish maintenance and access responsibility; refer when the condition or responsible party cannot be evaluated. ([Rule 230](../../../manuals/underwriting/manual.md#L3205-L3320); [Florida H.1.18 and H.1.53–H.1.56](../../../guidelines/appetite/fl-homeowners.md#L175-L183))

A prior liability complaint or injury at the premises is itself a review trigger. Review the allegation, location, injury or damage, disposition, and whether the condition was repaired, removed, or otherwise controlled. Rule 240 specifically calls for referral of liability claims involving hazardous conditions, animals, personal conduct, stairs, walkways, decks, pools, playground equipment, and similar premises features. ([Rule 240.O–240.R](../../../manuals/underwriting/manual.md#L3465-L3497); [Florida H.5.8 and H.5.16](../../../guidelines/appetite/fl-homeowners.md#L1007-L1018))

## Prior losses: evaluate cause and recurrence, not just payment

Obtain loss history before accepting, renewing, or materially changing a risk. Compare the applicant's disclosures with available carrier reports, inspection information, and other approved sources. Record the source and review date. Material discrepancies, unavailable history, or loss information that cannot be reasonably reconciled require referral. ([Rule 240.A–240.B](../../../manuals/underwriting/manual.md#L3321-L3334); [Florida H.5.1 and H.5.18–H.5.20](../../../guidelines/appetite/fl-homeowners.md#L987-L1033))

The general manual requires review of reported, paid, denied, and open property claims during the prior **3 years** and referral when the history shows **2 paid property claims**. The Florida guide uses a **5-year** review period and the same 2-paid-claim referral threshold. Apply the applicable state or product window; do not silently substitute one period for the other. Neither threshold means that every risk is automatically ineligible, but a referred risk must not be bound without the required underwriting authority. ([Rule 240.C–240.D](../../../manuals/underwriting/manual.md#L3335-L3348); [Florida H.5.2–H.5.3](../../../guidelines/appetite/fl-homeowners.md#L991-L1002))

For each reported loss, document:

1. date, location, cause, affected property, payment status, and final disposition;
2. whether the event involved the insured location, another location, a household member, personal property, or liability arising from ownership or occupancy;
3. the repair, remediation, mitigation, or replacement performed and reliable evidence supporting it; and
4. the present condition and any reason the same cause, component, feature, or activity could recur.

Do not treat a closed claim, denied claim, withdrawn claim, or claim with no payment as irrelevant. Review the underlying allegation and circumstances. Refer unresolved causes, incomplete or cosmetic repairs, repeated damage, open claims, unclear mitigation, suspected misrepresentation, and prior liability, animal, premises, vacancy, rental, or business-related losses. Florida guidance likewise requires attention to water, wind, fire, theft, liability, and weather losses and says that a closed claim does not prove that the underlying condition was corrected. ([Rule 240.E–240.H and 240.O–240.AW](../../../manuals/underwriting/manual.md#L3349-L3372); [Rule 240.AO–240.AT](../../../manuals/underwriting/manual.md#L3587-L3628); [Florida H.5.4–H.5.16 and H.5.21–H.5.27](../../../guidelines/appetite/fl-homeowners.md#L1002-L1076))

Loss history is evidence for risk selection, not a substitute for current-condition review. A catastrophe classification, recovery, or claim payment does not establish that the physical cause was corrected. Compare the loss record to the application and inspection, document conflicts neutrally, and tailor any requested evidence to the hazard actually under review. ([Rule 240.AP–240.AW](../../../manuals/underwriting/manual.md#L3595-L3628); [Florida H.5.31–H.5.39](../../../guidelines/appetite/fl-homeowners.md#L1095-L1165))

## Occupancy, vacancy, and rental use

### Verify the actual occupancy

Before binding or continuing coverage, verify who resides at the premises, who owns or controls it, who maintains it, and whether a named insured actually resides there. Compare the statement with inspection findings and other reliable information. Refer seasonal or intermittent use, nonprincipal residences, unclear ownership or management, active construction, uninhabitable premises, sale-related transition, tenant occupancy, mixed occupancy, shared access, or any arrangement that does not fit the requested form. ([Rule 250.A–250.E and 250.P–250.T](../../../manuals/underwriting/manual.md#L3648-L3680); [Rule 250.U–250.AJ](../../../manuals/underwriting/manual.md#L3719-L3788))

State appetite can narrow or permit an exception. For example, Florida may bind an owner-occupied or primary residence when the information is complete and consistent, and may consider a seasonal residence when regular personal use and responsible care are demonstrated. That does not erase the general rule to refer an intermittent or unusual arrangement; it means the state guide supplies the applicable acceptance test. ([Florida H.1.3–H.1.6](../../../guidelines/appetite/fl-homeowners.md#L129-L142))

### Vacancy and unoccupancy

Distinguish a temporary absence from vacancy or unoccupancy using the total condition of the premises: customary occupants and personal property, utilities, heat, water and electrical service, maintenance, mail and delivery monitoring, caretaker or emergency access, security, and the ability to discover and mitigate damage. Refer uncertain classifications, abandoned or unsecured premises, boarded openings or damaged locks, impaired security, and vacant premises with prior water or fire damage. ([Rule 250.F–250.O and 250.AL–250.BA](../../../manuals/underwriting/manual.md#L3663-L3718); [Rule 250.AN–250.AO](../../../manuals/underwriting/manual.md#L3845-L3862))

Rule 250 directs the underwriter to apply the vacancy condition and treats vandalism as excluded after 60 days of vacancy. That is an internal underwriting instruction and must not be presented as a universal policy result. The issued form controls coverage and notice: the 2024 HO-3 requires prompt notice when the insured location becomes vacant or unoccupied, including the expected duration and reason. ([Rule 250.F](../../../manuals/underwriting/manual.md#L3663-L3669); [2024 HO-3, G.67](../../../forms/HO/MS/HO-3/2024-03.md#L1420-L1432))

### Rental and lodging use

Confirm whether any part of the dwelling or a detached structure is rented, held for rental, used for home-sharing, or used for rooming, boarding, employee lodging, work-crew housing, or other compensated accommodation. Obtain the occupancy arrangement, lease or platform details when material, rental duration and turnover, tenant selection and management, maintenance duties, the insured's lawful inspection access, and the use of common areas. Refer undisclosed rental, short-term or platform rental, unclear possession, subleasing, unauthorized occupants, or any arrangement where the insured lacks reasonable oversight. ([Rule 250.U–250.AI and 250.AV–250.AX](../../../manuals/underwriting/manual.md#L3719-L3788); [Rule 250.W–250.AE](../../../manuals/underwriting/manual.md#L3738-L3771))

Florida's appetite guide permits a tenant only when the requested form fits the disclosed occupancy, allows an incidental room rented to a resident relative when household use remains primary, and does not treat short-term lodging as ordinary homeowners occupancy. Those are internal eligibility tests. The 2024 HO-3 separately defines business to include rental for economic gain and contains its own Coverage E rental exception and exclusions; underwriting approval does not expand those terms. ([Florida H.1.49–H.1.52](../../../guidelines/appetite/fl-homeowners.md#L281-L298); [2024 HO-3, DEF.7 and X.14–X.15](../../../forms/HO/MS/HO-3/2024-03.md#L62-L70))

## Business activity and the Coverage E boundary

Ask about work performed at the residence, compensation, customers or clients, employees, inventory, equipment, deliveries, patient or student visits, animal-related services, professional services, and any commercial or agricultural operation. A purely clerical or remote activity may remain acceptable under a state guide only when it does not change the residential character or introduce the listed exposure. Any business operation from the residence, business visitor traffic, care activity, hazardous operation, or undisclosed business use is a referral trigger under Rule 230 and the Florida guide. ([Rule 230.AA–230.AD](../../../manuals/underwriting/manual.md#L3129-L3165); [Florida H.1.20–H.1.22](../../../guidelines/appetite/fl-homeowners.md#L217-L230); [Florida H.7.26](../../../guidelines/appetite/fl-homeowners.md#L1458-L1467))

Keep the two questions separate:

- **Underwriting question:** Is the actual activity within the homeowners appetite, and are the premises, visitors, equipment, and controls acceptable? If not, refer; if the activity is not eligible or approval is not obtained, do not bind or continue.
- **Coverage question:** If an occurrence or claim later arises, do the issued policy, Coverage E, endorsements, definitions, and exclusions respond? The 2024 HO-3 Coverage E grants defense and payment for covered bodily injury or property damage arising from an occurrence, but excludes business liability and has separate exclusions for professional services, rental, vehicles, animals used in business, and other activities. A referral or acceptance decision cannot answer that contract question. ([2024 HO-3, Coverage E E.1–E.8](../../../forms/HO/MS/HO-3/2024-03.md#L933-L963); [2024 HO-3, X.14–X.17 and X.34–X.41](../../../forms/HO/MS/HO-3/2024-03.md#L1041-L1061); [2024 HO-3, X.54](../../../forms/HO/MS/HO-3/2024-03.md#L1185-L1190))

For a reported liability matter, promptly send the claim through the applicable claims process rather than deciding it from this page. The policy requires prompt occurrence and claim notice, forwarding of legal papers, cooperation, and no voluntary payment or assumed obligation without consent, subject to the policy's stated exceptions. ([2024 HO-3, Coverage E E.21–E.23](../../../forms/HO/MS/HO-3/2024-03.md#L1001-L1019); [liability claim-handling guidance](../../../guidelines/claims/liability-claim-handling.md#L11-L21))

## Changes that require re-underwriting

Recheck and refer the risk when information changes after submission, at renewal, or during servicing. The most important triggers are:

- owner occupancy changes to nonowner, seasonal, intermittent, vacant, tenant, mixed, lodging, or platform-based occupancy;
- a tenant, subtenant, employee, work crew, unrelated resident, or unauthorized occupant takes possession;
- a residence begins or stops being used for a business, home-based service, customer-facing activity, care activity, storage, or other compensated use;
- a new pool, trampoline, animal, watercraft, recreational feature, hazardous material, construction project, or other Rule 230 hazard appears or loses its control;
- a prior loss, liability complaint, open claim, repair issue, or inspection finding reveals a condition that was not disclosed or is not resolved; or
- ownership, control, maintenance responsibility, access, or the requested form no longer matches the facts.

Rule 250 requires prompt notice of owner-to-nonowner occupancy changes and referral of undisclosed rental use. Florida's authority guidance requires referral of material post-submission occupancy or use changes and undisclosed business or rental activity. Rule 230 requires referral when a hazard cannot be adequately evaluated, and Rule 240 requires updated review when new loss information changes the prior assessment. ([Rule 250.H, 250.W, and 250.BD–250.BE](../../../manuals/underwriting/manual.md#L3681-L3688); [Rule 230.BE–230.BF](../../../manuals/underwriting/manual.md#L3297-L3320); [Rule 240.AY–240.BB](../../../manuals/underwriting/manual.md#L3629-L3646); [Florida H.7.24–H.7.27](../../../guidelines/appetite/fl-homeowners.md#L1451-L1471))

Do not remove, minimize, or reclassify a hazard or loss to avoid referral. A referred risk remains pending until the required control, evidence, and approval are documented. If the facts remain unresolved, the risk is not ready to bind or continue. ([Rule 230.BF](../../../manuals/underwriting/manual.md#L3313-L3320); [Florida H.5.35–H.5.42](../../../guidelines/appetite/fl-homeowners.md#L1133-L1185); [Florida H.7.22 and H.7.25](../../../guidelines/appetite/fl-homeowners.md#L1444-L1460))

## File documentation checklist

The underwriting file should make the decision reproducible:

- describe the hazard, loss, occupancy, rental, or business fact in neutral terms;
- identify the source, date, location, and people or property involved;
- state the control, repair, remediation, supervision, or maintenance responsibility;
- record the state/product rule applied, any conflict resolved, and the referral reason;
- retain material inspection, repair, lease, loss-report, photograph, or applicant-support evidence;
- record the required correction, approval authority, final classification, and effective date; and
- keep contract coverage questions with the policy and claims analysis rather than treating this internal page as a coverage opinion.

Complete, factual notes support auditability and later claim review. The manual requires documentation of hazard and loss decisions, while the Florida guide requires the referral submission to include loss description, cause, repair status, supporting information, and applicant explanation. ([Rule 230 documentation requirements](../../../manuals/underwriting/manual.md#L2971-L3008); [Rule 240.BB](../../../manuals/underwriting/manual.md#L3640-L3646); [Florida H.5.29 and H.5.39–H.5.42](../../../guidelines/appetite/fl-homeowners.md#L1078-L1087))

## Related guidance

- [Eligibility and product lines](eligibility-and-product-lines.md) — product and baseline eligibility decisions.
- [Authority referrals and clearance](authority-referrals-and-clearance.md) — escalation and approval handling.
- [Renewal and adverse action](renewal-and-adverse-action.md) — servicing decisions after a material change or referral.
<!-- openwiki: broken internal link [../../../coverage/liability/incidental-business-and-personal-injury.md] file "../../../coverage/liability/incidental-business-and-personal-injury.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Incidental business and personal injury](../../../coverage/liability/incidental-business-and-personal-injury.md) — coverage analysis for business-related or personal-injury questions.
<!-- openwiki: broken internal link [../../../claims/guidelines/liability-claim-handling.md] file "../../../claims/guidelines/liability-claim-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Liability claim handling](../../../claims/guidelines/liability-claim-handling.md) — investigation and claim communications after an occurrence or claim.
