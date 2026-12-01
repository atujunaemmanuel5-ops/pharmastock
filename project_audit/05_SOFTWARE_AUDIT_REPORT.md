# PharmaStock AI — Software Audit Report

## File inventory and connectivity

### Tracked application files

| Path | Responsibility | Connected? | Audit finding |
|---|---|---|---|
| `api/main.py` | FastAPI app, endpoints, orchestration | Yes; primary backend entry point | Broad exception fallbacks can hide DB problems; API path is not fully integration-tested |
| `api/schemas.py` | Pydantic request/response models | Partially | Request models are used; `ExpiryRecord`, `StockSummaryRecord`, `DrugBank`, `ConfirmRequest`, and `GenericResponse` are not used as endpoint response models |
| `src/config.py` | Paths, columns, flags, ATC descriptions | Yes | Centralized and readable; first partial-day policy remains unresolved |
| `src/data_prep.py` | Load, validate, calendar check, wide-to-long, save/reload | Yes | Strong validation; direct-execution missing-file fallback uses a relative import that can fail |
| `src/forecasting.py` | Baselines, Random Forest, evaluation, live forecast pipeline | Yes | Working artifacts; RF rolling refit methodology and stale notes need correction |
| `src/inventory.py` | Batch validation, stock summary, expiry report, reorder, velocity | Yes | `load_product_group_catalogue()` is an empty stub; group reorder uses pack size 1 |
| `src/expiry.py` | Expiry status, FEFO, usable stock, at-risk units | Yes | Core rules are clear; no batch-flow simulation |
| `src/velocity.py` | Generic wide/long velocity and growth helpers | Partly | Unit-tested helper; API uses `inventory.velocity_report()` instead |
| `src/simulate_drugs.py` | Load simulated catalogue, shares, drug sales | Yes | Validates basic columns and non-negativity; does not enforce `is_simulated=True` in every loader |
| `src/simulate_inventory.py` | Alternate inventory loader | No primary callers found | Duplicates part of `inventory.load_inventory_batches()` and is not used by API |
| `src/demo_data.py` | Deterministic clean-checkout fallback | Yes when inputs absent | Useful fallback, but uses `date.today()` so fallback outputs are date-dependent rather than fully reproducible |
| `src/db.py` | SQLAlchemy runtime schema, seeding, logs, uploads, confirmations | Yes | SQLite default is practical; current DB state is stale/contaminated; runtime constraints differ from SQL schema |
| `src/security.py` | Optional API/admin key gate | Yes for protected routes | Shared static keys are not an identity/access-control system |
| `src/safety/*` | Rules, interactions, prescription gate | Yes | Deterministic and testable; source data is development/unverified |
| `src/rag/*` | PDF ingestion, chunking, lexical retrieval, extractive answer, evaluation | Yes | Functional retrieval; no embeddings or generative model |
| `src/inspect_data.py` | Read-only raw CSV inspection and cross-file checks | Standalone utility | Useful analysis script; it imports matplotlib and is not part of runtime |
| `dashboard/app.py` | Full Streamlit UI | Yes, calls API | Legacy fallback; API upload/admin calls do not send auth headers |
| `frontend/src/App.jsx` | Primary React UI | Yes, calls API | Full UI; browser-visible API/admin key support is risky outside controlled demo |
| `frontend/src/main.jsx`, `styles.css` | React mount and styling | Yes | No automated UI tests found |
| `sql/schema.sql` | PostgreSQL-oriented DDL | Not executed by SQLite runtime | Useful reference, but not authoritative for local schema |
| `sql/migrations/001_hardening.sql` | PostgreSQL migration reference | Partially mirrored in Python | No full migration framework |
| `sql/schm.sql` | Intended schema file | No | Empty and unnecessary |
| `models/.gitkeep` | Model artifact placeholder | No model artifacts | Forecast model is not persisted |
| `src/notebooks/anayzing_data.ipynb` | Intended notebook | No | Empty notebook; no EDA reproducibility |
| `practice/*` | Earlier learning/prototype scripts | Ignored and not part of primary tree | Includes broken/unfinished experiments; remove from submission package or label clearly |

### Data and generated artifacts

- Tracked: forecast CSVs, RAG PDFs, golden questions, `.gitkeep`.
- Ignored but present: raw inputs, processed outputs, SQLite DB, Python caches, frontend `dist`, local environment, `.tools`, virtualenv.
- The ignored DB is not generated from a clean state during this audit; its counts differ from current CSV inputs.

## Entry points and commands

| Purpose | Command/evidence | Status |
|---|---|---|
| Prepare real sales | `python -m src.data_prep` | Implemented; writes processed CSV, not executed in audit |
| Run forecast pipeline | `python -m src.forecasting` | Implemented; writes forecast artifacts, not executed in audit |
| Start API | `uvicorn api.main:app --reload` | Documented; source compiles; endpoint suite not executed |
| React dev UI | `cd frontend; npm.cmd run dev` | Documented; existing dist present; build not rerun |
| Streamlit UI | `streamlit run dashboard/app.py` | Source present; not executed |
| RAG smoke eval | `python -m src.rag.evaluate` | Executed: 20 questions, 1.0 document, 0.9 page hit rate |
| Pure tests | `pytest` excluding API test | Executed: 12 passed |
| Full tests | `python -m pytest -q` | Not executed because API tests mutate the repository DB |

## Database audit

### Runtime tables

