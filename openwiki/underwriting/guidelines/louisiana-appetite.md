---
type: underwriting-guidance
title: Louisiana Homeowners Appetite
description: Internal Louisiana underwriting guidance for evaluating homeowners property condition, roof and wind exposure, water backup, prior losses, occupancy, referral handling, and binding authority. It separates internal appetite controls from Louisiana contract language and bulletin requirements.
tags: [underwriting, homeowners, Louisiana, property-condition, wind-hail, water-backup, referrals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-53b0fcac982bbc589328cd99
    resource: repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md
  - id: openwiki-source-1fa05a0fd929d1f05f011dff
    resource: repo://forms/HO/LA/HO-01-17/2020-09.md
  - id: openwiki-source-1a23ac5f105f70e05c6ce688
    resource: repo://guidelines/appetite/la-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Louisiana Homeowners Appetite

This page is internal underwriting guidance for Louisiana homeowners risks. Use it to decide whether a submission fits routine appetite, needs correction or more information, must be referred, or should be declined. It is not a policy, endorsement, binder, coverage grant, or substitute for the issued declarations and policy terms. The source guide expressly says that the insuring agreement and declarations establish the insurance offered and that internal guidance must not alter filed form provisions or declarations ([Louisiana appetite guide](../../../../guidelines/appetite/la-homeowners.md#L8-L66)). The broader underwriting manual likewise requires pre-bind review, referral before binding, reliable information, and documented authority ([Personal Lines Underwriting Manual](../../../../manuals/underwriting/manual.md#L10-L57)).

> **Layering rule.** Internal guidance `constrains` when or how a risk may be accepted, referred, or handled. It does not change contract meaning. The Louisiana amendatory endorsement controls when it conflicts with the base policy, and the Louisiana hurricane-deductible bulletin requires disclosures and administration consistent with the policy contract. See [Louisiana state overlay](../../state-overlays/louisiana.md), [wind and hail deductibles](../../coverage/perils/wind-hail-deductibles.md), [property and water risk](../manual/property-and-water-risk.md), and [state exceptions](../manual/state-exceptions.md) for related internal pages.

## Decision path

```mermaid
flowchart TD
    Start["Start pre-bind review"] --> Facts["Verify current property occupancy and loss facts"]
    Facts --> Eligible{"Meets stated eligibility and authority limits"}
    Eligible -->|No| Resolve["Resolve information or refer or decline"]
    Eligible -->|Yes| Roof["Check roof and weather exposure"]
    Roof --> Water["Check water backup and drainage exposure"]
    Water --> Losses["Check prior losses and repair status"]
    Losses --> Occupancy["Check occupancy and use"]
    Occupancy --> Bind["Document basis and bind only within authority"]
    Resolve --> Approved{"Documented approval and conditions satisfied"}
    Approved -->|No| Stop["Do not bind"]
    Approved -->|Yes| Bind
```

*This flow summarizes the guide's pre-bind sequence: verify facts, apply eligibility and authority controls, resolve referral issues, and document before binding.*

## Routine appetite and hard boundaries

- **Coverage A:** The appetite guide allows binding only from **$125,000 through $750,000**, inclusive. Separately, the individual line underwriter's authority is **$500,000**; a request above that authority is referred, and the requested limit must not be reduced solely to avoid referral. The state manual says not to write Coverage A above **$750,000** ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L100-L119); [Rule 540](../../../../manuals/underwriting/manual.md#L7190-L7205)).
- **Current condition:** Do not bind an uninhabitable or materially unrestored dwelling, open construction area, exposed framing, unsecured access point, active plumbing leak, unrepaired water damage, visible mold condition, unsafe heating condition, or unresolved material hazard. A future promise to correct the condition is not a present eligibility basis ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L121-L160); [appetite guide](../../../../guidelines/appetite/la-homeowners.md#L215-L254); [appetite guide](../../../../guidelines/appetite/la-homeowners.md#L1470-L1525)).
- **Occupancy and use:** Owner-occupied primary residences are the ordinary fit. Seasonal or secondary residences may be considered only with regular care and comparable maintenance. Vacant or prolonged-neglect dwellings should be declined; unrelated residents, frequent turnover, unclear control, transient lodging, vacation rental activity, or material business use require referral or decline under the guide ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L121-L160); [appetite guide](../../../../guidelines/appetite/la-homeowners.md#L229-L266)).
- **Information quality:** Evaluate the risk as presented. Obtain clarification for incomplete or conflicting property, occupancy, or loss facts; do not use favorable characteristics to override a mandatory referral. Record the basis for acceptance, referral, or declination ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L24-L66); [Personal Lines Underwriting Manual](../../../../manuals/underwriting/manual.md#L61-L99)).

## Roof age and condition

The roof rules are strict because the guide treats roof condition as material to wind and water exposure:

1. A roof must be serviceable with no unresolved damage. **Roof age at or above 20 years is outside appetite and is declined.** Establish age from reliable evidence; missing or conflicting age information is referred ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L393-L425); [Rule 540](../../../../manuals/underwriting/manual.md#L7190-L7225)).
<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md#L7226-L7275] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
2. Evaluate the complete roof system: covering, flashing, penetrations, drainage, and visible supporting components. Refer missing, lifted, curled, cracked, brittle, loose, displaced, improperly secured, exposed, or visibly deteriorated material; temporary or widespread patching; repeated emergency coverings; incompatible installation; obstructed or inadequate drainage; and defective gutters or downspouts ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L426-L488); [Rule 540](../../manuals/underwriting/manual.md#L7226-L7275)).
3. Do not bind active roof leakage, roof-related water entry, or visible interior staining attributed to roof failure. Historic staining can be considered only when the cause is corrected and there is no ongoing failure. Refer sagging, uneven planes, structural movement, deck deterioration, damaged penetrations, uncertain repair extent, or a roof that cannot be assessed ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L449-L503)).
4. Do not treat a partial repair or closed roof claim as proof that the whole roof is sound. Require completed repairs and supporting evidence before binding; do not bind on an open-ended promise. Use the most adverse confirmed condition when sources conflict, record the age and condition basis, and refer any exception request involving age, condition, material, or prior damage ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L471-L506)).

