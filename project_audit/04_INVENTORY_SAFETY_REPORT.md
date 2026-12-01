# PharmaStock AI — Inventory, Expiry, FEFO and Safety Report

## Inventory formulas actually used

### Stock and coverage

- Physical stock: `Σ qty_on_hand` across all batches (`src/inventory.py:309-338`).
- Usable stock: `Σ qty_on_hand` where `expiry_date >= as_of_date` (`src/inventory.py:320-327`). The boundary date is treated as usable.
- Days cover: `usable_units / average_daily_demand`; if demand ≤ 0, infinity when stock exists, otherwise 0 (`src/inventory.py:360-364`).

### Reorder recommendation

`reorder_recommendation()` (`src/inventory.py:367-408`) computes:

```text
demand = max(0, average_daily_demand)
lead_time_demand = demand × lead_time_days
safety_stock = max(0, service_z × forecast_error × sqrt(lead_time_days))
reorder_point = lead_time_demand + safety_stock
raw_reorder = max(0, reorder_point - usable_units)
reorder_quantity = ceil(raw_reorder / pack_size) × pack_size
```

Default `service_z=1.65` is a planning constant. `forecast_error` is documented as an absolute daily error estimate, but the API passes the sample standard deviation of the last 28 group observations (`api/main.py:144-150`), not a validated forecast-residual standard deviation. Risk is High when stock is zero or coverage is below lead time, Medium when coverage is below lead time + 7, otherwise Low (`src/inventory.py:387-394`).

### API group-level assumption

`recommendation_for_group()` applies group forecast demand to the sum of simulated unexpired stock for drugs whose `atc_level4` equals the group and calls the reorder helper with `pack_size=1` (`api/main.py:139-150`). Therefore:

- existing usable stock is included;
- supplier lead time is included as the mean catalogue lead time;
- safety stock is included heuristically;
- actual medicine pack sizes are not used in this group recommendation;
- stock already on order is not represented anywhere in the data model or formula;
- expiring stock is excluded from usable stock, but demand is not allocated batch-by-batch;
- the result is simulated and should be described as a planning signal, not a stockout prediction.

### Velocity and trend

`velocity_report()` (`src/inventory.py:419-437`) computes each simulated drug’s units/day as the sum of quantities in a strict recent window divided by 28 or 90, labels it Fast if the 28-day value ≥10, Medium if ≥3, otherwise Slow (`:411-416`), and marks trend Rising/Falling/Stable using ±5% comparison of 28-day to 90-day velocity. This supports the dashboard but uses simulated drug sales, not real medicine sales.

`src/velocity.py:22-48` separately supports wide group data and generic recent velocity. `load_product_group_catalogue()` in `src/inventory.py:182-186` is an empty stub and returns `None`; it is not connected to the API.

## Expiry and FEFO

`src/expiry.py` implements:

- status: Expired `<0`, Critical `0–30`, Watch `31–90`, OK `>90` days (`expiry_status`, `:11-18`);
- FEFO candidate: `days_to_expiry >= 0` and positive stock, sorted by `expiry_date`, then `batch_id` (`fefo_pick`, `:37-41`);
- usable stock: all non-expired batches, including a batch expiring today (`usable_stock`, `:44-49`);
- units at risk: `ceil(qty_on_hand - max(0,daily_demand) × days_to_expiry)`, floored at zero; expired stock is all at risk (`:51-55`).

`src/inventory.py:244-306` creates a report, marks one earliest eligible batch per drug as `is_fefo_pick`, and returns all statuses. `check_cart()` refuses a drug when no eligible batch exists (`src/safety/dispense_check.py:28-38`). `confirm_dispense()` rechecks the selected batch’s quantity and expiry in a transaction (`src/db.py:244-270`).

### FEFO strengths

- Expired batches are excluded from picking.
- Earliest valid expiry is selected.
- Zero-stock batches are excluded.
- Tie-breaking is stable by batch ID.
- Core behavior is covered by `tests/test_inventory.py:8-14` and `tests/test_safety.py:47-53`.

