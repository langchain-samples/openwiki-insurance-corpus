---
type: policy assembly guide
title: Editions and State Attachments
description: Rules for selecting the governing insurance form edition and assembling endorsements, state amendatory forms, bulletins, and supersession. Use this page to separate operative contract language from memoranda, training guidance, and other interpretive material.
tags: [policy assembly, governing edition, endorsements, state forms, supersession]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T16:46:05.071Z
sources:
  - id: openwiki-source-f4ebd2ece3eaf490178dfc41
    resource: repo://forms/HO/MS/HO-3/2018-09.md
  - id: openwiki-source-7176aead92778c93cb0441d2
    resource: repo://forms/HO/MS/HO-3/2024-03.md
  - id: openwiki-source-ff7de1315ac46ce4dd65d251
    resource: repo://forms/HO/TX/HO-01-45/2022-01.md
  - id: openwiki-source-9a9291b2de270f91ca242ea5
    resource: repo://memoranda/HO-3-2024-03.md
  - id: openwiki-source-8460fe3c58470ce6ec8d9b51
    resource: repo://training/choosing-the-governing-edition.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T16:46:05.071Z" }
---
# Editions and State Attachments

## Purpose and authority boundary

Policy assembly answers **which issued wording governs** before anyone interprets coverage. The governing contract is the policy package issued for the risk: the applicable base form, the declarations and schedules that identify the selected coverage, and attached endorsements or amendatory forms. A filing memorandum can explain why wording changed; training can explain a review method. Neither one is a substitute for the issued contract language.

The 2024-03 HO-3 agreement says coverage is provided only as stated in the policy and that the policy contains the agreement between the parties; its terms may be changed only by authorized written action (**AGR.1**, **AGR.12**). The 2022-01 Texas form separately states that a conflicting term in that endorsement governs, while nonconflicting terms remain applicable (**T.1–T.3**). Thus, the Texas amendatory form **amends** the applicable base policy where its terms conflict; the base form continues to supply nonconflicting terms. This relationship requires reading both provisions, not treating the state form as a replacement for the entire base form.

## Governing-edition rule

Use the edition actually issued for the policy and coverage at issue, not the newest file, a familiar title, a quote, a specimen, or a training example. The HO-3 2018-09 file identifies itself as **superseded** by HO-3 2024-03 for policies effective on or after 2024-03-01, while preserving the older edition for policies written under it (2018-09 form notice). The 2024-03 form is effective 2024-03-01 (frontmatter) and states that its coverage applies only during the policy period and under the conditions existing when the loss occurs (**AGR.8**). Accordingly:

- For a policy written under the 2018-09 wording, retain 2018-09 even if the claim is reviewed later.
- For a policy effective on or after 2024-03-01, select 2024-03 unless the policy record identifies another applicable form or a later authorized change.
- Do not infer the edition from the claim date alone. Confirm the policy period, issued form record, declarations, and attached endorsements.
- If issuance evidence conflicts or is missing, record the uncertainty and refer it for clearance rather than selecting the wording that produces the preferred result.

```mermaid
flowchart TD
    A["Collect issued policy record"] --> B["Confirm policy period and form edition"]
    B --> C{"Edition evidence consistent"}
    C -->|yes| D["Select the issued base form"]
    C -->|no| E["Hold conclusion and refer for clearance"]
    D --> F["Identify attached state and other endorsements"]
    F --> G{"Endorsement addresses the issue"}
    G -->|yes| H["Apply specific amended wording"]
    G -->|no| I["Retain base wording"]
    H --> J["Read remaining nonconflicting terms together"]
    I --> J
```

*This flow shows the evidence-first sequence for choosing a base edition and applying an attached state form.*

## State amendatory forms and other attachments

An endorsement is operative only when the policy record makes it part of the package. Check its line, state, edition, effective date, and attachment or schedule reference. The Texas HO 01 45 file identifies itself as a Texas amendatory endorsement for line HO-3, edition 2022-01, effective 2022-01-01 (frontmatter). Its scope provisions say it applies to the matters addressed by its terms, controls conflicts, does not provide coverage unless coverage is expressly provided, and does not enlarge coverage beyond that expressly provided (**T.1–T.5**, **T.22**).

Apply an attachment in this order:

1. **Authenticate applicability.** Match the state, line, edition, effective date, policy period, and issued attachment record.
2. **Read the attachment with the base form.** Locate the subject provision in the endorsement and the corresponding base provision. Preserve base language that is not changed.
3. **Apply the specific change.** The Texas form itself says its conflicting term governs (**T.2–T.3**) and that its terms do not create coverage (**T.4**). A deductible or notice provision therefore changes administration only as stated; it is not a standalone coverage grant.
4. **Check further written changes.** The Texas form says a change affecting the insurer's obligations is effective only when made in writing (**T.9**) and that a waiver is effective only when made in writing (**T.8**).
5. **Record the assembled result.** Cite the base provision and the acting attachment provision in the file note, including the precise conflict or amendment.

When an older attachment is marked superseded, the attachment is **superseded** for the stated effective date, but it remains applicable to policies written under it. Do not silently replace it with the current edition: determine which attachment was issued with the policy at issue.

## Bulletins, memoranda, and training

Keep non-contract sources in their proper roles:

- **Form and endorsement text:** operative contract language. Use it to determine grants, exclusions, limits, duties, precedence, and effective application.
- **Filing memorandum:** explanatory history. The HO-3 2024-03 memorandum says the revision clarified organization, definitions, deductibles, coverage, exclusions, settlement, and claim duties (M.1.1–M.1.31). Those explanations help locate changes but do not replace the form’s wording.
- **Bulletin or operational notice:** implementation or communication guidance unless the issued policy or applicable law makes it part of the contract. Verify any claimed change against the actual written form and policy record.
- **Training:** workflow guidance. The governing-edition training says to match the edition label to wording attached to the account, read endorsements with the base wording, and escalate missing or conflicting evidence (L.2.5–L.2.18, L.2.25–L.2.28).

A memorandum may explain that wording was revised; it does not itself amend the insured’s policy. A training page may recommend a review step; it does not create coverage. Use both as guidance, while citing the operative form provisions for the contractual conclusion.

## Assembly checklist and escalation triggers

Before relying on an assembled policy, confirm:

- the policy period and effective date;
- the base form line and edition;
- the declarations and schedules identifying selected coverage and limits;
- every attached endorsement or state amendatory form, including its state, line, edition, and effective date;
- supersession notices and whether they preserve prior written policies;
- the specific provision changed by each attachment and the unchanged base provisions that remain in force; and
- the source supporting each conclusion.

Escalate when the policy record has multiple candidate editions, a missing attachment, an unexplained state mismatch, an effective-date gap, or a conflict between system metadata and issued wording. Document the evidence reviewed and the unresolved question; do not resolve the gap by importing language from a later edition or by treating a memorandum or training statement as contract text.

## Related pages

- [HO-3 coverage form](../coverage/forms/ho-3.md)
- [Texas state overlays](../state-overlays/texas.md)
- [Authority referrals and clearance](../underwriting/manual/authority-referrals-and-clearance.md)
