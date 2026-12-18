---
type: underwriting-guidance
title: Underwriting State Exceptions
description: Internal underwriting guidance for Florida, Texas, California, New York, Louisiana, North Carolina, Colorado, and Illinois. Summarizes state-specific thresholds, referral triggers, authority controls, disclosure handoffs, and the approved form or bulletin evidence that must support the file.
tags: [underwriting, state-exceptions, referrals, disclosures, authority-controls]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-7dd90be03dbdd65accd7c766
    resource: repo://bulletins/CA/cdi-2022-03-earthquake-offer.md
  - id: openwiki-source-662caafdca8e6cd719c848e2
    resource: repo://bulletins/CO/doi-2022-08-roof-settlement.md
  - id: openwiki-source-cf3bdf4919dc01656b85cad5
    resource: repo://bulletins/FL/oir-2022-01-hurricane-deductible.md
  - id: openwiki-source-6f2e8c6b93df2e40df6addd5
    resource: repo://bulletins/IL/idoi-2017-10-water-backup-disclosure.md
  - id: openwiki-source-53b0fcac982bbc589328cd99
    resource: repo://bulletins/LA/ldi-2020-07-hurricane-deductible.md
  - id: openwiki-source-f746f2b2238c7adabef58c79
    resource: repo://bulletins/NC/ncdoi-2018-03-fungi-disclosure.md
  - id: openwiki-source-68a2db0cd9edccc70901d481
    resource: repo://bulletins/NY/dfs-2016-02-nonrenewal.md
  - id: openwiki-source-38049e374f54d1eb9a15f4ef
    resource: repo://bulletins/TX/b-2021-08-windstorm-deductibles.md
  - id: openwiki-source-e727eafd0d05d9605e658315
    resource: repo://forms/HO/CA/HO-01-04/2021-06.md
  - id: openwiki-source-822f35c9e6943f4967e8b585
    resource: repo://forms/HO/CO/HO-01-05/2022-10.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-0af9506b894fd5b634b6ea44
    resource: repo://forms/HO/IL/HO-01-12/2015-02.md
  - id: openwiki-source-1fa05a0fd929d1f05f011dff
    resource: repo://forms/HO/LA/HO-01-17/2020-09.md
  - id: openwiki-source-a18ccaad3bb970c7f28bf589
    resource: repo://forms/HO/NC/HO-01-32/2018-05.md
  - id: openwiki-source-0d6a76164fce2d196a0998b8
    resource: repo://forms/HO/NY/HO-01-31/2016-04.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Underwriting State Exceptions

## Purpose and control boundary

This page is **underwriting-guidance**, not regulatory text. Rules 500–570 in the Personal Lines Underwriting Manual are internal carrier direction for acceptance, referral, authority, and file handling. They do not change coverage or replace a state bulletin, policy, endorsement, or other approved form. Apply the state rule before binding, document the facts and authority used, and refer an exception rather than promising approval. The manual’s general controls require pre-bind review, prohibit binding a risk that requires referral, require documentation of authority and referral outcomes, and direct that coverage concerns be handled through the appropriate review path (`manuals/underwriting/manual.md#L1-L118`).

The state overlays provide the state-facing navigation and policy assembly context: [California](../../state-overlays/california.md), [Colorado](../../state-overlays/colorado.md), [Florida](../../state-overlays/florida.md), [Illinois](../../state-overlays/illinois.md), [Louisiana](../../state-overlays/louisiana.md), [New York](../../state-overlays/new-york.md), [North Carolina](../../state-overlays/north-carolina.md), and [Texas](../../state-overlays/texas.md). For adverse-action timing and notice handling, also use [Renewal and adverse action](renewal-and-adverse-action.md).

### Operating flow

```mermaid
flowchart TD
    S["Identify state and transaction"] --> V["Verify location occupancy and ownership"]
    V --> T["Apply state threshold and exception rule"]
    T --> D{"Does the risk meet the rule"}
    D -->|"No"| R["Refer decline or obtain approved exception"]
    D -->|"Yes"| A["Check delegated authority and disclosure"]
    A --> C{"Is authority and evidence complete"}
    C -->|"No"| R
    C -->|"Yes"| B["Bind or issue through approved workflow"]
    R --> F["Record facts source authority and disposition"]
    B --> F
```

