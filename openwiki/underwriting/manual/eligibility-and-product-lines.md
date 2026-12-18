---
type: underwriting concept
title: Eligibility and Product Lines
description: Underwriting boundaries for eligible personal-residential risks, occupancy, and selection between HO-3 Special Form and HO-5 Comprehensive Form. Use this page to identify acceptance thresholds, referral triggers, and when state appetite guidance requires additional review.
tags: [underwriting, eligibility, product-lines, occupancy, homeowners]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-1a7fd187295c6f9ef57d73cb
    resource: repo://guidelines/appetite/ca-homeowners.md
  - id: openwiki-source-b4a32c6164f88c97824a6cfb
    resource: repo://guidelines/appetite/nc-homeowners.md
  - id: openwiki-source-da67a262bebb42780999bd2a
    resource: repo://guidelines/appetite/tx-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---
# Eligibility and Product Lines

## Purpose and decision order

This page summarizes the personal-lines eligibility framework. The underwriting manual is internal direction: apply it before binding, stay within delegated authority, document the basis for acceptance or referral, and do not treat underwriting guidance as a coverage grant. Coverage remains governed by the issued policy and its forms.

A practical decision sequence is:

```mermaid
flowchart TD
    A["Gather reliable risk facts"] --> B["Select candidate homeowners form"]
    B --> C{"Meets form thresholds?"}
    C -->|"No"| D["Decline or refer"]
    C -->|"Yes"| E{"Owner occupied personal residence?"}
    E -->|"No or uncertain"| D
    E -->|"Yes"| F{"Material condition or unusual use?"}
    F -->|"Yes"| D
    F -->|"No"| G["Document and bind within authority"]
```

*The flow summarizes the manual’s pre-bind eligibility and referral controls.*

## Product boundaries

### HO-3 Special Form

The manual’s HO-3 eligibility rule requires Coverage A of at least **$150,000** and refers limits above **$1,500,000**. Protection class above 8 is also a referral trigger. The dwelling must be owner-occupied and used as the insured’s residence.

HO-3 is not routine placement for a nonowner-occupied or commercially used property. Tenant, roomer, boarder, short-term lodging, transient occupancy, and commercial activity require referral; unlawful occupancy or unlawful property use is declined. Manufacturing, repair, storage, or processing activity on the premises is likewise referred.

### HO-5 Comprehensive Form

HO-5 has a narrower and higher-value eligibility band: Coverage A must be at least **$300,000** and no more than **$2,500,000** (submissions above that ceiling are referred). Protection class must not exceed 6. The dwelling must be owner-occupied and used as the insured location.

Rental activity, undisclosed rental exposure, short-term guest or transient use, vacancy, construction, and major renovation are referral conditions under the HO-5 rule. Unrepaired damage, material roof deterioration, repeated water intrusion, foundation movement, unsafe electrical or heating conditions, solid-fuel heating, uncontrolled fuel exposure, business or agricultural activity, livestock, and aggressive-animal concerns also require review rather than routine acceptance.

These thresholds are product-specific. Do not change a submitted value or overlook an occupancy issue merely to keep a risk in a preferred product; use the applicable authority and refer when the rule requires it.

## Occupancy and use

Owner occupancy is a baseline eligibility characteristic for both products. Verify who occupies the dwelling and whether it is the insured’s residence or insured location. Treat uncertain or conflicting occupancy information as a reason to obtain reliable facts and refer if the uncertainty cannot be resolved.

Personal residential use is distinct from rental, transient lodging, business, agricultural, manufacturing, repair, storage, or processing use. These uses can change property, maintenance, fire, and liability exposure. Document the use represented by the applicant and the disposition of any referral.

## Property condition and unusual exposure

The dwelling must be maintained in sound condition. Visible roof deterioration, active leakage, temporary repairs, structural movement, exterior rot, exposed openings, unrepaired loss damage, material renovation, unsafe electrical or heating systems, plumbing or drainage problems, unresolved moisture, and unusual construction or energy equipment are material review points. A favorable loss history does not replace review of current adverse conditions.

Water features, unusual structures, and other nonstandard characteristics may introduce liability or property exposure outside routine personal-lines handling. Verify protective features and condition where relevant; do not credit an unsupported feature. Refer conditions that cannot be resolved through reliable information.

## State appetite guides

State appetite guidance supplements, rather than replaces, the manual. It may permit a risk characteristic for consideration while still imposing program-specific limits or requiring complete disclosure. For example, the California guide permits consideration of owner-occupied dwellings and primary residences, and may consider seasonal residences when occupancy, maintenance, and access are fully disclosed. It sets a Coverage A range of $300,000 to $2,000,000 and a protection-class limit of 7, which is distinct from the manual’s generic HO-5 thresholds. Other state guides differ materially: North Carolina states a $150,000–$1,000,000 Coverage A range, while Texas states $150,000–$1,200,000 and protection class no higher than 8.

Apply the applicable state guide together with the selected product rule. A broad appetite statement cannot override a specific eligibility restriction, and neither source changes policy coverage. Record the state, product, material facts reviewed, and any referral or authorized exception in the underwriting file.

## Documentation and authority

Before binding, document the risk information reviewed, occupancy, product and Coverage A selection, protection class, material condition findings, and the basis for acceptance or referral. Do not bind a risk requiring referral, exceed delegated authority, split a risk to avoid a limit, or rely on unrecorded approval. Refer incomplete, conflicting, unusual, or potentially misrepresented information through authorized channels.

## Sources

<!-- openwiki: broken internal link [../../manuals/underwriting/manual.md] file "../../manuals/underwriting/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Personal Lines Underwriting Manual](../../manuals/underwriting/manual.md)
<!-- openwiki: broken internal link [../../guidelines/appetite/ca-homeowners.md] file "../../guidelines/appetite/ca-homeowners.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [California Homeowners Appetite Guide](../../guidelines/appetite/ca-homeowners.md)
- Related product reference: [HO-3 Special Form](../../coverage/forms/ho-3.md)
