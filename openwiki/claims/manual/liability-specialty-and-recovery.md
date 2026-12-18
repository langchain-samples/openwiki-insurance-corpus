---
type: claims manual concept
title: Liability Specialty and Recovery
description: Operational rules for opening, investigating, defending, settling, and closing liability claims. Covers specialty escalation, authority controls, indemnity and defense separation, and preservation and referral of subrogation, contribution, and recovery opportunities.
tags: [liability claims, defense, indemnity, subrogation, contribution, recovery]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:24:20.119Z
sources:
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:24:20.119Z" }
---

# Liability Specialty and Recovery

Liability handling combines fact development, coverage analysis, defense coordination, settlement control, and recovery preservation. The governing policy and claim facts determine coverage, defense, and settlement obligations; this page summarizes the handling practices in the claims guidance and manual rather than replacing policy terms.

## Operating model

```mermaid
flowchart TD
    A["Receive occurrence, offense, claim, or suit notice"] --> B["Open file and acknowledge receipt"]
    B --> C["Identify insureds, claimant, allegations, and service facts"]
    C --> D["Review policy, coverage grant, exclusions, and conditions"]
    D --> E{"Potential defense obligation?"}
    E -->|Yes| F["Assign counsel and control privileged coverage analysis"]
    E -->|No or unclear| G["Escalate coverage review and preserve position"]
    F --> H["Develop facts, liability, damages, and defense"]
    G --> H
    H --> I["Check other insurers, indemnitors, and responsible parties"]
    I --> J{"Recovery opportunity?"}
    J -->|Yes| K["Preserve evidence and notify recovery resource"]
    J -->|No| L["Continue claim evaluation"]
    K --> L
    L --> M{"Settlement or disposition ready?"}
    M -->|Yes| N["Confirm authority, terms, release, and recovery effects"]
    M -->|No| H
    N --> O["Resolve defense, indemnity, expense, recovery, and reporting duties"]
    O --> P["Retain analysis, payments, releases, reports, and closing rationale"]
```

*This flow shows the controlled path from liability notice through defense, recovery review, settlement authority, and closure.*

## Specialty intake and early triage

Open a liability file when notice of an occurrence, offense, claim, or suit arrives, and record receipt acknowledgement. Identify every named insured, additional insured, claimant, witness, allegation, and service detail before making a coverage decision. Obtain the complaint or demand, summons, correspondence, and supporting materials; preserve envelopes, electronic transmission details, service information, photographs, recordings, messages, and physical evidence without altering originals.

The first evaluation should distinguish alleged fault from confirmed fault. Do not admit liability or make a coverage, liability, or damages commitment before the facts and authority support it. Identify bodily-injury allegations at opening and route medical information through appropriate handling channels. Inspect damaged property when it will assist liability or damage evaluation, and obtain repair information where property damage is alleged.

Refer serious injury, fatality, intentional-conduct, complex-liability, unusual coverage, litigation, or settlement matters for supervisory or specialist review. Specialty referral does not stop ordinary necessary handling: continue investigation and communication unless the referral direction requires otherwise. The manual also requires appropriate assignment based on loss characteristics and specialized resources for complex exposures.

## Coverage, defense, and indemnity

Review the policy in effect for the occurrence or offense before assigning counsel. Compare the allegations with the coverage grant, exclusions, endorsements, and conditions. When information identifies a potential coverage defense, issue a reservation of rights within 15 days; describe it accurately as a reservation, not as a denial, acceptance, or payment commitment.

The duty to defend is broader than the duty to indemnify. Appoint defense counsel when allegations potentially fall within the coverage grant and no exclusion clearly eliminates the defense obligation. Give counsel the complaint, coverage correspondence, known facts, and litigation instructions, while directing counsel not to disclose privileged coverage analysis to claimants or other adverse parties. Do not delay necessary defense activity while prior-loss or coverage information is being investigated.

Keep defense expense distinct from indemnity exposure when allegations are mixed or indemnity remains unresolved. Monitor discovery, motions, mediation, trial preparation, counsel spending, and changes in litigation strategy. Settlement review must consider allegations, damages, release terms, response requirements, defense cost, indemnity, and any restricted or punitive damages allegations.

## Other responsibility and recovery

Review early facts for possible subrogation, contribution, indemnity, or other recovery. Another insurer, indemnitor, employer, contractor, property manager, manufacturer, utility, or other responsible party may share responsibility. Preserve evidence and relevant records before inspection, mitigation, repair, destructive testing, disposal, release, or settlement can impair recovery. The investigation should preserve information without making liability admissions.

When a viable recovery opportunity is identified, notify the appropriate recovery resource and continue liability handling while recovery review proceeds. Before approving a release or settlement, protect subrogation, contribution, and indemnity opportunities. Obtain approval for agreements affecting another insurer’s rights, contribution position, or subrogation recovery. A proposed agreement with nonstandard indemnity, confidentiality, consent, admission, or future-performance language requires referral because it may create obligations beyond payment of the claim.

## Settlement and authority

Confirm assigned authority before making a settlement offer, accepting a demand, authorizing counsel, or approving expense. Evaluate total known exposure—not merely the claimant’s demand—including indemnity, allocated expense, anticipated defense cost, and related obligations. Do not split payments or expense approvals to avoid referral. Document the facts supporting the authority request, known coverage issues, defense strengths and weaknesses, offers and demands, urgency, and any approval conditions.

Preliminary discussions with counsel may address settlement parameters while authority is pending, but must state that no commitment has been approved. Renew authority when material facts, damages, venue, litigation posture, terms, or release language changes. Obtain a complete release before payment on behalf of an insured unless counsel approves another resolution method, and communicate material developments to the insured and appointed counsel.

## Closure and records

Close only after confirming that defense, indemnity, expense, recovery, and reporting obligations are resolved. Retain the coverage analysis, payment records, releases, litigation reports, and closing rationale in the electronic file. Maintain a chronological activity record and document material conversations, referrals, approvals, and evidence sources. Reopen the claim when material new information arrives after closure.

## Sources

<!-- openwiki: broken internal link [../../guidelines/claims/liability-claim-handling.md] file "../../guidelines/claims/liability-claim-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Liability claim handling guideline](../../guidelines/claims/liability-claim-handling.md)
<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Claims manual](../../manuals/claims/manual.md)
