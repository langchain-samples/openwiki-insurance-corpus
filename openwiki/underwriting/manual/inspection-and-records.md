---
type: underwriting-guidance
title: "Inspections and Underwriting Records"
description: "Operational guidance for triggering property inspections, evaluating inspection and applicant evidence, documenting underwriting decisions, preserving records, and handling missing or conflicting information. Separates internal Rules 600 and 610 from Florida regulatory duties and policy-contract conditions."
tags: [underwriting, inspections, records, evidence, referrals, Florida]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-3e56fc05a722b22e22786e30
    resource: repo://bulletins/FL/oir-2023-04-roof-age-nonrenewal.md
  - id: openwiki-source-243115596013c4ec281c4a90
    resource: repo://guidelines/appetite/fl-homeowners.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---
# Inspections and Underwriting Records

## Purpose and governing boundary

<!-- openwiki: broken internal link [../../guidelines/florida-appetite.md] file "../../guidelines/florida-appetite.md" does not exist. Fix the href or restore the target, then delete this comment. -->
An inspection is an underwriting evidence control, not a promise that a property is safe, eligible, or covered. Use the [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md) for internal acceptance, referral, and file-handling direction. The [Florida Homeowners Appetite Guide](../../guidelines/florida-appetite.md) is likewise internal guidance: it supports consistent selection but does not alter the policy form. The policy, endorsements, and applicable law control coverage, policy duties, inspection rights, conditions, exclusions, and settlement.

This page therefore separates three record layers:

1. **Internal underwriting evidence.** Rules 600 and 610 require enough current, reliable information to make and explain an underwriting decision. These are carrier controls; missing evidence can stop binding, require referral, or prevent closure.
2. **Regulatory records and communications.** Florida Bulletin OIR-2023-04 imposes duties for covered Florida residential-property practices, including roof-age decisions and nonrenewals. Those duties apply independently of the internal file standard and can require notices, review of policyholder submissions, and records available to the Office.
3. **Contract conditions.** A policy inspection provision or other policy term governs the insurer’s and insured’s contractual rights and duties. Do not turn an internal inspection request into a coverage interpretation, and do not use an underwriting note to amend or replace the contract.

## Inspection decision flow

```mermaid
flowchart TD
    A["Collect current risk facts"] --> B{"Information complete, consistent, and reliable?"}
    B -- "No" --> C["Order inspection or obtain reliable evidence"]
    B -- "Yes" --> D{"Rule 600 or filed Florida trigger?"}
    D -- "Yes" --> C
    D -- "No" --> E["Review evidence and material findings"]
    C --> E
    E --> F{"Material finding or discrepancy remains?"}
    F -- "Yes" --> G["Resolve, refer, or obtain authorized exception"]
    F -- "No" --> H["Record decision, authority, conditions, and sources"]
    G --> I{"Recorded clearance or approval?"}
    I -- "No" --> J["Hold; do not bind or close"]
    I -- "Yes" --> H
    H --> K["Preserve supporting file and close only after required follow-up"]
```

*This flow shows the minimum control path from incomplete information to evidence, clearance, documented action, and file closure.*

## When an inspection is required or prudent

### Internal Rule 600 triggers

Rule 600.A requires an inspection when underwriting information is **incomplete, inconsistent, or unreliable**. The risk must not be bound until the inspection issue is resolved or an authorized exception is recorded. The file must identify the trigger, the information requiring verification, and the binding disposition.

Rule 600.B creates an exact roof threshold: **require a roof survey before binding when roof age reaches 15 years**. The survey must provide enough information to identify roof condition, materials, installation quality, and visible deterioration. Record the reported roof age, survey request, survey findings, and underwriting action.

Other Rule 600 triggers include deferred maintenance; vacancy, unoccupancy, or inadequate security; structural movement or foundation distress; material exterior, roof, plumbing, electrical, heating, drainage, slope, vegetation, access-feature, water-feature, recreational, animal, business-use, construction, or repair concerns; discrepancies between the property and its application; prior unrepaired damage; unclear or stale inspection photographs; unreliable inspection sources; and conflicting third-party or aerial information. The practical test is not whether an applicant has supplied a reassuring statement. It is whether reliable evidence establishes the condition relevant to acceptance.

Rule 600 also sets the completion standard:

- Review findings promptly and refer a material hazard outside delegated authority (**600.AQ**).
- Issue corrective requirements only for a material condition affecting acceptability, state the required outcome, and avoid speculative repair instructions (**600.AR**).
- Confirm completion with reliable evidence; an unsupported verbal statement is not enough (**600.AS**).
- Close the inspection process only after every material finding is resolved, referred, or documented as accepted within authority (**600.AX**).

### Florida roof inspection trigger

For Florida residential-property binding, Bulletin OIR-2023-04 B.3.2 separately requires an insurer to obtain a roof inspection **before binding when the roof is 15 years old**, consistent with filed underwriting standards, and to retain the inspection information supporting the underwriting action. The same 15-year threshold appears in Rule 600.B, but the sources have different roles: Rule 600 is internal carrier direction; B.3.2 is a regulatory duty for the bulletin’s covered practices.

