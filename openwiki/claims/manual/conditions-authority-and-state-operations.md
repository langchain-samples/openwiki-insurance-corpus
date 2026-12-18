---
type: claims-guidance
title: Claims Conditions, Authority, and State Operations
description: Operational guidance for adjuster authority, claim-file controls, post-loss duties, proof of loss, appraisal, suit handling, prompt-payment monitoring, catastrophe operations, and state-specific claim procedures. Separates internal manual controls from policy conditions and state handling standards.
tags: [claims handling, adjuster authority, proof of loss, appraisal, prompt payment, catastrophe operations, state procedures]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-3bd145be9dd2d256294b3e9a
    resource: repo://bulletins/NC/ncdoi-2021-06-claims-handling.md
  - id: openwiki-source-d2d0e0eee59ab93741467060
    resource: repo://bulletins/TX/b-2019-02-prompt-payment.md
  - id: openwiki-source-e727eafd0d05d9605e658315
    resource: repo://forms/HO/CA/HO-01-04/2021-06.md
  - id: openwiki-source-a8c95d71a2a2351aaf8e360c
    resource: repo://forms/HO/FL/HO-01-09/2023-07.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---
# Claims Conditions, Authority, and State Operations

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
This page is a working map for handling a property claim from intake through closure. It combines the [Property Claims Handling Manual](../../manuals/claims/manual.md), policy conditions in the California, Florida, and Texas forms, and state claim-handling bulletins. The sources do not have the same legal function:

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- The **manual** is an internal operating and authority control. It does not alter coverage or create obligations to an insured ([manual 1.A–1.G](../../manuals/claims/manual.md)).
- A **policy form or amendatory provision** states contractual duties, conditions, and payment terms for the policy edition and risk at issue.
<!-- openwiki: broken internal link [../../bulletins/NC/ncdoi-2021-06-claims-handling.md] file "../../bulletins/NC/ncdoi-2021-06-claims-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/TX/b-2019-02-prompt-payment.md] file "../../bulletins/TX/b-2019-02-prompt-payment.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- A **state bulletin** states regulatory claim-handling standards for the jurisdiction and effective period. It can apply to delegated work; delegation does not transfer the insurer's responsibility. See [North Carolina Bulletin NCDOI-2021-06](../../bulletins/NC/ncdoi-2021-06-claims-handling.md) and [Texas Bulletin B-2019-02](../../bulletins/TX/b-2019-02-prompt-payment.md).

When sources conflict or a deadline is unclear, preserve the receipt and decision dates, identify the controlling policy and jurisdiction, and escalate before communicating a definitive position. Do not convert an internal diary target into a contract term or regulatory requirement.

## Operating path

```mermaid
flowchart TD
    Intake["Receive claim and timestamp notice"] --> Jurisdiction["Identify policy edition and state standard"]
    Jurisdiction --> Contact["Acknowledge and establish handling channel"]
    Contact --> Protect["Address safety and mitigation"]
    Protect --> Investigate["Investigate cause, coverage, scope, and value"]
    Investigate --> Ready{"Material information sufficient?"}
    Ready -->|No| Request["Make focused request and diary the response"]
    Request --> Investigate
    Ready -->|Yes| Decision["Accept, deny, or explain remaining issue"]
    Decision --> Payment["Pay supported amount within controlling terms"]
    Payment --> Dispute{"Proof, appraisal, or suit issue?"}
    Dispute -->|No| Close["Review obligations and close or reopen"]
    Dispute -->|Yes| Escalate["Preserve record and route to authority or counsel"]
    Escalate --> Close
```

*This flow shows the manual's control sequence; the applicable policy and state standard determine the legal deadline at each timed step.*

## 1. Authority and file controls

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
At assignment, record the claim role, authority status, restrictions, policy, named insured or claimant, loss location, reported date, and source of notice. The manual limits an adjuster to investigation, evaluation, negotiation, and payment activity within delegated authority; changing policy terms or waiving conditions requires separate carrier approval ([manual 1.A–1.G](../../manuals/claims/manual.md)). A loss evaluated above $25,000 must be referred before the carrier is committed to settlement or payment, and no transaction may be split to evade an authority referral ([manual 1.V–1.W](../../manuals/claims/manual.md)).

