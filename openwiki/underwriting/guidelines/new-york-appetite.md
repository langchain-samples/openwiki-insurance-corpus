---
type: underwriting-guidance
title: New York Homeowners Appetite
description: Internal New York homeowners risk-selection guidance for construction, roof, water, occupancy, prior losses, referrals, renewals, handling, and delegated authority. Separates carrier appetite and workflow controls from New York notice requirements and HO-01-31 policy terms.
tags: [underwriting, homeowners, new-york, risk-selection, renewals]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-68a2db0cd9edccc70901d481
    resource: repo://bulletins/NY/dfs-2016-02-nonrenewal.md
  - id: openwiki-source-0d6a76164fce2d196a0998b8
    resource: repo://forms/HO/NY/HO-01-31/2016-04.md
  - id: openwiki-source-ff8a10adb5aaa9d147aa506d
    resource: repo://guidelines/appetite/ny-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---
# New York Homeowners Appetite

## Status and scope

This page is **internal underwriting guidance** for New York homeowners business. It is not a policy, does not promise acceptance or renewal, and must not be used to change coverage, exclusions, conditions, deductibles, or claim duties. The New York appetite guide says to evaluate the complete submission, verify material facts, document exceptions and referrals, and treat its direction as operational rather than contractual (**H.0.1–H.0.22**). The general manual likewise requires pre-bind review within delegated authority and prohibits using manual language to alter coverage (**Rules 100.A–100.F and 100.M–100.P**).

The layers are different:

| Layer | What it controls | What it does not do |
| --- | --- | --- |
| **Internal appetite** | Whether the carrier will ordinarily accept, restrict, decline, or refer the risk; what evidence is needed before action | It is not a coverage grant or a promise to renew |
| **Internal authority and workflow** | Who may bind, when a referral or approval is mandatory, and what must be recorded | It does not cure an ineligible risk or authorize a policy-term change |
| **New York regulatory notice requirements** | The timing, content, delivery, and records for cancellation and nonrenewal notices | They do not replace underwriting review or create coverage |
| **HO-01-31 New York amendatory endorsement** | Contract terms governing the policy, including cancellation/nonrenewal, deductibles, claim duties, and definitions | It does not turn an internal appetite rule into a coverage provision |

For policy action, apply the law and the policy form as applicable; use the more protective notice requirement where requirements differ. The current source for New York notice timing is **DFS-2016-02**, not the seeded DFS-2010-09 bulletin, which is expressly marked superseded for policies effective on or after February 22, 2016. See the [current New York bulletin](../../../bulletins/NY/dfs-2016-02-nonrenewal.md) (**B.1.1–B.1.21**) and the [legacy bulletin](../../../bulletins/NY/dfs-2010-09-nonrenewal.md) notice at its head.

## Decision path

```mermaid
flowchart TD
    A["Receive new business, renewal, or change"] --> B["Verify current material facts"]
    B --> C{"Material information unresolved"}
    C -->|yes| R["Hold and refer"]
    C -->|no| D["Review NY appetite"]
    D --> E{"NY referral condition present"}
    E -->|yes| R
    E -->|no| F{"Within assigned authority"}
    F -->|no| Q["Obtain authorized approval"]
    F -->|yes| G["Bind or release renewal terms"]
    Q --> G
    R --> H["Record reason evidence and disposition"]
    G --> H
    H --> I["If adverse renewal action use compliant notice"]
```

*This flow summarizes the evidence, referral, authority, documentation, and notice controls in the New York appetite guide and Personal Lines Underwriting Manual.*

## Core New York appetite

### Limits, construction, and property condition

- The New York appetite guide permits Coverage A from **$200,000 through $1,500,000**, protection class through **8**, and owner-occupied principal residences with a reliable valuation and ordinary residential construction (**H.1.1–H.1.10**). This is the New York appetite position; the general HO-3 eligibility rule has a $150,000 minimum and refers limits above $1,500,000 (**Manual Rule 110.A–110.C**), so do not substitute the general minimum for the more specific New York appetite.
- The dwelling must be maintained: roofs, siding, foundations, exterior openings, heating, plumbing, electrical, and water systems must be serviceable, and known repairs must be completed or supported by credible plans (**H.1.8–H.1.15**). Unresolved property damage, structural movement, unsafe systems, active leakage, or material renovation requires referral under the New York exceptions (**Manual Rule 530.D, 530.U–530.AC, 530.AQ–530.AT**).
- Verify construction and protection information from reliable evidence. Incomplete or unusual construction, unpermitted work, altered structures, restricted emergency access, and material discrepancies are referral conditions (**Manual Rule 200.A–200.P and 200.AA–200.AO**). Do not assume a favorable applicant description overrides inspection or other reliable evidence.
- The internal rule constraining a form or transaction is separate from the contract: endorsements may be attached only when the risk facts support the requested coverage and the risk is eligible; water-related attachments require evaluation of water sources, drainage, and plumbing (**Manual Rule 400.A–400.O**). An endorsement cannot be used as a workaround for an ineligible risk (**Manual Rule 400.G**).

