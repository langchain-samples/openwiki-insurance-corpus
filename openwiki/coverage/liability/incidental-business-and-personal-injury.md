---
type: coverage
title: Incidental Business and Personal Injury Liability
description: Coverage analysis for incidental business activities and personal injury offenses under homeowners Coverage E and Coverage F. Compares the named HO-3, HO-4, HO-5, and HO-6 editions with the HO-24-82 personal injury endorsement and separates contractual coverage from claim-handling guidance.
tags: [coverage, liability, homeowners-insurance, business-activities, personal-injury]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:58:07.486Z
sources:
  - id: openwiki-source-140687b379118f9f7520b12c
    resource: repo://forms/HO/MS/HO-04-12/2018-09.md
  - id: openwiki-source-f4fc59de1cb7591d8be379e1
    resource: repo://forms/HO/MS/HO-24-82/2011-05.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-ea6397bf6ad5bac1c652ab3a
    resource: repo://forms/HO/MS/HO-4/2021-10.md
  - id: openwiki-source-25d651d4a45fc0fd8ab047e2
    resource: repo://forms/HO/MS/HO-5/2022-06.md
  - id: openwiki-source-9a3362ddf208da1fe1570617
    resource: repo://forms/HO/MS/HO-6/2023-02.md
  - id: openwiki-source-b835c3d80d50a5ec159c2c2a
    resource: repo://guidelines/claims/liability-claim-handling.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:58:07.486Z" }
---

# Incidental Business and Personal Injury Liability

## Scope and controlling documents

This page covers two different liability questions:

1. Whether **Coverage E — Personal Liability** responds to third-party bodily injury or property damage connected with an activity that may be a business; and
2. Whether **Coverage F — Medical Payments to Others** can pay medical expenses without a liability finding when the injury is connected with that activity.

A third question arises only when the policy includes **HO-24-82 — Personal Injury Coverage**: whether a listed personal-injury offense, such as defamation or invasion of privacy, is covered. HO-24-82 is not a general business-liability policy and does not turn every advertising, reputational, or business dispute into a covered personal injury.

The cited base forms are different editions: HO-3 (2024-03), HO-4 (2021-10), HO-5 (2022-06), and HO-6 (2023-02). Their similar headings do not make their exclusions interchangeable. The policy in force, its definitions, applicable limits, exclusions, conditions, and endorsements must be read together.

```mermaid
flowchart TD
    A["Reported third party matter"] --> B{"Classify the alleged harm"}
    B -->|"Bodily injury or property damage"| C["Coverage E analysis"]
    B -->|"Accidental bodily injury medical expense"| D["Coverage F analysis"]
    B -->|"Listed personal injury offense"| E["HO-24-82 analysis"]
    C --> F{"Business connection"}
    D --> F
    E --> G{"Listed offense and policy period"}
    F -->|"No"| H["Apply ordinary grant and exclusions"]
    F -->|"Yes"| I["Apply form specific business exclusion and exception"]
    G -->|"Yes"| J["Apply endorsement exclusions and limit"]
    G -->|"No"| K["No endorsement coverage on this record"]
    H --> L["Check limits conditions and other endorsements"]
    I --> L
    J --> L
```

*This flow shows the coverage-routing sequence; it does not replace the applicable policy language.*

## What counts as a business

The business definition is an important threshold issue, not a label supplied by the claimant. All four named base editions generally use economic gain as the central concept, but the details differ:

