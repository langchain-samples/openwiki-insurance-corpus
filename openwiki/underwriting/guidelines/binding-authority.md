---
type: underwriting guide
title: Binding Authority
description: Rules for deciding when a personal-lines risk may be bound within delegated authority, when approval or referral is required, and which actions are prohibited. Covers Coverage A thresholds, evidence requirements, mandatory referrals, documentation, and Texas-specific limits.
tags: [underwriting, binding authority, referrals, risk selection, coverage limits]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-e3f8eeadc60c530791e87a00
    resource: repo://guidelines/authority/binding-authority.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---
# Binding Authority

Binding authority is permission to commit the carrier only within the authority assigned to the underwriter and only after the required risk review is complete. It does not expand policy coverage or replace policy terms: the underwriting manual is internal carrier direction, while coverage is determined by carrier-issued coverage terms. [Referral Authority](./referral-authority.md) and [Authority Referrals and Clearance](../manual/authority-referrals-and-clearance.md) govern escalation and clearance workflows.

## Binding decision

Before binding, use current, reliable information and verify material risk characteristics. The account record must identify the facts reviewed, the authority used, and the basis for acceptance. Do not assume favorable conditions that are not supported, bind while material information is missing or conflicting, or rely on an earlier decision after material facts change. Required underwriting conditions must be satisfied or referred; they may not be waived without authorized approval.

```mermaid
flowchart TD
    Start["Receive binding request"] --> Review["Review current risk information"]
    Review --> Complete{"Complete and consistent?"}
    Complete -- No --> Refer["Refer and hold binding"]
    Complete -- Yes --> Appetite{"Within appetite and conditions?"}
    Appetite -- No --> Refer
    Appetite -- Yes --> Limit{"Within delegated limit?"}
    Limit -- No --> Refer
    Limit -- Yes --> Record["Record facts and authority basis"]
    Record --> Bind["Issue accurate binding confirmation"]
```

*This flow shows the required pre-bind decision path: unresolved information, appetite concerns, or authority overages stop routine binding and require referral.*

A producer’s request, urgency, or informal approval does not enlarge delegated authority. Do not divide an exposure across related locations, schedules, or submissions to avoid referral. Do not issue a binder until the applicable authority review is complete, and do not represent that coverage is bound prematurely.

## Coverage A authority limits

The standard Coverage A limits are:

- A line underwriter may bind a requested limit up to and including **$800,000**.
- A senior underwriter may bind a requested limit up to and including **$1,500,000**.
- A request above the acting underwriter’s authority must be referred before a binder is issued.

Authority applies to the actual exposure reviewed, not merely to a number typed into a form. Evaluate the limit with available valuation information; confirm that the application, quote, and binder agree; and bind only the approved limit. Refer unclear or conflicting limits, unsupported estimates, unusual valuation methods, apparent underinsurance, material property changes, and post-quote limit changes. An increase after issuance requires appropriate approval.

Do not use a reduction in another coverage, a manuscript statement, or special wording to justify Coverage A beyond authority. Required conditions remain applicable even when the limit is within authority. Preserve the submission materials and document the authority basis and any approval in the underwriting file.

## Mandatory referral triggers

Hold binding or other underwriting action pending referral disposition when the risk presents a mandatory trigger. Material examples include:

- a reported loss of **$100,000 or more**, an open or disputed claim, bodily-injury or property-damage allegations, a demand for damages, pending litigation, or suspected material misrepresentation;
- prior underwriting cancellation or nonrenewal, a hazard-related decline by another carrier, unverifiable ownership, a trust or estate ownership structure, or materially inconsistent application information;
- business activity, commercial storage, manufacturing or repair, regular public access, vacancy or unoccupancy, renovation, unrepaired structural damage, foundation movement, roof damage or leakage, recurring water intrusion, unresolved plumbing leakage, mold, electrical or heating hazards, fuel concerns, or unusual construction;
- pools or spas, trampolines or climbing structures, aggressive or exotic animals, commercial vehicle use, invalid or restricted driving privileges, serious moving violations, alcohol-related driving conduct, modified or unusual vehicles, primarily rental property, short-term lodging, organized events, identity concerns, fraud indicators, or adverse inspection findings.

These triggers require review even if another feature appears favorable. Document the specific condition, source, verification performed, referral reason, disposition, and any imposed conditions. If a material hazard cannot be corrected before binding, it cannot be cured by a note or informal assurance and may require decline.

## Information and file controls

Use current and reliable sources; do not credit protective features that cannot be verified. An inspection report is treated as current for 12 months after receipt, but stale or incomplete information must still be referred when it cannot support the decision. Reassess authority whenever classification, occupancy, ownership, valuation, or other material risk information changes.

Record decisions clearly and contemporaneously. The file should show the facts relied upon, the authority level, the Coverage A limit, required conditions, referral communications, authorized response, and final action. Approval must come through an authorized channel and must be retained; unrecorded approval cannot support carrier action.

## Texas-specific limits

For Texas risks, verify the address before quoting or binding and apply the Texas exception structure:

- line underwriter authority ends at **$800,000** Coverage A;
- requests above $800,000 and up to **$1,200,000** go to a senior underwriter;
- requests above **$1,200,000** must be declined or referred;
- refer water backup limits above **$25,000** before binding; and
- obtain a roof inspection before binding when the roof is **15 years or older**.

Also verify insurable interest, actual occupancy, property description, and commercial activity. Conflicting ownership or occupancy information and undisclosed commercial activity require referral.

## Prohibited actions

Do not bind outside authority, split an exposure to evade a limit, backdate coverage for a known loss or circumstance, remove a required condition, rely on unsupported or conflicting facts, or treat this guide as a coverage grant. Do not promise an exception or acceptance before authorized review. When the practical effect of an exception or unusual exposure is unclear, stop and seek underwriting direction.
