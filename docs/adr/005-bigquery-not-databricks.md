# ADR 005: BigQuery as the serving layer, not a Databricks lakehouse

## Status
Accepted

Date: 2026-12-16

## Context
Nordic Home (SHP02): freshness 1 hour, 75% on time on every lane, budget $90 a month. In session 9 I loaded the same events into Databricks as bronze, silver and gold Delta tables and trained a delay model with MLflow. The lakehouse did two things my BigQuery platform didn't: silver read both schema versions with `COALESCE`, so gold recovered the **22 schema-v2 shipments** that the batch and replay paths lost, and time travel restored a bad overwrite (8,505 rows back to 43,466). The question is whether Nordic Home's platform should serve from Databricks, from BigQuery, or both.

## Options considered
1. **Databricks lakehouse as the serving layer:** Delta tables, time travel, MLflow in one place; but a workspace plus its compute bills while it runs, and it would be a second platform next to Google Cloud for one ocean-only customer with four lanes.
2. **BigQuery only:** already holds the live and curated tables, bills per query and per GB stored, has its own time travel (7 days) and BigQuery ML for models.
3. **Both:** BigQuery for the ops view, Databricks for history and ML; two copies of the data and two bills.

## Decision
We chose **BigQuery only**. The lakehouse's real lesson was not the engine but the pattern: keep raw data untouched (bronze), fix schema changes in one cleaning step (silver), and serve from there. I apply that inside BigQuery and the raw archive: schema-v2 fields are mapped in the pipeline, bad events go to a dead-letter topic instead of being dropped, and BigQuery time travel covers accidental overwrites.

## Consequences
- **Cost:** no extra platform; BigQuery storage and queries at Nordic Home's volume cost a few dollars a month, while a Databricks workspace with compute would take most of the $90.
- **Freshness:** unchanged: the ops view is seconds behind, against a 1-hour target.
- **Complexity:** one platform, one bill, one set of permissions.
- **What gets harder:** MLflow-style experiment tracking; BigQuery ML covers the delay model (ADR 004), and if Nordic Home needed heavier ML I would revisit option 3.