<!-- openwiki: broken internal link [../../bulletins/NC/ncdoi-2021-06-claims-handling.md] file "../../bulletins/NC/ncdoi-2021-06-claims-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/TX/b-2019-02-prompt-payment.md] file "../../bulletins/TX/b-2019-02-prompt-payment.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The file is the authoritative handling record. Maintain a chronological record of notice, contacts, requests, inspections, decisions, approvals, payments, and transfers. Preserve the source and delivery record for material communications, including oral communications. The manual requires a complete file for coverage, damage, payment authority, and oversight; the North Carolina and Texas bulletins likewise require records sufficient to show material communications, investigation, evaluation, decisions, and payment activity ([NC bulletin B.1.10 and B.2.4](../../bulletins/NC/ncdoi-2021-06-claims-handling.md); [TX bulletin B.1.15 and B.2.3–B.2.4](../../bulletins/TX/b-2019-02-prompt-payment.md)).

Keep these distinctions visible in notes and correspondence:

1. **Reported facts** are what the insured or claimant says happened.
2. **Investigation** develops cause, scope, ownership, condition, and other evidence.
3. **Coverage analysis** applies the policy to the established facts.
4. **Valuation** measures covered damage and payment, including deductible, depreciation, limits, and interested-party issues.
5. **Authority action** approves a commitment, reservation, denial, settlement, payment, referral, or exception.

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/NC/ncdoi-2021-06-claims-handling.md] file "../../bulletins/NC/ncdoi-2021-06-claims-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/TX/b-2019-02-prompt-payment.md] file "../../bulletins/TX/b-2019-02-prompt-payment.md" does not exist. Fix the href or restore the target, then delete this comment. -->
An estimate is not a coverage decision. Investigation, inspection, a request for proof of loss, or an advance payment should not be described as acceptance of coverage unless the approved determination says so. Do not promise repair results, contractor performance, or payment beyond the established authority. Vendors and independent adjusters may supply work product, but the carrier retains claim-handling responsibility and must review material recommendations ([manual 1.AM and 1.AQ](../../manuals/claims/manual.md); [NC bulletin B.2.39–B.2.40](../../bulletins/NC/ncdoi-2021-06-claims-handling.md); [TX bulletin B.2.29–B.2.30](../../bulletins/TX/b-2019-02-prompt-payment.md)).

## 2. Post-loss duties and claim investigation

The controlling form determines what the insured must do and what the carrier may request. Common duties in the seeded forms include prompt notice, reasonable protection from further damage, preservation and inspection of damaged property, cooperation, records and receipts, information about other insurance and interested parties, truthful responses, and examination under oath when reasonably requested.

The forms also preserve important boundaries:

<!-- openwiki: broken internal link [../../forms/HO/CA/HO-01-04/2021-06.md] file "../../forms/HO/CA/HO-01-04/2021-06.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **California HO-01-04 (2021-06):** the insured must protect property, keep expense records, allow inspection, provide a proof of loss when reasonably requested, identify other insurance and liens or mortgages, and preserve damaged property when reasonably possible. The carrier must explain additional information requests and may pay an undisputed amount without waiving evaluation of the balance ([California claims-handling conditions T.7–T.18 and T.27–T.30](../../forms/HO/CA/HO-01-04/2021-06.md)).
<!-- openwiki: broken internal link [../../forms/HO/FL/HO-01-09/2023-07.md] file "../../forms/HO/FL/HO-01-09/2023-07.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **Florida HO-01-09 (2023-07):** the insured must protect and preserve property, provide a signed and sworn proof of loss when requested, supply reasonably related records, cooperate, and preserve evidence. The carrier may obtain expert or appraiser assistance without that activity constituting coverage, and may pay an undisputed portion while other matters remain under review ([Florida claims-handling conditions T.1–T.21 and T.33–T.49](../../forms/HO/FL/HO-01-09/2023-07.md)).
<!-- openwiki: broken internal link [../../forms/HO/TX/HO-01-45/2022-01.md] file "../../forms/HO/TX/HO-01-45/2022-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **Texas HO-01-45 (2022-01):** the insured must give prompt notice, protect and preserve property, provide a signed and sworn proof of loss when requested, and supply reasonably related information. The form expressly separates investigation, requests, and payment from an admission of coverage and permits reevaluation when material information appears ([Texas claims-handling conditions T.1–T.10, T.20–T.30, and T.41–T.49](../../forms/HO/TX/HO-01-45/2022-01.md)).

Request only information material to cause, coverage, ownership, valuation, payment, or a policy condition. State why a request is needed, avoid repeating information already in the file, and diary receipt and review. A material inconsistency is a reason for focused investigation or referral, not an unsupported fraud conclusion. Preserve original records and do not discard or alter evidence merely because a claim is disputed.

## 3. Proof of loss

A proof of loss is the insured's formal statement of the claimed amount and supporting facts. It is not, by itself, a coverage determination, appraisal award, or admission that the claimed amount is owed. On receipt:

