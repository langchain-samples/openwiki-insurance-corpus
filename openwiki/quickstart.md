---
type: concept
title: Coverage Wiki Quickstart
description: Route a homeowners coverage question to the right line or form, coverage part, peril, state overlay, claims, underwriting, or policy-assembly page. Use the source and edition checks here to keep contract language, regulation, internal guidance, and interpretation separate.
tags: [insurance, coverage, navigation, policy-assembly, claims, underwriting]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-19T07:25:32.455Z
sources:
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-d2ea423343a02d2233c77383
    resource: repo://training/attaching-endorsements.md
  - id: openwiki-source-8460fe3c58470ce6ec8d9b51
    resource: repo://training/choosing-the-governing-edition.md
  - id: openwiki-source-a6e7a7f52df2ed58605a3898
    resource: repo://training/guidance-versus-contract.md
generated: { by: "openwiki/0.10.0", at: "2026-12-19T07:25:32.455Z" }
---

# Coverage Wiki Quickstart

Use this page as the front door to the coverage wiki. Start by classifying the question, then identify the policy’s line, governing edition, state, and attached forms before relying on a substantive answer. The corpus covers five lines—HO-3, HO-4, HO-5, HO-6, and DP-3—and eight state overlays; line and state are organizing axes, not substitutes for the coverage subject ([wiki instructions](INSTRUCTIONS.md#L9-L18)).

## Route the question

```mermaid
flowchart TD
    Start["Start with the question"] --> Kind{"What decision is needed?"}
    Kind --> Contract["What does the policy cover or exclude?"]
    Kind --> State["What state requirement applies?"]
    Kind --> Claim["How should the reported loss be handled?"]
    Kind --> Underwrite["Will the carrier write or change this risk?"]
    Kind --> Assemble["Which documents govern this policy?"]
    Contract --> Key["Identify line, edition, state, and endorsements"]
    Key --> Part["Choose coverage part or subject"]
    Part --> Peril["Choose peril, condition, or settlement issue"]
    Peril --> Overlay["Check the state overlay"]
    State --> Overlay
    Claim --> ClaimsPage["Claims manual or claims guideline"]
    Underwrite --> UWPage["Eligibility, authority, or appetite guidance"]
    Assemble --> AssemblyPage["Editions, endorsements, and attachments"]
    Overlay --> Answer["Read controlling sources and cite the exact provisions"]
    ClaimsPage --> Answer
    UWPage --> Answer
    AssemblyPage --> Answer
```

*This map separates contract interpretation, state requirements, claim operations, carrier decisions, and document assembly before they converge on an evidenced answer.*

### Fast routing table

| If the question is mainly about… | Go first to… | Then check… |
| --- | --- | --- |
| What the policy covers, excludes, writes back, or how it settles | [Coverage Parts A–D](coverage/parts/property-a-d.md), [Coverage Parts E–F](coverage/parts/liability-e-f.md), or the relevant form/peril page | The governing edition, endorsements, and state overlay |
| Which form line or edition applies | The applicable [form page](coverage/forms/ho-3.md) and [policy assembly page](policy-assembly/editions-and-state-attachments.md) | The issued policy record and attached forms |
| A state notice, deductible, disclosure, or amendatory requirement | The applicable [state-overlay page](state-overlays/california.md) | The regulator bulletin and implementing amendatory form |
| Intake, investigation, mitigation, reservation, proof, payment, or escalation | [Claim Intake, Investigation, and Mitigation](claims/manual/intake-investigation-and-mitigation.md) | The relevant claims manual or loss-type guideline |
| Whether to accept, refer, bind, attach, renew, or decline a risk | [Eligibility and Product Lines](underwriting/manual/eligibility-and-product-lines.md) | [Authority and referrals](underwriting/manual/authority-referrals-and-clearance.md), appetite, and state exceptions |
| Which forms, endorsements, and overlays compose the operative policy | [Editions, Endorsements, and State Attachments](policy-assembly/editions-and-state-attachments.md) | The issued declarations, schedules, effective dates, and complete attachment set |

## First checkpoint: identify what governs

Before answering a coverage question, record the line/form, edition, policy period, state, location, relevant coverage part, and attached endorsements or amendatory forms. Do not infer the governing wording from a familiar form title, a quote, a specimen, a system label, or a training example. The governing-edition training says to match the issued policy record to the attached wording, read endorsements with the base wording, and escalate when materials are incomplete, conflicting, or unclear ([training](../training/choosing-the-governing-edition.md#L9-L26)).

The source path is meaningful. Use the repository location to preserve line, state, form, and edition context ([README](../README.md#L11-L25)). A later edition does not erase the earlier one: frozen forms and bulletins remain unchanged, and the earlier wording continues to govern policies written under it ([README](../README.md#L26-L34)). When a source marks an edition as superseded, read both the superseded and replacement editions and say which policies each governs; do not silently apply the live edition to an older policy ([wiki instructions](INSTRUCTIONS.md#L88-L94)).

For attached forms, verify the actual wording, insured, location or subject, effective date, schedules, and referenced attachments. A title alone is not enough, and a listed-but-missing endorsement is a document problem rather than proof of its coverage effect ([endorsement training](../training/attaching-endorsements.md#L9-L27)). Use [policy assembly](policy-assembly/editions-and-state-attachments.md) when the question is which documents belong together; use a coverage page when the question is what those documents mean.

## Contract and coverage routes

The coverage route is **coverage part → peril or subject → state overlay**. The parts are:

- **A–D property and loss of use:** [Coverage Parts A through D](coverage/parts/property-a-d.md). Use it for dwelling, other structures, personal property, and loss-of-use or fair-rental-value questions.
- **E–F liability and medical payments:** [Coverage Parts E and F](coverage/parts/liability-e-f.md). Use it for personal liability, medical payments, defense, supplementary payments, exclusions, and conditions.

Then follow the subject:

- **Line/form:** [HO-3](coverage/forms/ho-3.md), [HO-4](coverage/forms/ho-4.md), [HO-5](coverage/forms/ho-5.md), [HO-6](coverage/forms/ho-6.md), or [DP-3](coverage/forms/dp-3.md). Each form page compares the editions held by the corpus; confirm which edition was issued before applying its position.
- **Peril or loss mechanism:** [water damage](coverage/perils/water-damage.md), [water backup](coverage/perils/water-backup.md), [fungi, wet or dry rot, and bacteria](coverage/perils/fungi-and-bacteria.md), [earthquake](coverage/perils/earthquake.md), or [wind, hail, and percentage deductibles](coverage/perils/wind-hail-deductibles.md).
- **Property subject or settlement:** [additional structures and insured interests](coverage/property/additional-structures-and-insured-interests.md), [loss assessment](coverage/property/loss-assessment.md), [personal-property limits and scheduling](coverage/property/personal-property-limits-and-scheduling.md), [ordinance or law](coverage/conditions/ordinance-law.md), or [roof settlement](coverage/settlement/roof-settlement.md).
- **Liability subject:** [incidental business and personal injury liability](coverage/liability/incidental-business-and-personal-injury.md) or the broader E–F page above.

Do not turn a training explanation into a coverage conclusion. Guidance and training can identify questions and operational expectations, but the contract determines coverage; defined terms, exclusions, conditions, and endorsements must be read in context ([guidance versus contract](../training/guidance-versus-contract.md#L9-L26)).

## State-overlay routes

Use a state page when the question asks what a regulator requires, what notice or disclosure is due, how a state deductible works, or which amendatory form implements the requirement. The eight overlay destinations are [California](state-overlays/california.md), [Colorado](state-overlays/colorado.md), [Florida](state-overlays/florida.md), [Illinois](state-overlays/illinois.md), [Louisiana](state-overlays/louisiana.md), [New York](state-overlays/new-york.md), [North Carolina](state-overlays/north-carolina.md), and [Texas](state-overlays/texas.md).

A state overlay is not a replacement for the base form. Read the overlay with the governing line/edition and policy attachments. Where an amendatory form implements a bulletin, cite both; where a state rule constrains attachment or handling, do not describe that constraint as if it changed the contract’s general meaning. The [assembly page](policy-assembly/editions-and-state-attachments.md) is the next stop when the state form, effective transition, or attachment sequence is uncertain.

## Claims route

Route claim operations—not abstract contract meaning—to [Claim Intake, Investigation, and Mitigation](claims/manual/intake-investigation-and-mitigation.md). The claims manual requires opening a claim record when loss information is received, treating communications asserting damage or requesting benefits as notice, recording neutral loss facts, and avoiding a coverage characterization during acknowledgment ([claims manual](../manuals/claims/manual.md#L387-L429)). It also directs escalation for suspected criminal activity, fire-origin concerns, structural instability, hazardous conditions, and unresolved coverage defenses or conditions ([claims manual](../manuals/claims/manual.md#L417-L505)).

From the intake page, branch to [conditions, authority, and state operations](claims/manual/conditions-authority-and-state-operations.md), [property perils and loss types](claims/manual/property-perils-and-loss-types.md), or [liability, specialty claims, and recovery](claims/manual/liability-specialty-and-recovery.md). For focused handling, use the [water-loss](claims/guidelines/water-loss-handling.md), [roof-claim](claims/guidelines/roof-claim-handling.md), [mold-claim](claims/guidelines/mold-claim-handling.md), or [liability-claim](claims/guidelines/liability-claim-handling.md) guideline. If a claim question becomes “what does the policy cover?”, return to the applicable coverage part, peril, edition, and overlay rather than treating a handling guideline as contract authority.

## Underwriting route

Route carrier decisions—eligibility, product fit, binding, referral, attachment, renewal, and adverse action—to [Eligibility and Product Lines](underwriting/manual/eligibility-and-product-lines.md) and the relevant underwriting guidance. The underwriting manual makes eligibility fact-dependent and requires documentation; for example, its HO-3 rules set a minimum Coverage A, refer higher limits and specified occupancy, condition, and water exposures, and require owner occupancy and sound condition ([underwriting manual](../manuals/underwriting/manual.md#L315-L390)). It also requires referral when information is incomplete or conflicting and says borderline risks go to authority review rather than being accepted on assumption ([underwriting manual](../manuals/underwriting/manual.md#L1052-L1076)).

Use [authority, referrals, and clearance](underwriting/manual/authority-referrals-and-clearance.md) for delegated authority and mandatory referral mechanics; [endorsement attachment and deductible rules](underwriting/manual/endorsements-and-deductibles.md) for attachment decisions; [property, roof, and water risk](underwriting/manual/property-and-water-risk.md) for physical risk; [liability, loss history, and occupancy](underwriting/manual/liability-losses-and-occupancy.md) for exposure facts; [renewal and adverse action](underwriting/manual/renewal-and-adverse-action.md) for post-bind decisions; and [underwriting state exceptions](underwriting/manual/state-exceptions.md) for state-specific rules. Keep these internal decisions separate from the contract answer: guidance can constrain when the carrier attaches or accepts a form, but it does not rewrite the form.

## Source and citation discipline

Use the source family that answers the question:

- **Forms and endorsements:** contract language; use the exact issued line, state, form, and edition.
- **Bulletins:** regulator-issued requirements; check later bulletins for supersession.
- **Guidelines and manuals:** living carrier guidance for underwriting, claims, or rating; use the relevant rule or section, not a whole-file citation.
- **Memoranda:** interpretation of an edition change, never authority; compare the memorandum with the form and let the form control if they differ.
- **Training and FAQs:** interpretation and operational explanation, never a substitute for a form, bulletin, guideline, or manual value.

These distinctions follow the corpus layout and wiki instructions ([README](../README.md#L11-L25); [wiki instructions](INSTRUCTIONS.md#L20-L34)). For every substantive answer, cite the exact provision that establishes it. If a conclusion composes documents, name the acting document and state whether it **supersedes**, **writes back**, **preserves**, **modifies**, **implements**, or **constrains** the other document ([relationship rules](INSTRUCTIONS.md#L60-L87)).

When the answer depends on a number, limit, deductible, percentage, period, threshold, or identifier, take it from the controlling form, bulletin, guideline, or manual—not from training prose. If the sources conflict or the issued wording is incomplete, preserve the uncertainty and escalate rather than guessing.
