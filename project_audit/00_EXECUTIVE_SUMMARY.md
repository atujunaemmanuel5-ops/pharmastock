# PharmaStock AI — Executive Audit Summary

Audit date: 2026-11-05 (workspace timezone Africa/Kampala)

## Verdict

PharmaStock AI is a credible local-first classroom/prototype demonstration of pharmacy inventory decision support. The implemented core is a FastAPI service backed by SQLite, with a React presentation UI and a retained Streamlit UI. It combines:

- real historical daily sales at eight ATC product-group levels;
- five forecast candidates (four baselines plus a Random Forest candidate), selected separately by product group;
- simulated drug-level sales, batches, expiry dates, and supplier lead times;
- deterministic prescription, expiry/FEFO, interaction, and duplication checks;
- a page-cited lexical retrieval assistant, not an embedding/LLM RAG system;
- database persistence, audit records, upload/restore flows, and a browser dashboard.

It is not a clinically validated pharmacy system, a current-demand forecasting service, or a production-ready dispensing authority. The repository itself says that a licensed dispenser makes the final decision, and the code does not verify prescription authenticity or clinical safety.

## Evidence status by capability

| Capability | Audit classification | Evidence |
|---|---|---|
| Sales validation/preparation | Implemented and tested in unit scope | `src/data_prep.py:157`, `tests/test_data_prep.py`; processed file has 16,840 rows |
| Forecasting | Implemented; persisted evaluation exists; evaluation methodology needs strengthening | `src/forecasting.py:267`, `data/forecasts/forecast_evaluation.csv` |
| Inventory/reorder | Implemented heuristic; limited test coverage and simulated inputs | `src/inventory.py:367`, `api/main.py:134` |
| Expiry/FEFO | Implemented and unit-tested for core selection | `src/expiry.py:20`, `tests/test_inventory.py:8` |
| Dispensing safety | Implemented deterministic rules; clinical verification incomplete | `src/safety/dispense_check.py:11`, `tests/test_safety.py` |
| Interaction lookup | Implemented against mapped DDInter development files plus hardcoded demo severities; not a clinical guarantee | `src/safety/interactions.py:36` |
| RAG/reference assistant | Implemented as lexical, extractive retrieval with citations; not generative/vector RAG | `src/rag/retrieve.py:37`, `src/rag/answer.py:11` |
| API | Implemented; pure source compiles; API tests exist but were not executed because they mutate the repository SQLite database | `api/main.py`, `tests/test_api.py` |
| React UI | Implemented in source; existing `frontend/dist` is present; build was not rerun because it rewrites generated output | `frontend/src/App.jsx`, `.github/workflows/ci.yml` |
| Streamlit UI | Implemented as legacy fallback and connected to API | `dashboard/app.py` |
| PostgreSQL deployment | Documented/partially implemented adapter; not verified in this environment | `sql/schema.sql`, `src/db.py:104` |

## Measured facts

- Real daily source: 2,106 rows, 13 columns, 2014-01-02 through 2019-10-08; no missing calendar dates, duplicate dates, missing cells, or negative sales values.
- Processed series: 2,105 dates × 8 groups = 16,840 long-format observations; final date 2019-10-07 because the configured last partial day is dropped.
- Zero-sales observations in the raw groups range from 1.23% (`N02BE`) to 67.90% (`N05C`). There are 26 days where every group is zero.
- Synthetic pack: 60 base drugs, 28 allocation-share rows, 39,660 simulated sales rows, 113 batches, and 60 prescription-rule rows. A checked-in catalogue addition adds `D061`, so the loader can expose 61 file-level catalogue rows.
- Synthetic inventory as of 2026-10-24: 113 batches, 2 expired, 5 critical (0–30 days), 9 watch (31–90 days), and 97 over 90 days; 13,770 units total.
- Forecast artifact: 40 rows = 8 groups × 5 methods; 26 origins and 182 scored days per group. Random Forest is selected for 7 groups; 7-day moving average is selected for `R03`.
- RAG smoke evaluation: 20 questions, 100% document-hit rate and 90% exact-page-hit rate at top-5. This is retrieval performance only, not answer correctness or clinical validation.
- Safe tests executed: 12/12 pure data/inventory/safety/RAG tests passed. API tests were not executed.
- Source compilation: `python -m compileall -q api src dashboard tests` passed.

## Highest-priority issues before defence/demo

1. Treat the current SQLite file as disposable state, not evidence of reproducibility. It currently has 80 drugs and 80 dispensing-log rows, unlike the checked-in input pack; `seed_database()` returns early when any drug exists (`src/db.py:145-153`).
2. Correct the stale `notes/evaluation_plan.md`: it describes three methods and moving-average winners, while the current code/artifacts contain five methods and mostly Random Forest winners.
3. Explain that the forecast evaluation is chronological and leakage-aware for features, but the Random Forest is trained once before the first rolling origin (`src/forecasting.py:285-289`) rather than refit at each origin.
4. Be explicit that the reorder calculation uses simulated stock and a normalized pack size of 1 at the API group level (`api/main.py:149`); it does not model stock on order.
5. Do not call the assistant “generative AI,” “vector RAG,” or “LLM RAG.” It is lexical retrieval plus concatenated source passages.
6. Treat the working-tree `.env.example` change as a security issue: it contains hard-coded-looking key values instead of placeholders. Do not expose the values; rotate them if they are real.

## Readiness assessment

| Target | Verdict | Reason |
|---|---|---|
| Classroom demonstration | Ready with a clean/reset demo database and verified local inputs | Core flows and pure tests are present; current DB state is contaminated/stale |
| Controlled prototype | Partially ready | Good separation of rules and UI, but simulated inventory, incomplete clinical verification, and limited API/integration testing remain |
| Real pharmacy pilot | Not ready | No clinical validation, prescription verification, identity layer, operational data validation, robust concurrency/quantity semantics, or current-data forecasting |
| Production | Not ready | Secrets/config hygiene, deployment/database migration discipline, authentication architecture, observability, and end-to-end evidence are insufficient |

See the other reports in this folder for the detailed evidence and defence preparation.
