---
type: coverage reference
title: Personal Property Limits and Scheduling
description: Coverage C protects covered personal property subject to a policy-wide contents limit, category-specific special limits, exclusions, and location rules. Scheduled personal property is separately identified by description and limit, while form editions and policy types can materially change the percentages, amounts, and covered-property provisions.
tags: [Coverage C, personal property, special limits, scheduled property, homeowners, dwelling]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-9317c9df787e726c2de69887
    resource: repo://forms/HO/MS/HO-04-61/2012-02.md
  - id: openwiki-source-9679ec1f8a738a9848624d0a
    resource: repo://forms/HO/MS/HO-04-65/2018-09.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---
# Personal Property Limits and Scheduling

## How to read the coverage

Coverage C is the personal-property section of a homeowners or dwelling policy. It is not an automatic promise to pay every contents loss: the property must qualify as covered personal property, the cause of loss must be covered, and the applicable limit, special limit, deductible, valuation, and exclusions still govern.

A useful hierarchy is:

1. **Coverage C limit** — the aggregate limit available for covered personal property under the policy.
2. **Special limit** — a lower (or, if endorsed, increased) cap for a defined class or circumstance, such as theft of jewelry or firearms.
3. **Scheduled limit** — the limit shown for an individually described item under a scheduled-property endorsement.
4. **Policy conditions and exclusions** — requirements that continue to apply even when a special or scheduled limit is available.

```mermaid
flowchart TD
    A["Claimed personal property"] --> B{"Covered under Coverage C?"}
    B -->|No| X["No Coverage C payment"]
    B -->|Yes| C{"Individually scheduled?"}
    C -->|Yes| D["Apply schedule description and scheduled limit"]
    C -->|No| E["Apply Coverage C limit and any category special limit"]
    D --> F["Apply exclusions, conditions, valuation, and deductible"]
    E --> F
    F --> G["Determine covered payment"]
```

*This flow shows the order in which coverage qualification and the applicable limit interact; it is not a substitute for the policy form.*

## Coverage C and the base contents limit

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-3/2024-03.md#L241-L275] file "../../forms/HO/MS/HO-3/2024-03.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The HO-3 edition reviewed provides Coverage C for personal property owned or used by an insured. It covers property at the residence premises and can cover property elsewhere subject to the policy’s away-from-premises provisions. In that edition, the Coverage C limit is **50% of the Coverage A limit** and applies to the total amount of covered personal property; moving property to multiple locations does not increase the aggregate limit. See [HO-3 2024-03, Coverage C](../../forms/HO/MS/HO-3/2024-03.md#L241-L275).

