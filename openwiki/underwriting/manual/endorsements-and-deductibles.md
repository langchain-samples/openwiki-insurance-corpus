---
type: underwriting-guidance
title: Endorsement Attachment and Deductible Rules
description: Underwriting controls for deciding whether an endorsement may be attached, matching it to the correct insured, location, and property, and selecting or referring deductible treatment. Separates internal attachment guidance from the contract meaning of water, roof, and wind or hail endorsements.
tags: [underwriting, endorsements, deductibles, water-backup, roof, referrals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-6a71dbfe57881e21b8a0e5ea
    resource: repo://forms/HO/MS/HO-04-90/2027-01.md
  - id: openwiki-source-5802aac0ff04777c19a4717f
    resource: repo://forms/HO/MS/HO-23-74/2025-05.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Endorsement Attachment and Deductible Rules

## Scope and governing boundary

This page is internal **underwriting guidance**, not policy language. The attachment controls constrain when staff may use an approved form; they never modify, broaden, restrict, or interpret coverage. The applicable policy and endorsement control the contract meaning. The authority guide likewise says its guidance is not part of a policy contract and cannot expand contractual coverage. See [Binding Authority and Exceptions, H.0.1–H.0.6](../../../guidelines/authority/binding-authority.md#L9-L19).

The material controls are **Rule 400 — Endorsement Attachment Rules** and **Rule 410 — Deductible Options**. Use this page with the [underwriting manual](../../../manuals/underwriting/manual.md#L5089-L5109), the [editions and state attachments](../../policy-assembly/editions-and-state-attachments.md), and [authority referrals and clearance](authority-referrals-and-clearance.md). For claim-side context, see [Water Backup](../../coverage/perils/water-backup.md), [Wind and Hail Deductibles](../../coverage/perils/wind-hail-deductibles.md), and [Roof Settlement](../../coverage/settlement/roof-settlement.md).

## Attachment decision

Review every requested endorsement before binding or renewal. Attach it only when the risk is eligible, the facts support the requested coverage, and the request does not conflict with the underwriting decision. If eligibility is uncertain, required information is incomplete or conflicting, or a material condition remains unresolved, suspend attachment and refer rather than assuming that the form will cure the problem. These are internal processing controls, not coverage changes. The baseline is Rule 400.A–400.G: support the attachment with current risk facts, resolve unclear requests, confirm eligibility, and do not use an endorsement as a workaround for an ineligible risk ([Rule 400.A–400.G](../../../manuals/underwriting/manual.md#L5091-L5131)).

Match the endorsement to all three of these dimensions before issuance:

1. **Named insured and interest.** Verify ownership, occupancy, use, and insurable interest for property-related requests.
2. **Location.** Confirm that the location data is complete and identifies the exposure receiving the endorsement.
3. **Insured property.** Confirm that the described building, structure, roof, contents, or other property is the property addressed by the request.

Do not attach a form to an unrelated exposure. Record the insured interest, matched exposure, location information, eligibility basis, and any correction made before issuance. This is the Rule 400.C–400.J matching and information control ([Rule 400.C–400.J](../../../manuals/underwriting/manual.md#L5103-L5149)).

Before processing, also check that:

- the endorsement wording matches the requested coverage intent and does not create an unintended grant;
- the form does not duplicate existing coverage;
- the effective date matches the transaction and is not being used retroactively to address a known loss;
- the final endorsement set matches the approved underwriting disposition; and
- post-processing review confirms that the intended change appears correctly.

Those controls come from Rule 400.G, 400.Z, 400.AB, 400.AS, 400.AZ, and 400.BG ([attachment wording and processing controls](../../../manuals/underwriting/manual.md#L5121-L5131), [duplicate and effective-date controls](../../../manuals/underwriting/manual.md#L5241-L5255), [final-set verification](../../../manuals/underwriting/manual.md#L5355-L5367), and [post-processing and final-set review](../../../manuals/underwriting/manual.md#L5397-L5443)).

```mermaid
flowchart TD
    A["Receive endorsement request"] --> B["Verify insured, location, and property"]
    B --> C{"Complete and consistent facts?"}
    C -->|No| R["Suspend and refer"]
    C -->|Yes| D{"Eligible and current risk supports form?"}
    D -->|No or uncertain| R
    D -->|Yes| E{"Water or roof condition requires review?"}
    E -->|Yes| F["Evaluate condition and required controls"]
    E -->|No| G{"Deductible selected and authorized?"}
    F -->|Unresolved| R
    F -->|Resolved| G
    G -->|No| R
    G -->|Yes| H["Attach through approved controls"]
    H --> I["Verify final endorsement set and document"]
```

*This flow shows the internal decision path; it does not determine contractual coverage.*

## Water-related endorsements

For a water-related endorsement, evaluate water sources, drainage, plumbing condition, and any prior or active water intrusion before attachment. Refer unresolved water-intrusion concerns, deterioration, active leakage, repeated drainage or sewer concerns, or a condition that makes eligibility uncertain. Record the water and drainage conditions, plumbing condition, identified concern, action taken, and referral disposition. Rule 400.M requires water-source and drainage review; Rule 400.N addresses repeated drainage or sewer concerns; and Rule 400.O requires plumbing review before endorsements affected by water discharge exposure ([Rule 400.M–400.O](../../../manuals/underwriting/manual.md#L5163-L5181)).

The underwriting manual adds practical property controls: identify all water sources; do not bind with active leakage, moisture staining, mold evidence, or wet building materials; evaluate below-grade areas, grading, roof runoff, plumbing materials, appliances, shutoffs, occupancy, and prior water claims; and document corrective action. These controls are especially important when the endorsement depends on drainage, sewer, sump, or plumbing conditions ([water and plumbing controls](../../../manuals/underwriting/manual.md#L2610-L2690)). A deductible or sublimit is not a substitute for correcting an unacceptable physical condition ([Rule 410.Q](../../../manuals/underwriting/manual.md#L5521-L5529)).

### Contract meaning: HO 04 90 water backup

The Mississippi HO-04-90 2027-01 form is effective only when attached and applies only as stated in the endorsement. It defines **Water Backup** as water backing up through a sewer or drain and **Sump Discharge or Overflow** as water discharging or overflowing from a sump, sump pump, or related equipment. It covers direct physical loss to insured property from those defined causes, subject to the endorsement’s limits, exclusions, and conditions ([HO-04-90 W.1–W.14](../../../forms/HO/MS/HO-04-90/2027-01.md#L1-L89)). It excludes flood and surface water that has not backed up through a sewer or drain, and it imposes maintenance, mitigation, notice, evidence-preservation, and documentation duties ([HO-04-90 W.15–W.29](../../../forms/HO/MS/HO-04-90/2027-01.md#L90-L145)).

Therefore, attachment review must identify the intended water source; it must not represent the form as general flood, seepage, plumbing, or all-water coverage. The form’s contract meaning comes from HO-04-90, while the decision to attach it comes from Rule 400 and the applicable authority. For a requested water-backup limit above **$25,000**, refer and do not issue the requested limit without authorized approval. Apply only the backup deductible available for the risk and approved by underwriting; do not alter it without authorization ([Rules 220.V–220.X](../../../manuals/underwriting/manual.md#L2731-L2765)).

## Roof-related endorsements

Before attaching an endorsement affected by weather-related property damage, confirm that roof condition supports the request. Refer unresolved deterioration, active leakage, unidentified roof-defect water damage, a roof near the end of its useful condition, an inferior connected roof section, or any condition that creates doubt about the roof’s ability to shed water or withstand ordinary weather. Do not treat the absence of visible damage as conclusive. Use interior, exterior, maintenance, inspection, and repair information together; accept completed qualified repairs only when the evidence reasonably addresses the concern. Document the observed condition, evidence, corrective action, and referral or exception basis ([roof authority controls H.2.41–H.2.60](../../../guidelines/authority/binding-authority.md#L236-L295)).

For wind or hail-related treatment, inspect the property-specific evidence. A wind-mitigation inspection must match the insured location and building; conflicting or incomplete inspection, application, photograph, roof, attachment, or opening-protection information requires clarification or referral. Do not bind while required wind-related information is outstanding, and document the reason for every referral and the information sent for review ([wind and hail authority controls H.3.1–H.3.37](../../../guidelines/authority/binding-authority.md#L296-L365)).

### Contract meaning: HO 23 74 roof settlement

The Mississippi HO-23-74 2025-05 form is a roof-surfacing loss-settlement endorsement, not a blanket roof-condition grant. It applies to covered loss involving roof surfacing, retains the policy’s other terms, and says it does not create coverage for an otherwise noncovered loss ([HO-23-74 preamble](../../../forms/HO/MS/HO-23-74/2025-05.md#L1-L63)). For roof surfacing with a roof age of **12 years or greater**, the form settles the covered loss on an **actual cash value** basis, whether or not the insured repairs or replaces it; it determines age from reliable evidence such as installation records, permits, invoices, inspections, photographs, or statements ([HO-23-74 W.1–W.8](../../../forms/HO/MS/HO-23-74/2025-05.md#L71-L119)). The form also applies the policy deductible and requires reasonable documentation when repair or replacement cost is material ([HO-23-74 W.19–W.20 and W.44–W.45](../../../forms/HO/MS/HO-23-74/2025-05.md#L113-L119), [#L198-L218](../../../forms/HO/MS/HO-23-74/2025-05.md#L198-L218)).

The internal attachment control therefore asks whether the current roof is eligible and whether the approved settlement treatment is correctly attached; it does not change the form’s ACV terms or decide whether a particular loss is covered.

## Deductible selection and thresholds

Apply Rule 410 before releasing the risk for issuance:

- The Section I all-other-perils deductible must be at least **$500**.
- Use only an available option supported by the risk characteristics and applicable coverage part.
- Do not infer a deductible that is not shown, substitute an unauthorized option, or combine terms from separate proposals.
- Reconcile the application, quote, rating information, declarations or issuance instructions, and final endorsement set.
- Refer conflicting, ambiguous, unavailable, manuscript, unsuitable, retroactive, post-loss, or otherwise exceptional deductible requests.
- Review the deductible for consistency with occupancy, construction, protection, property condition, location, prior losses, and material exposure changes.
- Complete the review before issuance and retain the basis, communications, authorization, and final selection in the underwriting file.

These controls are Rule 410.A–410.P and 410.R–410.BI ([deductible floor and selection](../../../manuals/underwriting/manual.md#L5459-L5499), [risk fit and exception controls](../../../manuals/underwriting/manual.md#L5501-L5577), and [issuance, change, referral, and record controls](../../../manuals/underwriting/manual.md#L5579-L5823)). A deductible cannot offset an unacceptable property condition or replace a required risk control ([Rule 410.Q and 410.BA](../../../manuals/underwriting/manual.md#L5521-L5529), [#L5771-L5777](../../../manuals/underwriting/manual.md#L5771-L5777)).

### State and form-specific contract thresholds

Do not generalize a form’s threshold across states or editions. Confirm the applicable edition and the values shown in the policy records.

| Form and edition | Contract meaning relevant to underwriting review |
|---|---|
| **HO 01 09 Florida, 2023-07** | The windstorm and hail deductible has a **2% minimum** and **15% maximum**; it applies to otherwise covered windstorm or hail loss and separately from other deductibles ([HO-01-09 T.1–T.6](../../../forms/HO/FL/HO-01-09/2023-07.md#L57-L69)). The endorsement’s scope section says it is attached to and forms part of the Florida policy, changes the policy only to the stated extent, and does not broaden coverage beyond its express terms ([HO-01-09 T.0](../../../forms/HO/FL/HO-01-09/2023-07.md#L9-L31)). |
| **HO 01 45 Texas, 2022-01** | The windstorm and hail deductible shown in the Declarations must be **at least 1% and no more than 10%**. It is calculated using the applicable limit for the damaged property, and the endorsement applies it separately from other deductibles ([HO-01-45 T.1–T.7](../../../forms/HO/TX/HO-01-45/2022-01.md#L59-L75)). |
| **HO 04 90 Mississippi, 2027-01** | Water-backup contract coverage is limited to the defined Water Backup and Sump Discharge or Overflow causes described above; attachment is a prerequisite but does not itself establish a separate contract or broader coverage ([HO-04-90 W.1–W.13](../../../forms/HO/MS/HO-04-90/2027-01.md#L1-L75)). |
| **HO 23 74 Mississippi, 2025-05** | Covered roof surfacing loss is settled on ACV when the damaged roof surfacing is at least 12 years old, subject to the endorsement and policy terms ([HO-23-74 W.1–W.8](../../../forms/HO/MS/HO-23-74/2025-05.md#L71-L119)). |

## Referral, hold, and documentation controls

Refer rather than bind when eligibility, matching, condition, deductible authority, or required evidence remains unresolved. A required referral must be completed before binding; do not issue, reinstate, amend, or use wording changes to avoid the referral. The authority guide requires referral for facts outside the expected profile and says the file must document the facts supporting an exception ([H.0.3–H.0.16](../../../guidelines/authority/binding-authority.md#L11-L35)). For prior-loss concerns, do not bind while a required referral is pending; present the loss cause, current status, corrective action, and recurrence concerns plainly ([H.5.1–H.5.17](../../../guidelines/authority/binding-authority.md#L445-L465)).

At minimum, the underwriting file should show:

- the request source and requested form, edition, state, and effective transaction;
- named insured, insured interest, location, and property matched;
- current eligibility facts and the water, plumbing, roof, occupancy, protection, and prior-loss evidence reviewed;
- the coverage intent and why the selected form addresses it without being used as an eligibility workaround;
- deductible selected, applicable coverage part, threshold or ceiling checked, and authorization for any exception;
- each clarification, referral reason, information provided, authority response, and final disposition; and
- the post-processing check that the final endorsement set and rating or issuance records match the approved decision.

Rule 400.BH requires a clear record for every attachment, revision, or removal, including facts, rationale, and authority; Rule 400.BI requires authorized direction before issuing an unaddressed endorsement issue ([Rule 400.BH–400.BI](../../../manuals/underwriting/manual.md#L5445-L5451)). Rule 410.BH–410.BI likewise requires support for the deductible decision and completion of review before issuance ([Rule 410.BH–410.BI](../../../manuals/underwriting/manual.md#L5813-L5823)).

### Quick release check

Before binding or releasing a policy change, confirm:

- [ ] The requested endorsement is the approved state and edition.
- [ ] Named insured, location, and insured property match the request.
- [ ] Current facts establish eligibility; no unresolved water, plumbing, roof, loss, occupancy, or protection issue remains.
- [ ] Any required referral is approved and documented; no pending referral is being bound.
- [ ] The deductible is available, clear, shown in the rating or issuance record, authorized, and consistent with the applicable coverage part.
- [ ] The final endorsement set implements the approved underwriting decision without changing contract meaning.
- [ ] The file contains the facts, rationale, authority, communications, and post-processing verification.