1. Record the request, controlling provision, deadline, recipient, delivery method, and response status.
2. Review promptly for signature or oath where required, claimed amount, loss facts, property interest, and supporting material.
3. Identify specific deficiencies and request a correction when missing information prevents meaningful evaluation. Do not reject a substantively sufficient submission only because it is not on a preferred carrier form.
4. Compare the submission with inspection findings, reported facts, estimates, ownership evidence, and other claim records.
5. Preserve the submission, drafts, attachments, delivery evidence, correspondence, and any withdrawal or reduction of the claimed amount.

<!-- openwiki: broken internal link [../../forms/HO/CA/HO-01-04/2021-06.md] file "../../forms/HO/CA/HO-01-04/2021-06.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/FL/HO-01-09/2023-07.md] file "../../forms/HO/FL/HO-01-09/2023-07.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/TX/HO-01-45/2022-01.md] file "../../forms/HO/TX/HO-01-45/2022-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The California form requires a proof of loss when reasonably requested and specifies facts of loss, each insured's interest, amount claimed, other insurance, and known liens or mortgages ([California T.15–T.16](../../forms/HO/CA/HO-01-04/2021-06.md)). Florida requires a signed, sworn proof with information known to the insured concerning the loss ([Florida HO-01-09 (2023-07) T.7](../../forms/HO/FL/HO-01-09/2023-07.md)). Texas permits a signed and sworn request stating information reasonably necessary to evaluate the claim ([Texas HO-01-45 (2022-01) T.4](../../forms/HO/TX/HO-01-45/2022-01.md)). Use the exact controlling edition; do not import a deadline or content requirement from another state's form.

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
A proof containing altered records, material misstatements, or unexplained valuation changes should be referred through the special-investigation or supervisory channel. Describe observed facts, preserve originals, and do not accuse the insured of fraud without evidence and required authority. If an undisputed covered amount is payable, do not hold it solely because a broader proof remains disputed; document the unresolved portion and the authority for payment ([manual 11.E–11.O](../../manuals/claims/manual.md)).

## 4. Appraisal and suit handling

### Appraisal

Appraisal addresses the amount of loss, not coverage, causation, policy interpretation, or whether property is excluded. Analyze a demand promptly, separate valuation issues from coverage issues, and refer a mixed or unclear demand. If appraisal proceeds, respond in writing through the assigned representative or counsel, select a competent and impartial appraiser, check conflicts, provide relevant factual valuation material, and preserve the appointments, communications, estimates, award, and scope record.

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/CA/HO-01-04/2021-06.md] file "../../forms/HO/CA/HO-01-04/2021-06.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The manual requires appraisers to agree on an umpire within **15 days** and directs immediate referral if they cannot agree ([manual 11.R–11.Z](../../manuals/claims/manual.md)). That is an internal operating rule. It must not be presented as a universal statutory or policy deadline. The California form states that appraisal may be required when the parties disagree on the amount of loss and does not determine coverage or other issues ([California T.43](../../forms/HO/CA/HO-01-04/2021-06.md)). Confirm the applicable form before stating that appraisal is mandatory, binding, unavailable, or subject to a particular selection period.

Review an award for signatures, completeness, stated items, and apparent scope before payment. Apply it only where coverage and claim conditions support payment, and keep any unresolved coverage or condition issue separate. Do not withhold a supported payment merely because the carrier dislikes the valuation result; refer an irregular or out-of-scope award. Record the payment trigger and timing basis under the applicable coverage terms.

### Suit and threatened litigation

Refer a demand, complaint, summons, legal paper, or material threat promptly to claim authority and, when directed, authorized counsel. Preserve the claim file and potentially relevant records; do not overwrite routine notes or destroy material evidence. Route substantive communications through counsel after representation is established, but continue appropriate fact development unless counsel or authority directs otherwise. Evaluate settlement using supported value, coverage position, litigation posture, and authority limits—not appraisal status alone.

<!-- openwiki: broken internal link [../../forms/HO/CA/HO-01-04/2021-06.md] file "../../forms/HO/CA/HO-01-04/2021-06.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/FL/HO-01-09/2023-07.md] file "../../forms/HO/FL/HO-01-09/2023-07.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/TX/HO-01-45/2022-01.md] file "../../forms/HO/TX/HO-01-45/2022-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Suit provisions vary materially by form. The California 2021-06 form requires compliance with policy terms and states a **one-year-after-loss** action period ([California T.7.1–T.7.3](../../forms/HO/CA/HO-01-04/2021-06.md)). The Florida 2023-07 form states a **five-year-after-loss** period ([Florida T.7.1–T.7.7](../../forms/HO/FL/HO-01-09/2023-07.md)). The Texas 2022-01 form states that an action must be commenced within **two years after the cause of action accrues** ([Texas T.7.1–T.7.12](../../forms/HO/TX/HO-01-45/2022-01.md)). These are policy provisions for the cited editions, not a general rule for every claim. Preserve the date analysis and refer any potential limitation issue before communicating a time-bar position.