### Roof age and condition

The New York appetite guide treats roof age as a review factor, not a substitute for condition evidence (**H.2.27–H.2.32**). The controlling general manual thresholds are more specific:

- At **15 years or older**, obtain current roof inspection findings before binding and hold binding authority until the findings support acceptable condition (**Manual Rule 210.A**).
- At **25 years or older**, the manual says to decline when replacement evidence is unavailable or unreliable and not to override the appetite limit through discretionary authority (**Manual Rule 210.B–210.D**). The appendix separately routes a roof at or beyond 25 years to declination processing unless an authorized exception is recorded (**Manual Rule 900.D**); do not treat an applicant’s statement of recent work as proof of a full replacement.
- Refer visible deterioration, missing/lifted/curled/cracked covering, active leakage, temporary or incomplete repairs, impaired drainage, failed flashing or penetrations, sagging or soft decking, moisture/rot, unidentified material, obscured areas, and conflicting interior/exterior evidence (**Manual Rule 210.E–210.AL**). The New York guide gives the same operational direction: do not bind an active leak, require completed-repair evidence, and document the final roof decision (**H.2.1–H.2.9 and H.2.42–H.2.60**).
- A contractor invoice or statement must identify the work and affected areas. Distinguish replacement from repair, overlay, recoating, or maintenance; an overlay does not establish the condition or age of the underlying roof (**H.2.28–H.2.33; Manual Rule 210.AM–210.AO**).

These are underwriting controls. The policy separately determines whether a later roof or wind loss is covered. Under HO-01-31, windstorm and hail deductibles apply only after determining that a covered direct physical loss occurred, are between **1% and 5%**, and do not create coverage for wear, deterioration, faulty maintenance, or excluded water (**HO-01-31 T.1.1–T.1.13 and T.1.45–T.1.59**). Do not use anticipated claim settlement to override present roof eligibility (**H.2.52–H.2.55**).

### Wind, hail, and coastal exposure

Review roof condition, exterior maintenance, trees, openings, unusual construction, and prior storm repairs as one weather-exposure picture. Refer unrepaired storm damage, temporary roof coverings, material roof deterioration, hazardous vegetation contacting the dwelling, unusual roof materials/configurations, or incomplete protective information (**H.3.1–H.3.26**). The general manual’s wind-mitigation inspection trigger is **Coverage A above $750,000** (**Manual Rule 200.F–200.I**); retain and reconcile the qualified inspection before relying on mitigation features.

For a coastal or seacoast location, apply the additional contract duties in HO-01-31: maintain roof coverings, drainage, gutters, downspouts, shutters/protective devices, vegetation, and exterior property; permit reasonable inspection; and take reasonable protective action (**HO-01-31 T.6.1–T.6.18**). Those are policy duties, not an internal reason to promise coverage. The New York appetite guide separately requires referral for waterfront locations, shoreline erosion, distressed retaining walls, and foundation movement (**Manual Rule 530.AM–530.AP**).

### Water, plumbing, drainage, and backup coverage

Water backup is not broad protection for every water-related loss. Before binding or attaching the coverage, establish the source and route of water, the condition of plumbing and drainage, the use of lower-level finished areas, sump/ejector/sewer systems, prior backups, recurring overflow, municipal issues, and repair status (**H.4.1–H.4.13 and H.4.30–H.4.38**).

- Do not classify surface water, flood, seepage, roof entry, appliance discharge, or an ordinary plumbing leak as sewer/drain backup merely because water appears near a drain (**H.4.2–H.4.4 and H.4.17–H.4.20**). The policy definition of “sewer backup” covers overflow, discharge, or release from a sewer, drain, sump, septic system, or related equipment, subject to all other policy terms (**HO-01-31 T.9.26**).
- Refer active plumbing deterioration, unresolved water intrusion, repeated backups, unclear remediation, or a drainage condition that has not been corrected (**Manual Rule 200.X; Manual Rule 530.Y–530.Z; Manual Rule 400.M–400.O**).
- The internal appendix requires referral for a requested water-backup limit above **$25,000**; do not quote that amount as available pending authority (**Manual Rule 900.E**). A sublimit does not create coverage for an otherwise excluded cause, and the deductible applies only after the loss falls within the endorsement’s insuring agreement (**H.4.20–H.4.21**).
- When a water loss is reported, obtain the discovery date, source/route, affected areas, mitigation steps, photographs, invoices, and repair records. The appetite guide instructs that a suspected water-backup loss be reported within **60 days after discovery** (**H.4.14–H.4.18**); the contract separately imposes prompt notice, cooperation, inspection, preservation, and reasonable mitigation duties (**HO-01-31 T.5.1–T.5.18 and T.5.37–T.5.45**). Do not turn the internal handling reminder into a new contractual deadline.