The bulletin also requires a clear, conspicuous disclosure of an inspection requirement before the applicant must pay a premium or accept coverage, including that inspection may affect eligibility, terms, premium, or whether coverage is offered (B.3.3–B.3.4). It provides an applicant a reasonable opportunity to submit a report from a qualified inspector (B.3.6), requires uniform standards for similarly situated risks (B.3.7), and requires written, sufficiently specific communication of an adverse binding decision (B.3.9). Do not represent that an inspection guarantees eligibility.

## What counts as usable inspection evidence

Use evidence that is tied to the insured location, current enough for the applicable rule, and capable of supporting the conclusion recorded in the file. Rule 600.AP requires a reliable source with sufficient authority and relevant expertise; altered, incomplete, or unverifiable inspection material is not a safe basis for acceptance. Rule 600.AO requires replacement or supplementation when photographs are unclear, outdated, incomplete, or inconsistent with reported conditions.

The evidence record should make clear:

- **Identity and scope:** property address or other location identifier, building or roof section inspected, inspection date or completion date, and scope or limitations.
- **Observed facts:** neutral descriptions of condition, materials, occupancy, maintenance, visible damage, safeguards, and relevant systems. Distinguish an observation from a report, inference, or technical conclusion.
- **Source and provenance:** inspector or source type, receipt method, receipt date, and any known reliability limitation.
- **Underwriting significance:** which eligibility, condition, restriction, referral, or authority question the evidence addresses.
- **Resolution:** corrective evidence, applicant response, additional report, recorded referral, authorized exception, or reason the issue remains unresolved.

The Florida bulletin permits reliance on inspections, reports, photographs, policyholder submissions, contractor information, permits, invoices, affidavits, and other reliable records. It requires evaluation of relevance and credibility, not rejection merely because a particular record type is absent. For roof replacement or condition, distinguish maintenance from replacement, identify roof covering material and configuration, and consider credible alternative evidence before an adverse action.

Do not use an inspection as professional repair advice. Rule 600.AW requires referral of technical questions requiring specialized evaluation. Underwriting decides whether the risk is acceptable under authority; it does not certify construction quality or guarantee future performance.

## Rule 610 documentation standard

Rule 610 requires a contemporaneous, source-based case record. At minimum, the record should allow another reviewer to reconstruct what was known, when it was known, who supplied it, what was verified, what remained uncertain, and why the resulting action was authorized.

### Record facts and timing

- Record each underwriting fact when received and identify its source; preserve the related material (**610.A**).
- Use carrier-approved terminology and record clarifications rather than replacing source language with informal labels (**610.B**).
- Record receipt and verification dates separately when timing matters (**610.C**), and identify the person or source providing material information (**610.D**).
- Record material discrepancies and resolve them before completing action when they affect eligibility, classification, or terms (**610.E**).
- Attribute applicant or representative statements and preserve their verification status; do not convert a reported statement into a verified fact (**610.AN**).
- Record information that cannot be verified, the attempted verification, and the underwriting treatment resulting from the limitation (**610.Y**).

### Record the decision, authority, and follow-up

The final entry must state whether the risk is acceptable, declined, referred, restricted, or subject to a condition, and must state the basis and follow-up (**610.F**). Also record:

- material eligibility findings and any exception authority (**610.I**, **610.S**);
- occupancy, ownership, construction, protection, loss, maintenance, and hazard facts when material (**610.J–610.P**);
- the referral trigger, package supplied, resulting direction, and authority (**610.G**, **610.AG**);
- every material condition, the responsible party, and completion or failure (**610.H**);
- requests for additional information, why it is material, response or nonresponse, and whether the response resolved the concern (**610.W–610.X**);
- material assumptions, adverse and favorable information, limitations, holds, contact attempts, and system or communication failures (**610.R**, **610.T–610.U**, **610.AL–610.AT**, **610.AQ–610.AR**);
- the final rationale for unusual risks, restrictions, coverage-related underwriting instructions, and departures from documented direction (**610.AW**, **610.AX–610.BB**).

Record material actions promptly and include the time of entry; do not reconstruct the file from memory (**610.AV**). Use factual, professional language without speculation or unrelated commentary (**610.AU**).

### Inspection-status timing: do not silently normalize an ambiguity

The manual contains more than one inspection-currency instruction. Rule 100.AJ says to treat an inspection report as current for **12 months after receipt**, and Rule 700.R says an inspection report remains valid for **12 months**. Rule 610.AA separately says to record inspection status and to treat an inspection report as valid for **“18 from its completion”**; that clause does not state a unit. Do not rewrite the latter as “18 months” by assumption. Escalate the discrepancy, record the applicable direction, and use the stricter supported control while the ambiguity is resolved. In every case, obtain updated information when the report cannot support the decision or conditions may have changed.

