---
type: underwriting-guidance
title: Eligibility and Product-Line Selection
description: Manual pre-bind guidance for choosing among HO-3, HO-4, HO-5, HO-6, and DP-3 based on occupancy, property, insurable interest, limits, and risk conditions. Separates internal eligibility and referral decisions from the coverage provided by the issued policy wording.
tags: [underwriting, eligibility, product-selection, homeowners, dwelling-property]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-ea6397bf6ad5bac1c652ab3a
    resource: repo://forms/HO/MS/HO-4/2021-10.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-8460fe3c58470ce6ec8d9b51
    resource: repo://training/choosing-the-governing-edition.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---

# Eligibility and Product-Line Selection

## Scope and operating boundary

This page is a product-selection aid for personal-lines underwriting. It does not grant, remove, or interpret coverage. Under **Rule 100**, the Manual is internal carrier direction for acceptance, referral, and file handling; apply it within delegated authority, before binding, and document the basis for the action (**100.A, 100.C, 100.D, 100.E**). Do not bind a risk that requires referral, and refer risks outside binding authority (**100.F**). Verify material risk characteristics and refer material uncertainty, incomplete information, adverse conditions outside normal tolerance, or unusual personal-lines features (**100.H–100.K, 100.S, 100.AI**). Record the decision, rationale, authority, and referral outcome contemporaneously (**100.V–100.X**).

The Manual is not applicant-facing language (**100.B**), and it cannot be used to promise an exception or coverage outcome (**100.N, 100.AV**). Apply eligibility direction consistently; exceptions require authorized approval (**100.M, 100.Y–100.Z**).

