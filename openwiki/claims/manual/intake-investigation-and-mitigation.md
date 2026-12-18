---
type: claims-guidance
title: Claims Intake, Investigation, and Mitigation
description: A practical claims-manual workflow from first notice and acknowledgment through causation, coverage review, evidence preservation, mitigation, valuation, communication, payment, and closure. Separates internal handling direction from the controlling policy terms.
tags: [claims, intake, investigation, mitigation, coverage, valuation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-98996e9748507677077d5997
    resource: repo://guidelines/claims/roof-claim-handling.md
  - id: openwiki-source-fe5cf28f9b15285dd496cba1
    resource: repo://guidelines/claims/water-loss-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-98a0b702206aa7ec38174d58
    resource: repo://training/water-losses-101.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---

# Claims Intake, Investigation, and Mitigation

## Scope and controlling authority

The [Property Claims Handling Manual](../../../manuals/claims/manual.md) is internal handling direction. It does not alter coverage or create obligations to an insured: Manual Chapter 1 requires the handler to apply the policy record and verified facts, and to keep coverage analysis separate from damage evaluation (1.F, 1.I–1.J). The applicable policy form, declarations, endorsements, and law control the claim outcome. The [DP-3 2026-01 form](../../../forms/DP/MS/DP-3/2026-01.md) states that the carrier may investigate and adjust as appropriate without waiving a term or defense (AGR.9), and that the insured must cooperate and provide material information (AGR.10). Its post-loss conditions require reasonable protection of covered property, retention for inspection, access to records and property, cooperation, and reasonable protective expenses (S.3–S.13); they also govern proof of loss, supporting documents, inspection, and the non-waiver effect of investigation (S.15–S.21). The [HO-3 2024-03 form](../../../forms/HO/MS/HO-3/2024-03.md) likewise requires compliance with post-loss duties and says coverage is determined from facts, policy terms, and applicable law without waiver through investigation, defense, or payment (AGR.6, AGR.9). Its dwelling conditions require protection, preservation, access, cooperation, consent before permanent repairs that may affect the determination, and proof-of-loss support (A.18–A.25), while Section I conditions address inspection, records, evidence, and cooperation (S.6–S.19).

Use the workflow below as an ordering discipline, not as a promise of coverage or payment. At each stage, record what is reported, what is observed, what remains unverified, and which policy provision or endorsement controls the next decision.

```mermaid
flowchart TD
    A["Receive loss information"] --> B["Open claim and acknowledge receipt"]
    B --> C["Check parties policy status and access"]
    C --> D["Protect property and preserve evidence"]
    D --> E["Investigate cause timing and scope"]
    E --> F{"Coverage issue resolved?"}
    F -->|"No"| G["Refer and issue tailored reservation"]
    G --> E
    F -->|"Yes"| H["Evaluate covered damage and mitigation"]
    H --> I["Apply valuation limits deductibles and interests"]
    I --> J["Communicate decision and payment basis"]
    J --> K{"Material new information?"}
    K -->|"Yes"| E
    K -->|"No"| L["Document resolution and close"]
```

*This flow shows the ordered handling path and the two controlled loops: continued investigation after a reservation and renewed review when material information arrives.*

## 1. Intake and acknowledgment

### Open the record and capture the report

Open a claim record for any communication asserting property damage, loss, or a request for benefits; formal claim language is not required. Manual Chapter 2, 2.A–2.B, requires the intake record to retain the source and substance of notice, reported date, location, and description. Identify the reporting party, relationship to the property, contact information, representatives, contractors, lenders, and other interested parties (2.C, 2.I–2.J). Do not assume a caller has authority to receive confidential information.

Record the reported facts neutrally. Ask only the questions needed to understand the allegation: what happened, when and where it was discovered, what property is affected, what emergency conditions exist, and what work has begun or is planned (2.D–2.F, 2.P, 2.S). Check for related or duplicate reports before consolidating files (2.H). Keep reported facts distinct from observations and conclusions.

Screen immediately for safety hazards, criminal activity, fire-origin concerns, structural instability, or other conditions needing specialist handling. Escalate without delaying reasonable emergency response (2.F–2.G). Identify occupancy and access restrictions, communication or language needs, and a preferred communication method (2.R, 2.V–2.W, 2.BX).

### Acknowledge without deciding coverage

Provide a clear acknowledgment, document its method, recipient, date, and delivery record, and explain the next steps in plain language. Manual Chapter 2, 2.K–2.M, prohibits expressing a coverage conclusion in the acknowledgment or promising payment, repair approval, or coverage. Meet the applicable acknowledgment deadline and escalate any risk of delay (2.L). The acknowledgment starts responsive handling; it is not acceptance of liability.

At intake, identify whether immediate protective action is needed. Advise the reporting party to protect property from further loss, but do not direct permanent repairs or work beyond necessary protection (2.F, 2.N). Preserve the acknowledgment and material verbal or electronic communications in the claim file (2.AI–2.AK).

## 2. Causation, evidence, and investigation

### Preserve first, then investigate safely

Request preservation of damaged property, relevant materials, and loss-related evidence when practical; do not require retention when safety or lawful disposal makes that unreasonable (Manual 2.O). Ask whether emergency services, restoration vendors, contractors, or authorities have relevant records, photographs, invoices, or statements (2.Q). Document any disposal, alteration, unavailable area, or condition that prevents complete inspection.

Inspect when necessary and use qualified resources for conditions outside the handler’s expertise (Manual 1.K–1.L). Preserve photographs and other visual information when they can support early evaluation, without requiring anyone to enter an unsafe area (2.AP). For demolition or emergency work, document the pre-work condition when possible and retain representative evidence, images, invoices, and work descriptions. The DP-3 conditions require damaged property to be retained and made available for inspection, while allowing reasonable protective measures (S.3–S.8); the HO-3 conditions similarly require protection, retention, inspection access, and preservation of cause evidence (A.18–A.22; S.6–S.19). Those policy duties are subject to safety and applicable law, not a reason to delay necessary emergency response.

### Establish cause, timing, and scope without assumptions

Evaluate the reported cause from available facts, not assumptions, and refer disputed or technically complex causation (Manual 1.N). Obtain a chronology, compare the account with physical evidence, and identify competing explanations. The scope record should identify damaged property and distinguish the claimant’s report from the handler’s observations (Manual 2.P; 1.M).

For water losses, Manual Chapter 3 requires prompt mitigation after discovery of covered water intrusion and, where covered water affects insured property, mitigation to begin within 3 days (3.A). It requires identifying the source and separating direct water damage from damage caused by excluded water movement (3.B, 3.D), inspecting before demolition where possible (3.E), and recording when the water was discovered (3.F). The [water-loss guidance](../guidelines/water-loss-handling.md) reinforces that source, path, duration, and applicable endorsements—not the presence of water alone—drive coverage analysis.

For roof losses, the [roof-claim guidance](../guidelines/roof-claim-handling.md) directs the handler to determine cause, scope, and location, distinguish direct physical loss from wear, deterioration, workmanship, or maintenance, and treat contractor opinions as evidence rather than the coverage determination (H.0.4, H.0.7–H.0.9, H.1.26). It also calls for reviewing prior repairs and conditions when relevant to causation or scope (H.0.13).

## 3. Coverage review and reservation of rights

Review the applicable policy terms before stating a coverage position. Keep the coverage analysis in a separate file entry from the damage estimate: an estimate measures claimed damage but does not establish that the policy responds (Manual 1.F, 1.I–1.J). Confirm policy status, insured property, parties, applicable limits, exclusions, conditions, and endorsements before extending guidance or authorizing payment (1.B, 1.E–1.G).

Screen the notice for facts requiring immediate coverage review and refer uncertainty about defenses or conditions to the assigned coverage resource (Manual 2.X). When the known facts require it, issue a reservation of rights within 10 days using approved language tailored to the identified issue (2.Y–2.Z). Send it to each party entitled to claim communications after confirming representative authority (2.AA). The reservation must identify the known concern without unsupported, vague, or irrelevant assertions, and it is not a denial, acceptance, or payment commitment (2.AC).

A reservation does not end the workflow. Continue investigation after issuance unless the coverage resource directs otherwise; do not suspend necessary mitigation or fact gathering solely because an issue exists (Manual 2.AB). Track missing information and the coverage decision period, and escalate a request for a conclusion that the known facts cannot support (2.AD–2.AF).

## 4. Mitigation and work controls

Mitigation and investigation run together. Address emergency mitigation within assigned authority, confirm that the work is reasonable and related to preventing further damage, and document the discussion, observed conditions, approvals, referrals, invoices, reports, and images (Manual 1.O; Chapter 3, 3.C). Do not interfere with emergency response or direct work that exceeds necessary stabilization. Do not guarantee contractor performance, repair results, or completion (1.P).

For water claims, review drying, extraction, stabilization, demolition, and cleaning separately from permanent repair; confirm the work addresses the reported event rather than unrelated maintenance or renovation. For roof claims, allow reasonable temporary protection of exposed property but do not treat permanent upgrades or elective improvements as emergency work. The [water-loss](../guidelines/water-loss-handling.md) and [roof-claim](../guidelines/roof-claim-handling.md) guidance are operational aids only; the policy’s reasonable-repairs, loss-settlement, exclusions, and endorsement terms control whether an expense is payable.

Preserve the distinction between mitigation expense, repair scope, and coverage. The [water-loss training](../../../training/water-losses-101.md) emphasizes that mitigation means reasonable action to prevent additional damage, that drying or emergency work should not be delayed while coverage is reviewed, and that the condition before work, work performed, affected areas, photographs, invoices, and moisture records should be documented (L.2.63–L.2.70). A mitigation invoice ordinarily shows work performed, not the cause of loss; use it with inspection findings and other evidence (L.4.35–L.4.40). A vendor report informs the evaluation but does not replace independent claim judgment. Review invoices for reasonable work, materials, equipment, affected areas, and authorized scope; refer unsupported or unrelated work.

## 5. Valuation, communication, and resolution

After cause and coverage are sufficiently developed, evaluate covered damage independently of the coverage conclusion. Review repair estimates for reasonable materials, labor, and scope; challenge unsupported, duplicate, or unrelated charges (Manual 15.AD–15.AE). Determine the valuation method before preparing the final estimate and apply it consistently; document depreciation, adjustments, and the basis for the method (15.AD). Account for verified ownership, mortgagees, lienholders, and other payment interests before issuing funds (15.AC).

Issue undisputed payment when the covered amount can be determined without waiting for an unrelated disputed issue; do not delay that payment solely because another issue remains under investigation (Manual 15.AF). Evaluate supplements against the original scope, newly discovered damage, causation, necessity, and applicable terms (15.AG). Reinspect or reopen when new evidence, completed mitigation, disputed scope, or a supported supplement may materially change the decision (Chapter 5, 5.51–5.53; 4.49, 4.60 for roof handling).

Communicate the coverage decision, payment basis, unresolved requirements, and any partial or disputed outcome clearly and in plain language. Do not describe a reservation as final, and do not promise payment, repair, or contractor performance. The water-loss guidance calls for a decision tied to the applicable coverage language and supported by the file; the roof guidance likewise requires a clear explanation of payment, partial payment, or denial.

Close only after recording the material facts, investigation, coverage analysis, valuation, payments, communications, reservations, referrals, unresolved issues, and closing rationale. Manual Chapter 5, 5.51–5.54, requires material reinspection, review of mitigation, cleaning, repair, and salvage activity, referral of unsupported disputes, and a closing record covering loss facts, damage evaluation, communications, payments, and disposition. Chapter 2, 2.AI and 2.CA–2.CB, additionally requires a chronological record, complete intake status, and an orderly transfer summary when responsibility changes. Premature closure can impair response to later developments; reopen when material information or a handling error requires renewed evaluation.

## Working principles

- Treat the manual and claim-specific guides as handling direction, never as contract language.
- Preserve the sequence: intake and acknowledgment → causation and evidence → coverage → mitigation → valuation → communication and resolution.
- Keep reported facts, observations, coverage analysis, and damage evaluation visibly separate.
- Preserve evidence when practical, but let safety and lawful disposal control.
- Continue reasonable mitigation and fact gathering during a reservation unless authorized coverage direction says otherwise.
- Cite the operative policy condition or endorsement for the particular decision; never infer coverage from a workflow rule alone.

## Source crosswalk

- [Claims manual](../../../manuals/claims/manual.md), Chapters 1–3, 5, and 15: authority, intake, water-loss handling, reinspection, valuation, payment, and closure.
- [DP-3 2026-01](../../../forms/DP/MS/DP-3/2026-01.md), AGR.9–AGR.10 and S.3–S.21: investigation, non-waiver, cooperation, mitigation, preservation, inspection, proof, and evaluation.
- [HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md), AGR.6, AGR.9, A.18–A.25, and S.6–S.19: post-loss duties, fact-and-policy coverage determination, protection, preservation, inspection, proof, and cooperation.
- [Roof claim handling](../guidelines/roof-claim-handling.md): roof causation, inspection, temporary protection, scope, and settlement handling.
- [Water loss handling](../guidelines/water-loss-handling.md): water source and path, mitigation, evidence, endorsements, valuation, and communication.
- [Water losses 101](../../../training/water-losses-101.md): practical distinctions between source, resulting damage, mitigation, evidence, vendor information, and permanent repair.