*This flow shows the internal pre-bind path: state identification, verification, threshold review, referral or authority review, then documented action.*

## State rule matrix

Use the matrix as a routing aid, then read the cited Rule 500–570 paragraphs for the complete requirement. A **refer** instruction is a hold on binding until the stated review is complete; it is not an automatic decline. A **decline** instruction is a hard appetite boundary unless an expressly authorized exception process applies. Do not convert a manual rule into a consumer-facing representation.

| State and manual rule | Internal thresholds and authority controls | Priority referral triggers | Disclosure or form handoff |
| --- | --- | --- | --- |
| **Florida — Rule 500** | Roof inspection at 15+ years; decline at 20+ years. Coverage A must be $200,000–$900,000; line authority ends at $600,000 and senior authority at $900,000. Apply the maximum named-storm deductible when the accepted profile requires it. (`manuals/underwriting/manual.md#L5825-L5887`, `#L6040-L6161`) | Refer roof deterioration, leakage, water or moisture damage, active construction, unsupported roof information, unusual occupancy, unresolved discrepancies, and adverse weather or prior-carrier action. Keep the complete file for accepted, declined, and referred risks. (`manuals/underwriting/manual.md#L5840-L5887`, `#L6089-L6224`) | Florida’s bulletin requires the hurricane deductible to be disclosed before bind or renewal, on the declarations page or a document delivered with it, with acknowledgment where the application selects the deductible. The disclosure must state a 2%–10% named-storm range and preserve a record of the version delivered. (`bulletins/FL/oir-2022-01-hurricane-deductible.md#L82-L110`, `#L137-L158`) Check the Florida amendatory endorsement separately; its 2023-07 form carries a 2%–15% windstorm-and-hail deductible and controls only as a policy term. (`forms/HO/FL/HO-01-09/2023-07.md#L13-L35`, `#L57-L76`) |
| **Texas — Rule 510** | Coverage A up to $800,000 may be bound at line level; $800,000–$1,200,000 requires senior review; over $1,200,000 is decline or referral. Refer water backup above $25,000 and apply the maximum windstorm deductible in seacoast territories. (`manuals/underwriting/manual.md#L6227-L6272`, `#L6415-L6477`) | Verify address, insurable interest, occupancy, roof condition, prior losses, protective devices, coastal territory, and deductible selection. Refer unrepaired roof or wind damage, unresolved water loss, impaired devices, restricted emergency access, and exceptions to deductible treatment. (`manuals/underwriting/manual.md#L6273-L6336`, `#L6400-L6477`) | The Texas bulletin requires separate windstorm and hail deductibles to be described in the policy and communications, with named-storm minimum 1%, hurricane maximum 5%, and seacoast windstorm maximum 10%; an increase in a windstorm deductible requires at least 30 days’ written notice. (`bulletins/TX/b-2021-08-windstorm-deductibles.md#L47-L76`, `#L104-L126`) The Texas HO 01 45 form separately states a 1%–10% windstorm-and-hail range and the policy calculation basis. (`forms/HO/TX/HO-01-45/2022-01.md#L59-L76`) |
| **California — Rule 520** | Bind only within delegated authority; line authority is $1,000,000. Do not issue Coverage A above $2,000,000. Replacement-cost settlement requires a 100% insured-to-value review. Do not waive or negotiate the earthquake deductible without authorized direction. (`manuals/underwriting/manual.md#L6577-L6610`, `#L6754-L6795`) | Verify address, dwelling condition, wildfire indicators, vegetation, access, prior fire or water damage, occupancy, ownership, construction, systems, and mitigation evidence. Refer material discrepancies, open claims, unrepaired damage, unusual construction, and material changes before or after issuance. (`manuals/underwriting/manual.md#L6611-L6685`, `#L6724-L6855`) | The California bulletin requires a written, clear earthquake offer for eligible residential issuance or renewal; it must identify material terms, limits, deductible, premium basis, and limitations, and retain the offer and response. (`bulletins/CA/cdi-2022-03-earthquake-offer.md#L21-L43`, `#L46-L100`) Review the CA HO 01 04 endorsement separately for policy wording; it applies only to California property and states the windstorm-and-hail deductible is determined by the policy. (`forms/HO/CA/HO-01-04/2021-06.md#L13-L33`, `#L59-L80`) |
| **New York — Rule 530** | Coverage A up to $750,000 may be bound; higher requests require referral. Refer any risk with three paid property claims. State exception credits require verified eligibility. (`manuals/underwriting/manual.md#L6855-L6880`) | Refer unresolved damage, vacancy, short-term lodging, business or agricultural activity, hazardous occupancy, unrepaired roof or water intrusion, unsafe systems, structural or access concerns, and conflicting ownership, occupancy, address, inspection, or carrier information. (`manuals/underwriting/manual.md#L6881-L7026`, `#L7087-L7186`) | New York cancellation and nonrenewal notices must distinguish the action, identify the policy and reason, use reliable delivery evidence, and be issued at least 60 days before nonrenewal, 20 days before nonpayment-excluded cancellation, or 15 days before nonpayment cancellation. (`bulletins/NY/dfs-2016-02-nonrenewal.md#L46-L91`, `#L94-L130`, `#L256-L275`) The NY HO 01 31 form is a separate policy-form check; it states its New York scope and a 1%–5% windstorm-and-hail range. (`forms/HO/NY/HO-01-31/2016-04.md#L13-L35`, `#L59-L80`) |
| **Louisiana — Rule 540** | Decline roof age at 20+ years, active water intrusion, and visible roof deterioration affecting weather resistance. Line authority for Coverage A is $500,000; the Coverage A ceiling is $750,000. Refer missing or conflicting roof age and unavailable maximum windstorm-and-hail deductible selection. (`manuals/underwriting/manual.md#L7187-L7244`, `#L7472-L7529`) | Refer unrepaired or repeatedly patched roofs, moisture, structural or exterior damage, vacancy or seasonal occupancy, business or short-term rental use, hazardous animals or recreational features, prior losses, open or incomplete claims, and storm-sensitive submissions outside the named-storm window. (`manuals/underwriting/manual.md#L7245-L7362`, `#L7370-L7529`) | Louisiana’s bulletin requires a clear deductible and named-storm-period notice before bind and at renewal, caps a hurricane deductible at 5%, requires the calculation basis, and requires claim-file documentation when the deductible is applied. (`bulletins/LA/ldi-2020-07-hurricane-deductible.md#L47-L81`, `#L93-L129`) The LA HO 01 17 endorsement separately states a 2%–5% windstorm-and-hail range and the occurrence rules. (`forms/HO/LA/HO-01-17/2020-09.md#L13-L35`, `#L59-L80`) |
| **North Carolina — Rule 550** | Refer Coverage A above $700,000. Require a roof inspection at 18+ years and hold binding pending review. Requests to change the fungi-and-bacteria aggregate or exceed the seacoast deductible ceiling require authority review. (`manuals/underwriting/manual.md#L7531-L7561`, `#L7756-L7788`) | Refer unresolved ownership or occupancy, business, care, rental or lodging use, vacancy, construction, structural or water damage, animal and premises liability hazards, loss or protection discrepancies, coastal and flood indicators, and incomplete material information. (`manuals/underwriting/manual.md#L7562-L7680`, `#L7681-L7859`) | North Carolina’s fungi bulletin requires a conspicuous disclosure and the statement “The most we will pay is $5,000 (five thousand dollars)” for policies containing the limitation; it must accompany new, renewal, replacement, and endorsement transactions. (`bulletins/NC/ncdoi-2018-03-fungi-disclosure.md#L24-L47`, `#L73-L104`) The NC HO 01 32 form separately sets a 1%–5% windstorm-and-hail range and directs claims adjustment under the claims-handling bulletin. (`forms/HO/NC/HO-01-32/2018-05.md#L13-L35`, `#L59-L80`) |
| **Colorado — Rule 560** | Require a roof inspection at 12+ years; decline at 22+ years. Coverage A above $850,000 requires authority referral. Apply the wind deductible ceiling and refer unsupported deductible selections. (`manuals/underwriting/manual.md#L7857-L7897`, `#L8011-L8063`) | Refer wildfire, vegetation, access, hydrant or water-supply concerns, vacancy or seasonal use, short-term rental or business use, animals or recreational features, solid-fuel or electrical hazards, structural movement, unrepaired weather loss, drainage, construction, and unsupported protection or inspection information. (`manuals/underwriting/manual.md#L7898-L8007`, `#L8064-L8218`) | Colorado’s roof-settlement bulletin permits an actual-cash-value roof schedule only when roof age is at least 15 years and requires clear disclosure of the settlement method and affected materials. (`bulletins/CO/doi-2022-08-roof-settlement.md#L21-L43`, `#L79-L101`) The CO HO 01 05 endorsement separately states a 1%–5% windstorm-and-hail range and points to the Colorado hail-deductible bulletin for administration. (`forms/HO/CO/HO-01-05/2022-10.md#L13-L35`, `#L59-L80`) |
| **Illinois — Rule 570** | Do not bind Coverage A above $700,000 without review. Refer water-backup limits above $15,000 and review sewer-backup limits against the premises exposure. Material information that cannot be verified is a decline point. (`manuals/underwriting/manual.md#L8219-L8264`, `#L8274-L8315`) | Refer location, ownership, occupancy, unrepaired water or roof damage, unsafe systems, prior fire, theft, liability or weather losses, vacancy, seasonal or short-term occupancy, business or commercial traffic, undisclosed occupants, security or fire-protection discrepancies, structural or drainage concerns, and unresolved claims or litigation. (`manuals/underwriting/manual.md#L8221-L8315`, `#L8316-L8567`) | Illinois water-backup disclosure must state whether coverage is included, optional, or unavailable, distinguish it from flood and other water damage, disclose the $5,000 maximum, capture selection or rejection, and be provided before purchase and at relevant renewal or endorsement. (`bulletins/IL/idoi-2017-10-water-backup-disclosure.md#L21-L43`, `#L55-L83`) The IL HO 01 12 endorsement is a separate policy-form check; it defines the windstorm-and-hail deductible by covered occurrence and does not replace the water-backup disclosure workflow. (`forms/HO/IL/HO-01-12/2015-02.md#L13-L35`, `#L57-L80`) |

