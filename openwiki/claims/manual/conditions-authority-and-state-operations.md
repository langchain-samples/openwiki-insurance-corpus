---
type: claims-guidance
title: Claims Conditions, Authority, and State Operations
description: A claims-handling guide connecting adjuster authority, policy duties after loss, proof of loss, appraisal, suit, prompt payment, catastrophe operations, and selected state constraints. It distinguishes internal manual controls from contract conditions and regulatory requirements.
tags: [claims handling, adjuster authority, proof of loss, appraisal, prompt payment, catastrophe operations, state requirements]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T19:33:56.229Z
sources:
  - id: openwiki-source-3bd145be9dd2d256294b3e9a
    resource: repo://bulletins/NC/ncdoi-2021-06-claims-handling.md
  - id: openwiki-source-68a2db0cd9edccc70901d481
    resource: repo://bulletins/NY/dfs-2016-02-nonrenewal.md
  - id: openwiki-source-d2d0e0eee59ab93741467060
    resource: repo://bulletins/TX/b-2019-02-prompt-payment.md
  - id: openwiki-source-d7e85cf3e721d2c3c6ee885c
    resource: repo://forms/DP/MS/DP-3/2026-01.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T19:33:56.229Z" }
---
# Claims Conditions, Authority, and State Operations

## How to use this page

<!-- openwiki: broken internal link [../../manuals/claims/manual.md] file "../../manuals/claims/manual.md" does not exist. Fix the href or restore the target, then delete this comment. -->
This page is a synthesis, not a replacement for the governing policy, state rule, or claim-specific authority direction. The [Property Claims Handling Manual](../../manuals/claims/manual.md) is internal handling guidance: it controls internal escalation, documentation, and workflow but does not change coverage or create obligations to an insured. The Mississippi DP-3 and HO-3 form provisions are contract conditions. The North Carolina and Texas bulletins are regulatory requirements for the jurisdictions and effective dates stated in those sources. Confirm the applicable edition, state attachment, and policy before sending a notice or taking a position; see [Editions and state attachments](../../policy-assembly/editions-and-state-attachments.md).

The central operating rule is to keep three questions separate:

1. **What may the handler do?** Apply the assigned authority and escalate when a threshold, issue, or communication exceeds it.
2. **What must the insured do under the contract?** Apply the form’s duties, proof, appraisal, payment, and suit provisions exactly as written.
3. **What must the carrier do under regulation?** Apply the controlling state deadline, communication, investigation, payment, and recordkeeping rule even when an internal process is more general.

```mermaid
flowchart TD
    A["Receive claim"] --> B["Record policy, state, parties, and receipt time"]
    B --> C["Check contract duties and applicable state standard"]
    C --> D["Investigate, mitigate, and document"]
    D --> E{"Decision or dispute?"}
    E -->|"Undisputed amount"| F["Authorize and issue payment"]
    E -->|"Proof or appraisal"| G["Separate amount from coverage"]
    E -->|"Suit or legal threat"| H["Preserve file and refer to counsel"]
    E -->|"Catastrophe"| I["Apply event routing and safety controls"]
    G --> D
    H --> D
    I --> D
    F --> J["Close only after obligations are complete"]
```

*This flow shows the controlled path from intake through investigation, dispute handling, payment, catastrophe routing, and closure.*

## Authority and role boundaries

Under manual **1.A**, **1.G**, and **1.V–1.W**, the adjuster acts only within the assigned claim role and delegated authority. Investigation, evaluation, negotiation, and payment are not authority to modify a policy, waive a condition, or create coverage. Document the assigned role, authority status, restrictions, evaluated exposure, referral date, approval request, and response.

The manual’s material internal thresholds are:

- Refer an evaluated loss **above $25,000** before committing the carrier to settlement or payment (**1.V**). Do not split activity to evade the threshold (**1.W**).
- In catastrophe operations, refer **incurred exposure above $50,000** to catastrophe leadership before committing carrier funds beyond delegated authority; suspend settlement authority pending direction (**13.D**).
- Obtain required approval before a settlement offer or payment exceeds assigned authority. These are internal authority controls, not policy limits and not regulatory safe harbors.

The handler must verify the policy, named claimant and representatives, interested parties, and policy terms before extending coverage guidance or authorizing payment (**1.B**, **1.E–1.F**, **1.Q**). Estimates measure claimed damage; they do not decide whether the policy responds (**1.J**). Keep coverage, causation, scope, valuation, deductible, and payment analyses distinguishable. Do not promise repair results or contractor performance (**1.P**), and do not direct work beyond reasonable emergency mitigation without authority (**1.O**).

