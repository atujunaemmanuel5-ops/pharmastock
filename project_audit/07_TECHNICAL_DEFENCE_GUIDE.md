# PharmaStock AI — Technical Defence Guide

## Short explanations

### 30 seconds

“PharmaStock AI is a pharmacy decision-support prototype. It forecasts seven days of historical demand for eight ATC product groups, combines that signal with simulated batch stock and expiry data to produce reorder planning signals, and applies deterministic dispensing checks for prescription gates, expiry/FEFO, interactions, and therapeutic duplication. It has a FastAPI backend, React dashboard, SQLite persistence, and a cited offline reference assistant. The sales history is real but old and group-level; drug-level inventory and dispensing records are simulated, so a licensed dispenser remains the final decision-maker.”

### One minute

“The system separates data science from safety rules. `src.data_prep` validates the daily sales file and reshapes it to long format. `src.forecasting` compares naive, moving-average, seasonal-naive, weekday-average, and Random Forest methods using chronological seven-day rolling windows, selecting a method per group. The API applies the forecast to simulated unexpired stock, lead time, safety stock, and pack rounding. The safety engine is deterministic: unknown drugs and hard blocks outrank interactions and warnings, and expired stock is never eligible. The assistant is extractive lexical retrieval over local Uganda/WHO documents with page citations; it does not make or authorize a dispensing decision.”

### Three minutes

Explain the flow in this order: raw sales → validation/calendar/partial-day policy → long-format history → forecast evaluation and winner table → API reads history plus simulated batches → stock/expiry/velocity/reorder view → cart safety engine → transaction/audit log. Then state the evidence: 16,840 processed real group observations; five current forecast candidates; RF selected for seven groups and moving average for `R03`; 113 simulated batches; 350 imported interaction pairs; 20-question RAG smoke test at 100% document hit and 90% exact-page hit; 12 pure tests passed. Finish with the boundary: no current-data claim, no clinical accuracy claim, no prescription authenticity verification, and no production readiness claim.

## 50 likely examiner questions

Each answer is deliberately honest. The “support” line names the implementation evidence; the follow-up is what to prepare next.

### Problem, users and scope

1. **What problem does the system solve?** — It helps a small pharmacy notice demand pressure, expiry exposure, and dispensing-rule risks in one workflow. It does not prove stockouts or replace a dispenser. **Support:** `README.md:3-16`, `notes/scope.md`. **Follow-up:** What real stockout labels would you collect?
2. **Who are the users?** — Pharmacy owners, stock managers, and licensed dispensers are the intended users; a pharmacist/dispenser is the final authority. **Support:** `notes/scope.md:1-18`. **Follow-up:** What permissions should each role have?
3. **What makes it AI-assisted?** — The evidence-based AI component is time-series forecasting with a Random Forest candidate; the assistant is information retrieval, not a generative model. Inventory and safety are conventional algorithms/rules. **Support:** `src/forecasting.py:217-245`, `src/rag/retrieve.py:37-61`. **Follow-up:** Why is a baseline valuable?
4. **What is innovative?** — The useful contribution is integration: a forecast is attached to reorder planning while expiry/FEFO and deterministic safety checks remain separate and auditable. It is not a novel ML algorithm. **Support:** `api/main.py:134-150`, `src/safety/dispense_check.py`. **Follow-up:** What would make the contribution stronger?
5. **Why not call it an ERP/pharmacy system?** — It lacks purchasing, invoicing, patient records, verified prescriptions, and operational integrations. It is a decision-support demo. **Support:** `notes/scope.md:64-80`. **Follow-up:** What is outside scope by design?

### Dataset and preprocessing

