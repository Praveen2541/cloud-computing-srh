# Lambda vs Kappa: one table, two ways

Session 8. Table: **carrier reliability per day** (ocean shipments that arrived, how many
reported a delay, on-time share). Both paths run the same SQL, `docs/reliability.sql`.

- **Lambda:** Spark on a single-node Dataproc cluster reads the raw archive
  (`gs://cc-praveen-raw/events/`) and writes `freight.carrier_reliability_batch`.
- **Kappa:** session 7's Dataflow pipeline replays the whole Kafka log with `--replay`
  into `freight.replay_events`; BigQuery runs the same SQL into `freight.carrier_reliability_stream`.

## The comparison

| | Lambda: batch job | Kappa: replay |
| --- | --- | --- |
| **How long to rebuild?** | About 7 min: ~4 min to create the cluster, then the Spark job in 2 min 39 s. | About 11 min to replay 42,933 events (~4 min starting the worker), then 7 s in BigQuery. |
| **Cost to run?** | One e2-standard-4 for ~10 min plus the Dataproc fee: a few cents. The cluster deletes itself when idle; the archive is cheap to store. | One e2-standard-2 worker for ~15 min: a few cents. **But** it needs Kafka running all the time (the GKE node) and a long log. That is the real cost. |
| **Code to maintain?** | A second code path: the Spark job (58 lines) plus its launch script (16), alongside the streaming pipeline. Two places where logic can drift apart. | Nothing new: the same streaming pipeline (about 280 lines) plus a 17-line script. One code path. |
| **Do the tables match?** | 19 rows: 18 carrier/day rows plus one `NULL / NULL` row with 22 shipments. | 18 rows, identical to the batch table's 18, but no `NULL` row: those 22 shipments are missing. |

## Do the two tables match?

```
+---------+--------------+---------------+----------------+---------------+----------------+
| carrier | arrival_date | batch_arrived | stream_arrived | batch_on_time | stream_on_time |
+---------+--------------+---------------+----------------+---------------+----------------+
| NULL    |         NULL |            22 |           NULL |         0.864 |           NULL |
| ATL     |   2026-12-11 |            20 |             20 |           0.2 |            0.2 |
| BLC     |   2026-12-11 |            19 |             19 |         0.421 |          0.421 |
| HRZ     |   2026-12-11 |            15 |             15 |             1 |            1.0 |
| KST     |   2026-12-11 |            15 |             15 |           0.8 |            0.8 |
| NWL     |   2026-12-11 |            16 |             16 |         0.938 |          0.938 |
| ORS     |   2026-12-11 |            23 |             23 |         0.696 |          0.696 |
| ATL     |   2026-12-15 |           574 |            574 |         0.176 |          0.176 |
| BLC     |   2026-12-15 |           546 |            546 |         0.337 |          0.337 |
| HRZ     |   2026-12-15 |           524 |            524 |             1 |            1.0 |
| KST     |   2026-12-15 |           561 |            561 |         0.643 |          0.643 |
| NWL     |   2026-12-15 |           537 |            537 |         0.747 |          0.747 |
| ORS     |   2026-12-15 |           572 |            572 |         0.427 |          0.427 |
| ATL     |   2026-12-16 |           325 |            325 |         0.148 |          0.148 |
| BLC     |   2026-12-16 |           333 |            333 |         0.315 |          0.315 |
| HRZ     |   2026-12-16 |           342 |            342 |             1 |            1.0 |
| KST     |   2026-12-16 |           352 |            352 |         0.574 |          0.574 |
| NWL     |   2026-12-16 |           321 |            321 |         0.785 |          0.785 |
| ORS     |   2026-12-16 |           333 |            333 |         0.474 |          0.474 |
+---------+--------------+---------------+----------------+---------------+----------------+
```

18 of 19 rows match exactly (`1` and `1.0` are the same value). The one difference is a row
with no carrier and no date: 22 shipments in the batch table that the stream table lacks.

**Why:** a second carrier feed (`partner-feed`) arrived this week with **schema v2**: it renamed
`carrier` to `carrier_code` and `event_time` to `occurred_at`. The SQL is the same on both paths,
so the difference comes from the path the data took:

- **Lambda** reads the raw archive, which keeps every message. Spark finds no `carrier` and no
  `event_time` in v2 events, so their 22 shipments land in a `NULL` row: kept, but unlabelled.
- **Kappa** replays through the streaming pipeline, whose `parse_event` requires `event_time`
  and drops anything without it, so the v2 events vanish silently.

The fix belongs in the parsing step: map `occurred_at` to `event_time` and `carrier_code` to
`carrier` for schema version 2, then rebuild. Both the archive and the Kafka log still hold the
original messages, so either path can be rebuilt after the fix.

## Which one I'd keep for Nordic Home

**Lambda**, as in ADR 001. Nordic Home's freshness target is 1 hour and its budget is $90 per
month. Kappa only works while Kafka runs all the time and keeps a long log; that GKE node alone
costs more per month than the whole budget. Lambda's batch side needs only the archive in Cloud
Storage, which is cheap, and a short-lived Spark cluster that deletes itself, and a daily rebuild
easily meets a reliability report read once a day. The price is a second code path, so the parsing
rules must stay identical in both: this week a schema change hit the two paths differently. The raw
archive at least kept the renamed events visible, as a `NULL` row, instead of dropping them.

*Note: Docker Hub was too slow from Cloud Shell, so I built `generator:v3` with Cloud Build from the
same Dockerfile (`gcloud builds submit`), which pushed it straight to Artifact Registry.*