<!-- openwiki: broken internal link [../../forms/DP/MS/DP-3/2026-01.md#L410-L434] file "../../forms/DP/MS/DP-3/2026-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The DP-3 edition reviewed demonstrates why the declarations and edition matter: its Coverage C limit is **zero percent of Coverage A** unless another limit or provision supplies coverage. It still describes covered personal property at the residence premises and certain away-from-premises situations. See [DP-3 2026-01, Coverage C](../../forms/DP/MS/DP-3/2026-01.md#L410-L434).

Accordingly, do not infer a universal percentage from the product name. Confirm the policy type, edition, declarations, and endorsements. The related [property coverages A–D](../parts/property-a-d.md) page provides the broader coverage-part context.

## Typical special-limit structure

Special limits cap payment for a specified category or circumstance; they do not independently create coverage. The reviewed HO-3 form includes, among others:

- money and precious metals: **$300**;
- theft of jewelry, watches, and precious stones: **$2,000**;
- theft of firearms: **$3,000**;
- watercraft, including trailers: **$1,500**;
- theft of silverware, goldware, and pewterware: **$3,000**;
- business property on the residence premises: **$3,000**; and
- electronic apparatus in or upon a motor vehicle: **$1,500**.

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-3/2024-03.md#L327-L369] file "../../forms/HO/MS/HO-3/2024-03.md" does not exist. Fix the href or restore the target, then delete this comment. -->
These figures are examples from one edition, not defaults for every policy. See [HO-3 2024-03, special limits](../../forms/HO/MS/HO-3/2024-03.md#L327-L369).

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-04-65/2018-09.md#L40-L69] file "../../forms/HO/MS/HO-04-65/2018-09.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/MS/HO-04-65/2018-09.md#L159-L171] file "../../forms/HO/MS/HO-04-65/2018-09.md" does not exist. Fix the href or restore the target, then delete this comment. -->
A special limit is generally applied to the covered loss in the stated category, not separately because several people own the property or because the property is spread across locations. The HO 04 65 increased-special-limits endorsement says that an increased limit replaces the otherwise applicable category limit, does not combine with limits for other categories, and changes only the special limits it expressly increases. Coverage, exclusions, location restrictions, and deductibles remain otherwise applicable. See [HO 04 65, increased special limits](../../forms/HO/MS/HO-04-65/2018-09.md#L40-L69) and [HO 04 65, limit operation](../../forms/HO/MS/HO-04-65/2018-09.md#L159-L171).

## Scheduled personal property

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-04-61/2012-02.md#L10-L35] file "../../forms/HO/MS/HO-04-61/2012-02.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Scheduling is item-specific, not a blanket increase for all similar property. Under HO 04 61, the attached Schedule identifies the property by description and may show its limit of liability. Property must actually appear in the attached Schedule; similar property that is not described is not scheduled merely because it resembles a scheduled item. If the Schedule and endorsement differ on the item description or limit, the Schedule controls. The policy’s terms continue to apply to unscheduled property, and exclusions are not removed merely by attaching the endorsement. See [HO 04 61, schedule and attachment rules](../../forms/HO/MS/HO-04-61/2012-02.md#L10-L35).

<!-- openwiki: broken internal link [../../forms/HO/MS/HO-04-61/2012-02.md#L37-L52] file "../../forms/HO/MS/HO-04-61/2012-02.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Operationally, a claim involving scheduled property requires reliable identification of the item and compliance with the applicable policy conditions. The schedule does not change ownership or waive policy conditions, and the insurer may require information reasonably necessary to identify the property. See [HO 04 61, identification and exclusions](../../forms/HO/MS/HO-04-61/2012-02.md#L37-L52).

Do not assume that a scheduled limit is added on top of the Coverage C limit or that it schedules an entire class. Read the current endorsement and attached schedule: the precise wording, deductible, valuation method, and effective edition control.

## Edition and underwriting considerations

Forms can contain different limits and even different basic-limit mechanics. Older editions may be superseded while remaining applicable to policies written under them; the reviewed HO 04 61 edition expressly identifies a later superseding edition and preserves its application to policies written under the older edition. Check the policy effective date and form edition before comparing amounts.

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L1019-L1048] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The underwriting manual treats contents limits and valuable-property information as exposure questions, not as numbers to adjust casually. It directs referral when the contents-limit percentage does not align with the dwelling exposure, when the jewelry-theft sublimit does not align with disclosed jewelry exposure, or when scheduled personal property suggests material exposure concerns. Document the information reviewed and the underwriting decision. See [underwriting manual rules 120.AX–120.BA](../../manuals/underwriting/manual.md#L1019-L1048).

For related operational discussion of endorsements and deductibles, see [Endorsements and deductibles](../../underwriting/manual/endorsements-and-deductibles.md).

## Practical checklist

When reviewing a personal-property limit or claim, confirm:

- policy type, effective date, form edition, declarations, and attached endorsements;
- whether the property is covered personal property and where it was located;
- the aggregate Coverage C limit and any applicable away-from-premises rule;
- the cause-specific or category-specific special limit;
- whether an increased-special-limits endorsement changes that exact category;
- whether the item is individually described on an attached schedule and what limit the schedule shows; and
- applicable exclusions, conditions, valuation provisions, and deductible.

When underwriting, compare the stated limits with the disclosed contents, jewelry, collections, firearms, and scheduled-property exposure. Refer material mismatches or unclear protection and valuation information rather than assuming that a standard percentage or special limit is adequate.
