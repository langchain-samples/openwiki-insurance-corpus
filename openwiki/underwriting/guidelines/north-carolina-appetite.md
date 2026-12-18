---
type: underwriting-guidance
title: North Carolina Homeowners Appetite
description: Internal North Carolina underwriting guidance for homeowners property condition, roof, wind and hail, water, fungi, occupancy, loss history, referrals, handling, endorsements, and delegated authority.
tags: [underwriting-guidance, homeowners, North Carolina, roof, wind-and-hail, water-risk, fungi, authority]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-f746f2b2238c7adabef58c79
    resource: repo://bulletins/NC/ncdoi-2018-03-fungi-disclosure.md
  - id: openwiki-source-a18ccaad3bb970c7f28bf589
    resource: repo://forms/HO/NC/HO-01-32/2018-05.md
  - id: openwiki-source-b4a32c6164f88c97824a6cfb
    resource: repo://guidelines/appetite/nc-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# North Carolina Homeowners Appetite

## Scope and decision order

This page is **internal carrier underwriting guidance**. It is not a policy, a coverage grant, a claim determination, a promise to bind, or a regulatory requirement. The North Carolina appetite guide says that eligibility guidance does not alter coverage and that the issued policy controls contractual rights and obligations (North Carolina Homeowners Appetite Guide, **H.0.1–H.0.10**, **H.1.1**). The Personal Lines Underwriting Manual is likewise internal carrier direction and must not be used to alter coverage (Manual **100.B**, **100.D**).

Use this order for a new business or renewal decision:

1. **Verify the risk.** Confirm the insured interest, address, construction, condition, roof, wind and hail exposure, water conditions, occupancy and use, requested limits, deductible, and loss history.
2. **Apply eligibility gates.** A risk must fit the North Carolina appetite before delegated authority is considered. Being below an authority ceiling does not make an otherwise ineligible risk bindable (Guide **H.7.1–H.7.2**, **H.7.7–H.7.11**).
3. **Hold and refer uncertainty.** Do not fill material gaps with assumptions. Resolve conflicting, incomplete, unreliable, or changed information before binding (Guide **H.7.8–H.7.10**, **H.7.38–H.7.45**; Manual **300.F**, **300.BE–300.BG**).
4. **Attach only supported forms.** An endorsement or restriction may be attached only when the risk facts, form, location, effective date, and authority support it (Manual **400.A–400.G**, **400.AB**, **400.AX**).
5. **Record the decision.** Preserve the facts, sources, referral reason, authority, approval conditions, and final disposition (Manual **610.A–610.I**, **610.AG**, **610.AV**).

```mermaid
flowchart TD
    Request["Receive NC homeowners request"] --> Facts["Verify risk facts and sources"]
    Facts --> Appetite{"Meets NC appetite gates"}
    Appetite -->|"No or unclear"| Refer["Hold and refer"]
    Appetite -->|"Yes"| Authority{"Within NC delegated authority"}
    Authority -->|"No"| Refer
    Authority -->|"Yes"| Forms["Review deductible and endorsements"]
    Forms --> Changed{"Material change or unresolved issue"}
    Changed -->|"Yes"| Refer
    Changed -->|"No"| Record["Record final review and bind"]
    Refer --> Approval{"Approval and conditions recorded"}
    Approval -->|"No"| DoNotBind["Do not bind"]
    Approval -->|"Yes"| Approved["Bind only approved terms"]
    Approved --> Record
```

*This flow shows the carrier-guidance sequence from fact verification through appetite, authority, form review, referral, approval, and binding.*

## Core North Carolina gates