Authority does not transfer with a vendor, independent adjuster, or field resource. North Carolina and Texas expressly retain carrier responsibility for delegated functions (NC **B.1.2**, **B.2.39–B.2.40**; TX **B.1.2–B.1.3**, **B.2.29–B.2.30**). The manual likewise requires control of independent-adjuster recommendations (**1.AQ**) and vendor scope and payment review. A representative’s assertion is not enough: verify authority before discussing claim information, and route sensitive communications through the authorized channel.

## Duties after loss and investigation

The contract and the manual operate together but do different work. The applicable form supplies the insured’s contractual duties; the manual supplies the carrier’s internal handling method. At intake, establish the file, record the source, date, location, reported cause, parties, and unverified information (**1.C**). Make prompt contact consistent with the claim-contact deadline (**1.D**), request only material information (**1.M**), inspect when needed (**1.K**), preserve evidence (**1.L**), and address reasonable emergency mitigation without making a coverage commitment.

The forms’ recurring duties include prompt notice, protection from further damage, repair-expense records, preservation and inspection of damaged property, production of relevant records, cooperation, and preservation of recovery rights. HO-3 2024-03 states these duties in **S.4–S.12** and DP-3 2026-01 in the corresponding conditions around **S.11–S.20**. These are contract duties, not a license to over-request information: the manual requires each request to be material and purpose-linked. The manual’s cross-reference says to report a loss within **60 days after discovery when the applicable provision requires that timing** (**20.AC**); do not treat 60 days as a universal deadline when the controlling form instead says prompt notice. An applicable form may also require an examination under oath or similar inquiry; coordinate it through approved procedures (**20.AE**).

For the Mississippi forms verified here:

<!-- openwiki: broken internal link [../../forms/DP/MS/DP-3/2026-01.md] file "../../forms/DP/MS/DP-3/2026-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **DP-3 2026-01:** the insured must provide a signed, sworn proof of loss within **60 days after the carrier’s request**. The proof must state the information reasonably required and identify the time and cause of loss (**S.15–S.16**; [DP-3 form](../../forms/DP/MS/DP-3/2026-01.md)).
<!-- openwiki: broken internal link [../../forms/HO/MS/HO-3/2024-03.md] file "../../forms/HO/MS/HO-3/2024-03.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **HO-3 2024-03:** the insured must provide a signed, sworn proof of loss within **90 days after the carrier’s request**. It must identify the time and cause, all persons with an interest, actual cash value and amount of loss for each claimed item, and encumbrances and liens (**S.13–S.15**; [HO-3 form](../../forms/HO/MS/HO-3/2024-03.md)).

Those are form-specific contract periods, not universal claims deadlines. The controlling form may be a different edition or state attachment. The manual therefore directs the handler to apply the proof period in the applicable coverage terms and not extend or shorten it without documented authority (**11.B**). Request only information material to loss, amount, ownership, valuation, or coverage (**11.D**); review a submission promptly; identify deficiencies specifically; and do not reject it merely because it is not in a preferred carrier format (**11.E**, **11.G–11.H**). Receipt is not acceptance of coverage (**11.F**, **11.M**).

The manual also requires payment of an authorized, undisputed covered amount even when a broader proof remains disputed (**11.N**). Preserve the signed proof, drafts, attachments, delivery evidence, correspondence, and any withdrawal or reduction statement (**11.P**, **11.Q**). Material misstatements or altered records go to special investigation review; do not accuse the insured without supporting facts and authority (**11.O**).

## Appraisal: amount of loss, not coverage

The manual requires the handler to evaluate an appraisal demand promptly and determine whether it concerns the **amount of loss**. Demands involving unresolved coverage, causation, or condition issues go to claim authority (**11.R–11.S**). A written response to a valid demand must come from the assigned representative or authorized counsel, while preserving unresolved coverage issues (**11.T**).

<!-- openwiki: broken internal link [../../forms/DP/MS/DP-3/2026-01.md] file "../../forms/DP/MS/DP-3/2026-01.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../forms/HO/MS/HO-3/2024-03.md] file "../../forms/HO/MS/HO-3/2024-03.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Both Mississippi forms reinforce the boundary. DP-3 **S.47** and HO-3 **S.47** state that appraisal determines only the amount of loss and does not determine coverage, policy interpretation, or compliance with policy conditions; the carrier retains rights and defenses not decided by the award ([DP-3](../../forms/DP/MS/DP-3/2026-01.md), [HO-3](../../forms/HO/MS/HO-3/2024-03.md)). Do not ask the appraisers to decide coverage or causation. Select a competent, impartial appraiser and check conflicts. The form deadlines differ: DP-3 **S.42** requires each party to select an appraiser within **20 days after receiving the written demand**; HO-3 **S.43** requires selection within **30 days after the demand**. Separately, the internal manual requires the appraisers to agree on an umpire within **15 days** and immediate referral if they cannot (**11.U–11.Y**); that internal diary/control rule does not replace either form’s appraisal provision.

