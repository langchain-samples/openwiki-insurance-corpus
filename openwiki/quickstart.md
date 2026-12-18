---
type: policy-assembly
title: Coverage Wiki Quickstart
description: A task-routing map for finding the right coverage concept, form edition, state overlay, claim workflow, or underwriting guidance page. It explains how the init-generated wiki groups the source corpus and where contract authority ends and guidance begins.
tags: [coverage, policy-assembly, claims, underwriting, navigation]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-8460fe3c58470ce6ec8d9b51
    resource: repo://training/choosing-the-governing-edition.md
  - id: openwiki-source-a6e7a7f52df2ed58605a3898
    resource: repo://training/guidance-versus-contract.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Coverage Wiki Quickstart

Use this page to choose the next page, not to decide coverage by itself. Start with the
question, identify the policy context, then follow the route below. The wiki is organized
for underwriters, adjusters, and agents across five lines—HO-3, HO-4, HO-5, HO-6, and
DP-3—and the state variants held in the corpus.

## The shortest route

1. **Name the task.** Is this a contract question, a claim-handling step, a policy-package
   question, or an underwriting decision?
2. **Fix the context.** Record the coverage part, peril or subject, form line and issued
   edition, state, effective dates, declarations, and attached endorsements. A renewal or
   endorsement may change the wording that governs the issue.
3. **Open the narrowest subject page.** Use the cross-line concept page first; then check
   the applicable form edition and state overlay.
4. **Use the source that controls the answer.** Forms and applicable state requirements
   establish authority. Manuals, guidelines, memoranda, and training help organize the
   review but do not replace the issued contract.
5. **Document uncertainty.** If the edition, attachment, state wording, or facts conflict,
   do not guess. Preserve what was reviewed and escalate through the relevant claim,
   underwriting, or coverage process.

## Route by question

| If the question is about… | Start here | Then check |
| --- | --- | --- |
| **Coverage A–D** — dwelling, other structures, personal property, or loss of use | [Coverage Parts A–D](coverage/parts/property-a-d.md) | The relevant peril, settlement, property-limit, or form-line page |
| **Coverage E–F** — personal liability or medical payments | [Coverage Parts E and F](coverage/parts/liability-e-f.md) | [Liability and personal injury](coverage/liability/incidental-business-and-personal-injury.md) and any state or endorsement page |
| **A peril or subject** — water, backup, fungi, earthquake, wind/hail, roof, ordinance or law, loss assessment, or personal-property limits | [Water damage and resulting loss](coverage/perils/water-damage.md) as the water-loss starting point | The matching page under [coverage/perils](coverage/perils/water-backup.md), [roof settlement](coverage/settlement/roof-settlement.md), or [ordinance or law](coverage/conditions/ordinance-law.md) |
| **A form line or edition** | [Policy assembly: editions, endorsements, and state attachments](policy-assembly/editions-and-state-attachments.md) | The applicable [HO-3](coverage/forms/ho-3.md), [HO-4](coverage/forms/ho-4.md), [HO-5](coverage/forms/ho-5.md), [HO-6](coverage/forms/ho-6.md), or [DP-3](coverage/forms/dp-3.md) page |
| **A state requirement or amendatory form** | The relevant [state overlay](state-overlays/florida.md) | The bulletin, amendatory form, governing edition, and any attached endorsement named there |
| **A newly reported or active claim** | [Claims intake, investigation, and mitigation](claims/manual/intake-investigation-and-mitigation.md) | The applicable claims manual page and the peril-specific claims guidance |
| **Eligibility or product fit** | [Eligibility and product lines](underwriting/manual/eligibility-and-product-lines.md) | [Property, roof, water, and plumbing risk](underwriting/manual/property-and-water-risk.md) and the applicable state appetite page |
| **Authority, referral, or clearance** | [Underwriting authority, referrals, and clearance](underwriting/manual/authority-referrals-and-clearance.md) | [Binding authority and exceptions](underwriting/guidelines/binding-authority.md) and the [referral authority matrix](underwriting/guidelines/referral-authority.md) |

### State overlays

Use a state overlay after identifying the base form and edition. The overlay is the place
to check state-specific notices, deductibles, deadlines, disclosures, cancellation or
nonrenewal rules, and claims procedures—not a substitute for reading the form it modifies.

- [California](state-overlays/california.md) · [Colorado](state-overlays/colorado.md) ·
  [Florida](state-overlays/florida.md) · [Illinois](state-overlays/illinois.md)
- [Louisiana](state-overlays/louisiana.md) · [New York](state-overlays/new-york.md) ·
  [North Carolina](state-overlays/north-carolina.md) · [Texas](state-overlays/texas.md)

## How the init-generated hierarchy works

`openwiki --init` builds the `openwiki/` pages and indexes from the repository source
corpus; the generated pages are a retrieval layer, not a replacement for the source files.
The navigation uses two complementary hierarchies:

- **Reader hierarchy:** coverage part → peril or subject → form line and edition → state
  overlay. This is the normal path for a coverage question.
- **Operational hierarchy:** claim intake and investigation, specialist claim handling,
  underwriting eligibility and risk, authority and referrals, and policy assembly. This is
  the normal path when the question is about what to do next rather than what a provision
  means.

The source families explain the authority boundary:

- **Forms and endorsements** are contract language. Each edition remains relevant to
  policies written under it; a later edition does not silently replace the wording of an
  older policy.
- **Bulletins and state amendatory forms** supply the regulatory and jurisdiction-specific
  layer. Read the bulletin and the form together when the overlay implements a state
  requirement.
- **Guidelines and manuals** are living internal guidance for underwriting, claims, and
  rating. They can constrain workflow or authority, but they do not rewrite the policy.
- **Filing memoranda and training** explain or interpret. Use them to locate issues and
  understand operational intent, then verify limits, deductibles, periods, exclusions, and
  conditions in the controlling form, bulletin, or applicable manual.

## Edition and authority checkpoint

Before giving a coverage answer, match the issued policy record to the wording attached to
that account. Check declarations, endorsements, renewal materials, and jurisdiction-specific
wording; a quote, specimen, system label, or familiar form name may not be the governing
wording. If labels or documents conflict, compare the attached wording and escalate rather
than selecting the edition that merely seems most likely.

For a claim or underwriting question, use guidance to identify facts and organize the review,
but build the conclusion from the applicable contract language and established facts. Guidance
and training are not contract authority and must not be presented as promises of coverage,
payment, denial, or eligibility.

## Source and scope note

This is a compact router. It intentionally does not restate limits, deductibles, exclusions,
conditions, deadlines, or state thresholds. Open the linked subject, form, state, claim, or
underwriting page and follow its citations to the controlling source. The corpus is synthetic:
its form numbers resemble industry conventions, but its operative language is invented and is
not legal advice.

For the source-model explanation, see the [corpus README](../README.md), the
[wiki instructions](INSTRUCTIONS.md), [Choosing the Governing Edition](../training/choosing-the-governing-edition.md),
and [Guidance Versus Contract Language](../training/guidance-versus-contract.md).