`src/db.py:30-101` declares `drugs`, `inventory_batches`, `sales_daily`, `rx_rules`, `interaction_pairs`, `doc_chunks`, `dispensing_log`, `sales_uploads`, `sales_upload_rows`, `schema_migrations`, and `admin_audit_log`.

Current read-only SQLite counts: 80 drugs, 133 batches, 56,500 sales rows, 80 rx rules, 350 interactions, 1,713 chunks, 80 dispensing logs, 0 uploads, 0 admin-audit rows, 1 migration record. This database is ignored by Git and cannot be assumed to be a clean seed.

### Schema mismatch risks

- `sql/schema.sql` declares foreign keys and check constraints, but SQLAlchemy runtime table definitions use plain string columns without `ForeignKey` or `CheckConstraint` objects (`src/db.py:30-89`).
- `sql/schema.sql` uses PostgreSQL `JSONB`/`BIGSERIAL`; runtime uses `Text`/`Integer` for portability.
- `interaction_pairs` differs: SQL DDL uses a composite primary key, runtime declares an auto-increment `id` plus a unique pair constraint.
- SQLite foreign-key enforcement is not explicitly enabled.
- `initialize_database()` performs a tiny ad hoc compatibility migration (`src/db.py:117-130`) instead of a complete migration system.

### Persistence strengths

- SQLAlchemy parameterized expression APIs are used for inserts/updates/selects; no obvious string-concatenated SQL injection path was found.
- Confirmation uses a transaction and `with_for_update()` (`src/db.py:248-263`) and rechecks stock and expiry.
- Upload data is recorded with creator, filename, dates, and rows.
- Dispense checks and confirmations are logged.

### Persistence weaknesses

- `record_dispense()` is called before confirmation validation, so a failed confirmation can leave an initial check log; this is defensible as an audit trail but should be explained.
- `seed_database()` deletes and reloads data only when forced; there is no user-facing clean reset command.
- `restore_uploaded_sales()` restores sales rows but does not rebuild forecast artifacts in the endpoint (`api/main.py:305-312`), so the winner table can remain stale after restore.
- `confirm_dispense()` decrements one unit per unique drug, not a requested quantity.

## API audit

### Endpoints

| Method/path | Purpose | Auth | Evidence |
|---|---|---|---|
| GET `/health` | Readiness/database status | None | `api/main.py:78` |
| GET `/products` | Eight group descriptions/date ranges | None | `:91` |
| GET `/products/{code}/history` | Recent group history | None | `:97` |
| GET `/forecast/{code}` | Up to 7-day forecast | None | `:108` |
| GET `/stockout-risk/{code}` | Planning risk alias | None | `:128` |
| GET `/reorder/{code}` | Reorder recommendation | None | `:153` |
| GET `/reorder/{code}/what-if` | Scenario calculation | None | `:158` |
| GET `/recommendations` | All group recommendations | None | `:176` |
| GET `/inventory/expiry` | Batch expiry/at-risk rows | None | `:181` |
| GET `/inventory/stock-summary` | Physical/usable stock | None | `:189` |
| GET `/inventory/drugs` | Catalogue | None | `:195` |
| GET `/inventory/velocity` | Simulated drug velocity | None | `:204` |
| GET `/inventory/product` | ATC descriptions | None | `:210` |
| POST `/inventory/medications` | Add simulated medicine/batch/rule | Admin when enabled | `:215` |
| GET `/safety/rules` | Review prescription rows | None | `:225` |
| GET `/safety/interactions` | Review interaction rows | None | `:231` |
| POST `/dispense/check` | Evaluate cart and log check | API key when enabled | `:240` |
| POST `/dispense/confirm` | Recheck, decrement one unit/drug, log confirmation | API key when enabled | `:248` |
| POST `/ask` | Cited assistant | None | `:263` |
| POST `/upload` | Validate/activate group CSV | Admin when enabled | `:268` |
| GET `/uploads` | Upload history | Admin when enabled | `:300` |
| POST `/uploads/{id}/restore` | Restore stored upload | Admin when enabled | `:305` |

Pydantic constrains cart length to at least one, question length to 1–1000, forecast horizon to 1–7, what-if inputs, and medication numeric fields. The API uses HTTP 400 for domain validation, 401/403/409/413/422/503 in the relevant paths.

## Security and privacy findings

- `.env` and `.tools` are ignored, but the tracked working-tree change to `.env.example` replaces placeholders with hard-coded-looking API/admin key values. Do not reproduce them in the audit; rotate them if real.
- `src/security.py` uses constant-time comparison and separates API/admin headers, which is good for a controlled demo.
- Default development mode has no authentication; production auth must be explicitly configured.
- The React app can embed `VITE_ADMIN_KEY` into browser JavaScript (`frontend/src/App.jsx:34-40,236`). This is not suitable for real authorization.
- CORS origins are configurable and not wildcard by default (`api/main.py:32-33`).
- No rate limiting, identity provider, key rotation, role model, secret manager, or abuse monitoring exists.
- Uploads are limited by bytes/rows and validated as CSV, but there is no malware/content scanning or durable object-store isolation.
- Error messages may expose internal exception details through HTTP 503 (`api/main.py:86-88`).
- No patient data is present in the supplied records, which reduces privacy risk for the demo.

## Quality conclusion

The code is coherent enough for a capstone prototype and the source compiles. Quality is strongest in validation, deterministic rules, and separation of UI from backend. Quality is weakest in reproducible state management, stale documentation, missing API/UI integration tests, incomplete schema discipline, and production security.
