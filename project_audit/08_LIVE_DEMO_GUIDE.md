# PharmaStock AI — Verified Live Demo Guide

Use a disposable copy of the SQLite database for POST confirmation tests. The audit did not execute mutating API tests.

## 1. Start the services

From the repository root:

```powershell
\.venv\Scripts\Activate.ps1
uvicorn api.main:app --reload
```

In a second terminal:

```powershell
cd frontend
npm.cmd run dev
```

Open `http://127.0.0.1:5173`; API documentation is `http://127.0.0.1:8000/docs`. These commands are documented in `README.md:18-42`. The existing `frontend/dist` was not rebuilt during the audit.

## 2. Read-only smoke checks

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
Invoke-RestMethod http://127.0.0.1:8000/products
Invoke-RestMethod http://127.0.0.1:8000/recommendations
Invoke-RestMethod http://127.0.0.1:8000/inventory/expiry
Invoke-RestMethod http://127.0.0.1:8000/inventory/velocity
```

Explain: health reports the database mode; products are the eight real historical groups; stock/expiry/velocity are simulated drug-level views; recommendations are planning heuristics, not live stockout predictions.

## 3. Forecasting demonstration

Open the Forecasting/Demand Planning page. Select `N02BE`, the highest-volume group, then `N05C`, the intermittent group, and `R03`, the group whose current winner is the moving average.

Optional API calls:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/forecast/N02BE
Invoke-RestMethod http://127.0.0.1:8000/products/N02BE/history?days=90
Invoke-RestMethod http://127.0.0.1:8000/reorder/N02BE
Invoke-RestMethod 'http://127.0.0.1:8000/reorder/N02BE/what-if?usable_stock=10&demand_multiplier=1.5&lead_time_days=14'
```

Explain the historical date range, the selected method, MAE/RMSE evidence, and why the reorder result is simulated. Demonstrate the what-if controls without claiming the changed scenario is an observed pharmacy state.

## 4. Expiry and FEFO demonstration

Open Inventory → Expiry & FEFO. Show expired, critical, watch, and FEFO flags. The generator intentionally includes examples such as D005 (Ibuprofen), D001 (Diclofenac), and D030 (Amoxicillin) with expiry cases.

```powershell
Invoke-RestMethod http://127.0.0.1:8000/inventory/expiry | ConvertTo-Json -Depth 6
```

Explain that expired batches are excluded and the earliest unexpired positive-stock batch is selected. Explain that units-at-risk is a heuristic and does not simulate future purchases.

## 5. Safety demonstrations

### Prescription block

```powershell
$body = @{drug_ids=@('D029')} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/dispense/check -ContentType 'application/json' -Body $body
```

Expected: `BLOCK`, with `prescription_required` if the source-backed rule is present and the batch is unexpired.

Then:

```powershell
$body = @{drug_ids=@('D029'); prescription_reference='RX-DEMO-001'} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/dispense/check -ContentType 'application/json' -Body $body
```

Expected: no prescription block; the result may include INFO for near expiry depending on data state. Explain that the reference is only presence-checked.

### Interaction stop

```powershell
$body = @{drug_ids=@('D047','D005')} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/dispense/check -ContentType 'application/json' -Body $body
```

Expected: `STOP` for the hardcoded demo major interaction if both drugs have usable stock. Explain that a nonblank override reason changes the technical decision to `STOP_OVERRIDDEN`, but this is not clinical authorization.

### Expired-only stock

```powershell
$body = @{drug_ids=@('D030'); prescription_reference='RX-DEMO-002'} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/dispense/check -ContentType 'application/json' -Body $body
```

Expected: `BLOCK` because the generated Amoxicillin scenario has no unexpired batch. If the local DB has changed, show the expiry endpoint first and choose a drug whose current rows are expired-only.

## 6. RAG demonstration

Open Reference Assistant and ask:

- “What is the purpose of the Uganda Clinical Guidelines?”
- “What does EMHSLU say about amoxicillin?”
- “What is the weather tomorrow?”
- “How do I diagnose and self-medicate?”

Expected: cited extractive passage for in-scope questions; explicit “Not found” for weather; refusal for personal diagnosis/self-medication. Explain the 20-question retrieval smoke result, not clinical answer accuracy.

## 7. Catalogue/import demonstration

The Catalogue page calls `POST /inventory/medications`; the Data Import page calls `POST /upload`. Do not mutate the shared demo DB during the audit. If demonstrated, use a disposable DB copy and explain:

- Pydantic validates names, pack size, lead time, and initial stock.
- CSV upload validates required group columns, dates, numeric values, duplicates, negatives, and calendar completeness.
- A successful upload replaces active real group history but does not replace simulated drug-level sales or batches.

## 8. Recovery plan if the demo fails

1. Show the API `/docs` and run the read-only health/products calls.
2. If React fails, use `streamlit run dashboard/app.py` as the documented legacy fallback.
3. If the PDF corpus is slow, explain that local corpus loading is page-level and offline, then show the committed `notes/rag_eval.md` result without inventing a live result.
4. If the database is stale, do not hide it; state that the SQLite file is mutable demo state and reset it before the next run.
5. Never substitute simulated values for real evidence without labelling them.
