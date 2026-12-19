---
type: claims-guidance
title: Water Loss Claim Handling
description: End-to-end handling guidance for water-loss claims, from first notice and emergency mitigation through source and causation analysis, coverage allocation, proof, payment, recovery, and closure. Use the applicable policy edition and endorsement; this page distinguishes internal claims-manual controls from policy coverage terms.
tags: [claims, water loss, mitigation, causation, coverage, payment]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-0ac4f0d1fc1220eee9804cfe
    resource: repo://forms/DP/MS/DP-04-95/2021-05.md
  - id: openwiki-source-af35759075f03e69c4b0c838
    resource: repo://forms/HO/MS/HO-04-27/2016-05.md
  - id: openwiki-source-cd26c30cc942869b52618f95
    resource: repo://forms/HO/MS/HO-04-90/2010-10.md
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-57869e6df01fc9fc3871c8c7
    resource: repo://forms/HO/MS/HO-04-91/2019-03.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Water Loss Claim Handling

<!-- openwiki: broken internal link [../../../manuals/claims/manual.md#chapter-3-water-losses] heading anchor "chapter-3-water-losses" does not exist in "../../../manuals/claims/manual.md". Fix the href or restore the target, then delete this comment. -->
Water-loss handling is a fact-development workflow, not a conclusion based on the presence of water. Open and acknowledge the report, protect people and property, preserve the pre-repair condition, establish the source and route of entry, then apply the policy, endorsement, deductible, limit, and valuation provisions that actually govern the loss. The [Property Claims Handling Manual](../../../manuals/claims/manual.md#chapter-3-water-losses) supplies internal handling rules; it does not create coverage. Review the policy and the applicable base form and endorsement before stating a coverage position ([manual §§1.E–1.J](../../../manuals/claims/manual.md#L39-L75)).

> **Scope note:** `guidelines/claims/water-loss-handling.md` is the assigned destination in the seed list, not an independent evidence source; it is therefore deliberately not cited as evidence.

## Operating flow

```mermaid
flowchart TD
    A["Receive report and open claim"] --> B["Acknowledge without promising coverage"]
    B --> C["Address safety and reasonable emergency mitigation"]
    C --> D["Preserve evidence and inspect before demolition when possible"]
    D --> E["Establish source, duration, and route of entry"]
    E --> F{"Covered water path and direct physical loss?"}
    F -->|"No or unresolved"| G["Document exclusion or refer for further facts"]
    F -->|"Yes"| H["Separate covered damage, failed part, and unrelated condition"]
    H --> I["Apply form, endorsement, deductible, limit, and valuation"]
    I --> J["Review scope, invoices, proof, and payment authority"]
    J --> K["Pay supported covered amount or explain unresolved position"]
    K --> L["Refer recovery and close only after material issues resolve"]
```

*This flow shows the decision order required by the claims manual and the water-loss endorsements: stabilize first, establish the physical mechanism, allocate coverage and amount, then pay or escalate.*

### 1. Intake, acknowledgment, and immediate protection

1. **Open the claim from the report as received.** Treat a communication asserting property damage, loss, or a request for benefits as notice even if it is informal. Record the reporting party and relationship to the property, location, date and circumstances as reported, occupancy and access constraints, work already started, other insurance or potentially responsible parties, and emergency responders or vendors. Keep reported information separate from verified findings ([manual §§2.A–2.T](../../../manuals/claims/manual.md#L388-L460)).
<!-- openwiki: broken internal link [../../../manual/claims/manual.md#L3965-L3969] file "../../../manual/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
2. **Acknowledge without deciding coverage.** Give a clear receipt acknowledgment, meet the applicable acknowledgment deadline, explain the next steps in plain language, and do not promise payment, repair approval, or coverage ([manual §§2.K–2.M](../../../manuals/claims/manual.md#L424-L437)). The manual’s general acknowledgment control is within 15 days ([manual §§12.4–12.5](../../../manual/claims/manual.md#L3965-L3969)).
3. **Address safety and mitigation immediately.** Ask whether water is active, whether utilities can safely be shut off, whether occupants can safely enter, and whether structural or contamination hazards exist. Direct only reasonable protective action within authority; do not direct unnecessary permanent work. The water-loss chapter requires prompt mitigation, including beginning within 3 days after discovery when covered water affects insured property, and requires documentation of discovery, instructions, invoices, reports, and images ([manual §§3.A–3.C](../../../manuals/claims/manual.md#L711-L727)). The manual separately requires qualified assistance for compromised ceilings, floors, or supports and referral for sewage, suspected contamination, or unsafe occupancy ([manual §§3.R–3.S, 3.BK](../../../manuals/claims/manual.md#L813-L817), [manual §§3.BK](../../../manuals/claims/manual.md#L1083-L1087)).
4. **Do not penalize reasonable emergency action merely because inspection was not first.** Evaluate why mitigation began, what evidence remains, and whether the work was reasonable; the manual says not to deny solely because mitigation began before inspection ([manual §§9.AI–9.AJ](../../../manuals/claims/manual.md#L3249-L3257)). Separate emergency services from permanent repair and review each invoice for necessity, observed condition, authorized scope, and relation to the reported loss ([manual §§3.X–3.Z](../../../manuals/claims/manual.md#L849-L863)).

### 2. Preserve the physical record and investigate causation

Inspect affected areas before demolition when conditions permit; when emergency work prevents a complete inspection, preserve representative evidence and document the limitation ([manual §§3.D–3.F](../../../manuals/claims/manual.md#L729-L747)). Obtain context and detail photographs showing water lines, connections, damaged finishes, the surrounding area, and the route of travel. Preserve failed appliances, supply lines, pumps, valves, and other components when safe and practical. The manual specifically requires preserving water lines, appliance connections, and damaged finishes before repairs conceal them ([manual §§3.BL](../../../manuals/claims/manual.md#L1089-L1093)).

Establish, in order:

- **Source and system:** plumbing fixture, appliance, supply line, heating or air-conditioning system, sprinkler, roof or exterior opening, sewer or drain, sump system, surface water, groundwater, or another source. Inspect accessible components and obtain qualified findings where the source is concealed or disputed ([manual §§3.H, 3.O–3.Q](../../../manuals/claims/manual.md#L759-L807)).
- **Route of entry:** from inside or outside the insured location; through a plumbing system, sewer, drain, sump, opening, or over land. Distinguish plumbing discharge from surface water, seepage, overflow, and drainage backup ([manual §§3.B–3.D](../../../manuals/claims/manual.md#L717-L741)).
- **Timing and character:** when discovered, what conditions existed immediately before and after discovery, and whether the event was sudden and accidental, gradual, repeated, or progressive. Refer uncertain duration, repeated leakage, or progressive deterioration rather than assuming a discrete event ([manual §§3.F–3.G](../../../manuals/claims/manual.md#L741-L755)).
- **Quality and condition:** whether water is visibly contaminated; whether materials can be dried, cleaned, repaired, or must be removed; and whether staining, rot, deterioration, or microbial conditions predated the reported event ([manual §§3.R–3.V](../../../manuals/claims/manual.md#L813-L839)).

A report of water alone is not enough. Under HO 04 90 (2027-01), the insured must establish backup through a sewer or drain or covered sump water, and the carrier determines cause from physical evidence, weather, maintenance records, expert opinions, and insured information ([HO 04 90 (2027-01), §§W.1 W.7–W.9, W.43–W.45](../../../forms/HO/MS/HO-04-90/2027-01.md#L60-L105), [same endorsement, §§W.43–W.45](../../../forms/HO/MS/HO-04-90/2027-01.md#L230-L249)). The DP 04 95 endorsement likewise requires the water or waterborne material to be the direct cause and defines backup/sump mechanisms separately ([DP 04 95, §§W.1–W.5](../../../forms/DP/MS/DP-04-95/2021-05.md#L42-L52), [definitions §§W.1–W.10](../../../forms/DP/MS/DP-04-95/2021-05.md#L565-L583)).

### 3. Allocate damage before estimating

Create separate scope categories for:

- **Direct physical loss to insured property** caused by the covered water event.
- **Emergency mitigation** that is reasonable, necessary, and directed at preventing further direct physical loss.
- **The failed source or system itself.** Do not assume that coverage for resulting damage also pays to repair, replace, redesign, upgrade, or improve the sewer, drain, sump system, appliance, or defective component. For example, HO 04 90 (2027-01) covers resulting damage but excludes repair or replacement of equipment solely because it failed or became defective ([§§W.29–W.31](../../../forms/HO/MS/HO-04-90/2027-01.md#L214-L229)); DP 04 95 makes the same resulting-damage/source-repair distinction ([§§W.16–W.17](../../../forms/DP/MS/DP-04-95/2021-05.md#L68-L77)).
- **Excluded movement or condition:** flood, surface water, groundwater, unsupported roof or wall entry, continuous or repeated seepage, wear, deterioration, maintenance, contamination, prior damage, and unrelated renovation or improvement. The exact exclusions depend on the applicable form; do not substitute contractor labels for policy terms ([HO 04 27, §§W.10–W.18](../../../forms/HO/MS/HO-04-27/2016-05.md#L54-L75), [DP 04 95, §§W.10–W.20](../../../forms/DP/MS/DP-04-95/2021-05.md#L60-L99)).
- **Unverified or unrelated work.** Review supplements, testing, drying, cleaning, demolition, disposal, and reconstruction against observed conditions and the direct connection to the reported event. The manual requires a direct connection for every material damage category and excludes unrelated maintenance, renovation, or prior-condition work ([manual §§3.BA–3.BC](../../../manuals/claims/manual.md#L1021-L1035)).

Use qualified mitigation findings for moisture decisions, verify drying before reconstruction or closure, and reinspect when the evidence does not establish completion ([manual §§3.V–3.W, 3.AZ](../../../manuals/claims/manual.md#L837-L845), [manual §§3.AZ](../../../manuals/claims/manual.md#L1011-L1019)).

## Coverage decision matrix

Apply the policy period, base policy, and attached endorsement in force for the loss. The following are handling routes, not automatic coverage grants:

| Reported mechanism | What must be established | Typical policy treatment to test |
| --- | --- | --- |
| Sudden discharge or overflow from an in-premises plumbing, heating, air-conditioning, sprinkler, or household-appliance system | The system, point of escape, timing, and direct physical damage | HO 04 27 provides specified water-damage coverage for accidental discharge/overflow and certain system or appliance breakage, while excluding repeated seepage, backup, groundwater, flood/surface water, and uncreated openings ([§§W.1–W.20](../../../forms/HO/MS/HO-04-27/2016-05.md#L43-L87)). Review the base policy and other attached provisions before relying on the endorsement. |
| Sewer or drain backup | Reverse flow through the sewer or drain caused the direct physical loss | Test the applicable water-backup endorsement. HO 04 90 (2010-10) defines backup through a sewer or drain and requires it to cause the loss ([§§W.5–W.6](../../../forms/HO/MS/HO-04-90/2010-10.md#L40-L49)); HO 04 90 (2027-01) also recognizes blockage, collapse, break, or malfunction and requires proof of the route ([§§W.39–W.45](../../../forms/HO/MS/HO-04-90/2027-01.md#L214-L249)). |
| Sump discharge or overflow | Water escaped from the sump, pump, or related equipment and caused direct physical loss | Test equipment condition, power, obstruction, and external-water facts. HO 04 90 (2027-01) expressly addresses mechanical failure, electrical interruption, obstruction, and inability to remove water ([§§W.3–W.12](../../../forms/HO/MS/HO-04-90/2027-01.md#L68-L92)); HO 04 91 covers sump, pump, and related equipment for unit-owners ([§§W.1–W.9](../../../forms/HO/MS/HO-04-91/2019-03.md#L43-L61)). |
| Surface water, flood, groundwater, seepage, or unsupported exterior entry | Actual movement and entry path, not merely the label in an estimate | These are commonly excluded or separately limited. HO 04 27, DP 04 95, and HO 04 91 contain express exclusions for flood/surface water, groundwater, or unsupported openings; document the physical path before applying them ([HO 04 27, §§W.10–W.18](../../../forms/HO/MS/HO-04-27/2016-05.md#L54-L75), [DP 04 95, §§W.10–W.16](../../../forms/DP/MS/DP-04-95/2021-05.md#L60-L77), [HO 04 91, §§W.20–W.30](../../../forms/HO/MS/HO-04-91/2019-03.md#L79-L103)). |

**Edition control.** HO 04 90 (2010-10) is superseded by HO 04 90 (2027-01) for policies effective on or after 2027-01-01, but remains in force for policies written under the earlier edition ([HO 04 90 (2010-10), edition notice](../../../forms/HO/MS/HO-04-90/2010-10.md#L1-L10)). Verify the policy effective date and attached form rather than using the newest wording by default.

### Limits, deductibles, and unit-owner or dwelling-property overlays

Do not combine limits or deductibles merely because several water mechanisms appear in one loss. Allocate the covered damage first, then apply the provision that governs that category:

- DP 04 95 (2021-05) states a **$5,000** maximum for Water Backup and Sump Overflow and a **$1,000** deductible for covered Water Backup loss ([§W.2 Limit of Liability](../../../forms/DP/MS/DP-04-95/2021-05.md#L113-L121), [§W.3 Deductible](../../../forms/DP/MS/DP-04-95/2021-05.md#L517-L525)).
- HO 04 27 (2016-05) states a **$2,500** maximum for water backup and sump overflow; it also provides a separate fungi/wet rot/dry rot/bacteria amount that must not be mistaken for water-backup limits ([§W.2 Limit of Liability](../../../forms/HO/MS/HO-04-27/2016-05.md#L95-L115)).
- HO 04 90 (2010-10) states a **$5,000** maximum for covered water backup or sump discharge/overflow ([§W.2 Limit of Liability](../../../forms/HO/MS/HO-04-90/2010-10.md#L107-L115)). HO 04 90 (2027-01) states a **$10,000** aggregate maximum regardless of the number of insureds, claims, or covered items ([§W.2 Limit of Liability](../../../forms/HO/MS/HO-04-90/2027-01.md#L254-L266)).
- HO 04 91 (2019-03), the unit-owners endorsement, states a **$7,500** maximum for water backup and sump overflow; a separate **$750** amount appears for covered loss under its later water-backup provision, so identify the applicable section and policy facts before calculating payment ([§W.2 Limit of Liability](../../../forms/HO/MS/HO-04-91/2019-03.md#L113-L119), [later limit provision](../../../forms/HO/MS/HO-04-91/2019-03.md#L163-L171)).

The base policy still controls covered property, valuation, other insurance, deductible application, and conditions unless the endorsement modifies them. For example, HO 04 27 applies its limit to covered loss and says the amount payable is subject to the deductible, evidence, inspection, cooperation, and allocation provisions ([§W.2 Limit of Liability](../../../forms/HO/MS/HO-04-27/2016-05.md#L95-L123)). Record the allocation and calculation in the claim file; do not offset unrelated damage under a sewer-backup deductible ([manual §§3.J–3.K](../../../manuals/claims/manual.md#L765-L783)).

## Proof, valuation, payment, and recovery

Request only information relevant to cause, extent, ownership, value, mitigation, and recovery: photographs, estimates, invoices, receipts, moisture or remediation reports, repair records, maintenance history, witness statements, and failed components. Policy duties commonly require prompt notice, access, cooperation, preservation of damaged property, records, and proof of loss; DP 04 95 lists these duties and requires identification and separation of water-backup damage ([DP 04 95, §§W.1–W.20 Conditions](../../../forms/DP/MS/DP-04-95/2021-05.md#L349-L417)). HO 04 90 (2027-01) likewise requires prompt notice, evidence preservation, records, photographs, invoices, receipts, inspection, and a statement when requested ([§§W.23–W.30](../../../forms/HO/MS/HO-04-90/2027-01.md#L145-L213)).

Before paying:

1. Reconcile the verified scope with the policy’s covered property, causation, exclusions, limit, deductible, valuation, and other-insurance provisions.
2. Review emergency and permanent work separately; question unsupported, duplicated, elective, upgraded, or unrelated charges ([manual §§3.X–3.Z, 3.BM–3.BN](../../../manuals/claims/manual.md#L849-L863), [manual §§3.BM–3.BN](../../../manuals/claims/manual.md#L1095-L1107)).
3. Confirm payee, mortgagee, lienholder, additional insured, and other verified property interests; use approved payment methods and prevent duplicate payment ([manual §§1.Q, 1.X–1.Y](../../../manuals/claims/manual.md#L111-L163)).
4. Refer an evaluated loss above **$25,000** before committing the carrier to settlement or payment, and obtain approval for any payment beyond assigned authority ([manual §§1.V–1.W](../../../manuals/claims/manual.md#L141-L151)).
5. Explain a payment, partial payment, denial, or deferred item in clear language tied to the evidence and policy basis. A reservation of rights is not a denial, acceptance, or payment commitment ([manual §§1.Z–1.AA, 2.AC](../../../manuals/claims/manual.md#L165-L187), [manual §§2.AC](../../../manuals/claims/manual.md#L497-L505)).
6. Issue any supported undisputed amount when coverage and amount are established; continue investigating disputed portions when the record requires it. Do not treat inspection, an estimate, mitigation payment, or one installment as resolution of every issue ([DP 04 95, §§W.20–W.29 Limit and payment](../../../forms/DP/MS/DP-04-95/2021-05.md#L151-L181), [HO 04 90 (2010-10), §§W.31–W.35](../../../forms/HO/MS/HO-04-90/2010-10.md#L546-L575)).

Refer water losses for subrogation when plumbing, appliance, construction, maintenance, or utility conditions may involve a responsible third party. Preserve the source, failed component, records, and mitigation condition; do not concede liability, accept a recovery payment, execute a release, or settle a recovery demand without subrogation direction ([manual §§18.M–18.P, 18.T–18.U](../../../manuals/claims/manual.md#L6060-L6118)).

## Escalation and closure checklist

Escalate or refer when any of the following remains material or outside authority:

- uncertain, conflicting, concealed, repeated, or progressive water source or duration;
- flood, surface water, groundwater, sewer/drain backup, sump, contamination, microbial condition, unsafe occupancy, structural instability, or disputed entry path;
- material disagreement over cause, scope, mitigation necessity, valuation, policy edition, limit, deductible, or other insurance;
- suspected misrepresentation, inflated damage, altered or discarded evidence, complaint, legal threat, regulatory inquiry, or media contact;
- third-party recovery potential, destructive testing, release, or settlement request; or
- a catastrophic condition affecting multiple locations or requiring coordinated response.

The manual requires referral of uncertain water origin, flood/surface-water allegations, sewer/drain backup, repeated damage, contamination, and water losses with potential subrogation; preserve the factual record because mitigation and repair can quickly alter it ([manual §§19.L–19.U](../../../manuals/claims/manual.md#L6353-L6407), [manual §§18.AH](../../../manuals/claims/manual.md#L6183-L6187)).

Close only after the coverage, causation, damage, mitigation, payment, recovery, and communication reviews appropriate to the facts are complete; record inspections, findings, payments, communications, classification, final disposition, and any remaining responsibility. Reopen when credible new information may materially affect coverage, scope, valuation, or payment ([manual §§3.BH–3.BI](../../../manuals/claims/manual.md#L1065-L1075), [manual §§9.BD–9.BE](../../../manuals/claims/manual.md#L3375-L3389)).

For adjacent guidance, see [Intake, investigation, and mitigation](../manual/intake-investigation-and-mitigation.md), [Water backup](../../coverage/perils/water-backup.md), and [Water damage](../../coverage/perils/water-damage.md).
