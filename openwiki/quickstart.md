---
type: policy-assembly
title: Coverage Wiki Quickstart
description: Route coverage, claims, underwriting, state-overlay, and policy-assembly questions to grounded pages and source families. Distinguishes contract and regulatory authority from internal guidance and interpretation.
tags: [coverage, claims, underwriting, state-overlays, policy-assembly]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---

# Coverage Wiki Quickstart

Use this page as a routing map, not as a substitute for the governing source. The corpus is synthetic insurance material; its forms and bulletins are not real carrier or legal authority.

## Start by identifying the question

| If you need to know… | Go to… |
| --- | --- |
| What the policy covers, excludes, writes back, or how it settles a loss | the relevant [coverage part](coverage/parts/property-a-d.md) or [liability part](coverage/parts/liability-e-f.md) page |
| How a peril or loss type operates | [Water damage](coverage/perils/water-damage.md), [water backup](coverage/perils/water-backup.md), [fungi and bacteria](coverage/perils/fungi-and-bacteria.md), [earthquake](coverage/perils/earthquake.md), [wind and hail deductibles](coverage/perils/wind-hail-deductibles.md), or [roof settlement](coverage/settlement/roof-settlement.md) |
| Which base form and edition governs | [Editions and state attachments](policy-assembly/editions-and-state-attachments.md), then the applicable base-form page in [Coverage and forms](#coverage-and-forms) |
| How a state requirement changes operations or attaches to the policy | the applicable state page in [State overlays](#state-overlays) |
| How to investigate or decide a claim | the claims pages below, especially [intake, investigation, and mitigation](claims/manual/intake-investigation-and-mitigation.md) and [conditions authority and state operations](claims/manual/conditions-authority-and-state-operations.md) |
| Whether a risk can be written, needs referral, or needs an inspection | the underwriting pages below, then [authority referrals and clearance](underwriting/manual/authority-referrals-and-clearance.md) or the relevant appetite/guideline page |

## Source authority: keep the layers separate

The source tree is organized as `forms/` (base forms, endorsements, and state amendatory forms), `bulletins/` (state regulatory issuances), `guidelines/` (living carrier guidance), `manuals/` (claims, underwriting, and rating guidance), `memoranda/` (edition-change interpretation), and `training/` (operational interpretation). Use the generated topic pages below to route into those source families; exact citations must identify the source document and edition or rule where applicable.

**Forms and endorsements are contract authority.** Use the exact form edition, provision, and attached endorsements. A later edition *supersedes* an earlier edition for policies written after its effective date; it does not erase the earlier edition for policies that it governed. State amendatory forms may modify the base form, and endorsements may write back, preserve, or modify particular provisions. State which document acts and which provision it acts on.

**Bulletins are regulatory authority.** A state bulletin may impose a requirement, and a state amendatory form may *implement* that requirement. Read the bulletin and implementing form together where the page describes the resulting overlay. Start with [Editions and state attachments](policy-assembly/editions-and-state-attachments.md) for assembly and then the state page.

**Guidelines and manuals are internal guidance.** They *constrain* how the carrier may underwrite, investigate, refer, or administer a policy; they do not change the contract. Do not present appetite, authority, claims, rating, or training guidance as policy language. For a decision, cite the controlling form or bulletin separately from the internal rule that governs the carrier's action.

**Memoranda and training are interpretation.** Use a filing memorandum to understand an edition change and training to understand an operational expectation, but take limits, deductibles, periods, and coverage from the form, bulletin, guideline, or manual that states them. If an interpretation conflicts with a form, the form controls.

## Route by domain

### Coverage and forms

- [Property Coverage Parts A-D](coverage/parts/property-a-d.md) — dwelling, other structures, personal property, and loss of use.
- [Liability Coverage Parts E-F](coverage/parts/liability-e-f.md) — personal liability and medical payments.
- [HO-3 Forms and Editions](coverage/forms/ho-3.md), [HO-4 Forms and Editions](coverage/forms/ho-4.md), [HO-5 Forms and Editions](coverage/forms/ho-5.md), [HO-6 Forms and Editions](coverage/forms/ho-6.md), and [DP-3 Forms and Editions](coverage/forms/dp-3.md) — governing base-form editions and changes.
- [Additional structures and insured interests](coverage/property/additional-structures-and-insured-interests.md), [personal property limits and scheduling](coverage/property/personal-property-limits-and-scheduling.md), [loss assessment](coverage/property/loss-assessment.md), and [ordinance or law](coverage/conditions/ordinance-law.md) — focused property questions.
- [Incidental business and personal injury liability](coverage/liability/incidental-business-and-personal-injury.md) — specialized liability provisions.

### Claims

Use the claims pages below to distinguish manual rules from claims guidelines. The focused guides cover [liability](claims/guidelines/liability-claim-handling.md), [mold](claims/guidelines/mold-claim-handling.md), [roof](claims/guidelines/roof-claim-handling.md), and [water loss](claims/guidelines/water-loss-handling.md). For contract conditions and adverse decisions, use [Claims Conditions Authority and State Operations](claims/manual/conditions-authority-and-state-operations.md); for evidence, causation, mitigation, and vendors, use [Claims Intake Investigation and Mitigation](claims/manual/intake-investigation-and-mitigation.md).

### Underwriting and rating

Use the underwriting pages below for [eligibility and product lines](underwriting/manual/eligibility-and-product-lines.md), [property and water risk](underwriting/manual/property-and-water-risk.md), [liability losses and occupancy](underwriting/manual/liability-losses-and-occupancy.md), [endorsements and deductibles](underwriting/manual/endorsements-and-deductibles.md), [inspection and records](underwriting/manual/inspection-and-records.md), and [renewal and adverse action](underwriting/manual/renewal-and-adverse-action.md). For approval boundaries, use [binding authority](underwriting/guidelines/binding-authority.md) and [referral authority](underwriting/guidelines/referral-authority.md). [Rating inputs and adjustments](underwriting/rating/inputs-and-adjustments.md) is the route for material rating facts, not a replacement for coverage authority.

### State overlays

Start with the state pages below, then select [California](state-overlays/california.md), [Colorado](state-overlays/colorado.md), [Florida](state-overlays/florida.md), [Illinois](state-overlays/illinois.md), [Louisiana](state-overlays/louisiana.md), [New York](state-overlays/new-york.md), [North Carolina](state-overlays/north-carolina.md), or [Texas](state-overlays/texas.md). Confirm the state, policy line, form edition, effective date, bulletin, and amendatory form before applying a state-specific result.

## A defensible lookup sequence

1. Identify the line, state, policy date, and governing base-form edition.
2. Read the controlling form provision and any attached endorsement or state amendatory form.
3. Check the relevant bulletin for the regulatory requirement and effective period.
4. Consult the claims or underwriting manual/guideline for the carrier's operational constraint; label it as guidance, not contract language.
5. Record exact citations and state whether the later or acting document *supersedes*, *writes back*, *preserves*, *modifies*, *implements*, or *constrains* the other document.

If the sources conflict or leave an ambiguity, preserve the competing provisions and escalate rather than inventing a resolution.
