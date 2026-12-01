# PharmaStock AI — Limitations, Priorities and Readiness

## Limitations by category

| Category | Evidence | Effect | Priority |
|---|---|---|---|
| Data | Real data ends 2019-10-07 and is group-level only | No current or medicine-specific demand claim | Fix wording before demo; new data is future work |
| Data | First day is known partial in hourly data but retained | Small boundary bias may affect training | Medium |
| Data | Kaggle licence/provenance not fully recorded | Submission/legal reproducibility risk | High before publication |
| Synthetic data | Drug-level sales, stock, expiry, and lead times are simulated | Inventory conclusions are scenario outputs, not pharmacy evidence | Must be stated in every demo |
| Forecast | RF is frozen before rolling origins and not refit per origin | Comparison is not a fully symmetric rolling retrain | High for technical defence; code improvement can be future work |
| Forecast | No prediction intervals or calibrated residual model | Safety stock lacks uncertainty calibration | Medium/high before pilot |
| Forecast | No model artifact or versioned training manifest | Difficult to reproduce exact live model state | Medium |
| Inventory | API normalizes pack size to 1 at group level | Reorder quantity is not a purchasable medicine-pack recommendation | High before operational use |
| Inventory | No stock-on-order, purchase orders, wastage, or stockout labels | Risk/reorder signal can be materially wrong | High before pilot |
| Inventory | Units-at-risk does not simulate FEFO consumption across batches | May over/under-estimate expiry exposure | Medium |
| Dispensing | No quantity field; confirmation decrements one unit per unique drug | Cannot model real prescriptions/cart quantities | High before pilot |
| Clinical | Prescription reference is presence-only | Cannot authenticate a prescription | Must be explicit; must fix before clinical use |
| Clinical | DDInter mapping is development data; no pharmacist sign-off | Interaction coverage/severity may be incomplete or misinterpreted | High before any pilot |
| RAG | Lexical/extractive retrieval, no answer-level correctness evaluation | High lexical hit rate does not prove safe or complete answers | Medium |
| RAG | Light mode returns curated built-in passages instead of ingesting PDFs (`src/rag/ingest.py:231-232`) | Hosted behavior differs from local full-corpus behavior | High if deployed |
| Software | Existing ignored DB has different contents from current inputs | Demo results can vary by machine/state | High before demo |
| Software | Runtime schema differs from PostgreSQL DDL and no full migration tool | Deployment drift/data-integrity risk | High before pilot |
| Security | Static API/admin keys; browser-visible admin key possible | Weak identity/authorization and secret exposure | High before pilot |
| Testing | 12 pure tests pass; API tests not executed in this audit; no UI tests | Core boundary unproven end-to-end | Medium/high |
| Documentation | `notes/evaluation_plan.md` describes stale methods/results | Examiner may detect contradiction | Fix before defence |
| Deployment | Render config defaults to SQLite (`render.yaml:13-14`) despite README recommending managed PostgreSQL | Persistent filesystem/redeploy semantics need verification | High before deployment |

## What to fix before the demonstration

1. Use a clean demo DB initialized from the intended data pack; record the commit and input checksums.
2. Update stale forecast documentation and show the current 5-method table.
3. Add a visible “historical 2014–2019 / simulated inventory” banner to the presentation narrative.
4. Prepare one actual cart walkthrough: Misoprostol with no reference → BLOCK; same with a reference → can confirm if unexpired; Warfarin + Ibuprofen → STOP; expired-only Amoxicillin → BLOCK.
5. Do not display or distribute the current hard-coded-looking `.env.example` key values; restore placeholders and rotate any real keys.
6. Decide whether the final demo is React or Streamlit and rehearse only that path; README says React is primary.

## What can be future work

- refitted rolling-origin evaluation, WAPE/MASE and prediction intervals;
- real pharmacy data adapter with stock-on-order and purchase-order state;
- quantity-aware dispense transactions;
- pharmacist-reviewed prescription/interaction rule registry;
- managed identity/authentication, secret management, rate limiting, and audit review;
- versioned migrations and deterministic seed/reset tooling;
- answer-level RAG evaluation and optional vector/hybrid retrieval if justified.

## Readiness decisions

### Classroom demonstration — Ready with controls

The system has a coherent UI, endpoints, deterministic safety examples, forecast artifacts, RAG citations, and passing pure tests. The demo must use only simulated labels and a clean state. Do not claim live accuracy or real clinical authorization.

### Controlled prototype — Conditional

It is suitable for an internal technical prototype where a developer controls data, resets the DB, reviews every safety output, and treats recommendations as planning heuristics. It is not yet sufficiently tested for uncontrolled use.

### Real pharmacy pilot — Not ready

The missing clinical verification, quantity semantics, stock-on-order model, current data, real authentication, and operational integration are blocking issues.

### Production — Not ready

Production would require a different assurance level: formal threat modeling, secret rotation, identity/role management, migrations, backups, monitoring, availability testing, data governance, pharmacist/clinical validation, and outcome-based model evaluation.

## Prioritized improvement plan

| Priority | Change | Why |
|---|---|---|
| P0 | Remove/rotate exposed-looking example keys; clean/reset DB for demo | Security and reproducibility risk |
| P0 | Align documentation with actual forecast artifacts | Defence credibility |
| P0 | Label all synthetic/currently historical outputs visibly | Prevents unsafe interpretation |
| P1 | Add quantity-aware dispensing and stock-on-order fields | Core inventory/dispensing correctness |
| P1 | Add API integration tests in an isolated temporary DB | Proves real execution without mutating demo state |
| P1 | Add pharmacist verification workflow and rule metadata | Clinical governance |
| P2 | Refit RF at rolling origins and persist evaluation manifest | Stronger model evidence |
| P2 | Add WAPE/MASE and zero-safe intermittent-demand analysis | Better comparison across group scales |
| P2 | Replace ad hoc schema migration with versioned migrations | Deployment reliability |
| P3 | Add UI tests, monitoring, identity provider, and deployment hardening | Pilot/production readiness |