## Wind and hail exposure

<!-- openwiki: broken internal link [../../guidelines/appetite/la-homeowners.md#L617-L645] file "../../guidelines/appetite/la-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Obtain a wind mitigation inspection when **Coverage A exceeds $500,000**. An unavailable inspection is not satisfactory evidence of mitigation, and material roof alterations or repairs are referred before binding ([appetite guide](../../guidelines/appetite/la-homeowners.md#L617-L645)).
<!-- openwiki: broken internal link [../../guidelines/appetite/la-homeowners.md#L646-L706] file "../../guidelines/appetite/la-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Confirm current roof condition, consider hail susceptibility, verify that prior wind or hail damage was repaired, and do not bind active wind or hail damage requiring review. Conflicting roof, repair, or weather-loss information is referred ([appetite guide](../../guidelines/appetite/la-homeowners.md#L646-L706)).
<!-- openwiki: broken internal link [../../guidelines/appetite/la-homeowners.md#L653-L727] file "../../guidelines/appetite/la-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Apply only the wind or hail deductible and terms shown in the policy. The internal guide says not to offer terms below the hurricane deductible floor or above the maximum named-storm deductible, to provide required notice before an increase, and to refer exceptions before offering terms ([appetite guide](../../guidelines/appetite/la-homeowners.md#L653-L727)).
- The contract layer is separate: HO 01 17 sets a **2% minimum** and **5% maximum** windstorm and hail deductible and applies it to covered direct physical loss caused or contributed to by windstorm or hail, including qualifying wind-driven rain ([HO 01 17](../../../../forms/HO/LA/HO-01-17/2020-09.md#L59-L105)). The endorsement also defines a Named Storm Period as beginning when the named-storm designation takes effect and continuing **72 hours** after it ends ([HO 01 17](../../../../forms/HO/LA/HO-01-17/2020-09.md#L261-L309)). Internal guidance constrains the offer and referral decision; it does not rewrite those contractual rules.
- Louisiana Bulletin LDI-2020-07 requires clear disclosure before binding and at renewal when applicable, consistent terminology, and a deductible not exceeding **5% of applicable covered loss** under the bulletin's stated calculation rule. It also says policy terms and endorsements govern and that internal guidance cannot be used to apply a conflicting deductible ([LDI-2020-07](../../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L8-L35); [LDI-2020-07](../../../../bulletins/LA/ldi-2020-07-hurricane-deductible.md#L79-L112)). Treat the bulletin as a regulatory notice and administration source, not as internal appetite authority. The older LDI-2012-05 bulletin is superseded for policies effective on or after 2020-07-15 ([LDI-2012-05](../../../../bulletins/LA/ldi-2012-05-hurricane-deductible.md#L8-L15)).

## Water backup and drainage

Water backup coverage may be considered only when the residence's plumbing, drainage, or sewage systems appear maintainable and serviceable. Ask about prior drain backups, sewer overflows, sump events, system type, recurring slow drainage, odors, overflow, blockage, sump equipment, and backwater-device condition. Repeated backup losses, an unresolved drainage condition, or a source that cannot be established requires additional review or referral ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L731-L776); [appetite guide](../../../../guidelines/appetite/la-homeowners.md#L806-L835)).

Keep the source distinction explicit:

- Sewer, drain, sump, septic, roof, plumbing-leak, surface-water, flood, and exterior-opening causes are not interchangeable. Identify the source and do not treat every fixture overflow or lower-level water event as covered water backup.
- Review repair records, invoices, inspection findings, affected areas, and mitigation evidence. Separate emergency mitigation from permanent repair, preserve cause evidence where practical, and refer mixed sources, disputed causation, or significant contamination concerns ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L779-L827); [appetite guide](../../../../guidelines/appetite/la-homeowners.md#L838-L892)).
- The guide states a **60-day** internal loss-reporting requirement for a claimed water backup loss. This is handling guidance, not a new coverage term; apply the policy's actual notice and duties-after-loss provisions when determining contractual rights ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L775-L786)).
- Do not promise water-backup coverage, a deductible result, or payment while the source, cause, and applicable policy terms remain unresolved. The endorsement and declarations control the coverage, exclusions, limits, and deductible; internal guidance `constrains` underwriting and investigation steps without changing that meaning.

## Prior losses and referral triggers

Obtain available prior-loss information before binding. The principal quantitative referral trigger is **2 paid property claims within the prior 5 years**. Do not bind a referred account until underwriting provides a documented decision ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L929-L981)).

Regardless of payment status, review the cause, location, damaged property, repair status, and disposition of every reported property loss. Refer or escalate:

- repeated water damage, seepage, leakage, backup, overflow, or plumbing failure;
- roof damage, roof leakage, repeated exterior water entry, unrepaired weather damage, or a repair status that is incomplete, temporary, cosmetic, or unsupported;
- foundation movement, settling, collapse, earth movement, structural impairment, mold, rot, deterioration, or repeated moisture damage;
- unexplained material losses, conflicting loss information, open claims involving the insured location, or claims suggesting undisclosed renovation, structural change, occupancy change, business activity, rental use, or vacancy; and
- loss history indicating prior cancellation, nonrenewal, withdrawal, or a prior carrier concern associated with loss activity ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L982-L1069); [appetite guide](../../../../guidelines/appetite/la-homeowners.md#L1070-L1155)).

A closed claim is not proof of completed repair. Record neutral, supported facts: loss date, cause, location, damaged property, payment or closure status, repair evidence, and the applicant's explanation. Do not omit, alter, minimize, or reinterpret unfavorable information to avoid referral. Follow every approval condition exactly and retain the referral decision ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L1015-L1069); [appetite guide](../../../../guidelines/appetite/la-homeowners.md#L1105-L1155)).

## Referral, authority, and file handling

Use this control sequence for any non-routine risk:

1. **Stop the bind** when a mandatory referral, unresolved condition, missing material fact, or exception is present. Manual direction must be applied before binding; a risk requiring referral cannot be bound ([Personal Lines Underwriting Manual](../../../../manuals/underwriting/manual.md#L26-L57)).
2. **Submit complete facts.** State the referral reason and include material risk characteristics, unfavorable facts, loss details, repair status, inspection information, requested terms, and the authority sought. Do not change the risk description to avoid referral ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L1417-L1461); [Personal Lines Underwriting Manual](../../../../manuals/underwriting/manual.md#L139-L157)).
3. **Use the correct authority.** The line underwriter's Coverage A authority is **$500,000**. Refer Coverage A above that amount; do not write above the **$750,000** Louisiana ceiling. Refer any endorsement, exception, special handling, occupancy, ownership, or use issue outside delegated authority. Rule 540 governs Louisiana state exceptions ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L1375-L1422); [Rule 540](../../../../manuals/underwriting/manual.md#L7187-L7225)).
4. **Require affirmative, documented approval.** Silence, delay, another risk's decision, or anticipated future correction is not approval. Proceed only when the approval addresses the requested terms and conditions; do not depart from them. Record the authority basis and referral outcome ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L1443-L1525)).
5. **Re-review changes.** A materially changed submission, requested effective term, occupancy, property condition, or post-bind exposure requires renewed review. A binder must not exceed the authority actually granted ([appetite guide](../../../../guidelines/appetite/la-homeowners.md#L1476-L1525)).

For claim or loss handling, record the reported cause, location, and date at intake; verify the named insured, mortgagee, and insured location; preserve inspection evidence; document mitigation, source, scope, coverage decision, and payment status. The form's claims-handling provisions require acknowledgment within **14 days** after receipt, acceptance or rejection within **30 business days** after all requested items are received, and payment of an accepted claim within **30 business days** ([HO 01 17](../../../../forms/HO/LA/HO-01-17/2020-09.md#L427-L476)). Those are contractual handling terms, not appetite thresholds. The internal guide's water-backup 60-day reporting instruction and the form's claim duties must not be conflated.

## Binding checklist

Before binding, the file should show:

- Coverage A is within **$125,000–$750,000**, and the requested limit is within the individual **$500,000** line authority or has documented higher authority;
- current occupancy, use, ownership, property condition, and access are verified;
- roof age is supported, is below **20 years**, and the complete roof system is serviceable with no unresolved damage;
- if Coverage A exceeds **$500,000**, the required wind mitigation inspection is available and consistent with the risk;
- wind, hail, storm-deductible, water-backup, and declaration selections match the requested terms and are not represented beyond the issued contract;
- prior losses have been reviewed, including the **2 paid property claims in 5 years** trigger and repair evidence;
- every referral, exception, condition, and approval is documented before binding; and
- no material fact has changed since the authority decision.

If any item is unresolved, do not bind on assumption or on a promise of future correction. Refer, obtain the required approval, or decline under the applicable internal rule.
