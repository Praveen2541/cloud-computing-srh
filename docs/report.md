# Report: a freight platform for Nordic Home

Praveen · project `cc-praveen` · launch customer SHP02 Nordic Home · December 2026

## 1. Architecture and why

Nordic Home plans store openings around container arrivals, so what it needs most is to know early when a container will be late, and which carriers make its lanes late. Its targets are freshness of 1 hour, 75% on time on every lane, and $90 a month. It ships by ocean only, on four lanes.

I built a **Lambda** platform ([ADR 001](adr/001-processing-pattern.md)), diagram in [architecture/README.md](architecture/README.md):

- **Live path.** Producers on GKE publish ocean events to Kafka (Strimzi, 3 brokers, topic `ocean-events`, keyed by shipment ID so each shipment stays in order). Air events for other shippers arrive at an App Engine webhook and go to Pub/Sub. One Dataflow job reads both, validates each event, drops duplicates on `event_id`, and writes BigQuery live tables for the ops view and every raw message to an archive in Cloud Storage.
- **Batch path.** Once a day, Spark on a single-node Dataproc cluster reads the archive and rebuilds carrier reliability per day; BigQuery holds the curated rates, bookings and schedules that give on-time rate per lane.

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

I chose this shape for Nordic Home's targets. One hour of freshness is relaxed, and reliability is a daily measurement, so only the shipment events need to stream; everything else can be batch, which is cheap. In my session 3 plan I left Kafka and Dataproc out for the same reason; I built both in the workshops so I could compare Lambda and Kappa on real data, and the cost confirmed the plan (section 4).

## 2. Service choices and trade-offs

**Lambda, not Kappa** ([ADR 001](adr/001-processing-pattern.md), [lambda-vs-kappa.md](lambda-vs-kappa.md)). I rebuilt the same reliability table both ways. Lambda took about 7 minutes (4 to start the cluster, 2 min 39 s of Spark); Kappa replayed 42,933 events from Kafka in about 11 minutes plus 7 s of SQL. Kappa has one code path instead of two, which I value, but it only works while Kafka runs all the time with a long log, and that GKE node alone costs more than Nordic Home's budget. I rejected Kappa for cost; the price is a second code path whose parsing rules must stay identical, and section 3 shows what happens when they don't.

**Pub/Sub for air events, Kafka for ocean** ([pubsub.md](pubsub.md), [kafka.md](kafka.md)). Pub/Sub scales to zero and bills per message; its BigQuery subscription loaded `air_events_raw` with no code. Kafka gave me ordering per shipment and replay: when I killed broker 1, partition 1 moved to broker 2 and the producer kept writing because `min.insync.replicas=2` only needs two brokers. But all three brokers ran on one node in one zone. For the redesign I rejected Kafka for ocean events too ([ADR 003](adr/003-pubsub-instead-of-kafka.md)): Pub/Sub survives a zone for free, and Kafka's 30-day replay is replaced by the raw archive and Pub/Sub's 7-day seek.

**BigQuery, not a Databricks lakehouse** ([ADR 005](adr/005-bigquery-not-databricks.md), [week-3.md](week-3.md)). The lakehouse was the only version that kept all shipments when the schema changed, and its time travel restored an overwrite from 8,505 rows back to 43,466. I kept the pattern (raw data untouched, one cleaning step that understands every schema version) but not the engine: a second platform would take most of $90 for one customer with four lanes.

## 3. What I tried, what failed, what I changed

**A schema change lost 22 shipments on one path and hid them on the other.** In session 8 my batch and replay tables matched on 18 of 19 rows. The 19th was a `NULL`/`NULL` row of 22 shipments in the batch table only. I traced it to a new partner feed with schema v2, which renamed `event_time` to `occurred_at` and `carrier` to `carrier_code`. Spark kept the events but couldn't label them; my streaming parser, which requires `event_time`, dropped them silently. Neither table was right. In the lakehouse I read both names with `COALESCE`, and gold recovered all 22 (+1 ATL, +3 BLC, +9 HRZ, +2 KST, +5 NWL, +2 ORS on 12-16). What I changed: in the redesign, the pipeline maps schema versions explicitly and sends anything it can't read to a dead-letter topic, so a schema change can never disappear without a trace.

