---
type: state-overlay
title: California State Overlay
description: California requirements for mandatory earthquake-coverage offers, notices, effective-date transitions, and related residential-property form implementation. Covers CDI-2014-06, CDI-2022-03, and the supplied DP-3, HO-01-04, and HO-3 editions.
tags: [California, state overlay, earthquake, residential property, notices]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-9709b20a8d828015e4701480
    resource: repo://bulletins/CA/cdi-2014-06-earthquake-offer.md
  - id: openwiki-source-7dd90be03dbdd65accd7c766
    resource: repo://bulletins/CA/cdi-2022-03-earthquake-offer.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-e727eafd0d05d9605e658315
    resource: repo://forms/HO/CA/HO-01-04/2021-06.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# California State Overlay

California’s earthquake overlay applies to admitted insurers issuing or renewing eligible residential property insurance. The required offer is separate from the underlying residential property policy: the policyholder must receive a clear opportunity to consider earthquake coverage, while acceptance remains optional. The overlay also governs the content and timing of notices, the evidence retained by the insurer, and the transition between the 2014 and 2022 bulletin regimes.

## Governing editions and transition

| Source | Edition/effective date | California role |
| --- | --- | --- |
| [California Bulletin CDI-2014-06 — Mandatory Earthquake Coverage Offer](../../bulletins/CA/cdi-2014-06-earthquake-offer.md) | 2014-06-30 | Earlier offer regime. It is superseded for policies effective on or after 2022-03-14, but remains in force for policies written under it. |
| [California Bulletin CDI-2022-03 — Mandatory Earthquake Coverage Offer](../../bulletins/CA/cdi-2022-03-earthquake-offer.md) | 2022-03-14 | Current offer and notice regime in the supplied sources. It applies from its effective date and requires implementation by that date. |
| [HO-01-04 California amendatory form, 2021-06](../../forms/HO/CA/HO-01-04/2021-06.md) | 2021-06 | California amendatory implementation; its T.57 provision expressly applies the provision as required by CDI-2022-03, B.2. |
| [HO-3 Homeowners 3 — Special Form, 2024-03](../../forms/HO/MS/HO-3/2024-03.md) | 2024-03-01 | Multistate base form; its earth-movement exclusions remain relevant to the underlying policy. |
| [DP-3 Dwelling Property 3 — Special Form, 2026-01](../../forms/DP/MS/DP-3/2026-01.md) | 2026-01-01 | Multistate base form; its earth-movement exclusions remain relevant to the underlying policy. |