6. **Why this dataset?** — It provides a multi-year daily series across eight ATC groups, enough for a chronological baseline comparison. It is historical, group-level, and fractional sales volume. **Support:** `data/SOURCES.md`, `data/raw/salesdaily.csv`, `src/config.py:52-74`. **Follow-up:** What is its licence?
7. **How large is it?** — 2,106 raw daily rows and 16,840 processed long rows after dropping one boundary date; eight groups. **Support:** `02_DATASET_EDA_REPORT.md`. **Follow-up:** Why is the processed count 16,840?
8. **How are missing values handled?** — Missing dates, missing numeric values, invalid numbers, and negatives raise validation errors; missing dates are not silently filled with zeros. **Support:** `src/data_prep.py:219-342`, `:405-461`. **Follow-up:** When would zero-filling be justified?
9. **Why drop the last day?** — The hourly companion ends at 19:00 on 2019-10-08, so the daily aggregate is treated as partial. The first partial day is retained by configuration and should be disclosed as an assumption. **Support:** `src/config.py:101-115`. **Follow-up:** How would you test the first-day decision?
10. **Are zero sales missing data?** — Not automatically. The file contains complete dates and recorded zero values; the system preserves them. There are 26 all-group-zero days, which need domain interpretation. **Support:** measured EDA and `src/data_prep.py:298-317`. **Follow-up:** Would closures need a calendar feature?
11. **Does the dataset contain medicines?** — No. It contains eight product groups. Individual drug catalogue, drug sales, stock, and expiry are simulated. **Support:** `README.md:10-16`, `src/config.py:59-74`. **Follow-up:** How would medicine-level data change the model?
12. **How is synthetic data generated?** — Seed 2026, Poisson quantities, weekday/seasonal factors, random drift, forced expiry demo cases, and pack-rounded batches. **Support:** `data/raw/synthetic_data/generate_synthetic.py:9-154`. **Follow-up:** What distortion can simulation introduce?
13. **Is it reproducible?** — The generator uses a fixed seed, but `src/demo_data.py` fallback uses `date.today()`, and the ignored DB may be stale. Reproducibility requires a clean DB, exact input pack, and commit. **Support:** `src/demo_data.py:20-30`, `src/db.py:145-153`. **Follow-up:** How would you make fallback data fully deterministic?
14. **What is the biggest data limitation?** — There are no observed stock balances, purchase orders, stockout outcomes, or real lead-time histories. Therefore inventory results are planning scenarios. **Support:** `02_DATASET_EDA_REPORT.md`, `notes/evaluation_plan.md:318-340`. **Follow-up:** What minimum fields would a pilot need?
15. **Why retain decimal quantities?** — The source values are sales volume rather than guaranteed whole-unit counts, so preprocessing preserves numeric decimals. **Support:** `src/data_prep.py:251-320`. **Follow-up:** Would the stock ledger use decimals?

### Forecasting and evaluation

16. **What is the prediction target and horizon?** — Daily sales volume per ATC product group, with a live API horizon of 1–7 days. **Support:** `api/main.py:108-125`, `src/forecasting.py:64`. **Follow-up:** Why not forecast individual drugs?
17. **Why use baselines?** — Baselines provide transparent benchmarks; a complex model should earn its place by improving on them. **Support:** `src/forecasting.py:157-187`, `BASELINES` at `:248-253`. **Follow-up:** Which baseline is strongest for `R03`?
18. **How does the Random Forest work here?** — It learns a mapping from lagged sales, rolling means, day-of-week, and month to the next value, then forecasts recursively so each prediction becomes future history. **Support:** `src/forecasting.py:191-245`. **Follow-up:** What is recursive error accumulation?
19. **What split is used?** — Chronological rolling seven-day windows: 26 origins and 182 scored days per group, beginning 2019-04-09. **Support:** `src/forecasting.py:267-309`. **Follow-up:** Why is random splitting inappropriate?
20. **What model won?** — Selection is per group: Random Forest wins seven groups; seven-day moving average wins `R03`. **Support:** `data/forecasts/best_methods.csv`. **Follow-up:** Why not select one global method?
21. **What are MAE and RMSE?** — MAE averages absolute error; RMSE squares errors before averaging and square-rooting, so it penalizes large misses more. Lower is better. **Support:** `src/forecasting.py:259-264`. **Follow-up:** Which metric would purchasing prefer?
22. **Why not MAPE?** — Zero actual sales make MAPE undefined and small actuals make it unstable. WAPE or MASE would be better additions. **Support:** `notes/evaluation_plan.md:172-175`. **Follow-up:** Define WAPE.
23. **Is there leakage?** — Feature construction uses history only and recursive RF never reads true future values. However, the RF is trained once before the first origin while baselines expand their history, so the comparison is not a fully refitted rolling evaluation. **Support:** `src/forecasting.py:197-214`, `:285-302`. **Follow-up:** How would you fix it?
24. **Why not LSTM/XGBoost?** — The project scope prioritizes transparent baselines and a small tabular model; advanced models would add tuning and validation burden without better evidence. **Support:** `notes/scope.md:64-80`. **Follow-up:** What evidence would justify XGBoost?
25. **Are forecasts current?** — No. The real history ends in 2019 and the committed future file starts 2019-10-08. They are historical demonstration outputs. **Support:** `data/forecasts/weekly_sales_forecast.csv`, `README.md:129-135`. **Follow-up:** What would make a forecast operationally current?