**Line-addressable rule sources:** [Rule 100, lines 13–314](../../../manuals/underwriting/manual.md#L13-L314); [Rule 110, lines 315–724](../../../manuals/underwriting/manual.md#L315-L724); [Rule 120, lines 725–1074](../../../manuals/underwriting/manual.md#L725-L1074); [Rule 130, lines 1075–1292](../../../manuals/underwriting/manual.md#L1075-L1292); [Rule 140, lines 1293–1618](../../../manuals/underwriting/manual.md#L1293-L1618); [Rule 150, lines 1619–1977](../../../manuals/underwriting/manual.md#L1619-L1977).

> **Selection is not coverage.** The rules below answer “does this risk fit this product, and can it be bound here?” The chosen policy contract answers “what does the issued policy cover, for which property, causes of loss, limits, exclusions, conditions, and duties?” Rule 100.D expressly prohibits using the Manual to alter coverage. For contract questions, identify the governing edition in the issued policy record, then read the declarations and endorsements with that edition. The training guidance warns that a title, quote, specimen, system entry, or underwriting note does not replace the issued wording ([governing-edition training](../../../training/choosing-the-governing-edition.md#L11-L22)).

## Product-line decision flow

```mermaid
flowchart TD
    Start["Describe the actual risk"] --> Interest{"Insurable interest and location clear?"}
    Interest -->|"No"| Refer["Refer or decline under applicable rule"]
    Interest -->|"Yes"| Occupancy{"What is the principal occupancy?"}
    Occupancy -->|"Owner residence"| Owned{"Detached dwelling or condominium unit?"}
    Occupancy -->|"Tenant residence"| HO4["Evaluate HO-4 under Rule 130"]
    Occupancy -->|"Dwelling property with lawful residential use"| DP3["Evaluate DP-3 under Rule 150"]
    Occupancy -->|"Transient, lodging, business, agricultural, or unclear"| Refer
    Owned -->|"Condominium unit"| HO6["Evaluate HO-6 under Rule 140"]
    Owned -->|"Detached dwelling"| Form{"HO-3 or HO-5 fit?"}
    Form -->|"HO-3 limits and risk fit"| HO3["Evaluate HO-3 under Rule 110"]
    Form -->|"HO-5 limits and risk fit"| HO5["Evaluate HO-5 under Rule 120"]
    Form -->|"Neither or uncertain"| Refer
    HO3 --> Review["Verify rule conditions, authority, and documentation"]
    HO4 --> Review
    HO5 --> Review
    HO6 --> Review
    DP3 --> Review
    Review -->|"All conditions met"| Bind["Bind only within authority"]
    Review -->|"Any referral trigger or unresolved material fact"| Refer
```

*This flow summarizes the Manual’s product-fit and referral sequence; it does not determine contract coverage.*

Use the product descriptions below as a screening sequence, not as permission to force a risk into a requested line. A risk that crosses a mandatory referral or decline boundary stays out of straight-through binding until the required authority resolves it.

## Product-fit boundaries

### HO-3 — owner-occupied detached dwelling (Rule 110)

Use HO-3 as the starting product for an **owner-occupied dwelling used as the insured’s residence**. Rule 110 requires Coverage A of at least **$150,000** (**110.A**) and refers limits above **$1,500,000** (**110.B**) and protection class above **8** (**110.C**). Tenant, roomer, or boarder occupancy is a referral (**110.D–110.E**); so are short-term lodging, commercial activity, manufacturing, repair, storage, or processing at the premises (**110.G–110.I**). Unlawful occupancy or property use is a decline (**110.J**).

The dwelling must be maintained in sound condition (**110.K**). Refer visible roof deterioration or active leakage (**110.L**), structural movement or foundation distress (**110.M**), damaged exterior or exposed openings (**110.N**), unrepaired loss damage (**110.O**), material renovation or reconstruction (**110.P**), unsafe or unusual construction features (**110.Q, 110.BN**), electrical or heating hazards (**110.R–110.U**), plumbing, sewer, drainage, mold, or moisture concerns (**110.W–110.Z**), and material site, access, vegetation, recreational, animal, or security hazards (**110.AA–110.AP**).

Also verify reliable utilities (**110.AQ**), material ownership and insurable interest (**110.BA–110.BC**), occupancy pattern (**110.BD–110.BE**), prior insurance and legal issues (**110.BG–110.BI**), valuation and the eighty-percent condition (**110.BJ–110.BK**), and unusual or specialized construction/features (**110.BL–110.BO**). Decline when material underwriting information cannot be verified (**110.AX**) or the risk does not meet carrier eligibility (**110.BP**).

The current HO-3 form itself describes Coverage A for the dwelling at the residence premises and principally residential use, while its agreement says coverage applies only as stated in the policy ([HO-3 2024-03](../../../forms/HO/MS/HO-3/2024-03.md#agr--agreement)). Those are contract provisions to read after line selection, not substitutes for Rule 110.

### HO-5 — higher-value comprehensive owner-occupied dwelling (Rule 120)

Use HO-5 only when the risk meets the more restrictive comprehensive-form screen. Rule 120 requires Coverage A of at least **$300,000** and declines submissions below that floor (**120.A**); Coverage A must not exceed **$2,500,000**, with higher submissions referred (**120.B**); and protection class must not exceed **6**, with out-of-range risks referred (**120.C**). The dwelling must be owner-occupied and used as the insured location (**120.D**).

Rental or short-term guest use, vacancy, construction, major renovation, unrepaired damage, roof deterioration, repeated water intrusion, structural movement, unsafe electrical or heating conditions, solid-fuel heating, fuel-storage concerns, business or agricultural activity, livestock, aggressive animals, pools, trampolines, material recreational liability, and relevant liability or property-loss histories are referral triggers under **120.E–120.Z**. Open claims, material misrepresentation, prior cancellation/nonrenewal, unexplained coverage lapse, unresolved carrier concerns, unverified protective devices, poor maintenance, plumbing or drainage defects, hazardous trees, unsafe access, and unverified location or construction information remain referral triggers under **120.AD–120.AV**.

The rule also requires review of the relationship between dwelling and contents limits, jewelry and scheduled-property exposure, collections, firearms storage, inspection findings, incomplete information, and conflicting statements (**120.AX–120.BE**). A risk that does not satisfy comprehensive eligibility is declined; borderline risks go to underwriting authority review (**120.BF**).

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-5/2022-06.md#i.a--coverage-a--dwelling] heading anchor "i.a--coverage-a--dwelling" does not exist in "../../../forms/HO/MS/HO-5/2022-06.md". Fix the href or restore the target, then delete this comment. -->
The current HO-5 form contains Coverage A dwelling provisions and separate perils, exclusions, conditions, liability, and personal-property sections ([HO-5 2022-06](../../../forms/HO/MS/HO-5/2022-06.md#i.a--coverage-a--dwelling)). Those provisions describe the contract selected; they do not turn a Rule 120 referral into an eligible risk.

### HO-4 — tenant contents (Rule 130)

Use HO-4 for a **tenant-occupied private residence** where the applicant has an insurable interest in the contents at the described location (**130.A–130.B**). Rule 130 refers protection class above **9** (**130.C**) and requires an identifiable complete address (**130.D**). Vacancy is a decline, and primary-residence tenant occupancy must be established (**130.E–130.F**).

Refer unlawful use or material occupancy misrepresentation (**130.G**); undisclosed roomers, boarders, shared occupancy, or subletting (**130.H–130.I**); material business property, visitors, operations, or care activity (**130.J–130.K**); unacceptable animal history (**130.L**); prior carrier action or recurring loss concerns (**130.M–130.O**); unclear, unusual, commercial, or specialized contents (**130.P–130.R**); unsuitable Coverage D or association-assessment relationships (**130.S–130.U**); construction, unrepaired damage, water or moisture, unsafe systems, unusual heat sources, restricted access, catastrophe, or security concerns (**130.V–130.AC**); incomplete binding information, identity/occupancy/prior-insurance discrepancies, nonresident named insureds, nonindividual ownership, conflicting evidence, or suspected fraud (**130.AD–130.AI**). Bind only after the overall tenant-contents appetite is satisfied (**130.AJ**).

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-4/2021-10.md#i.a--coverage-a--not-provided] heading anchor "i.a--coverage-a--not-provided" does not exist in "../../../forms/HO/MS/HO-4/2021-10.md". Fix the href or restore the target, then delete this comment. -->
HO-4 is not a dwelling-limit product: its current form labels **Coverage A as not provided** and separately provides Coverage C for personal property ([HO-4 2021-10](../../../forms/HO/MS/HO-4/2021-10.md#i.a--coverage-a--not-provided)). That contract distinction supports the line-selection boundary but does not by itself establish eligibility.

### HO-6 — condominium unit-owner residence (Rule 140)

Use HO-6 for a **legally established condominium unit used as a private residence by the named insured**. Rule 140 requires Coverage A from **$5,000 through $250,000** (**140.A**), an insurable interest (**140.B**), private residential use (**140.C**), and a completed residential structure (**140.K**). Confirm the condominium status and address (**140.I, 140.AH**).

Refer business or transient rental use, nonresident occupancy without regular residential use, regular public access, cooperative/stock/leasehold or similar non-condominium interests, substantial renovation or reconstruction, active construction without regular occupancy, unrepaired damage, unsafe conditions, structural or moisture problems, unsafe systems, solid-fuel heating, and relevant prior losses (**140.D–140.O, 140.V–140.AD**). Before selecting Coverage A, confirm the association’s master property coverage and the unit owner’s repair responsibility under governing documents (**140.P–140.T**). Refer unavailable, disputed, or materially limited master coverage or a limit inconsistent with that responsibility (**140.Q, 140.T**).

Continue screening for code enforcement, building vacancy or structural repairs, repeated building losses, impaired fire protection, restricted emergency access, association litigation or financial distress, assessment exposure, association-owned or another unit owner’s property, unusual personal property, hazardous materials, business storage, unusual delivery activity, and unlawful use (**140.U, 140.AJ–140.AZ**). Material misdescription is a decline (**140.BA**); record the final decision before issuing or changing coverage (**140.BB**).

<!-- openwiki: broken internal link [../../../forms/HO/MS/HO-6/2023-02.md#i.a--coverage-a--dwelling] heading anchor "i.a--coverage-a--dwelling" does not exist in "../../../forms/HO/MS/HO-6/2023-02.md". Fix the href or restore the target, then delete this comment. -->
The current HO-6 form’s Coverage A addresses building property the unit owner owns or is legally responsible for, including governing-document responsibility and a stated default limit ([HO-6 2023-02](../../../forms/HO/MS/HO-6/2023-02.md#i.a--coverage-a--dwelling)). Those are contract terms and valuation context; they do not replace the Rule 140 master-policy and eligibility review.

### DP-3 — dwelling property with lawful residential occupancy (Rule 150)

Use DP-3 where the exposure is a dwelling property with **lawful residential occupancy**, an applicant with an insurable interest, and a supportable dwelling risk. Rule 150 requires lawful residential occupancy and referral when occupancy is unclear (**150.A**), an insurable interest (**150.B**), and a lawful, accessible location (**150.C**). The dwelling must be of sound construction and serviceable condition (**150.D**), with Coverage A at least **$75,000** (**150.E**) and referral approval required above **$750,000** (**150.F**). A supportable replacement-cost estimate is required (**150.G**).

Refer deferred maintenance, roof damage or leakage, foundation or drainage concerns, electrical hazards, unreliable or temporary heat, plumbing defects, vacancy or inadequate care, seasonal/intermittent unmonitored occupancy, renovation or substantial repair, unrepaired fire or water damage, mold or unresolved moisture, adverse loss patterns, open/disputed claims, impaired protection, restricted access, wildfire/vegetation, coastal, flood/drainage, earth movement, mining or excavation exposures (**150.H–150.AD**). Business, professional-service, agricultural, transient, lodging, boarder, or nonhousehold use is a referral boundary (**150.AE–150.AI**); damaged or nonresidential detached structures and hazardous storage are also referred (**150.AJ–150.AL**).

Refer code or ordinance concerns, historic or specialized construction, shared responsibility, manufactured/modular/nontraditional construction, construction awaiting completion, estates/trusts with unclear authority, title or transfer disputes, foreclosure or uncertain control, and property-condition issues associated with financial distress (**150.AM–150.AW**). Require inspection or current photographs when condition, occupancy, or use is not established; resolve discrepancies among application, inspection, valuation, and loss information before binding (**150.AX–150.BA**). Suspected concealment or false statements, risks outside authority, coverage/property misalignment, unsupported valuation, and unsupported additional-living-expense limits require referral (**150.BA–150.BE**).

<!-- openwiki: broken internal link [../../../forms/DP/MS/DP-3/2026-01.md#i.a--coverage-a--dwelling] heading anchor "i.a--coverage-a--dwelling" does not exist in "../../../forms/DP/MS/DP-3/2026-01.md". Fix the href or restore the target, then delete this comment. -->
The current DP-3 form describes Coverage A for the described dwelling and principally private-residential use, with its own loss-settlement provisions ([DP-3 2026-01](../../../forms/DP/MS/DP-3/2026-01.md#i.a--coverage-a--dwelling)). Read that issued contract wording after product selection; do not infer that a DP-3 selection covers every use or condition that Rule 150 refers.

## Referral and binding checklist

Before binding or changing a policy:

1. **Identify the actual exposure.** Confirm location, occupancy, ownership/insurable interest, use, construction, condition, protection class, loss history, and requested limits. Do not assume favorable facts (**100.H–100.J, 100.AD, 100.AH**).
2. **Choose the narrowest fitting product line.** Use the product boundaries above: owner-occupied detached dwelling (HO-3 or HO-5), tenant contents (HO-4), condominium unit owner (HO-6), or dwelling property (DP-3). Do not use a line merely to accommodate requested coverage.
3. **Check mandatory thresholds and triggers.** Apply the applicable Rule 110, 120, 130, 140, or 150 limit, occupancy, property, condition, and authority requirements. A referral trigger is not an approval and a decline boundary is not a routine referral.
4. **Resolve material uncertainty.** Obtain reliable information; refer conflicts, missing material information, unusual conditions, adverse conditions beyond tolerance, suspected misrepresentation, or risks outside ordinary personal-lines handling (**100.I, 100.K, 100.AC, 100.AI, 100.S**).
5. **Check authority before binding.** Apply pre-bind review, binding limits, deductible direction, and any authorized approval. Do not split a risk to avoid referral (**100.E–100.G**).
6. **Document the action.** Record the facts reviewed, Manual rule basis, limit and authority, referral reason, response, conditions, and final acceptance, referral, or decline (**100.A, 100.V–100.Y**).

## Contract-reading boundary

After selecting a line, confirm the **governing edition** in the issued policy record. Read the declarations, base form, endorsements, definitions, insuring agreements, exclusions, conditions, and applicable law together. The seed forms show why this matters: HO-4 expressly provides no Coverage A, HO-6 allocates Coverage A around unit-owner responsibility, and the dwelling forms describe different property and residential-use provisions. These observations explain product fit; they are not a promise that a loss is covered.

For an actual coverage question, use the applicable form page and the issued policy materials: [DP-3 form](../../coverage/forms/dp-3.md), [HO-3 form](../../coverage/forms/ho-3.md), [HO-4 form](../../coverage/forms/ho-4.md), [HO-5 form](../../coverage/forms/ho-5.md), and [HO-6 form](../../coverage/forms/ho-6.md). Keep underwriting guidance separate from the chosen policy contract, and refer unresolved coverage concerns for appropriate review under **100.D**.