Before payment, review the award for completeness, signatures, stated items, and scope. Pay a valid award when coverage and conditions support payment; do not withhold solely because the carrier dislikes the valuation (**11.AB–11.AD**). The payment trigger and period are also form-specific: DP-3 **S.48** requires payment of a covered loss within **30 days after agreement or after an appraisal award becomes final**; HO-3 **S.35** requires payment within **60 days after agreement, entry of final judgment, or filing of an appraisal award**. Treat the award as resolving only what was submitted to appraisal. Keep a chronology of proof, appraisal, payment, and suit activity (**11.AR**).

## Suit, legal threats, and preservation

A demand, complaint, summons, threatened action, or similar notice goes promptly to designated claim authority (**11.AJ**). The manual applies the years within which an action may be brought **as stated in the applicable coverage terms**, not as a single universal period (**11.AK**). For the Mississippi forms verified here, DP-3 **S.72** and HO-3 **S.48** require an action against the carrier within **2 years after the date of loss**, subject to applicable law and the form’s other conditions. Do not communicate a time-bar position without authority review.

When suit is anticipated or filed, preserve all potentially relevant claim materials and suspend routine destruction or alteration (**11.AL**). Coordinate with authorized counsel, provide the factual file, and identify unresolved issues (**11.AM**). Do not negotiate directly with a represented insured on matters assigned to counsel without authorization (**11.AN**), but continue appropriate investigation unless counsel or claim authority directs otherwise (**11.AO**). Post-suit requests for examination, recorded statements, inspection, or production go to counsel (**11.AP**). Settlement still depends on supported value, coverage position, litigation posture, and authority limits (**11.AQ**).

North Carolina adds a regulatory overlay: the insurer must continue to evaluate a claim reasonably after litigation begins and remains responsible for material claim information provided to counsel (NC **B.2.32–B.2.33**). Litigation therefore changes coordination and preservation, not the need for accurate claim evaluation.

## Prompt payment and state overlays

### Baseline workflow

The manual’s Chapter 12 requires a prompt-payment diary at receipt (**12.1**), jurisdiction identification (**12.2**), an acknowledgment within **15 days** (**12.4**), active monitoring of the accept/deny deadline (**12.17**), and acceptance or rejection within **30 days after receiving requested items** (**12.18**). It also requires prompt payment of undisputed amounts, separate from disputed portions (**12.36–12.37**), payment-delivery monitoring, prompt correction of returned or undelivered payments (**12.41**), and prompt review of supplemental requests (**12.42–12.43**). These are internal manual standards unless the applicable state or policy imposes a different controlling obligation; record the jurisdiction and controlling source.

Do not manufacture delay with repetitive or irrelevant requests. Review submitted information promptly, treat the claim as ready when material information is available, and do not hold an undisputed amount for an unrelated issue (**12.13–12.16**, **12.36**). Keep the file authoritative and time-stamped, preserve material communications, and retain ownership when vendors assist (**12.57**, **12.65**, **12.77–12.78**).

### North Carolina: regulatory claims standards

North Carolina Bulletin NCDOI-2021-06 is regulatory, not merely internal guidance. It applies to admitted insurers and delegated claim handlers, and the carrier remains responsible for delegated activity (NC **B.1.1–B.1.5**, **B.2.39–B.2.40**). The requirements include good-faith, reasonable-care handling; clear and responsive communications; a reasonable investigation before refusing payment; relevant information requests; written explanations for denials, limits, and reservations; prompt payment of undisputed amounts; privacy controls; effective communication accommodations; widespread-loss procedures; and correction of material errors (NC **B.1.7–B.1.16**, **B.2.5–B.2.18**, **B.2.34–B.2.48**).

The bulletin’s specific claims standards require:

- acknowledgment within **30 days after receipt** (NC **B.4.2**);
- acceptance or denial within **30 business days after receiving all requested items necessary to evaluate the claim** (NC **B.4.5**); and
- a clear written decision identifying the relevant policy basis and material facts, with records sufficient to demonstrate compliance (NC **B.4.5–B.4.7**, **B.4.17**).

These deadlines differ from the manual’s 15-day acknowledgment and 30-day post-request disposition rule. For a North Carolina claim, apply the regulatory standard as the controlling minimum and retain the source and date calculation in the file; do not assume the internal diary rule displaces the state rule. The bulletin also prohibits using a status notice to delay a decision when the necessary information is available and requires continued activity on undisputed matters (NC **B.3.29–B.3.30**).

### Texas: prompt-payment requirements

Texas Bulletin B-2019-02 assigns responsibility to the insurer even when a managing general agent, administrator, adjuster, vendor, or other representative handles the function (TX **B.1.2–B.1.3**, **B.2.29–B.2.30**). It requires claim receipt records, reasonable investigation, relevant requests, clear status communication, and payment without conditioning an undisputed amount on a disputed matter (TX **B.2.2–B.2.10**, **B.2.21–B.2.25**).

