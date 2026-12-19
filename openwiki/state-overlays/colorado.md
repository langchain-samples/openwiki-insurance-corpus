---
type: state-overlay
title: Colorado State Overlay
description: Colorado requirements for hail and windstorm deductibles, roof-settlement disclosures, policyholder notices, filing, and implementation. Use this overlay to determine the applicable rule by policy timing and to align policy, underwriting, and claims materials.
tags: [Colorado, state overlay, hail deductible, roof settlement, property insurance]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-18e62e3e0cc23c448e9a7a88
    resource: repo://bulletins/CO/doi-2013-01-hail-deductibles.md
  - id: openwiki-source-ea49da73d188dae27727c39a
    resource: repo://bulletins/CO/doi-2019-05-hail-deductibles.md
  - id: openwiki-source-662caafdca8e6cd719c848e2
    resource: repo://bulletins/CO/doi-2022-08-roof-settlement.md
  - id: openwiki-source-822f35c9e6943f4967e8b585
    resource: repo://forms/HO/CO/HO-01-05/2022-10.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Colorado State Overlay

Colorado's overlay connects the Department of Insurance's hail-deductible and roof-settlement expectations to policy wording, disclosures, underwriting, and claims handling. It is an implementation reference, not a grant of coverage: the bulletins require administration consistent with the applicable policy and do not alter policy terms. See also [Wind and hail deductibles](../coverage/perils/wind-hail-deductibles.md), [Roof settlement](../coverage/settlement/roof-settlement.md), and [State exceptions](../underwriting/manual/state-exceptions.md).

## Rule timeline and supersession

