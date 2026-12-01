# PharmaStock AI — Actual Architecture Report

## One-sentence architecture

CSV/PDF inputs and simulated pharmacy records are loaded into Python domain modules; a FastAPI service reads/seeds SQLite, applies forecasting/inventory/safety/RAG logic, and serves JSON to a React frontend or legacy Streamlit dashboard.

## High-level architecture

```mermaid
flowchart LR
    A[Real Kaggle daily group sales] --> B[src.data_prep]
    S[Seeded synthetic catalogue, sales, batches, rules] --> C[src.db seed]
    P[Local reference PDFs and safety notes] --> R[src.rag.ingest]
    B --> D[data/processed daily_sales_clean.csv]
    D --> F[src.forecasting]
    F --> O[data/forecasts/*.csv]
    C --> DB[(SQLite data/pharmastock.db)]
    R --> DB
    DB --> API[FastAPI api.main]
    F --> API
    I[src.inventory + src.expiry + src.velocity] --> API
    Q[src.safety + interaction/rx rules] --> API
    R2[src.rag.answer] --> API
    API --> UI1[React/Vite frontend]
    API --> UI2[Streamlit legacy dashboard]
```

## Data-flow diagram

```mermaid
flowchart TD
    raw[data/raw/salesdaily.csv] --> load[src.data_prep.load_raw_data]
    load --> validate[src.data_prep.validate_and_prepare_data]
    validate --> wide[validated wide daily frame]
    wide --> calendar[complete_calendar + drop_partial_days]
    calendar --> long[to_long]
    long --> clean[data/processed/daily_sales_clean.csv]
    clean --> series[forecasting.load_daily_series]
    series --> eval[rolling_origin_evaluation]
    eval --> winners[best_methods.csv]
    winners --> forecast[forecast_next_days]
    forecast --> reorder[API group recommendation]
    sim[synthetic drug sales + batches] --> inventory[inventory/expiry/velocity]
    inventory --> reorder
    cart[drug IDs + prescription reference] --> safety[check_cart]
    catalogue[drugs + rx rules + interaction pairs] --> safety
    batches[batches] --> safety
    safety --> decision[BLOCK / STOP / WARN / INFO / OK]
    pdfs[PDF reference corpus] --> ingest[page extraction + 350-word chunks]
    ingest --> lexical[term/IDF-like lexical scoring]
    question[assistant question] --> lexical
    lexical --> answer[extractive answer + page citations]
```

## Component dependency diagram

```mermaid
flowchart TB
    api[api.main]
    api --> schemas[api.schemas]
    api --> db[src.db]
    api --> prep[src.data_prep]
    api --> forecast[src.forecasting]
    api --> inventory[src.inventory]
    api --> expiry[src.expiry]
    api --> safety[src.safety.dispense_check]
    api --> rag[src.rag.answer]
    api --> security[src.security]
    inventory --> simulated[src.simulate_drugs]
    inventory --> expiry
    safety --> rx[src.safety.rx_gate]
    safety --> interactions[src.safety.interactions]
    interactions --> simulated
    db --> simulated
    db --> rag_ingest[src.rag.ingest]
    rag --> retrieve[src.rag.retrieve]
    retrieve --> rag_ingest
    dashboard[dashboard.app] --> api
    react[frontend/src/App.jsx] --> api
```

## Request execution paths

### Forecast request

`GET /forecast/{code}` → `api.main.forecast()` (`api/main.py:108`) → cached `sales_data()` (`api/main.py:39`) → persisted `sales_daily` product-group rows, with CSV fallback → read `data/forecasts/best_methods.csv` if available → `forecast_next_days()` (`src/forecasting.py:315`) → JSON containing seven predicted rows, method, and `is_simulated: false` because group sales are real historical observations.

### Reorder request

`GET /reorder/{code}` → `recommendation_for_group()` (`api/main.py:134`) → group history and catalogue → unexpired simulated batch stock → seven-day forecast mean → `reorder_recommendation()` (`src/inventory.py:367`) → JSON risk, coverage, safety stock, reorder point, and pack-rounded quantity. At group level, the API passes `pack_size=1` and labels the result simulated (`api/main.py:149-150`).

### Dispensing request

`POST /dispense/check` → request validation (`api/schemas.py:48`) → persisted catalogue/batches/rules → `check_cart()` (`src/safety/dispense_check.py:11`) → unknown-drug check, source-backed prescription gate, FEFO/expiry, interaction pairs, and therapeutic duplication → precedence decision → `record_dispense()` (`src/db.py:230`) → JSON result with audit ID. RAG is not on this decision path.

### Assistant request

`POST /ask` → `answer_question()` (`src/rag/answer.py:11`) → scope and reference-term gates → `retrieve()` (`src/rag/retrieve.py:37`) → local PDF page chunks from `load_corpus()` → concatenates up to two retrieved passages → returns local filename/page/section citations. No external LLM or embedding service is called.

## Technology choices as actually used

| Technology | Actual role | Defence explanation |
|---|---|---|
| Python | Domain logic, data preparation, API integration | One language covers pandas data work, rules, forecasting, and service code. |
| Pandas/NumPy | CSV validation, reshaping, rolling statistics, feature arrays | Appropriate for a small tabular time-series prototype; not a distributed production data platform. |
| scikit-learn | `RandomForestRegressor` candidate and MAE/RMSE | A non-neural model can capture nonlinear lag/calendar relationships with little tuning; baselines remain the comparison anchor. |
| FastAPI/Pydantic | Typed HTTP API and request validation | Separates presentation from decision logic and provides OpenAPI docs. |
| SQLite/SQLAlchemy | Local persistence; optional PostgreSQL URL path | SQLite keeps the demo offline. PostgreSQL is documented but not verified here. |
| React/Vite | Primary browser UI | Modern, compiled single-page UI calling the API. `frontend/src/App.jsx` contains overview, dispensing, inventory, forecast, catalogue, and assistant views. |
| Streamlit | Legacy fallback UI | Faster Python presentation surface; README identifies React as primary. |
| PDF/PyMuPDF | Local page-level reference ingestion | Keeps the assistant offline and traceable to source pages. |
| RAG terminology | Partially applicable | Retrieval exists, but no embeddings, vector database, hybrid search, or generative model exists in the code. |

## Documented but not implemented

- Vector retrieval, embeddings, LLM-written answers, patient contraindication logic, Docker, authentication through a real identity provider, live e-prescription verification, and real pharmacy integrations are explicitly out of scope in `notes/scope.md`.
- PostgreSQL is an adapter/configuration option, not a verified deployment in this audit.
- `models/.gitkeep` is present but no persisted model artifact exists; the Random Forest is retrained in memory for live forecasts.

## Architecture weaknesses

1. `src/db.py:145-153` treats “any existing drug” as proof that the database is seeded, so stale local state can survive input changes.
2. Runtime SQLAlchemy tables omit the foreign keys and most check constraints present in `sql/schema.sql`; SQLite foreign-key enforcement is not enabled in `src/db.py`.
3. `api/main.py:47-48` catches any database exception for sales and silently falls back to CSV, which can hide a database outage from a user.
4. UI clients do not expose an authentication/session model; the React app can send a browser-visible admin key (`frontend/src/App.jsx:34-40,236`), which README itself warns is only suitable for a controlled demo.
5. The data, forecast artifacts, SQLite database, and documentation can represent different generations of the project.
