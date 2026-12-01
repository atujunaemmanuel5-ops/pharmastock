# PharmaStock AI — Forecasting Evaluation Report

## What is implemented

The target is daily sales volume per ATC product group. The live API horizon is at most 7 days (`api/main.py:108-125`). The pipeline evaluates five methods (`src/forecasting.py:72-76`):

1. Naive: repeat the last observed value (`forecast_naive`, `:157`).
2. 7-day moving average: repeat the mean of the last seven observations (`forecast_moving_average`, `:162`).
3. Seasonal naive: use the same weekday one week earlier (`forecast_seasonal_naive`, `:180`).
4. Four-week weekday average: average the same weekday over four prior weeks (`forecast_weekday_average`, `:185`).
5. Random Forest with lags/calendar features (`train_random_forest`, `:217`; `forecast_random_forest`, `:233`).

The model features are lag 1, 2, 7, 14, and 28; trailing 7/28-day means; day-of-week; and month (`src/forecasting.py:191-214`). The Random Forest has 200 trees, leaf size 5, random seed 42, and parallel workers (`:87-92`).

## Evaluation design

`rolling_origin_evaluation()` (`src/forecasting.py:267`) uses:

- 2,105 observations per group;
- `TEST_DAYS=182`, `HORIZON=7`, so 26 non-overlapping 7-day origins;
- 1,923 observations before the first test origin;
- 182 scored observations per group, from 2019-04-09 through 2019-10-07;
- identical test windows and actuals for every method.

This is chronological and does not feed true future values into recursive Random Forest forecasts. The model features are constructed from history only (`make_feature_row`, `:197-214`).

### Evaluation weakness

The Random Forest is trained once on the 1,923 observations before the first origin (`:285-289`) and reused for all later origins. The baseline methods receive expanding history at every origin, but the Random Forest does not. This avoids leakage but is not a fully refitted rolling-origin comparison. A stronger evaluation would train the model independently at every origin or use a pre-declared expanding-window refit policy.

The persisted results are therefore valid for the code that ran, but the claim should be “frozen-model rolling-origin comparison,” not “each model retrained at each rolling origin.”

## Persisted results

All values below come from `data/forecasts/forecast_evaluation.csv`; lower is better.

| Group | Naive MAE/RMSE | 7-day MA MAE/RMSE | Seasonal MAE/RMSE | Weekday MAE/RMSE | RF MAE/RMSE | Selected |
|---|---:|---:|---:|---:|---:|---|
| M01AB | 3.070 / 3.927 | 2.424 / 3.079 | 3.266 / 4.120 | 2.462 / 3.193 | **2.323 / 2.976** | RF |
| M01AE | 2.049 / 2.590 | 1.543 / 1.949 | 2.011 / 2.625 | 1.652 / 2.101 | **1.498 / 1.906** | RF |
| N02BA | 1.811 / 2.267 | 1.520 / 1.880 | 1.971 / 2.497 | 1.480 / 1.896 | **1.429 / 1.838** | RF |
| N02BE | 9.399 / 12.893 | 7.214 / 9.571 | 9.341 / 12.488 | 8.248 / 11.134 | **7.209 / 9.651** | RF |
| N05B | 3.942 / 4.852 | 3.615 / 4.376 | 4.254 / 5.428 | 3.295 / 4.213 | **3.140 / 3.899** | RF |
| N05C | 1.220 / 1.751 | 0.980 / 1.302 | 1.154 / 1.710 | 1.037 / 1.356 | **0.885 / 1.209** | RF |
| R03 | 5.702 / 8.999 | **4.554 / 6.799** | 6.225 / 9.201 | 5.168 / 7.540 | 4.596 / **6.742** | Moving average by MAE |
| R06 | 2.827 / 3.639 | 2.031 / 2.562 | 2.736 / 3.508 | 2.138 / 2.729 | **1.913 / 2.503** | RF |

Selection is per group using the lowest MAE (`src/forecasting.py:412-417`), not one global winner. Random Forest wins 7/8 groups; moving average wins `R03`. The output `weekly_sales_forecast.csv` contains 56 rows = 8 groups × 7 days.

## Metric definitions and interpretation

- MAE = `(1/n) × Σ |y - ŷ|`; lower is better; same units as sales volume; robust to individual large errors relative to RMSE.
- MSE = `(1/n) × Σ(y - ŷ)^2`; lower is better; not persisted directly, but RMSE squared.
- RMSE = `sqrt(MSE)`; lower is better; emphasizes large errors. Implemented via `mean_squared_error(...) ** 0.5` (`src/forecasting.py:259-264`).
- WAPE = `Σ|y - ŷ| / Σ|y|`; lower is better; scale-aware but can be dominated by high-volume groups. Not stored by the pipeline; unavailable from the committed CSV without reconstructing predictions.
- MAPE = average `|y - ŷ|/|y|`; lower is better but undefined when actual `y=0` and unstable for small denominators. The project correctly omits it because zero-sales days exist (`notes/evaluation_plan.md:174`).
- MASE = MAE divided by the mean absolute one-step change in the training series; lower is better and scale-free. Not implemented or persisted.
- Correlation/R is not a suitable primary accuracy metric for inventory action: a forecast can correlate well yet have biased volume. It is not implemented.

## Claims supported and unsupported

Supported:

- All five methods exist in code and the committed evaluation artifact has 40 rows.
- The test is chronological and scores 182 days/group.
- The Random Forest candidate is selected per group by MAE in the current artifact.
- Recursive Random Forest forecasts append predictions to history (`:233-245`).
- Live forecasts fall back to the moving average if history is shorter than the selected method requirement (`:326-345`).

Unsupported or overstated:

- `notes/evaluation_plan.md` still says three methods, 180 test days, moving-average winners, and 24 comparisons. Those statements are stale relative to the current code/artifacts.
- The evaluation does not prove current 2026 demand accuracy.
- It does not prove medicine-level forecasting, stock-out prediction, or clinical safety.
- There is no model persistence; live Random Forest forecasts retrain from all available history (`:350-352`).
- The 7-day future artifact is historical: processed data ends 2019-10-07 and forecasts start 2019-10-08.

## Recommended stronger evaluation

For the defence, propose this as future work:

1. Define a current cutoff and evaluate multiple rolling origins across several seasons.
2. Refit every ML model at each origin, or explicitly freeze all models so comparison is symmetric.
3. Report MAE, RMSE, WAPE and MASE per group; report zero-safe MAPE only with a clearly stated nonzero denominator.
4. Compare against a seasonal-naive baseline and a demand-zero/intermittent baseline for `N05C`.
5. Add prediction intervals or quantile forecasts before using safety stock operationally.
6. Evaluate the full decision: stockout/overstock/expiry outcomes against real inventory and purchase data.
