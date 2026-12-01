# Invented tables

Invented test data for the wiki-memory sidecar's table tools, the claims desk and the underwriting desk. They are
not source documents: the document tools (`ls`, `glob`, `grep`, `read_file`) never show them, and OpenWiki ignores
this folder.

| Table | Rows | Key | Columns |
|---|---|---|---|
| `policies.csv` | 54 | `policy_id` | `form`, `form_edition`, `state`, `status`, `effective_date`, `coverage_a_limit`, `deductible`, `endorsements` (`;`-separated), `endorsement_editions` (`CODE@EDITION`, one per endorsement), `windstorm_deductible_pct`, `risk_id` |
| `claims.csv` | 120 | `claim_id` | `policy_id`, `loss_type`, `loss_date`, `status`, `reported_amount`, `paid_amount`, `endorsement_applied`, `reported_date`, `handler_id`, `reserve`, `acknowledged_date`, `items_complete_date`, `decision_date`, `edition_applied`, `deductible_applied`, `referred` |
| `handlers.csv` | 6 | `handler_id` | `name`, `role`, `authority_usd` |
| `claim_notes.csv` | about 280 | `note_id` | `claim_id`, `date`, `handler_id`, `text` |
| `risks.csv` | 74 | `risk_id` | `year_built`, `construction`, `protection_class`, `roof_year`, `roof_material`, `roof_inspection_date`, `roof_condition`, `wind_mitigation_date` |
| `renewals.csv` | 24 | `policy_id` | `renewal_date`, `underwriter_id`, `decision`, `decision_reason`, `offered_form_edition`, `offered_endorsement_editions`, `offered_windstorm_deductible_pct`, `nonrenewal_notice_date`, `deductible_notice_date`, `referred` |
| `submissions.csv` | 20 | `submission_id` | `received_date`, `requested_effective_date`, `risk_id`, `state`, `form`, `form_edition`, `coverage_a_limit`, `deductible`, `endorsements`, `endorsement_editions`, `windstorm_deductible_pct`, `prior_losses`, `underwriter_id`, `status`, `bound_date`, `referred` |
| `underwriters.csv` | 6 | `underwriter_id` | `name`, `role` |

- The demo's today is **2027-03-02**: deadlines are counted to it.
- `endorsement_editions` gives the edition in force on the policy's `effective_date` (the earliest edition in the
  corpus when the policy predates them all). Policies that took effect in 2027 carry HO 04 90 2027-01.
- `windstorm_deductible_pct` is filled for TX and FL policies that carry the state amendatory endorsement and have a
  Coverage A limit, the amount the percentage applies to; it is empty elsewhere.
- `reserve` is the handler's current estimate of exposure on an open claim, 0 once closed or denied. An empty
  `acknowledged_date`, `items_complete_date` or `decision_date` means it has not happened yet. `items_complete_date`
  is when the last requested item arrived; `decision_date` is when the claim was accepted, denied or closed.
- `edition_applied` and `deductible_applied` are what the handler used, which is not always what the policy says.
  A denied claim adjudicated nothing, so both are empty on it.
- Notes stand in for claim documents.
- A policy renews every 12 months on the anniversary of `effective_date` (when it was first written), continuing the
  wording it carries. `renewals.csv` holds the pending renewal of every active policy whose next anniversary falls
  within 150 days of today; its offer carries `offered_*` wording (empty on a nonrenewal), and a policy's prior losses
  are its rows in `claims.csv`. An empty notice date means no notice was sent.
- `risks.csv` is the insured location of each policy and submission (`risk_id`); its state is read through them. Roof
  columns are empty for HO-4 and HO-6. Inspection dates are the latest inspection; empty means none.
- A submission's `prior_losses` are paid losses reported on the application, `;`-separated `DATE:AMOUNT`.
- `underwriters.csv` has no authority column: the guidelines and manual state underwriting authority by role and state.

Forms, editions and endorsements name documents in `forms/`. Ids, names, dates, amounts and notes mean nothing
outside the demo. Some claims carry an issue on purpose, for the claims desk to find; the answer key is not kept in
this repo.

Rebuild with `python3 data/generate.py` (deterministic: byte-identical output). `--key-out PATH` also writes the
claims desk's answer key to `PATH`, and `--uw-key-out PATH` the underwriting desk's; the generator fails if a seeded issue or a look-alike does not hold, judged only
from the tables as written (the rows the agent reads), or if a provision it cites no longer says what the issue
rests on. It also fails if a look-alike trips a rule no issue kind models (an accepted claim not paid within the
state's window, a loss above $25,000 or a roof loss above $10,000 left unreferred, a late acknowledgment or
decision on a decided claim), or a flagged claim trips one its key line does not list.

The underwriting tables are built the same way: every seeded issue and look-alike is re-judged from the tables as
written, every provision it rests on is located and its words checked, and the build fails if an item lands where the
corpus contradicts itself (an inspection between 6 and 18 months old, an MS Coverage A between $750,000 and
$1,000,000, a roof age on a threshold, a loss count that depends on where the look-back starts).