## 5. Prompt-payment operations

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The manual's Chapter 12 is an internal control set: open a diary on receipt, identify the governing state, timestamp events, monitor decision and payment milestones, escalate risk, preserve delivery evidence, and review closure. It directs an internal **15-day acknowledgment**, a **30-day accept-or-reject control after requested items are received**, and continued monitoring after acceptance ([manual 12.1–12.4 and 12.17–12.20](../../manuals/claims/manual.md)). Those controls do not replace the controlling state standard or policy term.

Use this deadline matrix as a starting point, then verify the policy edition, claim type, effective date, and applicable law before acting:

| Jurisdiction or contract source | Acknowledgment | Decision after required information | Payment after acceptance | Authority of the deadline |
| --- | --- | --- | --- | --- |
<!-- openwiki: broken internal link [../../bulletins/NC/ncdoi-2021-06-claims-handling.md] file "../../bulletins/NC/ncdoi-2021-06-claims-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/NC/ncdoi-2021-06-claims-handling.md] file "../../bulletins/NC/ncdoi-2021-06-claims-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| North Carolina Bulletin NCDOI-2021-06 | Within **30 days** after receipt ([B.4.2](../../bulletins/NC/ncdoi-2021-06-claims-handling.md)) | Within **30 business days** after all requested items necessary to evaluate the claim ([B.4.5](../../bulletins/NC/ncdoi-2021-06-claims-handling.md)) | Use the policy and applicable law; the cited bulletin provisions do not state a general payment interval in the source | State handling standard for the bulletin's effective scope |
<!-- openwiki: broken internal link [../../bulletins/TX/b-2019-02-prompt-payment.md] file "../../bulletins/TX/b-2019-02-prompt-payment.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/TX/b-2019-02-prompt-payment.md] file "../../bulletins/TX/b-2019-02-prompt-payment.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/TX/b-2019-02-prompt-payment.md] file "../../bulletins/TX/b-2019-02-prompt-payment.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Texas Bulletin B-2019-02 | Not later than **15 days** after receipt ([B.4.3](../../bulletins/TX/b-2019-02-prompt-payment.md)) | Within **15 business days** after receiving all items reasonably requested ([B.4.8](../../bulletins/TX/b-2019-02-prompt-payment.md)) | Within **5 business days** after acceptance ([B.4.13](../../bulletins/TX/b-2019-02-prompt-payment.md)) | State bulletin standard; preserve the source and effective edition |
<!-- openwiki: broken internal link [../../forms/HO/CA/HO-01-04/2021-06.md] file "../../forms/HO/CA/HO-01-04/2021-06.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/CA/HO-01-04/2021-06.md] file "../../forms/HO/CA/HO-01-04/2021-06.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/CA/HO-01-04/2021-06.md] file "../../forms/HO/CA/HO-01-04/2021-06.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| California HO-01-04 (2021-06) | Within **15 days**; acknowledgment may be oral, electronic, or written ([T.5](../../forms/HO/CA/HO-01-04/2021-06.md)) | Within **40 business days** after requested items ([T.31](../../forms/HO/CA/HO-01-04/2021-06.md)) | Within **30 business days** for an accepted claim ([T.36](../../forms/HO/CA/HO-01-04/2021-06.md)) | Policy amendatory provision for the cited form edition |
<!-- openwiki: broken internal link [../../forms/HO/FL/HO-01-09/2023-07.md] file "../../forms/HO/FL/HO-01-09/2023-07.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/FL/HO-01-09/2023-07.md] file "../../forms/HO/FL/HO-01-09/2023-07.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/FL/HO-01-09/2023-07.md] file "../../forms/HO/FL/HO-01-09/2023-07.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Florida HO-01-09 (2023-07) | Within **15 days** ([T.5](../../forms/HO/FL/HO-01-09/2023-07.md)) | Within **10 business days** after all requested items ([T.7](../../forms/HO/FL/HO-01-09/2023-07.md)) | Within **5 business days** after acceptance ([T.8](../../forms/HO/FL/HO-01-09/2023-07.md)) | Policy amendatory provision for the cited form edition |
<!-- openwiki: broken internal link [../../forms/HO/TX/HO-01-45/2022-01.md] file "../../forms/HO/TX/HO-01-45/2022-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/TX/HO-01-45/2022-01.md] file "../../forms/HO/TX/HO-01-45/2022-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/TX/HO-01-45/2022-01.md] file "../../forms/HO/TX/HO-01-45/2022-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Texas HO-01-45 (2022-01) | Within **15 days** ([T.5](../../forms/HO/TX/HO-01-45/2022-01.md)) | Within **10 business days** after all requested items ([T.7](../../forms/HO/TX/HO-01-45/2022-01.md)) | Within **5 business days** after acceptance ([T.8](../../forms/HO/TX/HO-01-45/2022-01.md)) | Policy amendatory provision for the cited form edition; compare with the Texas bulletin before relying on the interval |