### Occupancy and use

The ordinary New York appetite is an owner-occupied dwelling used as the applicant’s principal residence, with the named insured having an insurable interest (**H.1.4–H.1.5**). Verify who resides at the premises, who controls maintenance, whether the home is furnished and supervised, and whether use has changed. The general manual requires occupancy verification, referral of seasonal/intermittent or nonprincipal residence use, and referral of vacancy, construction, substantial repairs, and premises that cannot be normally inhabited (**Manual Rule 250.A–250.Q**).

For New York specifically, refer evidence of vacancy or intermittent occupancy, tenant or room rental, short-term lodging, business or commercial indicators, agricultural/livestock activity, detached business use, or conflicting mailing/premises information (**Manual Rule 530.E–530.K and 530.AW–530.BB**). Do not bind by relabeling a tenant, seasonal, short-term, or business exposure as ordinary owner occupancy. The HO-01-31 definitions distinguish “residence premises,” “residential property,” “business,” “vacant,” and “sewer backup”; those policy definitions control contract interpretation (**HO-01-31 T.9.4, T.9.23–T.9.26, and T.9.30**).

## Prior losses and mandatory referrals

Obtain available loss history before binding, renewing, or changing a risk; compare it with applicant disclosures; review causes, status, location, recurrence, severity, repairs, and current condition; and retain the source and rationale (**H.5.1–H.5.18; Manual Rule 240.A–240.H and 240.AU–240.BB**). A closed or paid claim is not proof that the underlying hazard was corrected. Refer unclear water, fire, roof, theft/vandalism, liability, structural, mold/moisture, electrical, heating, or drainage losses until the present exposure is supportable (**H.5.7–H.5.10 and H.5.19–H.5.33**).

The source set contains two levels of claim-count direction that must not be silently conflated:

- The New York state exception and the New York appetite guide refer a risk with **3 paid property claims** (**Manual Rule 530.B; H.5.2**).
- The general manual’s prior-loss rule refers a risk with **2 paid property claims**, and its renewal rule separately refers a renewal with **2 paid property claims** (**Manual Rule 240.C–240.D; Rule 700.D–700.F**).

For a New York account, record which rule is being applied and resolve any conflict with underwriting authority before binding or renewing. At a minimum, three paid claims is an express New York state-exception referral; do not clear that referral without underwriting direction (**Manual Rule 530.B**). Never suppress, minimize, or reclassify loss information to achieve appetite (**Manual Rule 240.AN and 240.BA–240.BB**).

A claim inquiry is not automatically a claim for regulatory notice purposes. If claim experience is used for a New York adverse action, verify the claim information and distinguish a claim from an inquiry, report, or request for information; the notice must state the specific claim-related reason. See [DFS-2016-02](../../../bulletins/NY/dfs-2016-02-nonrenewal.md) (**B.4.1–B.4.8**).

## Renewal and adverse action

Renewal is a new underwriting review, not an automatic continuation. Review current condition, occupancy/use, valuation, loss activity, inspection findings, protective features, prior conditions and exceptions, and any changed ownership or mortgagee information. Refer material changes, unresolved repairs, repeated water damage, roof/exterior deterioration, unreliable information, vacancy, business or rental use, and unresolved inspection findings (**Manual Rule 700.A–700.W**).

When the underwriting decision is not to continue coverage, use the correct adverse-action path:

1. **Decide and approve internally.** Record the factual basis, evidence, reviewer/authority, and final disposition. The manual requires an intent-not-to-renew notice only after underwriting direction is recorded (**Manual Rule 530.BC**) and requires the renewal file to document the reason, approval, and mailing record (**Manual Rule 700.AT–700.BI**).
2. **Distinguish the action.** Nonrenewal ends continuation at expiration; cancellation ends coverage before expiration. HO-01-31 defines the distinction and requires written notice (**HO-01-31 T.4.1–T.4.6**). Do not use a cancellation notice to stand in for nonrenewal.
3. **Meet the New York notice minimum.** For current New York notices, provide nonrenewal notice at least **60 days before policy expiration**; cancellation for a reason other than nonpayment requires at least **20 days**, and cancellation for nonpayment requires at least **15 days** (**DFS-2016-02 B.3.1–B.3.10**). HO-01-31 states the same 60/20/15 schedule (**T.4.4–T.4.6**). The general manual’s **45-day** nonrenewal instruction (**Rule 800.G**) is not the controlling New York minimum where the current bulletin and policy require 60 days; use the more protective applicable requirement and escalate uncertainty.
4. **Make the notice specific and supportable.** Identify the policy, insurer, action, effective date, and specific factual reason; use clear language; send to the required recipient/address by an approved method; and retain the actual notice and transmission evidence (**DFS-2016-02 B.2.5–B.2.20 and B.3.5–B.3.24**). A generic “underwriting” label is not enough when a specific roof, loss, occupancy, or property condition is available.
5. **Correct material errors.** Review information received after notice. If the stated basis is no longer accurate, take corrective action and communicate any withdrawal or corrected notice clearly (**DFS-2016-02 B.2.25–B.2.42; HO-01-31 T.4.47–T.4.52**).