**The Dataflow job would not start.** Launching the pipeline failed while staging a 279 MB jar ("Bytes stream is in unexpected state"). Retrying didn't help. I uploaded the jar myself with `gcloud storage cp` to the staging path Dataflow expects (named by its SHA-256) and launched with `--enable_artifact_caching`, which reuses it. Every later launch, including the replay, used that flag.

**A slow build tempted a shortcut.** In session 8 Docker Hub was too slow from Cloud Shell to build `generator:v3`. Re-tagging the v2 image as v3 would have "worked", but v3 had to contain the new partner feed, so the session 8 comparison would have been wrong. I built v3 properly with Cloud Build in 23 seconds, pushed straight to Artifact Registry.

**The budget changed under me.** My cost estimate used $45 a month; the course then raised Nordic Home's budget to $90. I corrected every document and the Terraform budget (`45 → 90`). I also removed every free-tier assumption from my estimates, because a real company pays list price; that raised today's production estimate from about $260 to about $340, mostly the GKE management fee.

## 4. Meeting the targets: freshness, reliability, budget

| Target | Measured | How | Result |
|---|---|---|---|
| Freshness 1 hour | 32 s | `seconds_behind` on `live_events`, session 7 | ✅ Met |
| 75% on time, every lane | 45.7%, 63.2%, 63.3%, 100% | `delay_per_lane.sql`, October data ([metrics.md](metrics.md)) | ❌ 3 of 4 lanes |
| $90 a month | ~$340 if run 24/7; €12.76 real cost of the workshops | Billing reports, credits excluded; 730-hour estimate ([cost-estimate.md](cost-estimate.md)) | ❌ ~$250 over |

**Freshness** is met with a lot of headroom: 32 seconds against 3,600. That headroom is also a warning: an always-on streaming job delivers far more freshness than Nordic Home pays for. A Cloud Monitoring alert fires at 45 minutes, before the target breaks; in a drill the email arrived about 6 minutes after a test event.

**Reliability** misses on three lanes, and the cause is the carriers, not the platform. In my live data HRZ was 100% on time while ATL was 15–20% and BLC 32–42%; NWL was 0 of 9 on KRPUS → USLGB in October. The platform can't make ships faster. What it can do is show buyers which carriers sink a lane (the reliability tables, and in the redesign a quarterly scorecard) and warn planners early (predicted arrivals, [ADR 004](adr/004-predictions-and-scorecard.md)). My session 9 model showed the carrier is what predicts lateness: lane alone scored 0.552, the same as always saying "on time", while lane plus carrier scored 0.731 (balanced 0.735).

**Budget** misses by about $250 a month if everything runs around the clock: about $195 for Kafka on GKE (node, disks and management fee) and $135 for the Dataflow worker. If I had to fit $90 for Nordic Home alone, I would cut Kafka first (ocean events to Pub/Sub) and replace the always-on job with a Pub/Sub → BigQuery subscription plus a scheduled query every 15–30 minutes, for about $10 a month. Nordic Home would lose only freshness it doesn't need and Kafka's long replay.

## 5. The redesign

The evolution brief turns the platform into a product for 25 shippers, with a budget of $45 per shipper on average ($1,125 a month in total), 99.5% availability that survives a zone, separate environments and CD, an API, a market benchmark, and for Nordic Home a daily predicted arrival date per container with last month's accuracy, plus a quarterly carrier scorecard that never changes once sent. Diagram: [architecture/v2.md](architecture/v2.md); every requirement and its priority: [redesign/impact.md](redesign/impact.md).

