---
type: underwriting-guidance
title: Referral Authority Matrix
description: Internal decision path for referring underwriting and claim matters that exceed delegated authority or remain materially uncertain. Defines the evidence, recorded approvals, hold controls, and coverage boundary that apply without changing policy terms.
tags: [underwriting, authority, referrals, claims escalation, documentation, coverage boundary]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-18T21:12:23.571Z
sources:
  - id: openwiki-source-c7690df4255f266075cd43d2
    resource: repo://guidelines/authority/referral-matrix.md
  - id: openwiki-source-77e27410bda4d59c2b779d5e
    resource: repo://manuals/claims/manual.md
  - id: openwiki-source-2b86de67275893a8b33d953b
    resource: repo://manuals/underwriting/manual.md
  - id: openwiki-source-a6e7a7f52df2ed58605a3898
    resource: repo://training/guidance-versus-contract.md
generated: { by: "openwiki/0.10.0", at: "2026-12-18T21:12:23.571Z" }
---

# Referral Authority Matrix

## Purpose and status

This page summarizes the carrier's **internal referral matrix**. It is an operating control for deciding when an underwriter or claim handler must stop short of an action, obtain direction, and document the result. It is not an insurance contract and cannot create, expand, restrict, waive, or otherwise change coverage. The source matrix says that directly in H.0.1–H.0.6 and requires a referral when the facts do not support a confident authority determination ([Referral Matrix H.0.1–H.0.8](../../../guidelines/authority/referral-matrix.md#L7-L29)). The [Personal Lines Underwriting Manual](../../../manuals/underwriting/manual.md#L9-L45) and [Property Claims Handling Manual](../../../manuals/claims/manual.md#L9-L19) make the same internal-guidance distinction.