| Decision area | Routine appetite or control | Refer, hold, or do not bind when | Source |
| --- | --- | --- | --- |
| **Coverage A** | The risk must be between **$150,000 and $1,000,000**, inclusive. | Refer above the appetite ceiling or when valuation cannot be supported. | Guide **H.1.3–H.1.4**, **H.1.54–H.1.55**, **H.7.2–H.7.4** |
| **Delegated authority** | For North Carolina, refer any Coverage A above **$700,000** before binding. The state exception controls the NC delegated ceiling. | Do not split or sequence coverage to avoid referral; do not bind while approval is pending. | Manual **550.A**, **550.BM**, **300.BC**, **300.X–300.Z**; Guide **H.7.3–H.7.6** |
| **Roof** | Evaluate age, surfacing, maintenance, vulnerable details, repairs, and remaining serviceability. | Obtain a roof inspection before binding at **18 years or older**; refer active leakage, widespread deterioration, unrepaired storm damage, structural distress, incomplete repairs, conflicting information, or condition that cannot be determined. | Guide **H.2.1–H.2.6**, **H.2.9–H.2.12**, **H.2.16–H.2.17**, **H.2.24–H.2.28**, **H.2.40–H.2.43**; Manual **550.B**, **550.BI–550.BK** |
| **Wind mitigation** | Review dwelling and roof condition, surrounding hazards, openings, and prior storm damage. | Obtain a wind mitigation inspection when Coverage A **exceeds $500,000**; refer unrepaired storm damage and unsupported or conflicting mitigation information. | Guide **H.3.1–H.3.4**, **H.3.9–H.3.18**; Manual **300.AN**, **300.AS**, **550.Q**, **550.AJ** |
| **Wind and hail deductibles** | Use the approved named-storm minimum and wind-deductible ceiling; confirm the selected deductible in the submission. | Refer a request outside approved deductible handling or with conflicting deductible information. | Guide **H.3.5–H.3.8**, **H.3.19–H.3.20**; Manual **410.C–410.P**, **410.N** |
| **Water and drainage** | Ordinary, inspectable plumbing, drainage, sewer, sump, and private water/sewer arrangements may fit when maintained and the source is understood. | Refer active leakage, recurring water damage, unresolved moisture, poor grading or drainage, sewer/drain/sump history, contamination, or missing repair and mitigation evidence. | Guide **H.1.11**, **H.1.30–H.1.33**, **H.4.1–H.4.13**, **H.4.19–H.4.28**, **H.5.7–H.5.8**; Manual **550.M**, **550.AG**, **550.AQ–550.AS**, **400.M–400.O** |
| **Fungi and bacteria** | Review the fungi, wet or dry rot, or bacteria treatment when a water or moisture exposure is present. | Refer requests to change the aggregate or attach mold-related treatment without risk support and authority. | Manual **400.AE**, **550.AL**; Guide **H.4.22–H.4.23** |
| **Occupancy and use** | Owner-occupied primary residential use is the ordinary fit; seasonal or secondary use requires reliable access, condition, and oversight. | Refer unclear ownership or occupancy, vacancy, unoccupancy, short-term lodging, substantial rental use, business or public-facing activity, care services, or construction/renovation. | Guide **H.1.5–H.1.6**, **H.1.24–H.1.27**, **H.1.56–H.1.58**, **H.7.12–H.7.15**, **H.7.23**; Manual **550.C–550.K**, **300.I**, **300.AK**, **300.AM**, **300.AP** |
| **Prior losses** | Obtain and evaluate reported loss information, including cause, repairs, recurrence potential, and present condition. | Refer a risk with **2 paid property claims within the prior 3 years**, incomplete or unavailable loss information, unresolved water/roof/fire/maintenance causes, or discrepancies with the application. | Guide **H.5.1–H.5.9**, **H.5.15–H.5.25**; Manual **550.AF–550.AJ**, **700.D–700.F** |

The **$150,000–$1,000,000** range is an appetite rule, and the **$700,000** figure is the North Carolina delegated authority ceiling. Neither is a statutory coverage limit. A risk between $700,000 and $1,000,000 may fit appetite but requires authority review; do not reduce the requested limit merely to evade referral (Guide **H.7.2–H.7.6**; Manual **550.A**).

## Property condition, roof, and catastrophe exposure