### FEFO limitations

- Units-at-risk uses each batch’s own demand estimate and does not simulate consumption across batches in FEFO order.
- It does not consider future replenishment or stock already on order.
- It does not model dispensing quantities: confirmation decrements one unit per unique drug ID, regardless of requested quantity.
- `DispenseRequest` has no quantity field (`api/schemas.py:48-51`), and `check_cart()` de-duplicates the cart (`src/safety/dispense_check.py:15-18`).

## Safety decision engine

The actual precedence in `check_cart()` (`src/safety/dispense_check.py:48-59`) is:

```text
UNKNOWN > BLOCK (prescription/no unexpired stock) > STOP (major interaction)
       > WARN (moderate interaction/ATC-level-4 duplication)
       > INFO (near expiry) > OK
```

`can_confirm` is true for OK, INFO, WARN, and STOP_OVERRIDDEN; false for UNKNOWN, BLOCK, and STOP. A major interaction becomes `STOP_OVERRIDDEN` only when a nonblank override reason is supplied. This is a clear deterministic safety boundary, but it is not a clinical decision system.

### Prescription gate

`load_rx_rules()` (`src/safety/rx_gate.py:15-44`) marks a prescription rule enforceable when `rule == prescription_required` and `source_ref` is nonblank. `prescription_check()` (`:47-66`) checks only presence of a reference string. It does not verify authenticity, prescriber, patient, date, or e-prescription status.

Current file evidence: 44 rows are `prescription_required`, 16 are `none`; 59 are `UNVERIFIED_PROPOSED`, and only 1 row has a source reference. This is why the system intentionally enforces only source-backed rows. A user-added catalogue row can become enforceable merely by supplying a source reference (`src/db.py:294-303`); that reference is not independently reviewed.

### Interactions and duplication

`load_ddinter_pairs()` (`src/safety/interactions.py:36-69`) reads the downloaded `ddinter_downloads_code_*.csv` files, exact-normalizes generic names to catalogue IDs, retains only mapped pairs and Minor/Moderate/Major severity, and deduplicates using a sorted pair key. `check_interactions()` checks every unordered cart pair (`:86-102`), so order is symmetric.

Measured current mapping: 350 pairs, comprising 272 Moderate, 50 Minor, and 28 Major rows; 55 distinct IDs appear as drug A and 51 as drug B. This is development data, not validated local clinical coverage.

The five hand-reviewed `DEMO_SEVERITIES` pairs (`:21-29`) override imported values for deterministic demos. “No returned pair” is treated as no known pair in the imported development data, not proof of safety; this is correctly disclosed in `notes/safety_rules.md`.

`duplication_alerts()` (`:105-113`) warns when more than one selected drug shares the same ATC level-4 value. That is a broad class-level alert and not proof of therapeutic equivalence or contraindication.

## Safety tests

Implemented and passing in the safe test subset:

- source-backed prescription blocks without a reference and allows with one;
- reversed major interaction matches symmetrically;
- major interaction stops, nonblank override produces STOP_OVERRIDDEN;
- unknown drug takes precedence;
- expired-only stock blocks;
- FEFO skips expired stock.

Not covered by the existing tests:

- duplicate cart IDs and quantity semantics;
- empty or malformed batch data at the API boundary;
- missing `source_ref` versus unverified status combinations;
- interaction severity conflicts across duplicated DDInter files;
- multiple simultaneous major/moderate/expiry/unknown conditions beyond one precedence example;
- concurrent confirmations and multi-unit dispensing;
- audit failure/database rollback behavior;
- forged or arbitrary prescription references;
- source freshness and pharmacist sign-off.

## Clinical boundary

The code validates technical rules: string presence, lookup matches, batch dates, and severity labels. It does not validate diagnoses, dosage, patient-specific contraindications, allergies, pregnancy status, or the clinical appropriateness of dispensing. The correct defence answer is “decision-support prototype with pharmacist-in-the-loop,” not “safe dispensing automation.”
