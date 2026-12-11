# Architecture: Nordic Home platform (v1)

Launch customer: **SHP02 · Nordic Home**. Freshness 1 hour · reliability 75% on every lane · budget $45 per month.

- **Red = live:** must stay within the 1-hour freshness target.
- **Blue = batch:** runs on a daily schedule.
- **Grey dashed = removed** from the reference platform.

```mermaid
flowchart LR
  subgraph live["LIVE: at most 1 hour behind reality"]
    events["Shipment events<br/>carrier tracking feed"] --> pubsub["Pub/Sub"]
    pubsub --> dataflow["Dataflow streaming<br/>delay vs planned arrival"]
    dataflow --> bqlive["BigQuery live tables<br/>shipment status, ETA slip"]
    bqlive --> ops["Ops view<br/>containers at risk per store opening"]
    bqlive --> alert["NEW: Delay alert<br/>ETA slips over 24 h, notify store planners"]
  end
  subgraph batch["BATCH: daily schedule"]
    files["Rate and schedule files<br/>daily from carriers"] --> gcs["Cloud Storage<br/>raw bucket"]
    gcs --> load["BigQuery load jobs<br/>load.sh, daily"]
    load --> bqcur["BigQuery curated<br/>rates, schedules, bookings"]
    bqcur --> exec["Exec view"]
    bqcur --> rel["NEW: Carrier reliability per lane<br/>vs 75% target"]
  end
  kafka["Kafka on GKE<br/>removed: Pub/Sub is enough, saves budget"]
  dataproc["Dataproc<br/>removed: data too small for Spark"]

  classDef liveBox fill:#fde2e2,stroke:#c0392b,color:#000
  classDef batchBox fill:#dbeafe,stroke:#1d4ed8,color:#000
  classDef removed fill:#f3f4f6,stroke:#9ca3af,stroke-dasharray:5 5,color:#6b7280
  class events,pubsub,dataflow,bqlive,ops,alert liveBox
  class files,gcs,load,bqcur,exec,rel batchBox
  class kafka,dataproc removed
```

## Changes from the reference platform

| Change | Reason |
|---|---|
| Added: delay alert | Focus is reliability. A late container means an empty showroom on opening day, so planners need warning as soon as an ETA slips. |
| Added: carrier reliability per lane | 3 of 4 lanes miss the 75% target (see `docs/metrics.md`). This view tracks it and supports carrier choice. |
| Removed: Kafka | Pub/Sub alone carries the event volume; a Kafka cluster on GKE would use up most of the $45/month budget. |
| Removed: Dataproc | Data is a few MB per day: BigQuery load jobs and SQL are enough, and a Spark cluster adds cost and work. |

Which of these must be live, and whether the platform should be Lambda or Kappa, is decided in `docs/adr/001-processing-pattern.md`.
