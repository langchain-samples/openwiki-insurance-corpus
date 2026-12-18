---
type: claims-guidance
title: Roof Claim Handling
description: A fact-first workflow for investigating roof losses, separating causation and mitigation from contract coverage, scoping components and prior damage, applying policy-specific valuation and deductibles, evaluating ordinance or law costs, and escalating unresolved issues.
tags: [claims, roof, property, causation, mitigation, valuation, escalation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-662caafdca8e6cd719c848e2
    resource: repo://bulletins/CO/doi-2022-08-roof-settlement.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Roof Claim Handling

Use this page as a handling workflow, not as a coverage grant. The policy form, declarations, endorsements, applicable law, and the facts of the loss control. Internal guidance cannot expand, restrict, or replace the contract. The [property perils and loss types](../manual/property-perils-and-loss-types.md), [ordinance or law reference](../../coverage/conditions/ordinance-law.md), [wind and hail deductible reference](../../coverage/perils/wind-hail-deductibles.md), and [roof settlement reference](../../coverage/settlement/roof-settlement.md) provide related coverage context.

> **Core separation:** establish what happened and what was damaged before deciding whether the loss is covered; determine the settlement method only after identifying the covered property and the applicable form or endorsement. Never use a roof-age schedule to decide whether wind, hail, water entry, or another cause produced covered damage.

## Workflow at a glance

```mermaid
flowchart TD
    A["Notice: date, location, reported cause"] --> B["Confirm policy, building, and property"]
    B --> C["Protect property and preserve evidence"]
    C --> D["Inspect roof system and related interiors"]
    D --> E{"Covered cause and direct physical loss supported?"}
    E -->|"No or unresolved"| F["Explain facts needed and escalate if material"]
    E -->|"Yes, in whole or part"| G["Separate current damage, prior condition, and excluded work"]
    G --> H["Scope repair, replacement, mitigation, and code work"]
    H --> I["Apply form or endorsement valuation by component"]
    I --> J["Apply applicable deductible and limits"]
    J --> K["Communicate coverage, estimate, and net payment"]
    K --> L{"New material evidence or disputed issue?"}
    L -->|"Yes"| D
    L -->|"No"| M["Pay, document, and close"]
```

*This flow separates factual investigation, coverage analysis, scope, valuation, and review of new information.*

## 1. Open the claim and frame the facts

Record the report source, date of loss, discovery date, insured location, affected building, reported cause, and the claimant's description of what changed. Confirm that the reported building and roof area are insured before discussing payment. The claims manual requires confirmation of the affected roof property, policy and endorsement review, and documentation of the source of reported facts ([Claims Manual, Chapter 4](../../../manuals/claims/manual.md#L1133-L1153)).

At first contact, keep the report neutral. Record “insured reports wind damage and interior staining,” not “covered wind loss.” A roof can show several conditions at once, and the same symptom can result from storm damage, deterioration, defective installation, maintenance, or repeated leakage. The roof guidance requires evaluating each claim from its facts, inspection findings, and policy terms and distinguishing direct physical loss from maintenance, wear, deterioration, and workmanship ([roof guidance](../../../guidelines/claims/roof-claim-handling.md#L9-L29)).

Confirm early whether the claim also involves:

- roof surfacing, flashing, underlayment, fasteners, vents, skylights, gutters, downspouts, drainage, decking, framing, or attached equipment;
- interior ceilings, walls, insulation, contents, detached structures, or loss of use; and
- a prior claim, prior repair, warranty, contractor involvement, or alleged code requirement.

The policy category matters. For example, the 2024 HO-3 treats attached dwelling property and roof surfacing under its dwelling provisions, while other structures are addressed separately ([HO-3 2024, A.11-A.18](../../../forms/HO/MS/HO-3/2024-03.md#L119-L137)). Do not assume that every roof-mounted item or nearby structure shares the dwelling's coverage.

## 2. Protect people, mitigate, and preserve evidence

Safety comes first. Do not send personnel onto a roof when access is unsafe, the structure is unstable, electrical exposure exists, or weather conditions make inspection unreasonable. Arrange a qualified or specialized inspection and document the hazard and safe inspection plan. The claims manual expressly routes unsafe roof access, structural instability, electrical exposure, and active weather to specialized inspection handling ([Claims Manual, Chapter 4](../../../manuals/claims/manual.md#L1181-L1191)).

Tell the insured to take reasonable temporary measures to protect property from further damage, and to keep receipts and photographs. Separate temporary protection from permanent repair in the estimate and notes. The HO-3 requires reasonable and necessary repairs to protect the dwelling and preservation of damaged property, while allowing emergency measures when reasonably necessary ([HO-3 2024, A.18-A.23](../../../forms/HO/MS/HO-3/2024-03.md#L133-L147)). The DP-3 similarly requires protection of covered property and accurate repair-expense records ([DP-3 2026, P.45-P.48](../../../forms/DP/MS/DP-3/2026-01.md#L1413-L1431)).

Before disposal or permanent repair, preserve removed materials when reasonably possible. Obtain photographs of the roof, interior effects, temporary work, detached materials, and representative undamaged areas. If emergency work has already obscured the condition, record what was removed, when, by whom, why it was necessary, and what photographs or samples remain. An inspection or mitigation payment is not, by itself, a coverage determination.

## 3. Inspect for cause and direct physical loss

Inspect the roof system and relevant interior areas, or obtain a qualified inspection when ordinary adjustment cannot answer the material questions. Record observations separately from statements and opinions:

1. **Roof surface and pattern:** material, slope, age evidence, missing or displaced materials, creases, fractures, punctures, impact marks, granule loss, and whether the condition is localized or widespread.
2. **Related components:** flashings, valleys, ridges, penetrations, vents, skylights, edges, underlayment, fasteners, gutters, downspouts, and drainage paths.
3. **Interior and attic:** moisture path, opening or entry point, staining, active moisture, deterioration, insulation condition, and inaccessible areas.
4. **Context:** weather information for the reported location and date, prior photographs, repairs, overlays, patching, maintenance, permits, invoices, warranties, and prior claims.

The claims manual directs the adjuster to inspect for wind, hail, falling objects, water entry, wear, deterioration, installation defects, and prior repairs; to verify the roof material; to distinguish observation from a contractor's conclusion; and to compare the water path with the claimed opening ([Claims Manual, Chapter 4](../../../manuals/claims/manual.md#L1193-L1269)). Use contractor estimates and opinions as evidence to evaluate, not as an automatic coverage decision ([Claims Manual, Chapter 4](../../../manuals/claims/manual.md#L1213-L1229)).

For wind, hail, or wind-driven rain, answer the causal sequence explicitly:

- Is there direct physical damage to the roof or exterior wall?
- Is the damage consistent with the reported event and location?
- Did the event create an opening through which rain entered?
- Is the interior damage attributable to that opening rather than prior leakage, condensation, or another source?

The HO-3 2024 covers direct physical loss to roof surfacing from wind or hail when the loss impairs the surface's ability to shed water, but excludes cosmetic-only wind or hail damage; interior rain, snow, sleet, sand, or dust damage requires a wind- or hail-created opening ([HO-3 2024, P.37-P.41](../../../forms/HO/MS/HO-3/2024-03.md#L533-L549)). The same form separately excludes wear, deterioration, faulty workmanship, repeated seepage, and leakage through an opening not caused by a covered peril ([HO-3 2024, P.19-P.22 and X.32-X.37](../../../forms/HO/MS/HO-3/2024-03.md#L505-L523), [X.32-X.37](../../../forms/HO/MS/HO-3/2024-03.md#L641-L655)). Apply the actual policy in force; these provisions are examples of why the causal path must be documented rather than inferred from a roof age or a weather report.

A roof-age threshold is a settlement rule, not a peril determination. The DP-3 2026 expressly states that the age from which its actual-cash-value roof schedule applies does not determine whether a peril is covered ([DP-3 2026, P.49-P.50](../../../forms/DP/MS/DP-3/2026-01.md#L1445-L1450)).

## 4. Separate current damage, prior condition, and excluded work

Build the scope from the condition immediately before and after the reported event. Identify each area by slope or location, component, material, and condition. Mark whether it is:

- current physical damage attributable to the reported event;
- preexisting, previously repaired, previously paid, or unrepaired damage;
- wear, deterioration, corrosion, rot, defect, inadequate maintenance, or faulty workmanship; or
- necessary access, removal, disposal, matching, code work, or other consequential work.

Do not presume all visible damage arose from the reported event. Obtain installation records, permits, invoices, maintenance and repair records, prior inspections, photographs, and claim history when age, condition, or causation is material. If evidence conflicts, ask focused questions and obtain a qualified roof, engineering, or other specialist opinion that addresses observations and causation rather than asking the expert to decide coverage. The roof guidance requires separating prior damage from current damage, documenting the source of each conclusion, and escalating conflicting age or cause evidence ([roof guidance](../../../guidelines/claims/roof-claim-handling.md#L401-L439)).

Aged or previously repaired roofing does not automatically defeat a later claim. Conversely, a new storm report does not convert deterioration or a failed installation into storm damage. Pay only separately supported current covered damage, and do not pay twice for damage included in a prior payment. Preserve original photographs and documents when duplicate recovery, altered evidence, or materially inconsistent reporting is suspected; refer through the appropriate investigation process without accusing the insured prematurely ([roof guidance](../../../guidelines/claims/roof-claim-handling.md#L411-L439)).

## 5. Mitigation and component scope

Review emergency invoices and temporary work for necessity, relation to the reported damage, and reasonable cost. Do not treat emergency work as proof that all permanent work is covered. The claims manual permits emergency roof work up to the stated internal authority without prior approval when immediate action is needed, but requires advance review above authority or when work appears unrelated to mitigation ([Claims Manual, Chapter 4](../../../manuals/claims/manual.md#L1153-L1175)). Follow current delegated authority; do not treat the example authority as a policy term.

For permanent scope:

- repair rather than replace when repair can restore the damaged property to like kind and quality without impairing function, unless the applicable form requires another result;
- include undamaged material only when it is reasonably necessary to perform covered repair, or when a separately applicable coverage provision supports it;
- separate surfacing from decking, framing, flashings, drainage, equipment, and interior property when their coverage or settlement differs;
- test matching, material availability, tear-off, disposal, detachment and reset, and hidden damage against the physical evidence; and
- remove upgrades, redesign, elective betterment, unrelated maintenance, and contractor preference from the covered scope.

The 2025-05 HO-23-74 endorsement provides a useful component-scope model: it pays necessary disposal and detachment/reset costs, considers matching only as needed to repair direct physical damage with like-kind-and-quality materials, and does not make appearance alone proof that undamaged surfacing must be replaced ([HO-23-74 2025-05, W.22-W.28](../../../forms/HO/MS/HO-23-74/2025-05.md#L166-L191)). It also permits consideration of hidden damage discovered during covered repairs only when that damage results from the covered loss ([HO-23-74 2025-05, W.52-W.57](../../../forms/HO/MS/HO-23-74/2025-05.md#L333-L359)). Use those rules only when that endorsement applies.

## 6. Ordinance or law

Treat code-related work as a separate coverage question, not as automatic roof scope. Obtain written direction, permit conditions, inspection records, applicable code provisions, or other reliable support from the authority having jurisdiction. Separate:

- repair of covered direct physical damage;
- additional work required solely by an ordinance or law; and
- elective upgrades or a contractor's preferred system.

The HO-3 2024 excludes increased costs caused solely by ordinance or law unless the policy otherwise provides coverage, while permitting covered reasonable compliance costs when the policy provides for them ([HO-3 2024, A.27](../../../forms/HO/MS/HO-3/2024-03.md#L143-L147)). The DP-3 2026 contains an ordinance-or-law exclusion, so do not assume that the same code work is payable under a dwelling form and a dwelling-property form ([DP-3 2026, P.41 and X.2](../../../forms/DP/MS/DP-3/2026-01.md#L1405-L1425), [X.2](../../../forms/DP/MS/DP-3/2026-01.md#L1450-L1458)). Confirm the applicable [ordinance or law coverage](../../coverage/conditions/ordinance-law.md) before including any additional amount.

## 7. Apply coverage and valuation separately

After the factual scope is stable, review the declarations, policy edition, endorsements, limits, exclusions, conditions, and deductible. Make two distinct decisions:

1. **Coverage:** what direct physical loss, if any, was caused by a covered peril and is not excluded?
2. **Settlement:** under the form or endorsement that applies to that covered property, what is the payable measure?

### Form-specific valuation controls

Never import a roof valuation rule from a different form, policy edition, state requirement, or endorsement. Cite the controlling form or endorsement in the estimate and claim letter for every valuation conclusion.

- **HO-3 2024 example:** the dwelling loss-settlement provision uses the dwelling's applicable basis for covered roof surfacing unless an actual-cash-value roof-schedule endorsement is attached. The provision says the scheduled limitation applies only to roof surfacing ([HO-3 2024, A.10-A.13](../../../forms/HO/MS/HO-3/2024-03.md#L116-L133)). Confirm the actual declarations and endorsement before applying that example.
- **DP-3 2026 example:** the dwelling provision states that roof surfacing is settled on an actual-cash-value basis unless the specified roof-schedule endorsement is attached, and the policy applies that basis only to roof surfacing ([DP-3 2026, A.1-A.2](../../../forms/DP/MS/DP-3/2026-01.md#L163-L177)). Its roof-age provision separately says the age threshold does not decide coverage ([DP-3 2026, P.49](../../../forms/DP/MS/DP-3/2026-01.md#L1445-L1449)).
- **HO-23-74 2025-05 example:** when this endorsement applies, roof surfacing is valued at actual cash value at the time of loss, considering like-kind-and-quality repair or replacement, depreciation, and other value-reducing factors; it does not pay more than that actual cash value whether or not the roof is repaired or replaced ([HO-23-74 2025-05, W.1-W.8](../../../forms/HO/MS/HO-23-74/2025-05.md#L370-L389)). It also requires the applicable deductible to be applied to the covered loss before payment ([HO-23-74 2025-05, W.19-W.21](../../../forms/HO/MS/HO-23-74/2025-05.md#L160-L166)).

Allocate the estimate by component when the policy treats roof surfacing differently from other building property. Apply depreciation, labor treatment, limits, and any payment floor only as the controlling form or endorsement allows. Do not let the roof schedule determine whether the component is damaged, whether the cause is covered, or whether unrelated property is included.

### Required settlement communication

Before issuing a roof valuation or settlement offer, explain in writing the coverage decision separately from the amount offered. Identify the valuation method, roof material and age information relied upon when material, depreciation and whether it is recoverable, deductible, limits, included and excluded components, matching or tear-off treatment, ordinance-or-law treatment, and any repair or replacement condition. Provide a written estimate that distinguishes repair from replacement and identifies the components included and excluded.

The Colorado DOI roof-settlement bulletin requires clear, non-misleading communications that distinguish coverage from amount, identify the settlement method, and explain depreciation, deductibles, matching, ordinance or law, disposal, estimate differences, included components, and excluded components ([Colorado DOI 2022-08, B.1-B.3](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L21-L49), [B.3.1-B.3.20](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L299-L365)). It also requires consideration of reliable age information and prohibits unsupported assumptions about age or condition ([Colorado DOI 2022-08, B.2.23-B.2.33](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L194-L246)). Apply the bulletin when it governs the claim and confirm current jurisdictional requirements.

For claims governed by that bulletin, a scheduled actual-cash-value method may apply to roof surfacing only when the roof is at least 15 years old, and when roof surfacing is replaced the bulletin describes a minimum of 25 percent of applicable roof-surfacing replacement cost, subject to the deductible. Those are disclosure and settlement controls, not causation rules; verify the governing policy and jurisdiction before using them ([Colorado DOI 2022-08, B.2.6 and B.2.30](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L124-L136), [B.2.30-B.2.34](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L223-L246)).

## 8. Deductibles, payment, and supplements

Determine the applicable deductible from the declarations and policy provisions after determining the covered amount and before calculating net payment. Check whether wind, hail, named storm, or another peril-specific deductible applies; do not assume the ordinary deductible. Document the selected deductible, trigger, calculation, and any minimum or ceiling. The Colorado bulletin requires the roof communication to identify the deductible and any separate cause-based deductible ([Colorado DOI 2022-08, B.3.10-B.3.11](../../../bulletins/CO/doi-2022-08-roof-settlement.md#L337-L349)); the DP-3 states that the deductible is subtracted from the covered loss before payment ([DP-3 2026, S.21-S.23](../../../forms/DP/MS/DP-3/2026-01.md#L1791-L1800)).

Issue undisputed covered payment promptly when authorized even if another component or cause remains disputed. Do not make payment dependent on beginning permanent repairs unless the controlling policy expressly makes additional payment conditional on completion. Review invoices, contracts, proof of payment, and completion evidence when the payment request depends on completed work. The claims manual addresses component-specific payment, completion evidence, undisputed payment, and supplemental review ([Claims Manual, Chapter 4](../../../manuals/claims/manual.md#L1317-L1397), [#L1445-L1489](../../../manuals/claims/manual.md#L1445-L1489)).

For a supplement, require new evidence that changes the supported covered scope, such as concealed damage observed during covered work, a documented authority requirement, or reliable proof that an included operation is necessary. A higher contractor estimate alone does not establish additional covered damage. Reinspect when new evidence or tear-off may materially change causation, scope, or valuation.

## 9. Escalation and file closure

Escalate before final determination when any of the following remains material or unresolved:

- unsafe access, structural instability, or a need for destructive or specialized testing;
- competing causes, repeated leakage, collapse, earth movement, suspected fraud, altered evidence, or materially inconsistent reports;
- conflicting age, condition, repairability, matching, or material-availability evidence;
- a code requirement, disputed endorsement, unusual deductible, or interpretation question;
- substantial prior damage, duplicate-recovery risk, subrogation or warranty issues;
- a represented insured, appraisal or litigation demand, reservation-of-rights issue, or payment beyond delegated authority; or
- a proposed scope that includes broad replacement, undamaged areas, upgrades, or work not tied to the covered loss.

The referral should state the question to be decided, the current coverage position, the evidence relied upon, disputed evidence, estimate by component, payments made, authority requested, and the next safe action. The roof guidance calls for specialized review for uncertain causation, altered or unavailable evidence, structural or safety issues, prior-loss conflicts, and material coverage disputes ([roof guidance](../../../guidelines/claims/roof-claim-handling.md#L49-L75), [#L105-L131](../../../guidelines/claims/roof-claim-handling.md#L105-L131)).

Close only after the file contains the chronology, inspection and mitigation evidence, prior-condition analysis, coverage decision, component estimate, valuation citations, deductible calculation, communications, payment status, supplemental status, and outstanding referral disposition. Reopen when material new information, supported supplemental damage, or a handling error could change the outcome. Maintain a neutral record: reported facts, observed facts, expert opinions, coverage analysis, and settlement calculation should remain distinguishable.

## Practical file checklist

- [ ] Policy period, location, building, declarations, limits, endorsements, and applicable deductible verified.
- [ ] Reported date, discovery date, cause, affected areas, and source of each fact recorded.
- [ ] Safety risk assessed; mitigation instructions, receipts, and temporary repairs documented.
- [ ] Roof surface, related components, attic/interior, openings, water path, and representative undamaged areas inspected or limitations recorded.
- [ ] Weather and other corroborating evidence collected without treating it as conclusive.
- [ ] Current damage separated from prior, excluded, maintenance, defect, and previously paid conditions.
- [ ] Contractor scope independently evaluated; repair, replacement, matching, tear-off, disposal, and hidden damage supported.
- [ ] Ordinance-or-law requirement verified separately and allocated separately.
- [ ] Each valuation rule tied to the controlling form or endorsement; roof schedule kept separate from causation.
- [ ] Deductible, limits, depreciation, payment floor, and net payment calculated and documented under the applicable policy.
- [ ] Written communication distinguishes coverage from amount and identifies included and excluded components.
- [ ] Escalations, authority, undisputed payment, supplements, and closure or reopening are documented.