## Transaction controls

1. **Identify and verify.** Determine the state from the verified risk address, then verify occupancy, ownership or insurable interest, material construction facts, and any state-specific territory information. A mailing address is not a substitute for the insured location. If material facts conflict or cannot be verified, hold the transaction and use the state rule’s referral or decline instruction.
2. **Apply the strictest applicable internal control.** Check hard appetite boundaries first, then authority ceilings, then inspection and evidence triggers. Do not split limits, use discretionary pricing to defeat a decline point, or treat a referral as approved authority. The manual expressly requires escalation of risks outside delegated authority and prohibits binding before required review (`manuals/underwriting/manual.md#L22-L42`).
3. **Separate underwriting from policy terms.** The manual controls risk selection and approval. The bulletin controls the cited disclosure or market-conduct expectation. The amendatory form controls the policy term only when it is the approved form attached to the policy. Do not use a form’s deductible wording to infer that a submission is eligible, and do not use an internal rule as a coverage grant.
4. **Complete the disclosure handoff.** At quote, application, issuance, renewal, endorsement, or claim stage as applicable, select the current state disclosure and corresponding approved form. Confirm that the declaration, application, endorsement, customer communication, and system output use consistent terminology. Record the version delivered, delivery method, acknowledgment or selection, and any correction.
5. **Escalate and document.** A referral file should state the trigger, evidence source, underwriting analysis, authority requested, decision, conditions, and date. An adverse action should use approved operational workflow and a supported reason. Retain the bulletin/form version separately from the internal manual rationale.

### Required evidence split

- **Internal decision:** cite the applicable Rule 500–570 paragraph in the underwriting file and record the authority or referral disposition.
- **External requirement:** cite the applicable state bulletin paragraph for the threshold, timing, content, retention, or claim/disclosure workflow.
- **Policy wording:** cite the applicable amendatory endorsement or form separately. The endorsement is evidence of the policy term, not evidence that the internal risk qualifies.

When a form and bulletin appear to differ, stop the transaction and route the conflict to underwriting, product, and compliance owners. Do not resolve the conflict through an informal local practice.