The preferred risk is a maintained residential dwelling with sound exterior surfaces, stable foundation, functional systems, safe premises, reliable access, and no material unresolved condition (Guide **H.1.2**, **H.1.7–H.1.18**, **H.1.28–H.1.35**). Refer structural movement, foundation or settlement concerns, unsafe premises, deferred maintenance, active leakage, impaired utilities, hazardous storage, or condition that cannot be reliably inspected or evaluated (Guide **H.1.31–H.1.33**, **H.1.48–H.1.50**, **H.1.58–H.1.64**; Manual **550.L–550.O**, **550.R–550.S**).

### Roof review

At **18 years or older**, obtain the required roof inspection before binding and hold the transaction pending review (Guide **H.2.2–H.2.3**; Manual **550.B**). The evidence should identify surfacing, observed condition, vulnerable details, recommendations, and repairs. Review more than one slope when available and do not treat cosmetic work, a payment, a future repair promise, or an unclear aerial image as proof of a sound roof (Guide **H.2.7–H.2.10**, **H.2.14–H.2.15**, **H.2.22**, **H.2.32–H.2.39**).

Do not bind active leakage, widespread deterioration, unrepaired storm damage, visible sagging, suspected structural impairment, widespread or temporary patching, improperly installed coverings, or incomplete repairs without authorized resolution (Guide **H.2.6**, **H.2.12**, **H.2.17**, **H.2.24**, **H.2.34**, **H.2.36**, **H.2.40–H.2.41**). Retain the inspection, photographs, repair records, and roof-age source (Guide **H.2.26–H.2.28**, **H.2.43**; Manual **610.AA–610.AE**).

### Wind and hail

Wind and hail eligibility depends on dwelling condition, roof condition, surrounding hazards, and credible information about wind-driven rain, uplift, falling objects, and hail exposure (Guide **H.3.1–H.3.3**). At Coverage A **above $500,000**, obtain a wind mitigation inspection before binding (Guide **H.3.4**). Review openings, trees, detached structures, exterior equipment, prior weather losses, and protective features; refer unrepaired storm damage and unverified mitigation (Guide **H.3.9–H.3.18**, **H.3.43–H.3.46**; Manual **550.Q**, **550.AJ**, **550.AA–550.AB**).

The approved deductible minimums and ceilings are carrier controls. Apply the selected treatment consistently and document it; a deductible is not a substitute for correcting an unacceptable roof or property condition (Guide **H.3.5–H.3.8**, **H.3.18–H.3.20**; Manual **410.Q**, **410.BA**).

## Water, backup, and fungi

Water-risk underwriting starts with source and recurrence, not with the label on an invoice. Distinguish sewer, drain, sump, septic, and related backup from surface water, runoff, rising groundwater, seepage, and water entering through an opening. Verify the point of entry, affected property, system serving the premises, pump operation, protective devices, prior repairs, and recurring conditions (Guide **H.4.2–H.4.10**, **H.4.24–H.4.29**).

Offer water-backup protection only when the risk meets the endorsement’s eligibility criteria. Review the declarations and endorsement schedule, identify the applicable sublimit and deductible, and refer repeated drainage or sewer concerns (Guide **H.4.1**, **H.4.11–H.4.13**; Manual **400.M–400.O**). A form attachment cannot cure unresolved water intrusion, and a deductible does not create coverage for an excluded source.

When handling a suspected water-backup loss, the guide instructs intake within **60 days after discovery**, reasonable mitigation, evidence preservation, source documentation, and contractor or utility findings (Guide **H.4.15–H.4.18**, **H.4.30–H.4.39**). This is internal handling direction; it does not replace or narrow the issued policy’s notice and claim duties. The form separately requires prompt notice and cooperation (HO 01 32, **T.5.2–T.5.8**, **T.8.15–T.8.20**).