## Missing, conflicting, or unreliable records

The operational consequence depends on whether the gap is curable:

| File condition | Required handling |
|---|---|
| A material fact is missing, inconsistent, or unreliable | Hold the decision and order an inspection or obtain reliable evidence under Rule 600.A; document the gap and request. |
| Inspection evidence is unclear, stale, incomplete, altered, or unverifiable | Do not rely on it as clearance; replace or supplement it and record the source limitation under 600.AO, 600.AP, and 610.Y. |
| Findings conflict with the application, photographs, claim record, or applicant submission | Record both sources, resolve the conflict before final action, and record the basis and reviewer under 610.E. Florida’s bulletin requires procedures for meaningful review of inspection conflicts (B.2.19). |
| A material condition can be corrected or supported | Obtain reliable completion evidence and record the determination under 600.AS and 610.AI. |
| A material issue remains unresolved or is outside authority | Refer it, record the disposition and authority, and do not bind or close on implied approval. |
| The applicant or insured does not provide material information or access | Record the request, attempts, response, and action. Any decline, cancellation, or adverse action must be permitted by applicable procedure, law, and policy; do not treat an internal evidence gap as an automatic contract remedy. |

A favorable verbal explanation, an old report, or a note that “reviewed” does not cure a missing material record. Conversely, absence of a preferred document is not by itself proof that the risk is unacceptable: evaluate credible alternative evidence and document why it is or is not sufficient.

## File preservation and retention

### Internal file controls

Rule 600.AV requires inspection records, photographs, reports, and related communications to be protected in the underwriting file, with access restricted to legitimate underwriting purposes. Rule 610.A requires preservation of related record material, and 610.AS requires a correction history for material data-entry changes. Do not delete, overwrite, or obscure the original evidence; add a dated correction or clarification that identifies the source and reviewer.

For adverse action, Rule 610.AZ requires the material rationale, source information, and authority. Rule 800.BC–800.BD requires immediate referral of threatened complaints, legal demands, or regulatory inquiries and preservation of related records without alteration; adverse-action records must not be deleted, overwritten, or obscured. Rule 800.BI closes the file only after required notice, approval, and record-retention activity is complete, and requires maintenance for authorized audit and review.

These are internal retention and auditability controls. The cited rules do not supply a universal number of retention years on this page; follow the carrier’s approved retention schedule and any longer applicable legal or regulatory period.

### Florida regulatory record duties

For Florida roof-age and nonrenewal practices, the bulletin requires records supporting each roof-age decision, including the information reviewed and basis for action (B.1; B.2.1–B.2.7). It requires retention of supporting roof information and related communications, and records must be available for regulatory review (B.2.43, B.2.50). The insurer must retain relevant inspection information for a 15-year roof binding trigger (B.3.2), preserve underwriting materials supporting a nonrenewal—including inspection information, roof information, and internal decision records (B.3.27)—and preserve a copy of each nonrenewal notice and evidence of delivery (B.3.26).

The same bulletin requires review of timely information submitted before a final roof-age-based nonrenewal and documentation of that consideration (B.2.14, B.2.26, B.3.13–B.3.15). A nonrenewal notice must be issued at least **120 days before policy expiration** (B.3.17), state a clear and specific principal reason, and accurately describe the roof information relied upon (B.3.20–B.3.22). These are regulatory notice and record duties, not a replacement for the internal file standard and not a new policy term.

## Practical pre-bind and adverse-action checklist

Before binding or finalizing a material property decision, confirm that the file contains:

- the trigger or reason no inspection was required;
- current, location-matched inspection or alternative evidence, with source, receipt/completion date, scope, and limitations;
- neutral findings and any discrepancy between the evidence and the application;
- the resolution, corrective-action evidence, referral, or recorded exception authority;
- the decision status, authority used, conditions, restrictions, and follow-up owner;
- material communications and applicant-supplied evidence, including how timely disputes were evaluated;
- the original reports, photographs, records, and correction history; and
- for Florida roof-age nonrenewal, the specific roof-age/condition basis, notice, delivery evidence, supporting materials, and review of information received before final action.

If any required item is missing, stop at the point required by the applicable rule: obtain evidence, hold, refer, correct, or decline only under authorized internal direction and applicable law and policy. Never treat a missing record as permission to assume a favorable fact, and never treat internal underwriting guidance as a contract condition.

## Related guidance

- [Underwriting Authority, Referrals, and Clearance](authority-referrals-and-clearance.md) — delegated authority, referrals, holds, and clearance outcomes.
<!-- openwiki: broken internal link [../../guidelines/florida-appetite.md] file "../../guidelines/florida-appetite.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Florida Homeowners Appetite Guide](../../guidelines/florida-appetite.md) — internal Florida selection guidance, including roof-condition evidence and documentation expectations.
- [Florida roof-age bulletin](../../../bulletins/FL/oir-2023-04-roof-age-nonrenewal.md) — regulatory roof-age, inspection, notice, and record duties.
