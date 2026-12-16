# ADR 004: BigQuery ML for predicted arrivals, frozen snapshots for the quarterly scorecard

## Status
Proposed

Date: 2026-12-16

## Context
Nordic Home plans store openings around container arrivals. Three of its four lanes miss the 75% on-time target (KRPUS → USLGB 45.7%, NLRTM → USHOU 63.2%, DEHAM → USNYC 63.3%; `docs/metrics.md`), with average delays of 42–56 hours. The brief asks for two things:
- **Every morning, a predicted arrival date for each open container, with how accurate last month's predictions were**, so planners know when to trust them.
- **A quarterly carrier scorecard** per carrier per lane that never changes after it is sent, even when late events arrive, and that can be produced again exactly.

In session 9 a logistic regression on Databricks showed the carrier matters: lane only scored 0.552 (no better than always saying "on time"), with carrier 0.731 accuracy and 0.735 balanced accuracy. But it said *whether* a shipment is late, not *when* it arrives.

## Options considered
1. **Keep the model in Databricks:** MLflow tracking is good, but it adds a second platform and a workspace bill for one model; week 3 concluded BigQuery fits Nordic Home better.
2. **BigQuery ML regression in the existing dataset:** `CREATE MODEL ... boosted_tree_regressor` predicting delay in hours from carrier, lane, origin, destination, month and delay reported so far; scheduled queries do training, prediction and the accuracy check. No new service.
3. **Vertex AI custom model:** most flexible, but needs training jobs, an endpoint and MLOps the team does not have yet.

For the scorecard: (a) recompute from live tables each time it is requested (simple, but late events change old results); (b) **freeze the inputs** at send time and store the output.

## Decision
We chose **option 2** for predictions and **(b)** for the scorecard.
- **Predictions:** weekly retraining; at **05:00** a scheduled query writes `predicted_arrival` for every open Nordic Home container. Each month, last month's predictions are joined to actual arrivals: mean error in days and **share within ±1 day, per lane**. Each prediction is shown with its lane's accuracy and a **trust flag** (trust when ≥ 70% of last month's predictions on that lane were within ±1 day). Until a month of history exists, everything is shown as "not yet measured".
- **Scorecard:** 5 days after each quarter ends, a job creates a **BigQuery snapshot table** of that quarter's events, runs the reliability query on it, and writes the CSV, the exact SQL and a SHA-256 checksum to a **versioned bucket**, then emails Nordic Home's buyers. Late events land in the live tables, never in the snapshot. To reproduce a past scorecard, re-run the stored SQL on the stored snapshot and compare the checksum.

## Consequences
- **Cost:** a few dollars a month: training scans a small table weekly, prediction and accuracy queries are tiny; snapshots only store changed blocks.
- **Freshness:** predictions are daily, as asked; the ops view stays within minutes.
- **Complexity:** three scheduled queries and one quarterly job to monitor; an alert if the 05:00 run fails, with a runbook entry.
- **What gets harder:** model quality is the real risk. If accuracy is low on a lane, planners see "don't trust" instead of a confident wrong date. Snapshots and scorecards are Nordic Home's data, so they are deleted with everything else if Nordic Home leaves (ADR 002); the bucket uses versioning, not a retention lock, so deletion stays possible.
