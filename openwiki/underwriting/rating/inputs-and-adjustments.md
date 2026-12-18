---
type: underwriting-guidance
title: Rating Inputs and Adjustments
description: Explains the homeowners and dwelling rating workflow, the material property and coverage inputs that determine the rating basis, and the controls for deductibles, protection, roof, wind mitigation, endorsements, increased limits, and state exceptions. Use it as internal rating guidance, not as a statement of policy coverage.
tags: [underwriting, rating, homeowners, deductibles, endorsements, state-exceptions]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-a831e6cf8f75394917fb0dc8
    resource: repo://forms/HO/MS/HO-23-77/2022-07.md
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-add01ee6690ea277c5253419
    resource: repo://manuals/rating/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Rating Inputs and Adjustments

This page describes how to build and validate a homeowners or dwelling rating result. It is internal underwriting guidance: it does not grant, remove, or interpret insurance coverage. The [rating manual](../../../manuals/rating/manual.md) controls the rating rules and current factors; the applicable policy, declarations, endorsements, and law control coverage. The rating manual itself says to hold incomplete submissions from final rating and to retain the source of each material input ([Part 1](../../../manuals/rating/manual.md#L9-L18)).

## Workflow at a glance

```mermaid
flowchart TD
    A["Complete submission"] --> B["Verify location and occupancy"]
    B --> C["Classify form property and construction"]
    C --> D["Establish replacement cost and limits"]
    D --> E["Assign territory base rating"]
    E --> F["Apply deductible protection roof and mitigation treatment"]
    F --> G["Rate endorsements and increased limits"]
    G --> H["Apply state exceptions and authority checks"]
    H --> I["Review document and release"]
    H --> J["Refer unresolved or unsupported result"]
```

*This flow shows the controlled sequence from complete submission through final rating or referral.*

A change to a material input is not just a data edit. Recheck the dependent rating treatment: for example, the manual requires deductible eligibility to be revalidated when location, occupancy, construction, or protection information changes ([Part 6](../../../manuals/rating/manual.md#L4383-L4410)).

## 1. Establish a reliable rating basis

### Submission, location, and territory

Start with a complete submission. Identify the insured location from reliable information, resolve conflicting addresses, and document any normalization used. The location drives the territory and can also affect catastrophe treatment, protection resources, deductible availability, and state-specific rules. Do not use a nearby territory as a convenience substitute. The rating manual requires the assigned territory to match the insured location and requires an explanation for any approved override ([Part 1](../../../manuals/rating/manual.md#L17-L36)).

The base rating basis is the combination of the applicable product or form, territory, construction classification, and protection class. The manual's HO-3 base-rate instructions require the territory result to be supported by the risk location and require referral when territory remains uncertain; use the same discipline for other product lines rather than inferring a class from a preferred premium ([HO-3 base-rate instructions](../../../manuals/rating/manual.md#L265-L286)). Do not reproduce or manually interpolate the rate tables. Use the approved rating system and record the returned territory, classification, and base result.

### Occupancy, use, and form

Classify the property before rating as owner occupied, tenant occupied, seasonal, vacant, or another supported occupancy. Separately verify the dwelling's use. Incidental business, short-term rental, room rental, shared occupancy, and other nonstandard uses can change both eligibility and the rating path. Refer a condition that cannot be placed in a defined class; do not select the most favorable class to complete a quote.

Select the form from the property type, occupancy, and requested coverage. A form is not interchangeable merely because its rating result is attractive. In the HO-3 form, the residence premises is the location where the insured resides and the policy's Coverage A dwelling is tied to that described premises ([HO-3, agreement and Coverage A](../../../forms/HO/MS/HO-3/2024-03.md#L16-L28), [HO-3, Coverage A](../../../forms/HO/MS/HO-3/2024-03.md#L99-L107)). Those are coverage facts; rating uses them to identify the correct product and exposure, not to rewrite the policy.

### Construction, age, roof, and protection

Classify construction from reliable underwriting information. Mixed, unknown, materially altered, or incompletely described construction requires referral. Record the source used when construction descriptions conflict. Consider dwelling age and substantial renovation, additions, or reconstruction when they affect classification or valuation; do not estimate a favorable factor from an incomplete description.

Verify roof covering, roof construction, age, and current condition before applying roof treatment. Missing, lifted, curled, cracked, displaced, deteriorated, obscured, or unfinished roof conditions are referral signals, not opportunities to assume a completed replacement. Roof evidence must describe the rated dwelling, not a neighboring property or only an accessory structure. The rating manual's roof guidance requires current, property-specific evidence and no favorable treatment while material condition concerns remain unresolved ([roof guidance](../../../manuals/rating/manual.md#L5061-L5105)).

Verify fire protection information and the applicable protection class from location-specific sources. Protective-device credits are separate from protection class: both the device and its operation must be supported, and the credited protection must serve the rated location. Do not treat a generic alarm description, product label, yard sign, or device at another premises as sufficient evidence ([protective-device controls](../../../manuals/rating/manual.md#L4639-L4674)).

## 2. Establish value, limits, and valuation treatment

Use the approved carrier methodology to establish the dwelling replacement cost estimate. Consider the reported characteristics that drive reconstruction cost, including supported construction, size and features, attached structures, and material updates. Refer an estimate that conflicts with observed characteristics or lacks material inputs.

Compare the selected dwelling limit with the replacement cost estimate and document any material variance. The dwelling limit is both a valuation control and a rating input. Determine whether extended replacement cost treatment and the applicable coinsurance or insured-to-value threshold are available before issuing the rating result; do not assume that a limit selection creates that treatment. The rating manual specifically requires the replacement-cost basis to be established before rating in its state-exception controls ([valuation controls](../../../manuals/rating/manual.md#L69-L101), [state valuation controls](../../../manuals/rating/manual.md#L8279-L8297)).

Review detached and auxiliary structures separately. Their construction, use, condition, and roof may differ from the primary dwelling. Identify structures requiring separate rating consideration and document how the selected product and limits treat them. An increased limit or endorsement can change the rating basis, but it does not automatically change what the underlying policy covers.

The HO-3 form illustrates the boundary: it defines the Coverage C limit as a percentage of Coverage A and states that a policy limit is the most payable for the applicable covered loss ([HO-3, limits](../../../forms/HO/MS/HO-3/2024-03.md#L19-L28), [HO-3, Coverage C](../../../forms/HO/MS/HO-3/2024-03.md#L219-L225)). Treat those provisions as coverage terms. Use the rating manual to calculate an approved rating adjustment for the selected limit; never infer coverage from a factor or use a factor to manufacture coverage.

## 3. Apply the base rating and controlled adjustments

### Base rating

After the basis is verified, use the current approved rating workflow to obtain the base result for the selected product, territory, construction, and protection class. The manual organizes base rates by territory and related classifications, but this page intentionally omits the values. Do not substitute a neighboring territory, manually combine rows, or use a stale factor. If the system result conflicts with the documented facts, stop and resolve or refer the discrepancy.

### All-other-perils and peril-specific deductibles

Apply the deductible that belongs to the coverage package and transaction being rated. The rating manual sets a $500 minimum for the all-other-perils (AOP) deductible, rejects entries below that floor, and prohibits custom deductibles without underwriting authority ([Part 6](../../../manuals/rating/manual.md#L4169-L4221)). Use only options available in the rating system and confirm that the description, coded selection, risk location, and factor agree.

A separate peril deductible controls when its terms apply. The manual requires a peril-specific deductible to be applied before the AOP deductible for that peril and prohibits using AOP treatment for a loss subject to the separate peril deductible ([deductible ordering](../../../manuals/rating/manual.md#L4305-L4381)). For wind or named-storm treatment, confirm that the related coverage and territory treatment exist, that the selected deductible is within approved parameters, and that the system supports the selection. Do not infer eligibility from coastal or property characteristics alone.

Recalculate after accepting a deductible change. Do not retain a factor from the previous selection, waive a deductible, backdate a change, or bind while eligibility is unresolved. When multiple requirements apply, use the most restrictive applicable requirement unless an authorized underwriting decision directs otherwise. See [wind and hail deductibles](../../coverage/perils/wind-hail-deductibles.md) for the separate peril-focused explanation.

### Protection credits

Protection credits require risk-specific evidence that the device is installed, operational, properly linked to the insured location, and eligible for the particular protection function. Verify monitoring when monitoring is required; do not equate burglary, fire, water, carbon-monoxide, convenience, or smart-home equipment without evidence that it performs the credited function.

The rating manual's general protective-device section identifies a 15% central-station discount and requires validation before applying it ([Part 7](../../../manuals/rating/manual.md#L4637-L4650)). State exception pages may prescribe a different credit or additional verification, so apply the state rule after determining the state and before finalizing the result. Remove or suspend a credit when the device is disabled, removed, disconnected, impaired, or no longer supported by current evidence.

### Roof and wind mitigation

Roof treatment is based on verified roof characteristics and condition, not on a general renovation statement. Confirm that evidence covers the primary rated roof, that replacement work is complete, and that the roof remains free of material unresolved damage. A roof-age or condition rule can be an eligibility or valuation issue rather than a favorable rating credit.

Wind mitigation treatment is likewise feature-specific. Verify the protected opening or other mitigation feature, the relevant construction, installation and completion status, and the scope of the protection. Do not credit storm shutters, impact-resistant openings, roof work, or other features merely because a submission says “wind resistant.” The manual requires the evidence to identify the actual feature and to match the rated construction; incomplete installation receives no credit ([wind mitigation evidence](../../../manuals/rating/manual.md#L5395-L5415), [mitigation completion and matching](../../../manuals/rating/manual.md#L5551-L5563)).

## 4. Rate endorsements and increased limits without confusing them with coverage

Endorsement selection follows the exposure and the requested, eligible change to the base policy. Confirm that the endorsement description, option, limit, risk characteristics, and rating basis match the approved rating entry. The rating manual's endorsement instructions require using the applicable premium basis and applying a limit-based factor to the premium developed before that adjustment ([endorsement rating instructions](../../../manuals/rating/manual.md#L5869-L5895)). Do not copy a charge from another option, location, state, or transaction.

Examples include water-backup treatment, windstorm or hail percentage deductibles, roof settlement treatment, and increased limits. The form source explains why the coverage boundary matters: HO 04 90 is an endorsement that supplies only the stated water-backup or sump-discharge treatment and has its own limit of liability ([HO 04 90](../../../forms/HO/MS/HO-04-90/2027-01.md#L16-L31), [HO 04 90 limit](../../../forms/HO/MS/HO-04-90/2027-01.md#L253-L271)). HO 23 77 changes the policy only for windstorm or hail loss and applies its percentage deductible to otherwise covered loss; it does not increase the underlying limit or create coverage for excluded property ([HO 23 77](../../../forms/HO/MS/HO-23-77/2022-07.md#L15-L24), [HO 23 77 deductible boundary](../../../forms/HO/MS/HO-23-77/2022-07.md#L30-L48)). Use these forms to identify the coverage change, but use the rating manual for the charge or factor.

For increased limits, select the approved coverage and limit combination first. The manual requires the listed factor to be applied only to the rating basis shown, prohibits interpolation or combining listed factors, and requires referral when no listed factor applies ([increased-limits instructions](../../../manuals/rating/manual.md#L7170-L7185)). An increased-limit factor is not permission to invent a limit, combine coverages, or claim that a policy limit is higher than the declarations or endorsement provides.

## 5. Apply state exceptions before release

State exception pages are part of the rating workflow, not optional commentary. After identifying the state and risk location, check the applicable state page for eligibility, limits, roof, wind, protection, deductible, valuation, and documentation requirements. A state rule can narrow an otherwise available treatment, require a different credit, or require referral rather than a discretionary surcharge or credit.

The rating manual's state section requires verification of the named insured, location, occupancy, construction, use, territory, wind exposure, roof, protection, coverage-specific deductibles, and replacement-cost basis ([state exception controls](../../../manuals/rating/manual.md#L8129-L8209)). The underwriting manual organizes additional state-specific rules, including separate Florida and Texas sections ([Florida state exceptions](../../../manuals/underwriting/manual.md#L5825-L5840), [Texas state exceptions](../../../manuals/underwriting/manual.md#L6227-L6243)). These examples are not a substitute for checking the current page for the actual state.

Do not carry a credit or deductible across states based on a prior policy record. For example, the rating manual's general central-station treatment and a state exception's central-station treatment may differ. Apply the state-specific rule supported by the current evidence, then document the state, rule, evidence, and resulting treatment. Resolve state conflicts before issuance; refer unresolved exceptions.

## 6. Final review, referral, and recordkeeping

Before releasing a quote, renewal, endorsement, or policy change:

1. Confirm that every material input has a source: location, state, occupancy and use, form, construction, age, roof, protection, replacement cost, limits, deductibles, mitigation, and requested endorsements.
2. Confirm that the rating-system selections agree with the documented facts and that changed inputs triggered dependent revalidation.
3. Confirm that the base treatment, each factor, endorsement charge, and limit adjustment was applied in the permitted order and only once.
4. Confirm state exception treatment and binding authority. The binding-authority guide permits binding only when the risk fits the available authority and requires referral when material facts fall outside the expected profile ([binding authority](../../../guidelines/authority/binding-authority.md#L1-L20)).
5. Record referrals, approvals, overrides, missing evidence, and corrections. Do not rely on an undocumented verbal assumption or use a free-text note as the sole support for a coded rating selection.

Refer rather than guess when the territory, occupancy, construction, roof, valuation, protection, deductible, endorsement eligibility, increased-limit factor, or state rule cannot be validated. The objective is a reproducible rating decision that matches the submitted risk and approved rating logic—not a convenient premium result.

For product eligibility and form selection context, see [Eligibility and Product Lines](../manual/eligibility-and-product-lines.md). For endorsement and deductible handling, see [Endorsements and Deductibles](../manual/endorsements-and-deductibles.md). For state-specific handling, see [State Exceptions](../manual/state-exceptions.md).