- **DOI-2013-01 (effective 2013-01-15):** The bulletin applied to admitted insurers offering, issuing, delivering, renewing, or administering Colorado property insurance with hail coverage. It was effective on issuance and required conduct on or after its effective date. Its three-percent ceiling applied to windstorm or hail deductibles. The source marks this edition **superseded by DOI-2019-05 for policies effective on or after 2019-05-20**, while retaining it for policies written under the earlier edition. ([2013 bulletin](../../bulletins/CO/doi-2013-01-hail-deductibles.md#L1-L18), [2013 ceiling](../../bulletins/CO/doi-2013-01-hail-deductibles.md#L108-L123))
- **DOI-2019-05 (effective 2019-05-20):** This bulletin applies prospectively to personal and commercial property policies providing hail coverage, including policy forms, endorsements, declarations, schedules, and other policy documents. It does not retroactively change already-issued policy terms. Its windstorm-and-hail percentage deductible may not exceed five percent of the applicable covered loss, calculated using the value stated in the policy. ([2019 applicability and prospective effect](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L1-L18), [2019 ceiling and calculation](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L55-L67))
- **DOI-2022-08 (effective 2022-08-09):** The roof-settlement disclosure requirements apply to Colorado property claims when roof settlement information is communicated, regardless of cause of loss, and apply to roof surfacing coverage. The bulletin states that its conduct requirements operate upon issuance, and the claim-settlement explanation section is effective upon issuance. ([2022 applicability and effective conduct](../../bulletins/CO/doi-2022-08-roof-settlement.md#L1-L20), [2022 roof coverage scope](../../bulletins/CO/doi-2022-08-roof-settlement.md#L131-L142), [2022 claim-section effective date](../../bulletins/CO/doi-2022-08-roof-settlement.md#L466-L474))

```mermaid
flowchart TD
    A["Identify policy and claim timing"] --> B{"Hail deductible or roof settlement communication?"}
    B -->|"Hail deductible"| C["Apply policy version and prospective bulletin rule"]
    C --> D["Confirm deductible, trigger, basis, and disclosure"]
    B -->|"Roof settlement"| E["Apply 2022 roof disclosure requirements"]
    E --> F["Disclose valuation, scope, depreciation, and deductible"]
    D --> G["Document and communicate the claim decision"]
    F --> G
```

This decision flow summarizes how the dated bulletins divide the implementation path; it does not replace the policy or the source requirements.

## Hail-deductible requirements

### Policy and sale-stage disclosure

The insurer must state the hail deductible plainly in the policy documents, identify the affected coverage and triggering circumstances, distinguish it from other deductibles, and disclose it before the insured is bound. The 2019 bulletin also requires accurate alignment among applications, declarations, forms, endorsements, and claim communications; the insurer must not impose a deductible absent from or different from the applicable policy documents. ([2019 policy and pre-bind requirements](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L19-L43))

Deductible options are permitted when clearly disclosed and fairly administered, but the insurer must retain the selected option. The policy must state whether the deductible applies per covered loss or another basis, and a percentage deductible must use the value stated in the policy. ([2019 requirements](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L55-L75), [2019 option and change controls](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L84-L103))

The 2013 notice section supplies a useful minimum disclosure checklist for policies written under that edition: identify the hail provision and trigger, application basis, causation and concurrent-cause treatment, affected property, calculation method, minimum or maximum, interaction with other deductibles, and any modifying endorsement or condition. Notice is due before binding, with renewal, and before adding a hail deductible to existing coverage. ([2013 notice timing and content](../../bulletins/CO/doi-2013-01-hail-deductibles.md#L280-L345))

### Claim administration

A hail deductible applies only when the loss results from the covered cause for which the deductible applies; hail in the vicinity alone is not enough. The insurer must evaluate the reported facts, retain support for the determination, and provide an explanation identifying the policy provision and basis when the deductible is applied. It must not use the deductible to reduce or avoid coverage beyond the policy authorization, and it must administer replacement-cost provisions separately unless the policy says otherwise. ([2019 claim determination and explanation](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L76-L91), [2019 coverage and valuation separation](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L42-L54))

Personnel and representatives must receive consistent guidance, and delegation to producers, administrators, adjusters, or other representatives does not relieve the insurer of responsibility. The insurer must maintain procedures and records sufficient to show the selected deductible and the basis for applying it. The 2019 bulletin also calls for carrier implementation in the underwriting manual's Colorado state exception and requires manual guidance to remain consistent with the deductible requirements. ([2019 responsibility and records](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L19-L43), [2019 implementation controls](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L84-L103), [2019 underwriting-manual implementation](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L195-L205))

## Roof-settlement requirements

### Policy, quote, and renewal disclosure

The insurer must state the roof settlement method clearly and distinguish roof surfacing from related damaged property when their settlement methods differ. If an actual-cash-value schedule applies to roof surfacing, the disclosure must identify depreciation; the schedule may be applied only when the roof is at least fifteen years old. The insurer must identify affected roof materials, explain how roof age is determined, make the schedule available on request, and disclose limitations based on age, condition, material, useful life, or cause of loss. ([2022 roof method and age threshold](../../bulletins/CO/doi-2022-08-roof-settlement.md#L131-L155))

The disclosure must explain the effect of depreciation, whether depreciation is recoverable, what labor, materials, removal, disposal, and related work are included, and the applicable deductible. A scheduled settlement may not be characterized as replacement cost. Required roof disclosures must be provided before binding and with a renewal when the settlement method changes; changed policy terms require an updated disclosure. ([2022 settlement elements and policy-stage notice](../../bulletins/CO/doi-2022-08-roof-settlement.md#L156-L187), [2022 pre-bind and change disclosure](../../bulletins/CO/doi-2022-08-roof-settlement.md#L188-L224))

### Claim notice and settlement explanation

When a claim includes roof damage, the insurer must provide a clear, conspicuous notice before issuing a settlement offer that includes roof valuation, and update it after a material change. The notice must identify whether valuation is replacement cost, actual cash value, or another policy-permitted method; explain depreciation and recovery conditions; identify age, condition, material, or cause-of-loss limitations; and explain repair/replacement prerequisites and any incurred-cost requirement. ([2022 claim notice timing and required content](../../bulletins/CO/doi-2022-08-roof-settlement.md#L296-L329))

Before requesting acceptance, the insurer must provide a written explanation of the proposed settlement, identify the valuation method and roof components in scope, provide a reasonably itemized estimate showing material, labor, and deductions, disclose depreciation and withheld amounts, and explain how the applicable deductible affects the settlement. Coverage or scope denials must identify both policy and factual bases. ([2022 proposed-settlement explanation](../../bulletins/CO/doi-2022-08-roof-settlement.md#L466-L525))

The disclosure must remain accessible and may be delivered electronically when reasonably calculated to reach the insured; the insurer must use another reasonable method when electronic delivery is impracticable. The explanation cannot be conditioned on accepting payment, and records must show the substance and delivery of material disclosures. ([2022 accessibility and records](../../bulletins/CO/doi-2022-08-roof-settlement.md#L20-L38), [2022 explanation and record duties](../../bulletins/CO/doi-2022-08-roof-settlement.md#L39-L63))

### Filing and implementation boundary

Each roof-settlement disclosure intended for use with a policy must be filed with the Department, identifying the forms and endorsements with which it will be used. A disclosure may not be used before filing; revisions must be filed before use; and the filed disclosure must match the version delivered to policyholders and remain consistent with governing policy language. A superseded disclosure must not be supplied in place of the current one. ([2022 filing and use controls](../../bulletins/CO/doi-2022-08-roof-settlement.md#L579-L636))

The bulletins preserve the policy as the coverage source. The 2019 hail bulletin expressly requires administration under the existing policy and applicable law, while the 2022 filing rules prohibit a disclosure from altering, limiting, expanding, or replacing policy terms. ([2019 non-retroactivity](../../bulletins/CO/doi-2019-05-hail-deductibles.md#L7-L18), [2022 policy-consistency boundary](../../bulletins/CO/doi-2022-08-roof-settlement.md#L623-L636))

## Form implementation and precedence

### Colorado amendatory endorsement: HO 01 05 (2022-10)

The Colorado HO 01 05 endorsement is the concrete form implementation for the hail rule. It makes the windstorm-and-hail deductible at least one percent and no more than five percent, applies it only to covered windstorm or hail loss, and directs administration to DOI-2019-05. Its operating terms apply the deductible to covered loss, including concurrent windstorm or hail causes, and state that related damage from the same event is one loss rather than multiple deductibles. ([HO 01 05 scope and Colorado-law precedence](../../forms/HO/CO/HO-01-05/2022-10.md#L11-L57), [HO 01 05 deductible operation](../../forms/HO/CO/HO-01-05/2022-10.md#L59-L101))

For claims, HO 01 05 applies the deductible after separating covered from uncovered damage where reasonably possible, before payment limitations and depreciation where the valuation terms require it, and once to damage from the same occurrence. Separate weather events may receive separate deductibles. These form mechanics implement the bulletin’s covered-loss and consistent-administration requirements; they do not make excluded or uninsured damage covered. ([HO 01 05 claim mechanics](../../forms/HO/CO/HO-01-05/2022-10.md#L101-L145))

The same endorsement includes a Colorado actual-cash-value roof schedule that applies to a roof covering that has reached fifteen years and states that actual cash value may reflect depreciation, age, condition, and remaining useful life. ([HO 01 05 roof schedule](../../forms/HO/CO/HO-01-05/2022-10.md#L701-L715))

### HO 23 74 roof endorsement: edition 2025-05

The seeded HO 23 74 2025-05 form is a generic roof-surfacing actual-cash-value endorsement, not a Colorado amendatory form. It says the endorsement does not change an applicable exclusion, condition, limit, or deductible; its first roof-surfacing provision uses an actual-cash-value basis at roof age twelve years or greater; and its deductible section states a twenty-percent payable percentage for composition-shingle roof surfacing within the applicable age category, with the deductible applied to covered damage. ([HO 23 74 identity and boundary](../../forms/HO/MS/HO-23-74/2025-05.md#L1-L18), [HO 23 74 age and settlement terms](../../forms/HO/MS/HO-23-74/2025-05.md#L89-L120), [HO 23 74 deductible section](../../forms/HO/MS/HO-23-74/2025-05.md#L570-L589))

**Colorado implementation warning:** do not treat the generic HO 23 74 twelve-year/20-percent text as the Colorado rule by itself. The Colorado-specific HO 01 05 form and DOI-2022-08 use a fifteen-year roof-age threshold, and Colorado law controls where the endorsement conflicts with applicable law. Any filing or form package using HO 23 74 in Colorado must reconcile its edition, schedule, and disclosure with the Colorado-specific endorsement and the Department filing requirement before use. This is a form-compatibility check, not a claim that the generic form is automatically invalid. ([Colorado fifteen-year provisions](../../bulletins/CO/doi-2022-08-roof-settlement.md#L131-L142), [HO 01 05 Colorado-law and fifteen-year provisions](../../forms/HO/CO/HO-01-05/2022-10.md#L43-L57), [HO 01 05 roof schedule](../../forms/HO/CO/HO-01-05/2022-10.md#L701-L715), [HO 23 74 generic twelve-year provision](../../forms/HO/MS/HO-23-74/2025-05.md#L89-L110))

## Implementation checklist

- Determine which hail-deductible bulletin and policy version govern; do not apply the 2019 rule retroactively to an already-issued policy.
- Make the selected hail deductible, trigger, affected coverage, calculation basis, and interaction with other deductibles visible before binding and in the policy record.
- At claim intake and adjustment, establish that the loss is a covered hail loss, verify the applicable policy deductible, calculate it from the policy-stated value, and document the basis for applying it.
- For roof claims, identify the roof surfacing settlement method and age/condition/material limitations before making an offer; explain depreciation, recoverability, scope, withheld amounts, and the deductible in the estimate.
- File every roof-settlement disclosure before use, associate it with the intended forms and endorsements, and retire superseded versions.
- Keep policy, underwriting, sales, representative, and claim communications aligned; delegation does not transfer compliance responsibility.

## Source files

- [Colorado Bulletin DOI-2013-01 — Hail Deductibles](../../bulletins/CO/doi-2013-01-hail-deductibles.md)
- [Colorado Bulletin DOI-2019-05 — Hail Deductibles](../../bulletins/CO/doi-2019-05-hail-deductibles.md)
- [Colorado Bulletin DOI-2022-08 — Roof Settlement Disclosures](../../bulletins/CO/doi-2022-08-roof-settlement.md)
- [HO 01 05 Colorado Amendatory Endorsement (Edition 2022-10)](../../forms/HO/CO/HO-01-05/2022-10.md)
- [HO 23 74 Actual Cash Value Loss Settlement — Roof Surfacing (Edition 2025-05)](../../forms/HO/MS/HO-23-74/2025-05.md)