### Inventory and expiry

26. **How is usable stock calculated?** — Sum stock in batches whose expiry date is on or after the batch’s as-of date. Expiry today is still usable. **Support:** `src/inventory.py:309-338`. **Follow-up:** Should a batch expiring today be dispensed?
27. **What is days of cover?** — Usable stock divided by average daily demand; zero demand produces infinity when stock exists. **Support:** `src/inventory.py:360-364`. **Follow-up:** What does infinity mean for reorder policy?
28. **How is safety stock calculated?** — `1.65 × forecast_error × sqrt(lead_time_days)`, floored at zero. It is a heuristic; API error is recent 28-day sample standard deviation, not validated residual error. **Support:** `src/inventory.py:380-385`, `api/main.py:144-150`. **Follow-up:** How would you calibrate it?
29. **How is reorder quantity rounded?** — Calculate reorder-point deficit, clamp at zero, then round upward to the pack size. **Support:** `src/inventory.py:395-407`. **Follow-up:** What if there is stock on order?
30. **Does reorder use real pack sizes?** — The underlying helper does, but the product-group API passes `pack_size=1`, explicitly normalizing sales-volume units. It is not a physical procurement quantity. **Support:** `api/main.py:149-150`. **Follow-up:** How would you make it medicine-specific?
31. **What is FEFO?** — First Expiry, First Out: choose the earliest unexpired batch with positive stock; batch ID breaks ties. **Support:** `src/expiry.py:37-41`. **Follow-up:** How is expired stock blocked?
32. **How are units at risk calculated?** — `ceil(stock − daily_demand × days_to_expiry)`, never below zero; expired stock is fully at risk. **Support:** `src/expiry.py:51-55`. **Follow-up:** What does the formula omit?
33. **What is fast/medium/slow?** — 28-day units/day ≥10 is Fast, ≥3 is Medium, otherwise Slow. Trend compares 28-day and 90-day velocities using ±5%. **Support:** `src/inventory.py:411-437`. **Follow-up:** Are these thresholds learned?
34. **Does it model stock on order?** — No field, table, or formula represents purchase orders or stock in transit. **Support:** `sql/schema.sql`, `src/inventory.py:367-408`. **Follow-up:** How does that affect over-ordering?
35. **Can it predict stockouts?** — No. It produces a risk level under simulated stock and assumptions, not a validated stockout prediction. **Support:** `api/main.py:150`, `notes/evaluation_plan.md:318-322`. **Follow-up:** What labels are required for stockout evaluation?

### Safety and clinical boundary

36. **What is the safety precedence?** — UNKNOWN, then BLOCK, then STOP, WARN, INFO, and OK. A major interaction can be STOP_OVERRIDDEN only with a reason. **Support:** `src/safety/dispense_check.py:48-59`. **Follow-up:** Why should unknown outrank warning?
37. **Does a prescription reference prove authenticity?** — No. The code checks only that a nonblank string is present. **Support:** `src/safety/rx_gate.py:47-66`, `notes/safety_rules.md`. **Follow-up:** What service would verify it?
38. **How many prescription rules are clinically verified?** — The input has 60 rows, 44 proposed prescription-required rules, but only one source-backed row and no pharmacist verification record. **Support:** `rx_rules.csv`, `data/SOURCES.md`. **Follow-up:** Why enforce only source-backed rows?
39. **How are interactions matched?** — Catalogue generic names are exact-normalized to IDs; cart combinations are generated unordered, and matching checks both orientations. **Support:** `src/safety/interactions.py:49-69,86-102`. **Follow-up:** What about an unmapped synonym?
40. **Does no interaction mean safe?** — No. It means no matching pair was found in the imported development data. **Support:** `notes/safety_rules.md`, `src/safety/interactions.py:94-102`. **Follow-up:** How would you communicate coverage?
41. **What is therapeutic duplication?** — A warning when selected drugs share an ATC level-4 class. It is a broad alert, not a clinical contraindication. **Support:** `src/safety/interactions.py:105-113`. **Follow-up:** Why can class-level duplication be over-broad?
42. **Does confirmation revalidate stock?** — Yes, it rechecks the selected batch’s existence, quantity, and expiry in a transaction. It decrements one unit per unique drug. **Support:** `src/db.py:244-270`. **Follow-up:** What is still missing for real quantities?
43. **Can two users oversell?** — The update is transactional and guarded by positive quantity, which helps concurrency, but there is no requested quantity and the full multi-item semantics need integration testing. **Support:** `src/db.py:248-263`, `tests/test_api.py:62-67`. **Follow-up:** Why was the API suite not run in this audit?
44. **Is the safety system clinically validated?** — No. It is technically rule-tested with development/reference data and needs pharmacist review. **Support:** `notes/verification_queue.md`, `notes/safety_rules.md`. **Follow-up:** What validation protocol would you propose?

