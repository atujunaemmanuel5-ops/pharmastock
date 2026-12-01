# PharmaStock AI — Consolidated Metrics Register

All values below are measured from repository files or read-only runtime inspection. “Unavailable” means the project does not persist enough evidence to calculate it without reconstructing predictions or collecting new data.

## A. Dataset metrics

| Metric | Value | Calculation/evidence | Status |
|---|---:|---|---|
| Raw daily rows | 2,106 | `pd.read_csv(data/raw/salesdaily.csv).shape[0]` | Measured |
| Raw daily columns | 13 | CSV header | Measured |
| Raw date range | 2014-01-02 → 2019-10-08 | Parsed `datum` with `%m/%d/%Y` | Measured |
| Real product groups | 8 | Config `SALES_COLUMNS` | Measured |
| Processed observations | 16,840 | 2,105 dates × 8 groups | Measured |
| Processed date range | 2014-01-02 → 2019-10-07 | `daily_sales_clean.csv` | Measured |
| Simulated base drugs | 60 | `drugs.csv` rows | Simulated |
| Simulated drug sales | 39,660 | 60 × 661 dates | Simulated |
| Simulated batches | 113 | `inventory_batches.csv` rows | Simulated |
| Synthetic sales date range | 2025-01-01 → 2026-10-23 | Simulated CSV | Simulated |
| RAG PDFs | 4 | `data/rag/*.pdf` | Measured |
| RAG PDF pages | 1,658 | 305 + 1,161 + 118 + 74 | Measured |
| RAG corpus records | 1,713 | `len(load_corpus())` | Measured |

## B. Data-quality metrics

| Metric | Value | Calculation | Status |
|---|---:|---|---|
| Missing raw calendar dates | 0 | Expected 2,106 vs present 2,106 | Measured |
| Duplicate raw dates | 0 | `datum.duplicated().sum()` | Measured |
| Missing real sales cells | 0 | Eight group columns | Measured |
| Negative real sales values | 0 | Group cells `<0` | Measured |
| All-group-zero days | 26 | Row sum across eight groups = 0 | Measured |
| Raw zero sales cells | 2,393 | Eight groups × 2,106 cells | Measured |
| First partial day | Yes | Hourly data has hours 08–23 only | Measured |
| Last partial day | Yes | Hourly data has hours 00–19 only | Measured |
| Simulated sales negatives/missing/duplicates | 0/0/0 | Loader/input checks | Measured |
| Simulated inventory expired batches | 2 | `expiry_date < as_of_date` | Simulated |
| Simulated critical batches | 5 | 0–30 days inclusive | Simulated |
| Simulated watch batches | 9 | 31–90 days inclusive | Simulated |
| Simulated inventory units | 13,770 | Sum `qty_on_hand` | Simulated |

## C. Forecasting metrics

Evaluation artifact: 40 rows, 8 groups × 5 methods, 26 origins, 182 days scored/group.

| Group | Best method | MAE | RMSE | Improvement vs seasonal naive |
|---|---|---:|---:|---:|
| M01AB | Random Forest | 2.323 | 2.976 | 28.89% |
| M01AE | Random Forest | 1.498 | 1.906 | 25.53% |
| N02BA | Random Forest | 1.429 | 1.838 | 27.46% |
| N02BE | Random Forest | 7.209 | 9.651 | 22.82% |
| N05B | Random Forest | 3.140 | 3.899 | 26.19% |
| N05C | Random Forest | 0.885 | 1.209 | 23.33% |
| R03 | 7-day Moving Average | 4.554 | 6.799 | 26.85% |
| R06 | Random Forest | 1.913 | 2.503 | 30.07% |

- RF wins: 7/8 groups.
- Moving average wins: 1/8 groups (`R03`).
- Global selected model: not one global method; selection is per group.
- WAPE, MAPE, MASE, and R/correlation: not persisted by the project. MAPE is mathematically problematic because zeros are present. A full reconstructed WAPE/MASE evaluation was not retained as a repository artifact.

## D. Inventory metrics

| Metric | Value | Evidence |
|---|---:|---|
| Pack sizes | 1–50 | Synthetic catalogue/batches |
| Lead-time values | 2, 3, 5, 7 days | Synthetic batches |
| Group forecast horizon | 7 days maximum | API validation |
| Reorder pack rounding | `ceil(raw/pack)×pack` | `src/inventory.py:395-396` |
| Stock-on-order field | Not present | No schema/input/function field |
| Actual stock-out labels | Unavailable | Dataset limitation |
| Actual lead-time history | Unavailable | Synthetic only |

## E. Expiry metrics

| Metric | Value |
|---|---:|
| Expired batches | 2 |
| Critical batches | 5 |
| Watch batches | 9 |
| FEFO rule | earliest non-expired, positive-stock batch |
| Units at risk | Per-batch heuristic; current total is dashboard/API-derived and not persisted as a project metric |

## F. Safety metrics

| Metric | Value | Status |
|---|---:|---|
| Prescription rule rows | 60 | Measured |
| Prescription-required rows | 44 | Measured |
| Source-backed rows | 1 | Measured |
| Unverified proposed rows | 59 | Measured |
| Imported mapped interaction pairs | 350 | Measured |
| Major/Moderate/Minor pairs | 28/272/50 | Measured |
| Safety tests passed | 5 test functions in `test_safety.py`; included in 12 safe tests | Measured execution |
| Clinical correctness | Unavailable | Requires pharmacist/clinical validation |
| Prescription authenticity checks | 0 | Presence-only reference check |

## G. RAG metrics

| Metric | Value | Evidence |
|---|---:|---|
| Golden questions | 20 | `golden_questions.csv` |
| Top-5 document hit rate | 100% | Executed `python -m src.rag.evaluate` |
| Top-5 exact-page hit rate | 90% (18/20) | Same run |
| Answer citation correctness | Not measured | No answer-level gold labels |
| Unsupported-answer rate | Not measured | Requires judged answer set |
| Out-of-scope test | Passing | Refuses diagnosis/self-medication test |
| Embedding/vector/LLM usage | 0 | No such dependency or code path |

## H. API/software metrics

| Metric | Value | Evidence/status |
|---|---:|---|
| Python source compilation | Pass | `compileall` executed |
| Safe pure tests | 12 passed, 0 failed | Executed; no API test |
| Full pytest suite | Not executed | API tests mutate repository DB |
| API tests in repository | 8 test functions | `tests/test_api.py` |
| UI tests | 0 found | No frontend/Streamlit test files |
| API endpoints | 22 route functions | `api/main.py` |
| Authentication | Optional API/admin static keys | `src/security.py` |
| Current SQLite DB | 80 drugs, 56,500 sales, 80 logs | Read-only inspection; ignored mutable state |
| Test coverage percentage | Unavailable | No coverage run/artifact |
