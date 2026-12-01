# PharmaStock AI — Dataset and EDA Report

## Source inventory

| Dataset | Evidence/status | Shape | Role |
|---|---|---:|---|
| `data/raw/salesdaily.csv` | Real historical Kaggle source, group-level sales volume | 2,106 × 13 | Main forecasting input |
| `data/raw/saleshourly.csv` | Real source companion | 50,532 × 13 | Used to identify partial boundary days |
| `data/raw/salesweekly.csv` | Source companion | 302 × 9 | Inspection/cross-file comparison only |
| `data/raw/salesmonthly.csv` | Source companion | 70 × 9 | Inspection/cross-file comparison only |
| `data/processed/daily_sales_clean.csv` | Generated/ignored processed artifact | 16,840 × 3 | Forecasting input |
| `data/raw/synthetic_data/drugs.csv` | Simulated, seed 2026 | 60 × 11 | Drug catalogue |
| `data/raw/synthetic_data/sales_daily_simulated.csv` | Simulated, seed 2026 | 39,660 × 4 | Drug-level velocity and demand |
| `data/raw/synthetic_data/inventory_batches.csv` | Simulated, seed 2026 | 113 × 10 | Batch stock/expiry |
| `data/raw/synthetic_data/rx_rules.csv` | Proposed rules; only one source-backed row | 60 × 8 | Prescription gate input |
| `data/raw/synthetic_data/interaction_demo_pairs.csv` | Demo candidates; all 12 severities blank | 12 × 6 | Fallback/demo documentation, not actual imported coverage |
| `data/rag/*.pdf` | Published reference PDFs stored locally | 4 PDFs, 1,658 pages total | Retrieval corpus |

`data/SOURCES.md` identifies the Kaggle source, DDInter 2.0 development downloads, Uganda/WHO documents, and the simulated pack. It does not record an exact Kaggle licence statement; this remains a submission task in `notes/scope.md`.

## Real sales data quality

- Date range: 2014-01-02 to 2019-10-08.
- Expected calendar days: 2,106; present: 2,106; missing: 0.
- Duplicate date rows: 0.
- Missing sales cells across eight groups: 0.
- Negative sales values: 0.
- All-group-zero days: 26/2,106 (1.23%). These are recorded zeros, not automatically missing days; the project has not established whether they represent closures.
- `Hour` is 276 on 2,104 rows, 248 on the first row, and 190 on the last row. The raw file appears to be daily aggregation of hourly data; the first and last days are partial in the hourly companion.
- The pipeline drops the last boundary day (`2019-10-08`) but retains the first (`DROP_FIRST_PARTIAL_DAY=False`) (`src/config.py:101-115`). This is an explicit assumption, not proven data completeness.
- Date format is explicitly `%m/%d/%Y` in `src/config.py:53-57`; this matches the raw data.

## Product-group distribution

| Group | Total volume | Mean/day | Median | Max | Zero days | Zero % |
|---|---:|---:|---:|---:|---:|---:|
| M01AB | 10,600.937 | 5.034 | 4.99 | 17.34 | 40 | 1.90% |
| M01AE | 8,204.619 | 3.896 | 3.67 | 14.463 | 36 | 1.71% |
| N02BA | 8,172.209 | 3.880 | 3.50 | 16.0 | 78 | 3.70% |
| N02BE | 63,005.403 | 29.917 | 26.9 | 161.0 | 26 | 1.23% |
| N05B | 18,645.737 | 8.854 | 8.0 | 54.833 | 43 | 2.04% |
| N05C | 1,249.958 | 0.594 | 0.0 | 9.0 | 1,430 | 67.90% |
| R03 | 11,608.823 | 5.512 | 4.0 | 45.0 | 484 | 22.98% |
| R06 | 6,107.818 | 2.900 | 2.0 | 15.0 | 256 | 12.16% |

The highest-volume group is `N02BE`; the lowest is `N05C`. `N05C`, `R03`, and `R06` are intermittent/zero-heavy. `N02BE` has the largest scale and maximum, so its absolute error will naturally be larger than small groups.