For fungi, wet or dry rot, and bacteria, the NC form states that the most payable for all such loss is **$5,000** and that loss is not covered unless coverage is expressly provided (HO 01 32, **T.8.8–T.8.10**). This is contract language, not an appetite threshold. The North Carolina bulletin requires a clear and conspicuous disclosure when the policy contains the limitation, including the statement, “The most we will pay is $5,000 (five thousand dollars)” (NCDOI-2018-03, **B.2.1–B.2.15**). The disclosure obligation applies to applicable new business, renewal, endorsement, and replacement transactions and requires records of the version delivered (Bulletin **B.2.16–B.2.25**).

Internal underwriting guidance **constrains when or how a fungi-related form or treatment is attached**; it does not add, remove, or reinterpret coverage. Keep the bulletin disclosure and the contract form aligned, and follow [Fungi and bacteria](../../coverage/perils/fungi-and-bacteria.md) for the coverage topic. For state-specific context, see [North Carolina state overlay](../../state-overlays/north-carolina.md).

## Occupancy, use, and loss history

Confirm that the named insured’s interest, residency, property control, and actual use match the submission. Owner-occupied primary residence is the normal fit. Seasonal or secondary residences may be considered only when access, maintenance, monitoring, and emergency response are supportable. Refer vacancy, unoccupancy, unclear ownership, short-term lodging, substantial or ongoing rental use, business or public-facing activity, care services, agricultural use, and active construction or major renovation (Guide **H.1.5–H.1.6**, **H.1.24–H.1.28**, **H.1.45–H.1.47**, **H.7.12–H.7.15**, **H.7.23**; Manual **550.C–550.K**, **550.T–550.U**).

Review loss history before binding and at renewal. The NC guide’s quantitative referral trigger is **2 paid property claims in the prior 3 years** (Guide **H.5.3**). Separately refer any loss with an unclear cause, incomplete or temporary repair, recurring water or roof condition, unresolved fire or liability hazard, repeated inquiries connected to the same condition, or an application discrepancy; paid status alone does not clear the underlying exposure (Guide **H.5.6–H.5.22**, **H.5.25–H.5.30**; Manual **550.AF–550.AJ**).

A referral is an underwriting review, not an acceptance or declination. Submit the loss date, cause, payment status, damaged property, repair evidence, current condition, applicant explanation, discrepancies, and available photographs or inspections. Do not bind until the referral disposition is recorded, and re-refer when material facts change (Guide **H.5.23–H.5.28**, **H.7.32–H.7.40**; Manual **300.X–300.Y**, **300.BG**).

## Referral and authority controls

Hold and refer when any of these remains unresolved:

- Coverage A exceeds **$700,000**, the effective date or insured interest is unclear, or the transaction would split or sequence exposure to avoid review (Manual **550.A**, **300.E**, **300.H**, **300.BC**).
- The property is vacant, unoccupied, used for business, short-term lodging, care, agriculture, or major construction, or the occupancy description conflicts across sources (Manual **550.E–550.K**, **300.I**, **300.AK**, **300.AM**, **300.AP**).
- The dwelling has unrepaired structural, fire, wind, hail, roof, water, moisture, foundation, settlement, drainage, electrical, plumbing, heating, or other unsafe conditions (Manual **550.L–550.S**, **550.AQ–550.AV**; Guide **H.1.7–H.1.14**, **H.2.6**, **H.3.15**, **H.4.19**, **H.7.23–H.7.24**).
- Loss information is incomplete, unavailable, inconsistent, or indicates repeated or unresolved exposure; prior cancellation, nonrenewal, refusal, or restriction is unexplained (Manual **550.AE–550.AJ**; Guide **H.5.4–H.5.5**, **H.5.19–H.5.22**).
- An endorsement, deductible, fungi treatment, or coverage restriction is unsupported, outside normal authority, mismatched to the risk, or requested to cure an ineligible condition (Manual **400.A–400.G**, **400.AE**, **400.AA**, **400.BD**; **410.P**, **410.Q**).
- Material misrepresentation, concealment, altered information, legal or regulatory concern, or an unusual risk is suspected (Guide **H.7.42–H.7.46**; Manual **300.AI–300.AJ**, **550.Z**, **550.CB**).

