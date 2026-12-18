---
type: state regulatory overlay
title: California State Overlay
description: California-specific rules for mandatory earthquake coverage offers, disclosures, records, filings, claim handling, and policy-form implementation. The overlay distinguishes the superseded 2014 bulletin from the effective 2022 requirements and relates them to the California HO 01 04 endorsement.
tags: [California, earthquake, state overlay, disclosures, underwriting, claims]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-9709b20a8d828015e4701480
    resource: repo://bulletins/CA/cdi-2014-06-earthquake-offer.md
  - id: openwiki-source-7dd90be03dbdd65accd7c766
    resource: repo://bulletins/CA/cdi-2022-03-earthquake-offer.md
  - id: openwiki-source-e727eafd0d05d9605e658315
    resource: repo://forms/HO/CA/HO-01-04/2021-06.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---

# California State Overlay

California residential-property business carries a mandatory earthquake-coverage offer obligation. The offer is separate from the underlying residential property policy: the insurer must explain that earthquake damage may not be covered unless earthquake coverage is purchased, describe material terms and limitations, and provide a meaningful way to accept or decline. The current bulletin applies to eligible new business and renewals and is effective **2022-03-14**.

This overlay complements the general [earthquake peril model](../coverage/perils/earthquake.md) with California offer, notice, filing, and implementation rules. It should be read with the policy-assembly guidance for [editions and state attachments](../policy-assembly/editions-and-state-attachments.md).

## Governing bulletin and transition

- [CDI-2022-03 — Mandatory Earthquake Coverage Offer](../../bulletins/CA/cdi-2022-03-earthquake-offer.md) is the operative bulletin for offers on and after 2022-03-14. It requires a written offer, with electronic delivery permitted when the applicant or insured has consented to it; the recipient must be able to retain or reproduce the offer.
- [CDI-2014-06 — Mandatory Earthquake Coverage Offer](../../bulletins/CA/cdi-2014-06-earthquake-offer.md) is marked superseded by the 2022 bulletin for policies effective on or after 2022-03-14, while remaining applicable to policies written under that edition. Its stated seismic deductible is 10 percent; the 2022 bulletin states 15 percent of applicable covered loss. Do not mix the editions when selecting offer language or deductible disclosures.

The current bulletin also calls for carrier implementation in the underwriting-manual state exception, identified as **Personal Lines Underwriting Manual, R520 Rule 520 — California State Exceptions**. Eligibility and offer behavior therefore belong in the carrier's California underwriting implementation rather than being inferred from generic earthquake handling.

## Required offer and disclosure behavior

For an eligible residential property policy, the insurer must:

1. Make the offer when issuing or renewing the policy, in clear and conspicuous written form. The notice identifies the offering insurer and the related residential property policy.
2. Explain that earthquake damage may not be covered by the residential property policy, identify how to request coverage, and provide contact information. The offer may be supplied by the insurer or another admitted insurer, but the responsible issuing entity must be identified.
3. State material coverage terms, including limits, exclusions, conditions, premium or rating basis, and the **15% seismic deductible** under the 2022 bulletin. The offer must distinguish that deductible from other policy deductibles.
4. Give the policyholder a reasonable opportunity to consider the offer. It must not be hidden inside a completed transaction, misleading advertising, or an unrelated cancellation/nonrenewal communication.
5. Obtain affirmative authorization before adding earthquake coverage. Silence is not acceptance; a request for information is not itself a declination. Acceptance and declination must be confirmed in writing.
6. Update the offer before acceptance when a material change affects the coverage, and issue documentation consistent with the terms accepted.

A nonrenewal notice must be provided at least **75 days before** nonrenewal takes effect. The earthquake offer must remain distinct and must not imply that declining earthquake coverage is the reason for nonrenewal unless that statement is accurate and lawful.

```mermaid
flowchart TD
    A["Issue or renew eligible residential policy"] --> B["Deliver clear written earthquake offer"]
    B --> C["Disclose coverage, limits, exclusions, premium, and 15% deductible"]
    C --> D{"Policyholder response"}
    D -->|"Accepts affirmatively"| E["Confirm terms and issue coverage documentation"]
    D -->|"Declines"| F["Confirm declination in writing"]
    D -->|"No response or asks questions"| G["Do not infer acceptance; retain offer record"]
    E --> H["Retain offer, response, and implementation records"]
    F --> H
    G --> H
```

*This flow shows the current bulletin's offer, response, documentation, and record-retention path.*

## Filing, systems, and operational controls

Before use, the insurer must file the offer and related applications, elections, rejections, acknowledgements, notices, endorsements, and disclosures. Filed materials must identify the applicable policy forms, terms, delivery method, and response-documentation procedure. Revised or replacement materials must be filed before use, and effective filings must be applied consistently without reverting to superseded materials.

The insurer remains responsible when producers, representatives, administrators, or third parties prepare or deliver the offer. It must train and supervise those participants, test automated systems after material changes, control translated communications, monitor complaints and recurring errors, and correct material defects—including issuing corrected notices when an error could affect the policyholder's decision. Offer and response records must identify the recipient, policy or application, delivery method, disposition, and any eligibility determination; they must be reproducible for Department review.

## Claims and form relationship

CDI-2022-03 separately sets claims standards for earthquake coverage: prompt acknowledgment, reasonable investigation, clear explanations for denials or limitations, payment of undisputed covered amounts without unreasonable delay, consistent deductible application, and preservation of claim records. These standards govern claims under earthquake coverage; they do not turn the underlying homeowners policy into earthquake coverage.

The [HO 01 04 California Amendatory Endorsement, 2021-06](../../forms/HO/CA/HO-01-04/2021-06.md) contains California form language that is relevant when assembling or interpreting the policy. Its earthquake provisions state a **15% deductible** of applicable covered property value, treat earth movement as covered only when earthquake coverage applies, adjust damage from the same earthquake occurrence together, and retain the insured's duties to mitigate, preserve property, report loss, cooperate, and submit to examination when required. The endorsement is a policy-form attachment; it is not a substitute for the separate mandatory offer and disclosure workflow.

### Implementation checklist

- Select the bulletin edition by the policy's applicable effective-date regime; do not combine 2014 and 2022 deductible or disclosure language.
- Apply California eligibility through the carrier's R520 state-exception implementation.
- Attach or reference the approved California form materials and ensure the offer matches the issued coverage.
- Capture affirmative acceptance or explicit declination; never treat silence as acceptance.
- Preserve delivery, response, filing, and correction evidence for Department examination.
- Route earthquake claims through the earthquake coverage terms and the current bulletin's claims controls, including the applicable deductible and policy conditions.