A referral is a **request for direction**, not a transfer of responsibility for the accuracy of the file. The person making the referral remains responsible for the facts supplied, the completeness of the submission, and accurate status communication. Do not describe a pending or favorable referral outcome as guaranteed coverage, payment, renewal, claim resolution, or binding. Contract language and verified facts control coverage decisions; guidance only helps identify issues and organize review ([Guidance Versus Contract Language](../../../training/guidance-versus-contract.md#L9-L22); [training answers](../../../training/guidance-versus-contract.md#L73-L87)).

## Decision path

```mermaid
flowchart TD
  Start["Receive matter and record role"] --> Facts["Gather current facts and sources"]
  Facts --> Scope{"Which authority path applies?"}
  Scope --> Underwriting["Underwriting authority check"]
  Scope --> Claims["Claim authority check"]
  Underwriting --> UGate{"Within authority and no trigger?"}
  Claims --> CGate{"Within authority and no uncertainty?"}
  UGate -- "Yes" --> UAct["Act within approved terms"]
  CGate -- "Yes" --> CAct["Investigate or act within authority"]
  UGate -- "No" --> Referral["Prepare documented referral"]
  CGate -- "No" --> Referral
  Referral --> Pending["Hold unauthorized commitment"]
  Pending --> Response{"Recorded disposition received?"}
  Response -- "No" --> Pending
  Response -- "Yes" --> Limited["Act only within disposition"]
  UAct --> Record["Record action and authority"]
  CAct --> Record
  Limited --> Record
```

*This flow shows the internal escalation and documentation sequence; it does not determine whether a policy covers a loss.*

## What triggers referral

Use the applicable product, role, and delegation rule. A matter must be referred when it exceeds the assigned authority, presents an unresolved material fact or inconsistency, requires an exception, or could materially affect acceptance, terms, pricing, handling, or settlement. Silence, delay, informal discussion, an automated indication, a producer statement, or an approval on another account is not authority ([Referral Matrix H.0.9–H.0.21 and H.7.20–H.7.34](../../../guidelines/authority/referral-matrix.md#L25-L55) and [Referral Matrix H.7.20–H.7.34](../../../guidelines/authority/referral-matrix.md#L758-L797)).

### Underwriting thresholds and examples

These are **internal underwriting controls**, not policy limits or customer-facing coverage promises.

| Matter | Referral or hold rule | Evidence and approval control |
| --- | --- | --- |
| **Coverage A authority** | The matrix permits a line underwriter to bind up to **$800,000** and a senior underwriter to bind up to **$1,500,000**. Above the applicable authority, refer before offering terms or binding ([H.7.1–H.7.7](../../../guidelines/authority/referral-matrix.md#L704-L721)). | Record the requested limit, complete available underwriting information, approver, approval terms, and conditions. Bind only the expressly approved terms; a material change requires renewed approval ([H.7.9–H.7.18](../../../guidelines/authority/referral-matrix.md#L721-L749)). |
| **Coverage A source-specific conflict** | Rule **150.F** of the underwriting manual separately says not to bind Coverage A above **$750,000** without referral approval ([manual Rule 150.F](../../../manuals/underwriting/manual.md#L1651-L1655)). Do not average $750,000 and $800,000 or assume one silently overrides the other. Confirm the applicable product, role, and current delegation; hold and escalate if the governing rule is unclear ([manual Rules 100.P and 100.W–100.Y](../../../manuals/underwriting/manual.md#L141-L161)). | Preserve the rule applied and the clarification or approval received. The more restrictive applicable control remains operative until authorized direction resolves the conflict. |
| **Water backup** | Refer a requested water backup limit above **$25,000**. Do not bind while that referral is pending ([H.4.1–H.4.4](../../../guidelines/authority/referral-matrix.md#L393-L413)). | Confirm the requested limit, drainage or sump facts, applicable terms, deductible, and any required safeguards; retain documented approval before binding. |
| **Prior losses** | Refer when available history shows **2 paid property claims**. Review the preceding **3 years** and refer incomplete, inconsistent, unverified, or materially concerning loss information ([H.5.1–H.5.8](../../../guidelines/authority/referral-matrix.md#L501-L517)). | Record each loss date, cause, payment status, repair status, location, source, applicant explanation, unresolved discrepancy, and referral disposition. Do not omit or recategorize losses to avoid referral ([H.5.9–H.5.17 and H.5.36–H.5.41](../../../guidelines/authority/referral-matrix.md#L519-L583)). |
| **Any eligibility or authority exception** | Refer a risk outside stated eligibility or delegated underwriting authority. Do not bind until the referral is reviewed and dispositioned ([manual Rules 100.C–100.F](../../../manuals/underwriting/manual.md#L21-L45); [manual Rule 150.BB](../../../manuals/underwriting/manual.md#L1939-L1943)). | State the observed condition, source, requested action or exception, proposed terms, corrective evidence, and reason the ordinary authority is insufficient. Do not promise approval. |

Feature-specific controls also exist for roofs, wind and hail, deductibles, occupancy, construction, and other hazards. Use the [Binding Authority and Exceptions](binding-authority.md) page for those gates rather than treating this summary as a replacement for the governing guideline or manual. An exception cannot be used to rewrite an issued policy or bypass a mandatory contract or endorsement provision.

### Claim-only authority thresholds

Claim thresholds belong to claim-handling guidance, not underwriting authority. Apply the assigned claim role and route the detailed operational analysis to [Claims Conditions, Authority, and State Operations](../../claims/manual/conditions-authority-and-state-operations.md).

- Refer an evaluated loss above **$25,000** to the designated authority **before** committing the carrier to settlement or payment. Obtain approval before any settlement offer or payment above assigned authority, and do not split claim activity to evade the threshold ([Claims Manual 1.U–1.W](../../../manuals/claims/manual.md#L131-L151)).
- For catastrophe claims, refer incurred exposure above **$50,000** to catastrophe leadership before committing carrier funds beyond delegated authority and suspend settlement authority pending direction ([Claims Manual 13.D](../../../manuals/claims/manual.md#L4341-L4345)). This is an internal authority threshold, not a policy or regulatory payment rule.
- Refer a claim for coverage review when material facts create uncertainty, but do not let referral status automatically suspend ordinary claim activity. Continue supported fact gathering unless the file is placed on a handling hold ([Claims Manual 12.23](../../../manuals/claims/manual.md#L4041-L4045); [Referral Matrix H.6.12–H.6.15](../../../guidelines/authority/referral-matrix.md#L609-L619)).
- Refer suspected fraud, material misrepresentation, or organized activity through the designated specialist channel. Record factual indicators and restrict sensitive material to authorized personnel; do not make an unsupported accusation ([Referral Matrix H.6.39–H.6.41](../../../guidelines/authority/referral-matrix.md#L669-L679)).

The claim threshold is about authority to investigate, negotiate, settle, or pay. It does not decide coverage, and an estimate or investigation is not an acceptance of coverage. Policy status and policy wording must be reviewed before a coverage position is communicated ([Claims Manual 1.E–1.J](../../../manuals/claims/manual.md#L37-L75)).

## Referral package: what the reviewer needs

A useful referral answers **what happened, what is uncertain, what action is requested, and what authority is needed**. Gather enough reliable information before referral without filling gaps by assumption.

### Underwriting submission

Include, as applicable:

1. **Identity and exposure:** applicant, insured location, occupancy or use, requested coverage, Coverage A limit, effective date, and the authority level being used.
2. **Material facts and sources:** application answers, inspection findings, valuation support, loss reports, photographs, repair records, public records, and the source and date of each material fact.
3. **Trigger:** the exact threshold, eligibility issue, exception, missing fact, conflict, or unusual condition that exceeds ordinary authority.
4. **Requested disposition:** the proposed acceptance, terms, condition, limitation, decline, withdrawal, or other action. Separate observed facts from the underwriter's conclusion.
5. **Corrective evidence and remaining uncertainty:** work completed, evidence of completion, unresolved questions, and why the evidence does or does not address the exposure.
6. **Communication record:** material producer or applicant communications, stated expectations, and any status already given without promising an outcome.

The matrix requires the requested Coverage A limit and complete available underwriting information in an expanded-authority referral, while the underwriting manual requires relevant risk facts, an identified reason, authorized response, and recorded conditions ([Referral Matrix H.7.9–H.7.16](../../../guidelines/authority/referral-matrix.md#L721-L743); [Underwriting Manual Rules 100.S and 100.W–100.Z](../../../manuals/underwriting/manual.md#L121-L161)). For prior losses, include cause, payment, repair, and location information rather than relying only on a claim count ([Referral Matrix H.5.4–H.5.10](../../../guidelines/authority/referral-matrix.md#L507-L523)).

### Claim submission

Include the policy and declarations information, reported facts, damage and valuation information, correspondence, photographs, estimates, specialist material, the issue presented, the amount or exposure evaluated, and the requested analysis. The referral recipient should be able to see the facts that exceed authority and the action proposed. Preserve the policy information, loss facts, damage information, correspondence, and analysis supplied for review ([Referral Matrix H.6.12–H.6.16](../../../guidelines/authority/referral-matrix.md#L609-L625)).

Do not stop necessary safety, mitigation, evidence preservation, or supported fact-gathering solely because a referral is pending. Do not deny, reserve, settle, compromise, pay, authorize irreversible work, or make another commitment outside assigned authority. Follow any handling hold and any authorized direction, and keep coverage analysis separate from valuation and authority action ([Claims Manual 1.G, 1.L, 1.N–1.O, and 1.V–1.W](../../../manuals/claims/manual.md#L53-L151)).

## Approval and disposition controls

A referral is complete only when the disposition is clear and recorded through an authorized channel.

1. **Hold the unauthorized action.** A pending referral is not approval. Do not bind, settle, pay, waive a condition, or communicate a final result until the required authority is documented.
2. **Require express direction.** Do not infer approval from silence, delay, informal conversation, an incomplete response, a producer request, or prior approval on another account ([Referral Matrix H.0.16–H.0.18](../../../guidelines/authority/referral-matrix.md#L43-L49)).
3. **Match the action to the response.** Record the approving authority, approved or declined terms, scope, conditions, limitations, and effective applicability. In underwriting, bind only what was expressly approved; in claims, commit funds or issue a settlement only within assigned or approved authority.
4. **Re-refer material changes.** A changed limit, term, fact, or submission may invalidate the earlier authority. Obtain renewed approval before binding or committing the changed matter ([Referral Matrix H.7.12–H.7.18](../../../guidelines/authority/referral-matrix.md#L730-L749)).
5. **Do not backdate or circumvent.** Never backdate an approval or binding action, divide related requests, or reduce a requested limit informally to avoid referral ([Referral Matrix H.7.6, H.7.27, and H.7.30](../../../guidelines/authority/referral-matrix.md#L712-L717); [Referral Matrix H.7.27–H.7.30](../../../guidelines/authority/referral-matrix.md#L775-L787)).
6. **Preserve the record.** Retain the referral request, supporting evidence, approval or disposition, material communications, and the final action in the underwriting or claim file ([Referral Matrix H.0.8 and H.0.18](../../../guidelines/authority/referral-matrix.md#L25-L49); [Underwriting Manual Rules 100.V–100.X](../../../manuals/underwriting/manual.md#L137-L157)).

An internal approval authorizes an operational action within the carrier's delegation; it does not attach an endorsement, amend a policy, waive a policy condition, or decide that a claim is covered. Policy modification requires separate authorized carrier action, and claim coverage positions must rest on the applicable policy and established facts ([Claims Manual 1.F–1.G](../../../manuals/claims/manual.md#L43-L55); [Guidance Versus Contract Language](../../../training/guidance-versus-contract.md#L73-L87)).

## File note standard

Use a contemporaneous, neutral note that lets another reviewer reconstruct the decision. At minimum, record:

- the date, handler, role, account or claim, and authority level;
- the material facts, source, date received, and unresolved conflict;
- the threshold or rule that triggered referral;
- the question or action submitted for approval;
- the evidence and analysis supplied;
- the recipient and authorized channel;
- the response, approver, terms, conditions, limitations, and effective scope;
- any change that required re-referral; and
- the final action, communication, and retained attachments.

Underwriting notes must state the reason for each referral and retain the response and approval basis. Claim files must record the referral reason, authority response, payments or settlement discussions, and final file review ([Underwriting Manual Rules 100.V–100.Y](../../../manuals/underwriting/manual.md#L137-L169); [Referral Matrix H.6.42–H.6.53](../../../guidelines/authority/referral-matrix.md#L669-L689)). Use factual, non-conclusory language, especially for suspected misrepresentation or fraud.

## Quick boundary check

Before acting, ask:

- Am I acting in underwriting or claims, and what delegation applies?
- Is the fact record complete, current, and internally consistent?
- Does a numeric threshold, exception, specialist issue, or authority question require referral?
- Have I recorded the requested action and supplied the evidence the reviewer needs?
- Is the response express, authorized, current, and limited to this file?
- Does the proposed action change policy wording or coverage? If so, stop: this matrix cannot authorize that change.

If any answer is uncertain, hold the unauthorized commitment and route the matter through the applicable underwriting or claim authority channel. Do not turn a referral decision into a customer-facing coverage promise.
