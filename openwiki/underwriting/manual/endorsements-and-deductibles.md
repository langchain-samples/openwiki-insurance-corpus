---
type: underwriting-guidance
title: Endorsement Attachment and Deductible Rules
description: Rules for attaching endorsements, selecting deductible options, documenting authority, and handling eligibility and state or policy interactions. Use this page to control underwriting and rating decisions without treating guidance as a replacement for the policy or endorsement wording.
tags: [underwriting, endorsements, deductibles, eligibility, authority, state-forms]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-884e0e1bd1dfb4241d618135
    resource: repo://forms/HO/MS/HO-23-77/2014-02.md
  - id: openwiki-source-a831e6cf8f75394917fb0dc8
    resource: repo://forms/HO/MS/HO-23-77/2022-07.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
  - id: openwiki-source-add01ee6690ea277c5253419
    resource: repo://manuals/rating/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Endorsement Attachment and Deductible Rules

This page is operational underwriting guidance for **Rule 400 — Endorsement Attachment Rules** and **Rule 410 — Deductible Options** in the [underwriting manual](../../../manuals/underwriting/manual.md#rule-400--endorsement-attachment-rules). It constrains when and how an endorsement or deductible option may be attached, selected, rated, or referred. It does **not** amend the policy, create coverage, replace an endorsement, or change the coverage result established by the governing policy documents.

The governing contract remains the policy, declarations, applicable endorsement, and any required notice. Read those documents together, using the edition and state attachment that govern the transaction. The [attaching-endorsements training](../../../training/attaching-endorsements.md) reinforces the boundary: notes explain the underwriting decision, while the endorsement changes the contract; one must not be used as a substitute for the other.

## The controlling decision

An endorsement is an implementation of an approved underwriting decision, not a workaround for an ineligible risk. Before issuance, confirm the request, the risk facts, eligibility, the intended wording, and the named insured, location, and property to which the form applies. If material facts are unresolved, information conflicts, the requested treatment is outside normal authority, or the form is unavailable, suspend or refer the request rather than guessing. These controls come from Rule 400.A–G, H, and 400.AX–BI in the [underwriting manual](../../../manuals/underwriting/manual.md#rule-400--endorsement-attachment-rules).

```mermaid
flowchart TD
    request["Requested endorsement or deductible change"] --> review["Review request, current risk facts, wording, and transaction"]
    review --> eligible{"Eligible and correctly matched?"}
    eligible -->|"No or unclear"| refer["Suspend or refer for clarification or authority"]
    eligible -->|"Yes"| deductible{"Does it affect deductible treatment?"}
    deductible -->|"Yes"| select["Validate available deductible, peril, location, limits, and authority"]
    deductible -->|"No"| authority["Confirm underwriting authority and approved processing"]
    select --> authority
    authority --> process["Attach or change through approved controls"]
    process --> verify["Recheck final endorsement set, deductible display, and records"]
    verify --> complete["Release only when the approved decision is accurately implemented"]
```

*This flow summarizes the Rule 400 attachment controls and Rule 410 deductible checks; a failed or unresolved check is a referral, not an assumed approval.*

## Rule 400: attaching an endorsement

Apply the following sequence to new business, renewal, policy change, endorsement revision, and removal:

1. **Identify the requested result.** Review every request before binding or renewing. Compare the request with the actual endorsement wording, including its coverage grant, limits, restrictions, exclusions, conditions, and effective application. Clarify a request that does not identify the intended coverage. The training source also warns that related endorsements may need to be read together and that duplicate or conflicting forms require correction or escalation ([attaching-endorsements training](../../../training/attaching-endorsements.md#l2--key-concepts)).
2. **Validate the risk and eligibility.** The risk facts must support the requested coverage and must not conflict with the underwriting decision. Confirm the required underwriting information, ownership, occupancy, use, location, protection, condition, prior losses, and other exposure facts material to the form. Do not use an endorsement to cure an ineligible risk. Rule 400 requires referral when eligibility is uncertain or information is incomplete or conflicting ([underwriting manual](../../../manuals/underwriting/manual.md#rule-400--endorsement-attachment-rules)).
3. **Match the form to the exposure.** Match the endorsement to the named insured, insured location, and insured property. Location-specific coverage requires complete location data. For property-related forms, verify ownership, occupancy, and use; for risk-specific forms, verify the feature or exposure the wording describes. An unrelated or vague match can create a gap or an unintended extension.
4. **Check the complete form set.** Compare the new form with the base policy, declarations, existing endorsements, and any form it references. Resolve duplicate, stacking, or conflicting language before issuance. A form that adds or restricts coverage must implement the approved underwriting intent, not silently broaden or narrow it.
5. **Confirm timing and processing.** The effective date must align with the transaction. Do not use an endorsement retroactively to address a known loss circumstance. Process through approved underwriting and servicing controls, then verify that the issued endorsement set reflects the approved disposition. Requests received through unclear or unauthorized channels, or changes conflicting with cancellation, nonrenewal, or an active underwriting disposition, require referral.
6. **Record the decision.** For every attachment, revision, or removal, record the request source, current risk facts, eligibility basis, coverage intent, form and wording reviewed, deductible treatment if relevant, authority, effective date, disposition, and any correction or referral. Rule 400.BH makes the facts, rationale, and authority part of the underwriting record.

### Risk-specific checks are not interchangeable

Rule 400 contains targeted checks that should be applied when relevant rather than treated as a universal checklist. Examples include water source and drainage for water-related forms; plumbing condition for water-discharge exposure; roof condition for weather-related property damage; electrical or heating condition for fire or freeze exposure; vacancy or seasonal use for supervision-sensitive forms; liability activities and animals; accessory structures; construction or renovation; valuation; safeguards; inspection findings; pending claims; and prior restrictions. A requested form does not remove the need to evaluate the underlying exposure.

## Rule 410 and rating controls: selecting a deductible

Rule 410 treats a deductible as a material underwriting term. The Section I all-other-perils deductible may not be below **$500** under Rule 410.A. The selected option must be available, clear, suitable for the exposure, applicable to the coverage part and location, and consistent across the submission and issuance instructions. Do not infer a missing deductible, substitute an unavailable or different option, use a deductible to offset an unrelated concern, or use it to cure unacceptable property conditions. Conflicting, ambiguous, manuscript, outdated, or exceptional treatment is referred for underwriting authority ([Rule 410](../../../manuals/underwriting/manual.md#rule-410--deductible-options)).

The rating manual’s [deductible factors](../../../manuals/rating/manual.md#part-6--deductible-factors) adds system and transaction controls:

- Use only options available in the rating system and confirm eligibility for the location, coverage package, transaction, peril, and final territory.
- Confirm the deductible before applying a factor; use the system-generated factor, and recalculate when the selection changes. Never carry forward a prior factor without recalculation.
- Do not bind with an unresolved deductible, estimate one while the rating system is unavailable, or apply a custom option without underwriting authority.
- Apply a peril-specific deductible before the AOP deductible when the peril-specific treatment applies. Do not use AOP treatment for a loss subject to a separate peril deductible, and do not retain a separate deductible for excluded or absent coverage.
- Revalidate eligibility when location, occupancy, construction, protection, limits, covered perils, or territory changes. Preserve an existing deductible only when the change does not alter eligibility; review replacement, rewrite, renewal, and endorsement changes rather than copying the prior selection.
- Use the most restrictive applicable mandatory requirement unless underwriting directs otherwise. An optional deductible must be affirmatively selected; an absent selection is incomplete information.

### Endorsements that affect deductibles

When an endorsement changes covered perils, property, limits, or deductible wording, review the deductible as part of the endorsement change. Confirm the type of loss or property to which the special deductible applies and distinguish it from the policy’s general deductible. The [training guidance](../../../training/attaching-endorsements.md#l6--knowledge-check) states that some endorsements change which deductible applies or how it is applied; the rating manual correspondingly requires a deductible review whenever an endorsement changes covered perils ([rating manual](../../../manuals/rating/manual.md#part-6--deductible-factors)).

Do not select a deductible from the form title alone. Confirm the cause of loss, damaged property, applicable limit or deductible basis, location, policy period, declarations, and any required notice. A deductible is applied only within the coverage and trigger established by the governing wording; it does not create coverage for an excluded loss.

## Confirmed form dependencies and state or policy interactions

These examples show why the form and edition must be checked before attachment or rating:

- **Florida HO-01-09 (2023-07):** the Windstorm and Hail Deductible has a **2% minimum** and **15% maximum**. It applies to covered windstorm or hail loss, separately from another deductible, and is calculated from the policy limits applicable to damaged property. It does not apply to loss not caused by windstorm or hail and does not create coverage for excluded loss ([Florida HO-01-09 (2023-07)](../../../forms/HO/FL/HO-01-09/2023-07.md#t1--windstorm-and-hail-deductible)). The endorsement also contains a notice-of-deductible-change section; confirm the notice, affected property, stated deductible, and effective date before treating an increase as operative ([Florida HO-01-09 (2023-07)](../../../forms/HO/FL/HO-01-09/2023-07.md#t2--notice-of-deductible-change)).
- **Texas HO-01-45 (2022-01):** the Windstorm and Hail Deductible shown in the Declarations must be at least **1%** and no more than **10%**. It is calculated using the applicable limit for the damaged property, applies to Coverage A and any coverage for which the Declarations identify it, and applies separately from another deductible ([Texas HO-01-45 (2022-01)](../../../forms/HO/TX/HO-01-45/2022-01.md#t1--windstorm-and-hail-deductible)). The declarations and coverage-specific identification therefore matter; do not attach or rate the deductible merely because a loss involves weather.
- **Mississippi HO-04-90 (2027-01):** this water-backup and sump-discharge endorsement is effective only when attached, and its provisions control only to the extent stated; unmodified policy terms remain in force. Its water-backup deductible is **$1,000 for each covered loss**, applied after other policy provisions and only to covered loss. The form applies that deductible to covered dwelling, other-structure, and personal-property damage from the same covered water backup without allocating the deductible among property categories ([Mississippi HO-04-90 (2027-01)](../../../forms/HO/MS/HO-04-90/2027-01.md#w3--deductible)).
- **Mississippi HO-23-74 (2025-05):** this roof-surfacing endorsement is effective only as an attached policy change and governs covered roof-surfacing loss settlement. Its deductible applies to covered roof-surfacing damage, and the form sets a **20% payable percentage** for composition-shingle roof surfacing within the applicable age category before the deductible is applied. Damage from the same cause is considered together; excluded damage and betterments are not part of the deductible calculation ([Mississippi HO-23-74 (2025-05)](../../../forms/HO/MS/HO-23-74/2025-05.md#w3--deductible)).
<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-23-77/2014-02.md#l1-l9] heading anchor "l1-l9" does not exist in "../../../forms/HO/MS/HO-23-77/2014-02.md". Fix the href or restore the target, then delete this comment. -->
- **Mississippi HO-23-77 (2022-07):** this is a Windstorm or Hail Percentage Deductible form. Its operative provisions determine the percentage deductible separately for covered property and apply it to each covered Windstorm or Hail Loss before payment; the endorsement does not expand covered property or override exclusions and limitations ([Mississippi HO-23-77 (2022-07)](../../../forms/HO/MS/HO-23-77/2022-07.md#w1--coverage-provided)). Use the 2022-07 edition only when it is the governing attachment; the repository identifies the 2014-02 edition as superseded for policies effective on or after 2022-07-01 ([Mississippi HO-23-77 (2014-02)](../../../forms/HO/MS/HO-23-77/2014-02.md#l1-l9)).

These form provisions are examples of contract dependencies, not alternate underwriting rules. Underwriting may constrain attachment and referral, but the applicable policy edition, state form, declarations, and notice determine the actual coverage and deductible result.

## Authority, referral, and final release

Refer rather than bind when eligibility, wording, deductible applicability, authority, or system treatment is unclear; when a request is outside normal practice; when a custom or manuscript deductible is proposed; when a deductible waiver, reduction, backdating, or exception is requested; when a current risk change affects eligibility; or when rating and underwriting instructions disagree. The record should preserve both the issue and the resolution.

Before release, confirm that:

- the final endorsement set matches the approved underwriting disposition;
- the named insured, location, property, coverage part, cause of loss, and effective date match the request;
- any special or separate deductible is supported by the governing form and declarations;
- the rating selection, factor, and issued display agree after recalculation;
- required notices and form dependencies are present; and
- the file records facts, rationale, authority, request source, and corrections.

For claim or customer explanations, do not infer the result from this guidance. Read the policy wording, declarations, applicable endorsement, and any governing notice together, then explain which deductible and coverage terms actually apply to the loss.