## Preprocessing execution path

`prepare_daily_sales()` (`src/data_prep.py:759`) performs:

1. `load_raw_data()` (`:93`) reads the raw CSV, with a deterministic fallback to `src.demo_data.processed_sales()` when the file is absent.
2. `validate_and_prepare_data()` (`:157`) checks required columns, exact date parsing, numeric/non-missing/non-negative values, and duplicate dates.
3. `standardise_columns()` (`:380`) keeps `datum` plus eight sales columns and discards source calendar columns.
4. `complete_calendar()` (`:405`) rejects missing dates rather than inventing zeros.
5. `drop_partial_days()` (`:468`) drops the configured last date.
6. `to_long()` (`:530`) creates `sale_date`, `product_group`, `quantity`.
7. `final_checks()` (`:575`) checks exact columns, all eight groups per date, duplicate date/group pairs, nulls, and non-negative quantities.
8. `save_processed()` and `verify_saved_file()` (`:674`, `:704`) write/reload the processed file.

This is a strong validation design for a small project. The main weakness is the unresolved first partial day and the absence of a formal source/data version manifest.

## Synthetic-data generation

`data/raw/synthetic_data/generate_synthetic.py` sets `SEED = 2026` (`:9`) and uses `np.random.default_rng(SEED)` (`:14`). It:

- defines 60 drugs, including 28 drugs assigned to the eight real product groups and 32 drugs outside those groups (`:18-81`);
- computes group allocation shares from `sim_base_daily_units`, rounded and corrected to sum to 1 (`:92-100`);
- generates 661 days of per-drug Poisson sales from 2025-01-01 through 2026-10-23, modified by weekday, seasonal functions, and a per-drug random drift (`:102-123`);
- generates one to three inventory batches per drug, with forced expiry cases for demonstration and pack-rounded quantities (`:125-154`);
- creates 60 prescription rows, setting only Misoprostol as source-backed (`:156-167`);
- creates 12 interaction candidate rows with blank expected severities (`:169-177`);
- creates 11 demo carts (`:179-194`).

The generated values are not observed pharmacy records. Allocation shares preserve group totals only in expectation/design; the simulated drug sales are independently Poisson-generated and are not actually obtained by allocating each daily real group observation. That distinction must be stated in the defence.

## Synthetic-data quality

- Simulated sales: 39,660 rows = 60 drugs × 661 days; no missing values, duplicates, or negative quantities; all `is_simulated=True`.
- Inventory: 113 batches, 60 drugs, one as-of date (2026-10-24), no missing values, no zero quantities, all simulation flags true.
- Expiry distribution: 2 expired batches/300 units; 5 critical batches/590 units; 9 watch batches/633 units; 97 over-90-day batches/12,247 units.
- Pack sizes range from 1 to 50; lead times are 2, 3, 5, or 7 days.
- The current workspace date is 2026-11-05, seven days after the synthetic as-of date. The rules use each row's stored `as_of_date`, so the demo is intentionally date-frozen rather than current.

## Important data limitations

1. The real data contains ATC group sales volume, not individual medicine unit sales.
2. There is no observed inventory balance, purchase order, supplier lead-time history, stock-out label, wastage, or expiry outcome in the real dataset.
3. The raw source is old relative to the current date; outputs dated 2019 are historical demonstrations, not live forecasts.
4. The source licence and “one pharmacy” provenance are not fully evidenced in the repository.
5. Zero-sales days may represent legitimate no-sales days or closures; the project does not model a closure calendar.
6. The real data’s fractional values show that “quantity” should be described as sales volume, not guaranteed pack/unit counts.

## Reproducibility observation

The repository tracks forecast CSVs and PDFs but ignores raw CSVs, processed CSVs, the SQLite DB, `practice/`, and environment/runtime folders. A clean clone therefore relies on the deterministic `src/demo_data.py` fallback for many runtime paths unless the excluded data pack is supplied separately. This is acceptable for a controlled demo only if the supplied data pack and exact commit are documented.