A pending referral is not approval. Do not rely on verbal or unrecorded approval, and bind a referred risk only within the recorded approved terms and conditions (Manual **300.X–300.Z**, **300.Y**; Guide **H.7.32–H.7.40**). For broader property and water investigation practices, see [Property and water risk](../manual/property-and-water-risk.md) and [State exceptions](../manual/state-exceptions.md).

## Handling and form boundaries

The guide includes operational handling direction as well as appetite rules. Keep the two functions distinct:

- Open the claim record promptly, capture reported facts without editorializing, verify the person seeking information, and explain that early coverage discussion remains subject to investigation and policy terms (Guide **H.6.1–H.6.5**).
- Begin reasonable mitigation within **7 days after discovery of damage** when circumstances allow; authorize only reasonable emergency measures, preserve damaged property when practical, and distinguish temporary protection from permanent repair (Guide **H.6.6–H.6.8**, **H.6.17–H.6.19**).
- Document cause, affected areas, deterioration, weather, water path, photographs, estimates, deductible, reserves, communications, proof of loss, and material discrepancies. Escalate unclear coverage, compliance concerns, suspected misrepresentation, and significant disputes (Guide **H.6.10–H.6.18**, **H.6.20–H.6.29**, **H.6.41–H.6.54**).
- The form’s claim provisions require acknowledgment within **30 days** after receipt, acceptance or rejection within **30 business days** after requested items needed for determination are received, and payment of an accepted claim within **30 business days** after payment becomes due (HO 01 32, **T.5.3**, **T.5.28**, **T.5.32**). These are contract obligations and insurer handling requirements, not underwriting authority limits.

Before binding or renewal, review each requested endorsement, match it to the insured, location, property, risk condition, and effective date, and retain the rationale and authority. Water-related forms require water-source and drainage review; roof-related forms require acceptable roof condition; mold-related treatment requires review of the fungi aggregate; and an inspection used for endorsement attachment is treated as valid for **6 months** under Manual **400.M–400.P**, **400.AE**, and **400.AN**. These controls constrain whether or when a form is attached; they do not amend the form or change coverage.

The bulletin and form remain separate sources: the bulletin controls the required fungi disclosure presentation, while HO 01 32 controls the contractual fungi limit, wind and hail deductible mechanics, claim duties, and claim timing. Where an underwriting note, form attachment, bulletin disclosure, or policy text appears inconsistent, stop and refer rather than resolving the conflict through a file note (Manual **400.AS**, **400.BI**; Guide **H.0.9**, **H.0.19**).

## File standard

The file must allow another authorized reviewer to reconstruct what was known and why the action was taken. Record:

- the source and date of material facts, including inspection, photographs, roof age, occupancy, ownership, use, loss history, water conditions, protective features, and valuation (Manual **610.A–610.E**, **610.J–610.O**, **610.AA–610.AE**);
- the eligibility finding, Coverage A, selected deductible, effective date, authority level, endorsement or restriction, and any unresolved limitation (Guide **H.7.1–H.7.11**, **H.7.29–H.7.41**; Manual **610.F–610.I**, **610.AG**, **610.AL–610.AX**);
- each referral trigger, requested information, approval authority, exact approved terms, conditions, and final disposition (Manual **100.W–100.Z**, **610.G–610.H**, **610.S**, **610.AP**); and
- completion evidence for corrective requirements. Do not close a condition from an unsupported verbal assurance, and reassess when material information changes before issuance (Manual **600.AR–600.AX**, **610.AI**, **300.BG**, **610.Q**).

This page constrains how the carrier evaluates and attaches North Carolina homeowners coverage; it does not change coverage. Coverage, exclusions, deductibles, conditions, claim duties, regulatory notices, and contractual limits must be determined from the applicable issued policy, endorsement, bulletin, and filed materials.