| Form edition | Definition detail relevant to incidental activity |
|---|---|
| HO-3 2024-03 | Business includes activity for economic gain, whether conducted at or away from an insured location, and includes economically motivated rental activity; unpaid volunteer activity is excluded from the definition. ([HO-3, DEF.7](../../../forms/HO/MS/HO-3/2024-03.md#L67-L67)) |
| HO-4 2021-10 | Business includes activity for economic gain, including a compensated service away from the residence premises; an activity customarily undertaken without a profit motive and not a regular occupation is excluded from the definition. ([HO-4, DEF.7](../../../forms/HO/MS/HO-4/2021-10.md#L55-L55)) |
| HO-5 2022-06 | Business is a trade, profession, occupation, or other activity engaged in for compensation or financial gain. ([HO-5, DEF.7](../../../forms/HO/MS/HO-5/2022-06.md#L67-L67)) |
| HO-6 2023-02 | Business includes compensated services, property rented to others for compensation, and profitable activity from the residence premises; a personal hobby not conducted for economic gain is excluded. ([HO-6, DEF.7](../../../forms/HO/MS/HO-6/2023-02.md#L55-L55)) |

Accordingly, an occasional unpaid favor, hobby, or volunteer activity may fall outside “business” under the applicable definition, but compensation, profit motive, regularity, rental activity, and the location of the activity must be tested against the edition in force. That classification does not by itself establish coverage: the insuring agreement and all exclusions still apply.

## Coverage E — Personal Liability

### Common grant, but edition-specific wording

Each named base form grants liability coverage for damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence, and each provides a defense for a covered claim or suit. The operative wording differs:

- **HO-3 2024-03** pays damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence, and covers occurrences at an insured location or personal activities; its defense ends when the applicable limit is exhausted. ([HO-3, Coverage E E.1–E.6](../../../forms/HO/MS/HO-3/2024-03.md#L935-L947))
- **HO-4 2021-10** provides Coverage E for legally owed damages caused by an occurrence, provides a defense at the insurer’s expense, and ends the defense when the applicable limit has been paid. ([HO-4, Coverage E E.1–E.5](../../../forms/HO/MS/HO-4/2021-10.md#L1009-L1025))
- **HO-5 2022-06** pays damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence, provides a defense, and ends the defense when the applicable limit is exhausted. ([HO-5, Coverage E E.1–E.7](../../../forms/HO/MS/HO-5/2022-06.md#L1131-L1150))
- **HO-6 2023-02** pays damages for which an insured is legally liable because of bodily injury or property damage caused by an occurrence, provides a defense, and ends the defense when the applicable limit is exhausted. ([HO-6, Coverage E E.1–E.7](../../../forms/HO/MS/HO-6/2023-02.md#L1018-L1035))

Coverage E is therefore an indemnity-and-defense grant for covered bodily injury or property damage; it is not a no-fault medical-payments grant and it does not eliminate the business exclusion.

### Business exclusions and incidental-activity treatment

The business result must be selected by edition rather than copied from one homeowners form to another:

| Form edition | Coverage E treatment |
|---|---|
| HO-3 2024-03 | Coverage E excludes bodily injury or property damage arising out of a business conducted by an insured, **but the exclusion does not apply to activities ordinarily incident to nonbusiness pursuits**. ([HO-3, E.7–E.8](../../../forms/HO/MS/HO-3/2024-03.md#L947-L950)) |
| HO-4 2021-10 | Coverage E excludes bodily injury or property damage arising out of or in connection with a business conducted from any location, whether or not the business is owned or operated by the insured. The quoted Coverage E provision has no matching incidental-nonbusiness exception. ([HO-4, E.8–E.10](../../../forms/HO/MS/HO-4/2021-10.md#L1025-L1032)) |
| HO-5 2022-06 | Coverage E excludes business-connected bodily injury or property damage, and separately excludes a business pursuit; the business-pursuit exclusion **does not apply to activities ordinarily incident to nonbusiness pursuits**. ([HO-5, E.8–E.11](../../../forms/HO/MS/HO-5/2022-06.md#L1150-L1158)) |
| HO-6 2023-02 | Coverage E excludes bodily injury or property damage arising out of or in connection with a business, **but the exclusion does not apply when coverage is expressly provided by the policy**. ([HO-6, E.8–E.11](../../../forms/HO/MS/HO-6/2023-02.md#L1033-L1040)) |

The practical distinction is material. Under HO-3 and HO-5, the cited Coverage E wording itself preserves ordinarily incidental nonbusiness activities. HO-4 does not contain that same exception in the cited grant. HO-6 requires an express policy provision; “incidental” alone is not the HO-6 wording. In every edition, separately test professional services, vehicles, watercraft, aircraft, premises, contractual liability, property in the insured’s care, custody, or control, and other applicable exclusions. For example, the HO-3 edition separately excludes professional services and business-connected vehicles and watercraft, even though its business exclusion has an incidental-activity exception. ([HO-3, E.8–E.15](../../../forms/HO/MS/HO-3/2024-03.md#L947-L965))

## Coverage F — Medical Payments to Others

Coverage F is separate from Coverage E. It pays necessary medical expenses for accidental bodily injury under its own conditions and does not require proof that the insured is legally liable. The four editions differ in the surrounding eligibility and timing language, but all four expressly address business:

- **HO-3 2024-03** pays necessary medical expenses for accidental bodily injury without regard to the insured’s legal liability; it covers certain people on or away from an insured location and excludes medical expenses arising out of a business, while preserving activities ordinarily incidental to nonbusiness pursuits. ([HO-3, F.1–F.8 and F.19–F.20](../../../forms/HO/MS/HO-3/2024-03.md#L985-L1010))
- **HO-4 2021-10** pays necessary medical expenses for accidental bodily injury without regard to fault, subject to its three-year timing and eligibility provisions; it excludes bodily injury arising out of or in connection with a business conducted by an insured, whether for profit or not. ([HO-4, F.1–F.6 and F.11–F.13](../../../forms/HO/MS/HO-4/2021-10.md#L1077-L1098))
- **HO-5 2022-06** pays necessary medical expenses for accidental bodily injury and covers people on or away from an insured location under the stated conditions; it excludes bodily injury arising from a business conducted from an insured location or engaged in by an insured, whether or not operated for profit. ([HO-5, F.1–F.8 and F.17–F.18](../../../forms/HO/MS/HO-5/2022-06.md#L1199-L1228))
- **HO-6 2023-02** pays necessary medical expenses incurred within three years after an accident without regard to legal liability; it excludes bodily injury arising out of or in connection with a business engaged in by an insured, whether conducted by the insured or another person. ([HO-6, F.1–F7 and F.11–F.12](../../../forms/HO/MS/HO-6/2023-02.md#L1066-L1090))

Thus, Coverage F should not be used to bypass a Coverage E business exclusion. First determine whether the injury and claimant satisfy Coverage F; then apply that edition’s business and other medical-payments exclusions. A no-fault payment is not an admission of liability under the cited forms.

## Personal injury offenses: HO-24-82

### What the endorsement covers

**HO-24-82 (2011-05) is the acting document for this personal-injury coverage.** It provides Personal Injury Coverage for an insured legally responsible for damages because of personal injury arising from an offense committed during the policy period. The offense must arise from ownership, maintenance, or use of an insured location or from personal activities, and the endorsement provides a defense for a covered claim or suit. ([HO-24-82, opening provisions and W.1–W.8](../../../forms/HO/MS/HO-24-82/2011-05.md#L16-L31))

The endorsement defines personal injury to include:

- false arrest, detention, or imprisonment;
- malicious prosecution;
- wrongful eviction, wrongful entry, or invasion of the right of private occupancy; and
- oral or written publication that slanders, libels, defames, or violates a person’s right of privacy.

Those listed offenses are the coverage boundary. A demand alleging reputational harm, privacy harm, or an advertising dispute still must identify a covered offense, a covered insured, a qualifying location or personal activity, a policy-period offense, and damages for which the insured is legally responsible. ([HO-24-82, W.1–W.8](../../../forms/HO/MS/HO-24-82/2011-05.md#L49-L63))

This endorsement’s publication and privacy offenses are the relevant personal-injury treatment in the cited materials. They should not be relabeled as a general “advertising injury” grant without checking the actual endorsement and policy wording.

### Business exclusions and the incidental relationship

HO-24-82 excludes personal injury arising from an insured’s business pursuits and from business activities conducted from an insured location. **The endorsement itself provides the relationship rule:** its opening exclusion does not apply when the policy otherwise provides coverage for a permitted incidental activity, and W.15 does not apply to activities ordinarily incidental to nonbusiness pursuits. ([HO-24-82, opening exclusions](../../../forms/HO/MS/HO-24-82/2011-05.md#L35-L43); [HO-24-82, W.14–W.16](../../../forms/HO/MS/HO-24-82/2011-05.md#L65-L79))

That relationship does not erase the endorsement’s other exclusions. HO-24-82 still excludes, among other things, knowing rights violations, knowing false publication, prior publication, criminal acts, professional services, employment-related practices, and business-connected privacy or information conduct. ([HO-24-82, W.9–W.16 and W.39–W.46](../../../forms/HO/MS/HO-24-82/2011-05.md#L65-L79); [HO-24-82, W.39–W.46](../../../forms/HO/MS/HO-24-82/2011-05.md#L121-L145))

Do not use HO-24-82 to restore excluded Coverage E bodily injury or property damage. It covers the endorsement’s defined personal injury offenses, subject to the endorsement and policy terms.

## Limits and endorsements

### Liability and personal-injury limits

Coverage E’s defense is tied to the applicable liability limit in each cited edition: HO-3, HO-4, HO-5, and HO-6 each state that the defense ends when the applicable limit is exhausted. Each also applies coverage separately to insureds without increasing the applicable limit. ([HO-3, E.3 and E.6](../../../forms/HO/MS/HO-3/2024-03.md#L939-L947); [HO-4, E.3](../../../forms/HO/MS/HO-4/2021-10.md#L1013-L1017); [HO-5, E.3](../../../forms/HO/MS/HO-5/2022-06.md#L1135-L1140); [HO-6, E.3 and E.23](../../../forms/HO/MS/HO-6/2023-02.md#L1022-L1025))

HO-24-82 likewise does not increase the limits merely because it is attached. Its limit section applies one limit to covered personal-injury damages, regardless of the number of injured persons, claimants, or legal actions, and treats related claims as arising from the same covered personal injury. ([HO-24-82, limit provisions](../../../forms/HO/MS/HO-24-82/2011-05.md#L16-L17); [HO-24-82, W.2 limit of liability](../../../forms/HO/MS/HO-24-82/2011-05.md#L207-L215))

The numeric limit is determined by the policy’s applicable declarations or limit provision; the cited coverage sections do not authorize a separate incidental-business limit. Do not infer a higher liability limit from the presence of an endorsement.

### HO-04-12 is a property endorsement, not liability coverage

**HO-04-12 (2018-09) is the acting document for its business-property subject matter.** It covers business property only as provided by its terms, leaves unmodified policy provisions unchanged, remains subject to policy conditions and exclusions, and expressly says it does not create coverage for a cause of loss or property otherwise excluded. ([HO-04-12, opening provisions](../../../forms/HO/MS/HO-04-12/2018-09.md#L16-L33))

Its business-property limit is $10,000 for business property on the residence premises, applied to the total covered loss from an occurrence. That is a property limit, not a Coverage E, Coverage F, or HO-24-82 personal-injury limit. ([HO-04-12, W.2 limit of liability](../../../forms/HO/MS/HO-04-12/2018-09.md#L167-L181))

## Coverage analysis checklist

1. **Identify the policy and edition.** Confirm the policy period, named form, declarations, and attached endorsements. Do not substitute HO-3, HO-4, HO-5, or HO-6 wording.
2. **Classify the alleged harm.** Separate bodily injury, property damage, medical expenses, and a listed personal-injury offense. A personal-injury allegation is not automatically bodily injury or property damage.
3. **Classify the activity.** Apply the policy’s business definition to compensation, profit motive, regularity, rental activity, location, and volunteer or hobby facts.
4. **Select the grant.** Use Coverage E for legally owed damages because of covered bodily injury or property damage; use Coverage F only for medical expenses meeting its separate accident, claimant, timing, and exclusion requirements; use HO-24-82 only for its defined personal-injury offenses when attached.
5. **Apply the business wording for that edition.** Check whether the form supplies an incidental-nonbusiness exception, requires an express policy provision, or contains no matching exception in the cited Coverage E provision.
6. **Apply the remaining exclusions.** At minimum, evaluate professional services, vehicles and watercraft, premises, contractual liability, property in care or control, employment or workers compensation, intentional or criminal conduct, and any offense-specific HO-24-82 exclusion.
7. **Apply limits and conditions.** Check the applicable liability or medical-payments limit, the endorsement limit, defense exhaustion language, notice, cooperation, and voluntary-payment requirements. A business-property sublimit is not a liability limit.
8. **Separate defense from indemnity.** A potentially covered allegation may require defense review even when indemnity remains disputed; defense ends when the applicable limit is exhausted under the form.

## Operational handling guidance (non-contractual)

The companion **Liability Claim Handling Guidance** is internal, non-contractual direction. It does not create coverage or alter policy terms; the policy’s insuring agreements, exclusions, endorsements, and conditions control. ([Guidance, H.0.1](../../../guidelines/claims/liability-claim-handling.md#L11-L11); [Guidance, H.5.60](../../../guidelines/claims/liability-claim-handling.md#L536-L537))

For a reported occurrence, offense, claim, or suit, the guidance calls for opening a liability file, identifying insureds and claimants, obtaining the complaint or demand and supporting materials, reviewing the policy in effect, and comparing allegations with the grant, exclusions, endorsements, and conditions. It directs a reservation of rights within 15 days after information identifies a potential coverage defense and permits defense counsel assignment when allegations potentially fall within the grant and no exclusion clearly eliminates the defense obligation. ([Guidance, H.6.1–H.6.11](../../../guidelines/claims/liability-claim-handling.md#L541-L561))

The guidance also recommends a further coverage review when an exclusion, endorsement, or condition may affect liability coverage, and says to issue a coverage position only after the material facts and policy language have been reviewed. These are handling expectations, not contractual coverage terms. ([Guidance, H.2.36](../../../guidelines/claims/liability-claim-handling.md#L247-L247); [Guidance, H.1.55–H.1.56](../../../guidelines/claims/liability-claim-handling.md#L148-L156))
