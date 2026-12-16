# Week 3: Lambda, Kappa and the lakehouse (Praveen, cc-praveen)

Launch customer: SHP02 Nordic Home (ocean only, freshness 1 hour, reliability 75% per lane, budget $45/month).

## The two versions we built

| | Lambda (batch) | Kappa (replay) |
|---|---|---|
| Source | Raw event archive in GCS | Kafka topic `ocean-events` (Strimzi on GKE, 3 brokers, 30-day retention) |
| Engine | Spark on a single-node Dataproc cluster | Beam pipeline on Dataflow, replaying the Kafka log |
| Output | BigQuery batch reliability table | BigQuery stream reliability table |
| Time | ~7 min (4 min cluster start + 2m39s job) | ~11 min replay (42,933 events) + 7 s BigQuery |

## What yesterday's comparison showed
- Batch and stream agreed on 18 rows (carrier x arrival date).
- Batch had an extra NULL/NULL row with 22 shipments from partner-feed schema v2 (`occurred_at` instead of `event_time`, `carrier_code` instead of `carrier`).
- Stream dropped those 22 shipments because the parser rejected events without `event_time`/`carrier`.
- Neither version handled the schema change correctly.

## What the lakehouse (gold) adds
- Bronze: 43,483 raw messages kept as they came, including the v2 fields and `CUSTOMS_HOLD`.
- Silver: 43,466 rows, one per event_id. `COALESCE(event_time, occurred_at)` and `COALESCE(carrier, carrier_code)` read both schema versions.
- Gold matches batch and stream exactly on 12-11 and 12-15. On 12-16 it is higher by +1 ATL, +3 BLC, +9 HRZ, +2 KST, +5 NWL, +2 ORS = **22 recovered shipments**, with no NULL row.
- Time travel: a deliberate `INSERT OVERWRITE` left only 8,505 ATL rows; `DESCRIBE HISTORY` showed version 0 (43,466 rows), and `RESTORE` to version 0 brought all 43,466 back.

## Delay model (MLflow, 5,450 shipments, 45% delayed)

| Run | Test accuracy | Balanced accuracy |
|---|---|---|
| Always "on time" baseline | 0.552 | 0.500 |
| Lane only | 0.552 | 0.500 |
| With carrier | 0.731 | 0.735 |

Lane alone learns nothing beyond the baseline (it predicts "on time" for everything). The carrier carries the signal. That helps a shipper choosing a carrier before booking, not ops watching shipments already at sea.

## Would a lakehouse fit Nordic Home?
- **Keep BigQuery as the serving layer.** It already meets the 1-hour freshness and per-lane reliability needs, and pay-per-query fits a $45/month budget.
- **A lakehouse helps with:** partner schema changes (bronze keeps everything, silver fixes it later), reprocessing history, undoing mistakes with time travel, and tracked ML experiments.
- **It doesn't fit as an always-on extra:** a Databricks workspace plus compute would eat most of $45/month for one ocean-only customer with four lanes.
- **Verdict:** BigQuery only for Nordic Home today. Add a lakehouse when there are many customers, frequent partner schema changes, or real ML needs. Until then, a raw "bronze" table in BigQuery plus its own time travel gives most of the benefit cheaply.
