# Architecture: Nordic Home platform (v1, as built)

Launch customer: **SHP02 · Nordic Home**. Freshness 1 hour · reliability 75% on time on every lane · budget $90 per month. Ocean only, four lanes.

This is what runs in `cc-praveen` after sessions 1–10. The redesign for the evolution brief is in [v2.md](v2.md).

- **Red = live path** (must stay inside the 1-hour freshness target)
- **Blue = batch path** (daily, Lambda: ADR 001)
- **Yellow = replay path** (Kappa comparison, session 8)
- **Grey = experiment / operations**, not in the data path

```mermaid
flowchart LR
  subgraph sources["Sources"]
    gen["Event producers on GKE<br/>generator:v3, partner feed (schema v2)"]
    airsrc["Air events<br/>(other shippers)"]
    files["Rate, schedule and booking files"]
  end

  subgraph live["LIVE: minutes behind reality"]
    kafka["Kafka on GKE (Strimzi)<br/>3 brokers, topic ocean-events<br/>3 partitions, RF 3, 30-day retention<br/>zonal cluster, 1 x e2-standard-4"]
    webhook["App Engine webhook<br/>accepts AIR only"]
    pubsub["Pub/Sub air-events<br/>ordering keys, dead letter"]
    dataflow["Dataflow streaming (Beam)<br/>1 x e2-standard-2<br/>parse, validate, dedupe on event_id"]
    bqlive["BigQuery live tables<br/>shipment status, delays"]
    ops["Ops view + dashboard"]
  end

  subgraph batch["BATCH: daily"]
    archive["Cloud Storage raw archive<br/>gs://cc-praveen-raw/events/"]
    dataproc["Dataproc single-node Spark<br/>reliability_job.py"]
    bqbatch["carrier_reliability_batch"]
    gcs["Cloud Storage raw files"]
    bqcur["BigQuery curated<br/>bookings, schedules (partitioned, clustered)"]
    metrics["Delay and on-time per lane<br/>docs/metrics.md"]
  end

  subgraph replay["REPLAY: Kappa comparison"]
    replayjob["Dataflow replay from Kafka<br/>offset reset, 42,933 events"]
    bqstream["carrier_reliability_stream"]
  end

  subgraph extra["Experiment and operations"]
    lake["Databricks lakehouse<br/>bronze / silver / gold, MLflow"]
    mon["Alert (oldest unread > 45 min),<br/>dashboard, $90 budget"]
    ci["GitHub Actions CI<br/>terraform fmt/validate, pytest"]
  end

  gen --> kafka --> dataflow
  airsrc --> webhook --> pubsub --> dataflow
  dataflow --> bqlive --> ops
  dataflow --> archive --> dataproc --> bqbatch
  files --> gcs --> bqcur --> metrics
  kafka --> replayjob --> bqstream
  archive -.-> lake
  pubsub -.-> mon

  classDef liveBox fill:#fde2e2,stroke:#c0392b,color:#000
  classDef batchBox fill:#dbeafe,stroke:#1d4ed8,color:#000
  classDef replayBox fill:#fef3c7,stroke:#b45309,color:#000
  classDef extraBox fill:#f3f4f6,stroke:#6b7280,color:#000
  class gen,kafka,webhook,pubsub,dataflow,bqlive,ops,airsrc liveBox
  class archive,dataproc,bqbatch,files,gcs,bqcur,metrics batchBox
  class replayjob,bqstream replayBox
  class lake,mon,ci extraBox
```

## One ocean event, end to end

1. A producer on GKE publishes the event to the Kafka topic `ocean-events`, keyed by shipment, so one shipment's events stay in order in one partition.
2. Dataflow reads it from Kafka, parses and validates it (`docs/transforms.py`: bad JSON, missing fields or unknown event types are dropped), and drops duplicates on `event_id`.
3. Dataflow writes it to the BigQuery live tables (the ops view) and to the raw archive in Cloud Storage.
4. The ops view shows it within seconds: Dataflow lag was **32 s** in session 7, against a 1-hour target.
5. Every day, Dataproc reads the archive and rebuilds `carrier_reliability_batch` (Lambda batch layer).

## What changed from the session 3 plan, and why

In session 3 I planned the platform without Kafka and without Dataproc, because Nordic Home's 1-hour freshness and small data didn't need them and the budget was tight. In the workshops I built both (session 5 Kafka, session 8 Spark), so I could compare Lambda and Kappa on real data. The cost proved the session 3 concern right: running everything around the clock would cost about **$260 a month against $90** (`docs/cost-estimate.md`), with the GKE node for Kafka as one of the two biggest parts. That is why the redesign removes Kafka again (ADR 003).

| Part | Session 3 plan | As built | Why |
|---|---|---|---|
| Ocean events | Pub/Sub | Kafka on GKE | Built in session 5 to learn Kafka and to replay history for Kappa (session 8) |
| Air events | Pub/Sub | App Engine webhook → Pub/Sub | Session 6; Nordic Home is ocean only, so this path serves other shippers |
| Batch layer | BigQuery load jobs | Dataproc Spark over the raw archive | Session 8; data is small, so in v2 this could become plain SQL |
| Lakehouse | none | Databricks (experiment only) | Session 9: recovered 22 schema-v2 shipments both other paths lost; not in production (`docs/week-3.md`) |