The bulletin is a regulatory notice requirement; the internal appetite determines whether the risk is acceptable; the endorsement supplies contract terms. None of those layers authorizes an unsupported adverse action or changes coverage by file note.

## Handling and documentation

### Underwriting file handling

Before bind, renewal release, endorsement attachment, or adverse action:

- use current, reliable information and verify material characteristics; refer unresolved discrepancies (**Manual Rule 100.H–100.J and 100.Q–100.T**);
- identify the specific appetite provision, evidence reviewed, referral reason, authority used, and disposition; do not rely on unrecorded approval (**Manual Rule 100.V–100.Z; Rule 300.X–300.Z**);
- do not bind a referred risk, split a transaction to avoid authority, or reduce Coverage A solely to fit authority (**Manual Rule 100.E–100.F; Rule 300.BC; H.7.1–H.7.7**);
- preserve inspection reports, photographs, repair records, claim information, correspondence, and approval evidence supporting the decision (**H.0.8, H.0.19, H.2.47–H.2.60, and Manual Rule 610**); and
- keep internal appetite language out of customer-facing policy explanations. Explain policy terms accurately and route coverage questions to the proper function (**H.0.2 and H.0.18; Manual Rule 100.B and 100.D**).

### If a loss is reported

The New York guide’s **H.6** is claim-handling direction, not an underwriting authority grant. Open and route a claim file, capture the loss date/location/cause, identify safety concerns, distinguish observed from reported damage, preserve evidence, document communications, and escalate unusual coverage, valuation, fraud, or litigation issues (**H.6.1–H.6.12 and H.6.21–H.6.36**). Under HO-01-31, the carrier acknowledges a claim within **15 days**, accepts or rejects it within **15 business days after receiving reasonably requested information**, and pays an accepted claim within **5 business days** (**T.5.4–T.5.6**). Those are policy claim-handling terms, not new appetite thresholds.

## Authority and form-attachment controls

The New York state exception permits a line underwriter to bind Coverage A only up to **$750,000** and requires referral above that amount (**Manual Rule 530.A**). The New York appetite guide repeats a **$750,000 Coverage A line authority**, requires referral above the limit, and prohibits reducing Coverage A merely to fit authority (**H.7.1–H.7.7**). The general binding rule contains $800,000 for ordinary authority and $1,500,000 for senior underwriting (**Manual Rule 300.A–300.D**), but the New York-specific $750,000 state exception controls New York line authority.

Before binding or renewing within authority, confirm that the valuation is supported, the risk is eligible, no mandatory referral is pending, and the approved terms are exactly the terms issued. A referral is not approval; a verbal or unrecorded approval is not enough (**Manual Rule 300.F–300.H, 300.Q–300.Y**). Exceptions require authorized approval and remain limited to the approved risk and terms.

For endorsements and coverage changes, the internal control **constrains attachment**: review every requested endorsement, match it to the named insured/location/property, confirm current risk facts and eligibility, evaluate water/roof/plumbing conditions where relevant, and refer an expansion or restriction outside normal authority (**Manual Rule 400.A–400.G, 400.M–400.P, and 400.AQ–400.AX**). The contract remains separate: HO-01-31 says it controls over conflicting policy language, changes the policy only as expressly stated, and does not create coverage unless it expressly provides it (**HO-01-31 T.0.1–T.0.8 and T.0.21–T.0.22**).

## Quick source map

- [New York appetite source](../../../guidelines/appetite/ny-homeowners.md): H.0–H.7, especially H.1, H.2, H.4, H.5, H.6, and H.7.
- [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md): Rules 100, 200, 210, 240, 250, 300, 400, 530, 700, 800, and 900.
- [New York DFS-2016-02](../../../bulletins/NY/dfs-2016-02-nonrenewal.md): current cancellation/nonrenewal notice and claims-information standards.
- [HO-01-31 (2016-04)](../../../forms/HO/NY/HO-01-31/2016-04.md): New York policy-form amendments and contract terms.
- [New York state overlay](../../state-overlays/new-york.md), [property and water risk](../manual/property-and-water-risk.md), [renewal and adverse action](../manual/renewal-and-adverse-action.md), and [state exceptions](../manual/state-exceptions.md): related operational pages.