The transition is date-sensitive rather than a blanket rewrite of every historical transaction: CDI-2014-06 states that CDI-2022-03 supersedes it for policies effective on or after 2022-03-14, while the 2014 edition continues for policies written under that edition ([2014 bulletin](../../bulletins/CA/cdi-2014-06-earthquake-offer.md#L1-L10)). CDI-2022-03 applies to offers made on or after the applicable effective date and requires pending transactions to be administered consistently with that date ([2022 bulletin](../../bulletins/CA/cdi-2022-03-earthquake-offer.md#L96-L115)).

```mermaid
flowchart TD
    Start["California residential property transaction"] --> Date{"Applicable policy and offer date"}
    Date --> Old["Policy written under CDI-2014-06"]
    Date --> Current["Policy effective or offer made on or after 2022-03-14"]
    Old --> OfferOld["Apply 2014 offer terms and 10 percent seismic deductible"]
    Current --> OfferCurrent["Apply 2022 offer and notice terms and 15 percent seismic deductible"]
    OfferOld --> Record["Record offer and response"]
    OfferCurrent --> Record
```

*This flow shows how the bulletin edition controls the offer requirements and deductible threshold.*

## Required earthquake-coverage offer

### CDI-2014-06 offer

Under the 2014 regime, the insurer must make the earthquake offer in connection with an applicable residential property policy, using a clear, conspicuous, understandable application, endorsement, notice, or other written communication. The offer must identify earthquake coverage as separate from the underlying policy, state the principal coverages, disclose material exclusions, conditions, and limitations, explain how the deductible applies, identify separate limits or other material restrictions, and provide a reasonable way to request coverage ([2014 bulletin](../../bulletins/CA/cdi-2014-06-earthquake-offer.md#L111-L160)).

The exact 2014 seismic-deductible threshold is **10 percent**. The offer must describe that deductible in plain language and explain its basis; it must not minimize the deductible or present it as insignificant ([2014 bulletin](../../bulletins/CA/cdi-2014-06-earthquake-offer.md#L133-L150)). The 2014 bulletin also calls for accurate disclosure of a coinsurance threshold and an ALE percentage when those concepts are applicable ([2014 bulletin](../../bulletins/CA/cdi-2014-06-earthquake-offer.md#L54-L74)). No numeric coinsurance or ALE threshold is stated in the supplied 2014 provisions.

For notices, CDI-2014-06 requires the offer notice when residential property insurance is offered and again with a renewal offer. The notice must plainly say that earthquake damage may not be covered unless purchased, distinguish earthquake coverage from the residential policy, disclose separate premium, deductible, limits, material exclusions and limitations, explain any condition affecting when coverage becomes effective, and state how to accept, decline, or obtain more information ([2014 bulletin](../../bulletins/CA/cdi-2014-06-earthquake-offer.md#L366-L437)). The supplied 2014 notice provisions do not state a separate numeric nonrenewal deadline.

The insurer remains responsible when an agent, broker, administrator, or other representative presents the offer. It must make the offer available through each distribution channel used for the underlying policy, apply underwriting standards consistently, and retain records of offers, acceptances, declinations, policy issuance, and related communications ([2014 bulletin](../../bulletins/CA/cdi-2014-06-earthquake-offer.md#L151-L180)).

### CDI-2022-03 offer

For the 2022 regime, the insurer must make an earthquake-coverage offer when issuing or renewing eligible residential property insurance. The offer must make clear that acceptance is optional, distinguish earthquake coverage from the underlying policy, identify the offering insurer and a contact route, be in writing (electronic delivery is permitted with consent), and be accessible for retention or reproduction ([2022 bulletin](../../bulletins/CA/cdi-2022-03-earthquake-offer.md#L104-L126)).

The offer must state the material terms, the property to which it applies, proposed coverage limits and their conditions, the premium or rating basis, material underwriting conditions, and the applicable deductible. The exact 2022 seismic-deductible threshold is **15 percent of the applicable covered loss** ([2022 bulletin](../../bulletins/CA/cdi-2022-03-earthquake-offer.md#L126-L165)). The 2022 bulletin separately identifies the insured-to-value threshold for replacement-cost settlement and the loss-of-use limit as material terms when applicable, but does not state numeric values for either in the supplied text ([2022 bulletin](../../bulletins/CA/cdi-2022-03-earthquake-offer.md#L54-L70)).

The insurer may use lawful underwriting standards and may provide coverage through its own form or another lawful arrangement, but it may not condition the required offer on unrelated insurance. Personnel and producers must be trained or supervised, and the insurer must correct incomplete, misleading, or inconsistent offers ([2022 bulletin](../../bulletins/CA/cdi-2022-03-earthquake-offer.md#L21-L50), [2022 bulletin](../../bulletins/CA/cdi-2022-03-earthquake-offer.md#L154-L179)).

## Notices, responses, and deadlines

The 2022 notice must be clear, conspicuous, written, and associated with the residential property policy. It must identify the insurer and policy, state that earthquake damage may not be covered unless earthquake coverage is purchased, explain how to request coverage with sufficient contact information, identify material limitations, exclusions, and deductibles, disclose underwriting requirements, and state when the earthquake premium is separate. It must also identify who will issue the earthquake coverage when another admitted insurer is involved ([2022 bulletin](../../bulletins/CA/cdi-2022-03-earthquake-offer.md#L361-L408)).

The notice must be delivered early enough to provide a meaningful opportunity to consider the offer and must not be withheld until after the related policy transaction is complete. A **notice of nonrenewal must be provided at least 75 days before nonrenewal takes effect**. The earthquake offer must be presented separately from a cancellation or nonrenewal notice when combining them would mislead, although related information may share a communication if every notice remains clear and conspicuous ([2022 bulletin](../../bulletins/CA/cdi-2022-03-earthquake-offer.md#L399-L429)).

Silence is not affirmative acceptance. The insurer must obtain authorization before adding earthquake coverage; a request for information is not a declination; and the insurer must retain evidence of delivery plus any acceptance, declination, or request for more information ([2022 bulletin](../../bulletins/CA/cdi-2022-03-earthquake-offer.md#L445-L470)). The 2014 bulletin likewise requires a reasonable opportunity to consider a declination and records capable of demonstrating the offer and response ([2014 bulletin](../../bulletins/CA/cdi-2014-06-earthquake-offer.md#L38-L50)).

## Relationship to the supplied policy forms

The underlying base forms exclude earthquake as earth movement, so a California earthquake offer must not be described as coverage already included in those forms. The 2024 HO-3 excludes loss caused by earth movement, including earthquake, landslide, mudflow, subsidence, sinkhole collapse, and related movement, and separately excludes shock waves or tremors resulting from earth movement ([HO-3 2024-03](../../forms/HO/MS/HO-3/2024-03.md#L475-L490), [HO-3 2024-03](../../forms/HO/MS/HO-3/2024-03.md#L579-L592)). The 2026 DP-3 likewise excludes loss caused by earth movement and defines the excluded movement in its peril provisions ([DP-3 2026-01](../../forms/DP/MS/DP-3/2026-01.md#L1264-L1278), [DP-3 2026-01](../../forms/DP/MS/DP-3/2026-01.md#L1441-L1451)).

The California [HO-01-04 amendatory form, 2021-06](../../forms/HO/CA/HO-01-04/2021-06.md) is the supplied California implementation link: T.57 says the provision is applied as required by California Bulletin CDI-2022-03, B.2 Requirements, subject to applicable law ([HO-01-04](../../forms/HO/CA/HO-01-04/2021-06.md#L169-L176)). Accordingly, the amendatory form implements the bulletin rather than turning the base HO-3 or DP-3 earth-movement exclusion into earthquake coverage. The underlying form exclusions and the separate California offer must be read together: the exclusion explains why the offer is necessary, while the amendatory implementation carries the California requirement into the policy form.

## Compliance checklist

- Select the applicable bulletin edition by the policy and offer effective-date rules; do not apply the 2022 edition indiscriminately to policies written under the 2014 regime.
- Make a separate, written earthquake offer when issuing or renewing eligible residential property insurance.
- State the applicable deductible exactly: 10 percent under the 2014 edition or 15 percent of applicable covered loss under the 2022 edition.
- Identify the insurer, policy or property, coverage limits, premium/rating basis, material limitations, exclusions, conditions, underwriting requirements, and request/contact method.
- Explain that the underlying residential policy may not cover earthquake damage and that earthquake premium may be separate.
- Deliver the notice in time for meaningful consideration; give nonrenewal notice at least 75 days before its effective date under CDI-2022-03.
- Do not infer acceptance from silence or an information request; obtain authorization before adding earthquake coverage.
- Retain evidence of the offer and the policyholder’s response, and ensure the California amendatory form implements the applicable bulletin.