The Texas sources deliberately require a control check: the bulletin states 15 business days for the decision, while the cited 2022 Texas form states 10 business days. Do not silently choose one. Confirm which requirement governs the claim, preserve both source references in the file, and escalate a conflict before a deadline is missed.

<!-- openwiki: broken internal link [../../bulletins/NC/ncdoi-2021-06-claims-handling.md] file "../../bulletins/NC/ncdoi-2021-06-claims-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/TX/b-2019-02-prompt-payment.md] file "../../bulletins/TX/b-2019-02-prompt-payment.md" does not exist. Fix the href or restore the target, then delete this comment. -->
For every timed event, record at least the receipt timestamp, jurisdiction and policy edition, information-request dates, date material items were received, decision date, acceptance date, payment authorization date, payment delivery result, and any approved exception. A claim is not operationally complete merely because a payment was issued: investigate returned or rejected payments, correct misdirected notices, and continue to monitor unresolved supplements or disputes. State standards also require clear explanations for decisions, deductions, partial payments, and remaining issues; do not use a settlement discussion to obscure whether the claim is accepted, denied, or still under review ([NC B.2.11–B.2.18](../../bulletins/NC/ncdoi-2021-06-claims-handling.md); [TX B.2.21–B.2.25](../../bulletins/TX/b-2019-02-prompt-payment.md)).

## 6. Catastrophe operations

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
When an event creates concentrated claim volume, assign the catastrophe designation and common event identifier before routing the claim. Confirm the reported cause, record the event identifier, and refer exposure above **$50,000** to catastrophe leadership before committing funds beyond delegated authority ([manual 13.A–13.D](../../manuals/claims/manual.md)). This is an internal authority threshold, not a policy or regulatory payment rule.

Catastrophe handling changes the operating method, not the evidence or authority standard:

- establish contact as soon as conditions permit and identify immediate habitability or protection needs;
- use remote inspection, images, videos, and descriptions when access is restricted or unsafe, while recording evaluation limitations;
- do not enter unsafe property; refer structural, electrical, contamination, and other hazards to qualified resources;
- distinguish emergency mitigation from permanent repair and document the authorized scope before vendor work begins;
- preserve evidence of cause and extent before demolition or disposal, and refer fraud or recovery potential promptly;
- maintain the same coverage, valuation, deductible, payment, communication, and file controls despite volume or weather disruption.

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../bulletins/NC/ncdoi-2021-06-claims-handling.md] file "../../bulletins/NC/ncdoi-2021-06-claims-handling.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The manual specifically requires active deadline control during weather, catastrophe, and access conditions; an operational disruption is not a blanket excuse to stop monitoring obligations ([manual 12.68–12.69 and 13.G–13.U](../../manuals/claims/manual.md)). North Carolina also requires procedures and reasonable resource allocation for widespread loss events ([NC B.2.37–B.2.38](../../bulletins/NC/ncdoi-2021-06-claims-handling.md)).

## 7. Closure checklist

Before closing or transferring the file, verify that:

- authority, policy edition, state standard, and all active deadlines are recorded;
- the chronology includes notice, requests, proof of loss, appraisal, payments, suit notices, and material decisions;
- coverage, causation, scope, valuation, deductible, interested-party, and payment issues are separately resolved or expressly reserved;
- undisputed amounts were paid or the reason for nonpayment was approved and documented;
- returned payments, supplemental damage, complaints, representatives, vendors, and catastrophe referrals have an owner and next action;
- any appraisal award, litigation paper, preservation instruction, or counsel direction is retained and routed correctly; and
- closure is approved only after material obligations are complete, with a clear basis for reopening if new information arrives.

This checklist is internal operating guidance. The policy and applicable state standard control the insured's duties, contractual deadlines, regulatory requirements, and legal effect.