```mermaid
flowchart LR
  subgraph sources["Event sources (25 shippers)"]
    ocean["Ocean carrier events"]
    air["Air events<br/>App Engine webhook"]
    rates["Rate files"]
  end

  subgraph ingest["Ingest: europe-west3, zone-redundant"]
    kafka["Kafka on zonal GKE"]
    pubsub["Pub/Sub topics<br/>ocean-events, air-events<br/>dead letter"]
  end

  subgraph process["Processing"]
    dataflow["Dataflow streaming<br/>Streaming Engine, autoscaling 1-3<br/>validates schema, adds shipper_id"]
    dataproc["Dataproc batch<br/>nightly reliability"]
    bqml["BigQuery ML<br/>delay model, retrained weekly"]
  end

  subgraph store["Storage"]
    archive["Raw archive<br/>dual-region bucket, turbo replication<br/>shipper=SHPxx/date=..."]
    bq["BigQuery freight dataset<br/>shipper_id on every row<br/>row-level access policies"]
    snap["Scorecard snapshots<br/>BigQuery snapshot + versioned bucket"]
  end

  subgraph serve["Serving: each shipper sees only its own data"]
    views["Authorized view per shipper"]
    ops["Ops view / dashboards"]
    api["Cloud Run API<br/>API Gateway, key + quota per shipper"]
    bench["Market benchmark<br/>daily, >= 5 shippers per lane"]
    pred["05:00 predicted arrivals<br/>+ last month's accuracy"]
    score["Quarterly scorecard<br/>emailed to buyers"]
  end

  subgraph platform["Running it"]
    cicd["GitHub Actions: CI + CD<br/>plan on PR, apply on merge<br/>Workload Identity Federation"]
    state["Terraform state in GCS<br/>staging + prod projects"]
    mon["Alerts + runbook, budget,<br/>billing export per shipper"]
  end

  ocean --> pubsub
  ocean -.-> kafka
  kafka -.-> dataflow
  air --> pubsub
  pubsub --> dataflow
  rates --> archive
  dataflow --> bq
  dataflow --> archive
  archive --> dataproc --> bq
  bq --> bqml --> pred
  bq --> snap --> score
  bq --> views
  views --> ops
  views --> api
  bq --> bench
  bench --> views
  cicd --> state

  classDef new fill:#d4f4dd,stroke:#2e7d32,color:#000
  classDef changed fill:#ffe0b2,stroke:#e65100,color:#000
  classDef removed fill:#eeeeee,stroke:#9e9e9e,color:#777,stroke-dasharray: 5 5
  classDef kept fill:#e3f2fd,stroke:#1565c0,color:#000

  class pubsub,dataflow,archive,bq changed
  class bqml,snap,views,api,bench,pred,score,cicd,state,mon new
  class kafka removed
  class ocean,air,rates,dataproc,ops kept
```

What I changed: **Kafka and GKE go** and all events use Pub/Sub ([ADR 003](adr/003-pubsub-instead-of-kafka.md)); **one shared BigQuery dataset** with `shipper_id` on every row, row-level access and a view per shipper, rather than a project or dataset per shipper ([ADR 002](adr/002-multi-tenancy.md)); a dual-region raw archive with one prefix per shipper, so one shipper can be deleted within 30 days; **BigQuery ML** for predicted arrivals with a trust flag per lane, and **scorecards from frozen snapshots** ([ADR 004](adr/004-predictions-and-scorecard.md)); a staging project, Terraform state in Cloud Storage and CD. What I kept: Lambda, Dataflow, BigQuery as the serving layer, the air webhook. I push back on running a second region all the time: the brief allows recovery from a region loss, and a dual-region archive plus a tested rebuild meets it for far less.

**Cost** ([cost-estimate.md](cost-estimate.md)): about $360 a month for all 25 shippers at list price, so about **$14 per shipper against $45**; the 26th shipper adds about $3–4. Today one shipper costs about $340; shared by 25, the redesign costs about the same in total.

**Migration** ([redesign/migration-plan.md](redesign/migration-plan.md)): six phases, each keeping the old path running until the new one has matched it for a week, checked with counts per shipper per day and the same reliability comparison as session 8. **The riskiest step** is switching ocean events from Kafka to Pub/Sub: ordering or deduplication could change the reliability numbers unnoticed. I dual-publish and compare for a week, and the rollback is switching the ops view back with one `terraform apply` while Kafka still holds 30 days of events. Running both for two weeks costs about $95 extra.

**What I changed after the board.** The board asked what happens if 25 shippers become 100: which three things I would change, and what would change in my diagram. My v2 only said that Dataflow needs a fourth worker at around 40–50 shippers, so I added a 100-shipper section to [architecture/v2.md](architecture/v2.md#at-100-shippers-added-after-the-architecture-board) and [cost-estimate.md](cost-estimate.md). The three changes: (1) Dataflow autoscaling goes from 1–3 to 1–8 workers, while Pub/Sub and the archive need no change; (2) onboarding becomes a Terraform module with one entry per shipper (view, row-access policy, archive prefix, API key and quota), because 100 hand-made views is where a leak between shippers would come from; (3) dashboards and the API read small precomputed summary tables per shipper, and BigQuery moves to a capacity reservation once on-demand queries cost more. My estimate is about $860 a month for 100 shippers, about $9 each against $45. It is still not load-tested, so the first staging test now replays events at 100-shipper volume.
