---
type: coverage condition
title: Ordinance or Law
description: How ordinance-or-law coverage interacts with the base property policy, endorsements, limits, enforcement requirements, and claim settlement. Use this page to separate covered direct physical damage from mandatory code-related costs and to account for state and form variation.
tags: [ordinance or law, property coverage, building code, claims handling, settlement]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-662caafdca8e6cd719c848e2
    resource: repo://bulletins/CO/doi-2022-08-roof-settlement.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-8128a40005a9dcb88892ab86
    resource: repo://forms/HO/MS/HO-04-16/2023-11.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---
# Ordinance or Law

Ordinance-or-law coverage addresses additional costs imposed by an applicable governmental requirement when a covered loss triggers enforcement. It is not a general improvement grant: the claimed work must be connected to covered direct physical loss and required by an enforceable law, code, order, permit condition, or similar authority action.

## Base policy and endorsement structure

The base homeowners form excludes loss arising from enforcement of an ordinance or law regulating construction, repair, replacement, maintenance, use, or occupancy, including increased costs of repair, replacement, demolition, removal, or reconstruction. The form points to an attached ordinance-or-law endorsement as the exception. See [HO-3 base form](../../../forms/HO/MS/HO-3/2024-03.md).

An attached endorsement changes that result only within its own terms. The 2023-11 HO 04 16 endorsement defines ordinance or law broadly enough to include statutes, regulations, codes, rules, orders, and other legal requirements imposed by an authority having jurisdiction. “Enforcement” can be an order, notice, permit requirement, inspection requirement, or similar governmental action. The requirement must be in force and enforced, and the loss must be direct physical loss caused by a covered peril during the policy period. See [HO 04 16 (2023-11)](../../../forms/HO/MS/HO-04-16/2023-11.md).

The endorsement can cover, subject to its limits and conditions:

- required repair, reconstruction, or replacement methods and materials that differ from those used before the loss;
- reasonable demolition and related debris removal when required;
- the value or removal of an undamaged portion when an authority requires its demolition; and
- required work on an undamaged portion when it is a condition of repairing the damaged portion.

It does not cover work that is merely preferred, voluntary, unrelated to the covered loss, or required only because the property was already deficient before the loss. Costs that would have been incurred without enforcement are not “increased cost.”

## Limits and settlement effects

Coverage is limited by the applicable form or endorsement, not by the existence of a code issue alone. The form should be checked for the percentage or stated limit, whether the limit is separate from the direct-physical-loss limit, and whether multiple ordinance-or-law components share one aggregate. For example, the sampled HO 04 16 endorsement states that appraisal determines the amount of loss, not whether coverage applies, and that payment or investigation does not waive exclusions, limitations, or defenses.

A dwelling-fire form illustrates that variation: its sampled DP-3 form makes ordinance-or-law coverage available at 20% of the applicable amount of insurance and limits it to the increased cost required for covered repairs or replacement. It separately addresses required demolition, compliant rebuilding, required upgrades to undamaged portions, debris removal, and replacement of undamaged property, while excluding voluntary improvements and requirements unrelated to covered damage. See [DP-3 form](../../../forms/DP/MS/DP-3/2026-01.md).

Settlement should therefore show direct repair cost and ordinance-or-law amounts as distinguishable components. Do not duplicate ordinary repair cost as an upgrade, and do not treat an estimate, inspection, or partial payment as an admission of coverage. Any deductible, sublimit, aggregate, actual-cash-value or replacement-cost condition, and payment timing must be taken from the policy and attached forms applicable to the loss.

## Claim evaluation sequence

The claims manual requires the adjuster to confirm covered direct physical loss first, identify the damaged building component, and separate damaged from undamaged property. The adjuster must then obtain the authority’s requirement, confirm that it applies to the insured location and planned repair, distinguish mandatory repair or replacement from elective improvement, and verify that the requirement was enforceable when applied. Notices, orders, permit conditions, code citations, and authority communications are stronger support than an unsupported contractor assertion. See [Claims Handling Manual, Chapter 16](../../../manuals/claims/manual.md).

```mermaid
flowchart TD
  loss["Covered direct physical loss?"] -->|No| stop["Do not allow ordinance or law amount"]
  loss -->|Yes| damage["Separate damaged and undamaged property"]
  damage --> authority["Verify enforceable requirement for this location and repair"]
  authority -->|Not established| review["Request authority support or refer coverage issue"]
  authority -->|Established| scope["Separate required work from elective improvement"]
  scope --> limit["Apply form limit and policy conditions"]
  limit --> settle["Show direct damage and compliance amount separately"]
```

This flow summarizes the manual’s required coverage and documentation sequence.

The insured’s notice, cooperation, records, estimates, invoices, photographs, permits, notices, and orders support the evaluation. Emergency measures to prevent further damage remain a distinct claim-handling issue; they do not automatically become ordinance-or-law costs. Material changes in authority information or repair scope should trigger a documented reevaluation.

## State and form variation

State guidance can impose disclosure obligations without expanding the policy’s coverage. Colorado DOI Bulletin 2022-08 requires the insurer to identify applicable ordinance-or-law limitations and explain that code-related work may be subject to policy conditions and limits. It also requires clear written estimates and explanations of material scope differences in the bulletin’s roof-claim context. See [Colorado bulletin](../../../bulletins/CO/doi-2022-08-roof-settlement.md).

Accordingly, determine the applicable state overlay, policy edition, endorsement, and loss facts before communicating a settlement. Explain what code-related work is included, what limitation or sublimit applies, and how the proposed payment treats the required work. Do not imply that a governmental requirement guarantees payment: coverage still depends on the covered-loss trigger, the applicable form, enforceability, scope, and documented amount.