The Texas prompt-payment deadlines are:

- acknowledge receipt no later than **15 days after receipt** (TX **B.4.3**);
- accept or reject within **15 business days after receiving all items reasonably requested for the claim** (TX **B.4.8**); and
- pay an accepted claim within **5 business days after acceptance** to the person entitled under the policy (TX **B.4.13**).

The source text contains duplicated words in those rules (for example, “15 days days” and “15 business days business days”); the substantive time periods are stated above exactly once for operational use. Texas also requires written rejection reasons, clear separation of accepted and rejected portions, prompt action on returned or rejected payments, and records showing communications, requests, decisions, and payments (TX **B.4.9–B.4.16**). Use the Texas deadlines rather than the manual’s generic 30-day disposition rule when Texas governs.

### New York: claims information used in cancellation or nonrenewal

New York Bulletin DFS-2016-02 is principally an underwriting and policy-administration rule, not a prompt-payment rule. It is included here only because claims staff may supply the claims information that supports a cancellation or nonrenewal. The claims file must distinguish an actual claim from an inquiry, verify the information, correct inaccurate records, and avoid treating a mere report as adverse without evaluating its nature (NY **B.4.3–B.4.9**). A claims-based notice must state the specific claims circumstance without unnecessary personal information (NY **B.4.4–B.4.5**).

The notice periods are regulatory notice constraints, not claim settlement deadlines: nonrenewal requires at least **60 days before policy expiration**; cancellation for a reason other than nonpayment requires at least **20 days before effectiveness**; and cancellation for nonpayment requires at least **15 days before effectiveness** (NY **B.3.2–B.3.4**). Claims personnel should not select or promise the notice action; route the verified claim history and any correction to the authorized underwriting or policy-administration function. The insurer remains responsible for the notice even when a producer or service provider delivers it (NY **B.2.1**, **B.3.23–B.3.24**).

## Catastrophe operations

The manual activates catastrophe handling when an event creates a concentrated volume of property claims and requires designation before routing (**13.A**). Use one approved event identifier on every related activity (**13.B–13.C**); refer incurred exposure above **$50,000** to catastrophe leadership before a commitment beyond delegated authority (**13.D**). Catastrophe designation does not relax ordinary coverage, payment, privacy, documentation, or authority controls.

Operational priorities are safe and active handling: establish contact as conditions permit (**13.E**); direct reasonable emergency measures without waiting for a full inspection (**13.G**); distinguish emergency mitigation from permanent repair (**13.H**); do not deploy or enter where conditions are unsafe (**13.I**, **13.J**, **13.R**); use remote inspection where access is restricted (**13.K**); preserve cause and extent evidence before demolition or disposal (**13.M**); and coordinate qualified evaluation of structural, electrical, contamination, and other hazards (**13.S**).

Continue to separate catastrophe damage from preexisting deterioration (**13.T**), investigate causation before a coverage decision (**13.U**), verify deductibles and storm-period information (**13.V–13.W**), and document reserves and material changes (**13.Y–13.Z**). Vendors may assist only within approved scope; they may not make coverage representations, and their invoices and work require carrier review (**13.AB–13.AD**). Prioritize unsafe conditions, severe damage, or vulnerable occupants without changing coverage standards (**13.AS**).

During high volume, monitor unassigned, inactive, or delayed files (**13.BG**), maintain status communications when access or operations delay progress (**13.AR**), and transfer files with pending decisions, vendor activity, and customer commitments identified (**13.BH**). Do not close while material mitigation, inspection, or coverage issues remain unresolved (**13.AU**). Event closure is not authority to discontinue service; each remaining claim needs an assigned ordinary-handling path (**13.BN**).

## File controls and escalation checklist

For every material event, the file should permit a reviewer to determine what happened, why the action was taken, when the deadline ran, who had authority, and what remains open. Before a material decision or closure:

- identify the governing form edition, state, and effective standard;
- verify insured, claimant, representative, mortgagee, lienholder, and payee authority;
- record receipt time, request dates, response dates, deadlines, and delivery evidence;
- separate coverage, causation, scope, valuation, deductible, appraisal, payment, and litigation issues;
- preserve proofs, estimates, photographs, reports, awards, correspondence, and original material communications;
- refer amounts above the applicable internal threshold, unusual coverage or condition questions, legal threats, conflicts, suspected fraud, unsafe conditions, and catastrophe severity as required; and
- confirm that payments, pending tasks, undisputed amounts, complaints, and transferred responsibilities are complete or assigned before closure.

Where sources conflict, do not resolve the conflict through an unsupported claim note. Identify the controlling policy or state requirement, preserve the issue chronology, and obtain the required authority or legal direction.
