---
type: underwriting control guide
title: Authority, Referrals, and Clearance
description: Operational rules for deciding whether a personal-lines risk may be bound within delegated authority, must be referred, or cannot be cleared. Covers pre-bind checks, mandatory escalation, approval conditions, and auditable documentation.
tags: [underwriting, authority, referrals, clearance, documentation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---
# Authority, Referrals, and Clearance

This page is the operating summary for authority and escalation decisions in the underwriting manual. It complements [Binding Authority and Exceptions](../guidelines/binding-authority.md) and [Underwriting Referral and Authority Matrix](../guidelines/referral-authority.md). The manual and applicable policy terms remain controlling: internal underwriting guidance does not create, expand, restrict, or waive coverage.

## Decision rule

Bind only when the risk is within the handler's active delegation, the material facts are sufficient and consistent, and all mandatory controls are satisfied. A pending referral is not approval. A referred risk may be bound only within the terms expressly approved by the authorized reviewer.

```mermaid
flowchart TD
    A["Collect and verify material risk facts"] --> B["Check authority, appetite, territory, limits, and terms"]
    B --> C{"Material issue or uncertainty?"}
    C -->|"No"| D["Document basis and complete final review"]
    D --> E["Bind through approved system"]
    C -->|"Yes"| F["Place underwriting hold and refer"]
    F --> G{"Authorized direction received?"}
    G -->|"No"| H["Do not bind"]
    G -->|"Yes"| I{"Conditions satisfied and terms unchanged?"}
    I -->|"Yes"| E
    I -->|"No"| J["Re-refer, restrict, or decline"]
```

*This flow shows the pre-bind authority and referral decision path.*

## 1. Authority and pre-bind clearance

Before binding, confirm the requested Coverage A limit against the handler's delegation: the ordinary limit is $800,000, while a senior underwriter may have authority up to $1,500,000. Confirm that the delegation is active and that the transaction is processed through approved carrier systems and access channels. Do not divide, sequence, or otherwise structure a transaction to avoid a limit or referral.

The pre-bind review must establish, at minimum:

- effective date, expiration, named insured identity, property location, territory, ownership or insurable interest, and occupancy;
- sufficient and reliable information about condition, construction, protection features, valuation, prior losses, prior cancellation or nonrenewal, and requested coverage;
- acceptable deductible, premium, payment handling, and available coverage provisions;
- no material mismatch between the submitted exposure and requested coverage; and
- no unresolved hazard, adverse information, discrepancy, or material change that would alter eligibility, pricing, terms, or authority.

Do not bind based on an assumption that missing information will later confirm eligibility. Resolve material conflicts before action; if they cannot be resolved, refer them.

## 2. Mandatory referral triggers

Hold binding, renewal, or coverage-broadening activity and refer when the manual requires elevated review. Important triggers include:

- Coverage A above the applicable delegation, or any risk outside the assigned authority, accepted territory, or personal-lines appetite;
- open, disputed, or otherwise material claims; a reported loss at or above $100,000; bodily-injury or property-damage allegations; demands, litigation, or intentional-conduct concerns;
- prior underwriting cancellation, nonrenewal, hazard-related decline, materially adverse insurance history, or an unexplained lapse;
- material application discrepancies, suspected misrepresentation or concealment, unverifiable ownership or identity, trust or estate ownership, or material omissions;
- business, commercial storage, manufacturing, repair, processing, regular public access, rental or short-term lodging, vacancy, unoccupancy, or ongoing renovation;
- unrepaired structural or foundation damage, roof damage or leakage, recurring water intrusion, unresolved plumbing or sewer backup, mold, rot, electrical or heating hazards, fuel concerns, or adverse inspection findings;
- pools, spas, trampolines, unusual animals, material liability hazards, unusual construction, unverified protective devices, or other conditions outside routine handling; and
- any requested exception, material post-bind change, disagreement about authority or terms, or information that does not support a clear eligibility decision.

The detailed matrix should be used when a trigger is present; the absence of a bullet above does not authorize routine handling of an unusual risk.

## 3. Referral handling and approval

A referral is a request for direction, not a transfer of responsibility for the accuracy of the file. Submit the material facts, the specific decision requiring approval, and the requested action through an authorized channel. Preserve the referral and supporting communications in the account record.

Do not infer approval from silence, delay, informal discussion, or an incomplete response. Do not rely on unrecorded verbal approval. Before binding, record the approving authority, approved terms, conditions, and any limits. If the facts or requested terms change, re-evaluate authority and re-refer rather than extending the earlier approval to an unrelated or changed risk.

Apply approval conditions exactly as authorized. If a condition cannot be satisfied or completion cannot be evidenced, keep the hold and refer, restrict, or decline. An exception is risk-specific and is not authority for other risks.

## 4. Conditions that cannot be cleared

Decline rather than clear a known condition when it materially increases expected loss and cannot be corrected before binding. The manual specifically identifies unresolved structural damage, foundation movement or material cracking, and unresolved roof damage, deterioration, or active leakage as conditions that cannot be cleared. Do not substitute a note, an applicant promise, temporary remediation, or an intention to repair for completed corrective action and reliable evidence.

Where a condition may be corrected, obtain support tied to the insured location and the actual work performed. Acceptable support depends on the issue but can include inspection findings, invoices, permits, contractor statements, dated photographs, or other reliable completion evidence. Reassess the risk after the evidence is received; do not close a requirement solely on an unsupported representation.

## 5. Clearance and documentation standard

“Cleared” means the material concern has been resolved sufficiently for the authorized underwriting decision—not merely that someone has acknowledged it. The file must make the decision understandable without unsupported assumptions. Record contemporaneously:

1. the fact, condition, or trigger and its source;
2. dates received and verified where timing matters;
3. conflicting information and how it was resolved;
4. the authority level used and any referral or approval;
5. conditions imposed, responsible party, completion evidence, and remaining limitations; and
6. the final status: acceptable, referred, restricted, declined, or held, with rationale and follow-up.

Record adverse information even when the risk is accepted, distinguish reported from verified information, and identify material assumptions. Record material communications, contact attempts, inspection and visual evidence, system limitations, and post-bind changes when they affect the decision. Keep the record factual and professional; do not turn underwriting notes into coverage interpretations.

## 6. Final review and post-bind changes

Before confirming binding, perform a final authority and risk review, verify that the record is complete, and ensure that the terms match the approved decision. Communicate binding terms accurately through authorized channels. After binding, reassess any material change affecting eligibility, rating, authority, or conditions and escalate cancellation, restriction, or other corrective action through the proper authority rather than making an unsupported coverage change.
