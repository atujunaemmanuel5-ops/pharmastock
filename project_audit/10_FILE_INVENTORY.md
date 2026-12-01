# PharmaStock AI — Complete Project Inventory

## Root and configuration

- `README.md` — project scope, run instructions, endpoint summary, limitations.
- `requirements.txt` — pinned Python dependencies.
- `pytest.ini` — pytest configuration.
- `render.yaml` — Render API service template; currently sets SQLite backend.
- `.env.example` — environment template; current working-tree change contains hard-coded-looking key values and must be treated as a security issue.
- `frontend/.env.example` — frontend API/key variable template with browser-key warning.
- `.gitignore` — ignores raw data, database, environment, caches, virtualenv, practice files, and frontend build/dependencies.
- `.github/workflows/ci.yml` — installs Python/Node dependencies, runs pytest, and builds frontend in CI.
- `PharmaStock_AI_Capstone_Guide.pdf` — project guide/reference artifact.

## Backend and domain code

- `api/main.py` — FastAPI entry point and all 22 route functions.
- `api/schemas.py` — Pydantic request/response models; several response models are currently unused.
- `src/config.py` — project paths, ATC codes, raw/processed columns, partial-day flags, synthetic paths.
- `src/data_prep.py` — raw CSV validation, date/calendar checks, wide-to-long conversion, save/reload verification.
- `src/forecasting.py` — five forecast methods, Random Forest features/training, rolling evaluation, winner selection, seven-day output.
- `src/inventory.py` — batch/catalogue validation, expiry report, stock summary, reorder heuristic, velocity report; includes unused `load_product_group_catalogue` stub.
- `src/expiry.py` — expiry status, FEFO, usable stock, units-at-risk.
- `src/velocity.py` — generic recent velocity/growth/trend helpers; partly duplicated by inventory reporting.
- `src/simulate_drugs.py` — loads synthetic catalogue/shares/drug sales.
- `src/simulate_inventory.py` — alternate batch loader, not used by the primary API path.
- `src/demo_data.py` — fallback simulated data for missing input artifacts.
- `src/db.py` — SQLAlchemy tables, SQLite/PostgreSQL URL selection, seeding, logs, uploads, confirmation transactions.
- `src/security.py` — optional API/admin key dependencies.
- `src/inspect_data.py` — read-only raw-file inspection and daily/monthly cross-check utility.
- `src/__init__.py` — package marker.

## Safety and RAG

- `src/safety/dispense_check.py` — central deterministic cart decision engine.
- `src/safety/interactions.py` — DDInter CSV normalization, demo severity overrides, symmetric cart-pair checks, duplication alerts.
- `src/safety/rx_gate.py` — prescription rule loader and reference-presence check.
- `src/safety/__init__.py` — package marker.
- `src/rag/ingest.py` — PDF page extraction, local/light-mode corpus loading, built-in passages.
- `src/rag/chunk.py` — 350-word chunks with 40-word overlap.
- `src/rag/retrieve.py` — stopword-filtered lexical/IDF-like scoring and document preference.
- `src/rag/answer.py` — scope gate, not-found/refusal behavior, extractive answer/citations.
- `src/rag/evaluate.py` — golden-question document/page-hit evaluator.
- `src/rag/__init__.py` — package marker.

## User interfaces and deployment

- `frontend/src/App.jsx` — primary React SPA: overview, dispensing, inventory, forecasting, catalogue, assistant.
- `frontend/src/main.jsx` — React mount.
- `frontend/src/styles.css` — UI styling.
- `frontend/package.json`, `package-lock.json` — Vite/React dependency manifest.
- `frontend/vite.config.js` — Vite React dev server.
- `frontend/vercel.json` — Vercel build/output/SPA rewrite.
- `frontend/index.html` — SPA HTML shell.
- `dashboard/app.py` — API-backed Streamlit UI retained as legacy fallback.
- `dashboard/requirements.txt` — dashboard runtime dependencies.

## Data, SQL, tests, and notes

- `data/SOURCES.md` — source and real/simulated status.
- `data/raw/` — ignored real/synthetic CSV inputs currently present locally.
- `data/processed/` — ignored processed sales/expiry artifacts plus `.gitkeep`.
- `data/forecasts/` — tracked evaluation/winner/future forecast CSVs.
- `data/rag/` — tracked PDFs and 20-question golden set.
- `data/pharmastock.db` — ignored mutable SQLite runtime database currently present.
- `sql/schema.sql` — PostgreSQL-oriented schema reference.
- `sql/migrations/001_hardening.sql` — migration reference.
- `sql/schm.sql` — empty duplicate schema file.
- `tests/test_data_prep.py` — two validation tests.
- `tests/test_inventory.py` — FEFO, risk, reorder, velocity helper tests.
- `tests/test_safety.py` — prescription, interaction, precedence, expired-stock tests.
- `tests/test_rag.py` — citation, refusal, not-found tests.
- `tests/test_api.py` — health, forecast, what-if, dispense, auth, confirmation tests; mutates DB and was not executed in this audit.
- `notes/evaluation_plan.md` — detailed but stale forecast report; currently conflicts with code/artifacts.
- `notes/rag_eval.md` — RAG boundary and executed smoke result.
- `notes/safety_rules.md` — safety precedence and caveats.
- `notes/scope.md` — scope, assumptions, simulated-data boundary, out-of-scope list.
- `notes/verification_queue.md` — pharmacist review queue.
- `notes/journal.md` — empty journal.

## Empty/legacy/unnecessary items

- Empty package marker files are normal and not defects.
- `src/notebooks/anayzing_data.ipynb` is empty and provides no reproducible analysis.
- `sql/schm.sql` is empty and duplicates the schema concept.
- `practice/` contains earlier scripts and is ignored; it is not the supported runtime and includes incomplete/old UI/API experiments.
- `models/.gitkeep` exists but no model artifact is persisted.
- Python/JS caches and `frontend/dist` are generated artifacts, not source evidence.
