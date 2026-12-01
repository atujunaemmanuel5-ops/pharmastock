# PharmaStock AI Audit Pack

This folder contains the evidence-based repository audit requested for the technical defence. No application source files, dependencies, databases, or generated application outputs were intentionally modified.

Read in this order:

1. [Executive summary](00_EXECUTIVE_SUMMARY.md)
2. [Architecture](01_ARCHITECTURE_REPORT.md)
3. [Dataset and EDA](02_DATASET_EDA_REPORT.md)
4. [Forecasting evaluation](03_FORECASTING_EVALUATION.md)
5. [Inventory and safety](04_INVENTORY_SAFETY_REPORT.md)
6. [Software audit](05_SOFTWARE_AUDIT_REPORT.md)
7. [Limitations and readiness](06_LIMITATIONS_AND_READINESS.md)
8. [Technical defence guide](07_TECHNICAL_DEFENCE_GUIDE.md)
9. [Live demo guide](08_LIVE_DEMO_GUIDE.md)
10. [Metrics register](09_METRICS_REGISTER.md)
11. [Complete file inventory](10_FILE_INVENTORY.md)

## Verification performed

- `python -m pytest -q tests/test_data_prep.py tests/test_inventory.py tests/test_safety.py tests/test_rag.py` → 12 passed.
- `python -m src.rag.evaluate` → 20 questions, document hit rate 1.000, exact-page hit rate 0.900 at top-5.
- `python -m compileall -q api src dashboard tests` → passed.
- Read-only CSV, PDF, SQLite, Git, and source inspection completed.

The API test file was not run because its confirmation test decrements the repository SQLite database. The React build was not rerun because it rewrites `frontend/dist`. The current working-tree changes in `.env.example` and `src/rag/ingest.py` were preserved.