### RAG, API, security and deployment

45. **Is this generative AI?** — No. It is local PDF extraction, word chunking, lexical scoring, and extractive passage concatenation; no LLM or embedding dependency exists. **Support:** `src/rag/chunk.py`, `src/rag/retrieve.py`, `requirements.txt`. **Follow-up:** Explain RAG versus training.
46. **What does the RAG evaluation prove?** — On 20 committed questions, top-5 document hit was 100% and exact-page hit 90%. It does not prove answer correctness or clinical safety. **Support:** `src/rag/evaluate.py`, `notes/rag_eval.md`. **Follow-up:** What is Hit@3?
47. **Why use FastAPI?** — It gives a typed HTTP boundary, Pydantic validation, OpenAPI docs, and lets multiple UIs consume one decision engine. **Support:** `api/main.py:31-33`, `api/schemas.py`. **Follow-up:** Why not put logic in Streamlit?
48. **How is authentication implemented?** — Optional API/admin static keys read from environment variables and compared with `hmac.compare_digest`; local development can be unauthenticated. **Support:** `src/security.py:17-57`. **Follow-up:** Why are browser admin keys unsafe?
49. **What is the main production security issue?** — Static keys, no identity/role provider, optional local auth, and a working-tree `.env.example` containing hard-coded-looking values. The values must not be exposed and should be rotated if real. **Support:** `.env.example`, `frontend/src/App.jsx:34-40`, `src/security.py`. **Follow-up:** What would production auth use?
50. **Is the project production-ready?** — No. It is classroom-demo ready with controls, conditional as a controlled prototype, and not ready for a pharmacy pilot or production because of data, clinical, quantity, state, security, and evaluation gaps. **Support:** `06_LIMITATIONS_AND_READINESS.md`. **Follow-up:** What would you fix in one month?

## Twenty important functions to understand

1. `src.data_prep.validate_and_prepare_data`: parses and validates required columns, dates, numbers, missing values, negatives, and duplicate dates.
2. `src.data_prep.complete_calendar`: rejects absent dates rather than inventing zeros.
3. `src.data_prep.to_long`: converts eight wide sales columns into date/group/quantity rows.
4. `src.data_prep.prepare_daily_sales`: orchestrates the full preparation pipeline.
5. `src.forecasting.load_daily_series`: loads and validates one observation per calendar day per series.
6. `src.forecasting.forecast_moving_average`: repeats the last-seven-day mean.
7. `src.forecasting.forecast_weekday_average`: averages four prior same-weekday values.
8. `src.forecasting.make_feature_row`: builds leakage-aware lag and calendar features.
9. `src.forecasting.train_random_forest`: fits the seeded 200-tree model on one series.
10. `src.forecasting.forecast_random_forest`: performs recursive multi-step prediction.
11. `src.forecasting.rolling_origin_evaluation`: scores all methods on equal chronological windows.
12. `src.forecasting.run_pipeline`: writes evaluation, winner, and seven-day forecast artifacts.
13. `src.expiry.add_expiry_fields`: adds days/status/FEFO flags.
14. `src.expiry.fefo_pick`: returns the earliest eligible batch.
15. `src.expiry.units_at_risk`: estimates stock unlikely to sell before expiry.
16. `src.inventory.reorder_recommendation`: computes demand, safety stock, reorder point, risk, and pack rounding.
17. `src.inventory.velocity_report`: computes simulated 28/90-day velocity and trend.
18. `src.safety.dispense_check.check_cart`: composes all safety reasons and applies precedence.
19. `src.rag.retrieve.retrieve`: scores lexical term overlap with document preference and returns ranked chunks.
20. `src.db.confirm_dispense`: transactionally rechecks and decrements one unit per selected drug, then logs confirmation.

## RAG versus training

Training changes model parameters from examples. RAG leaves the model/algorithm unchanged and retrieves external reference passages at query time. This project’s assistant is even narrower: it has no language model; it retrieves and concatenates local text with page metadata.
