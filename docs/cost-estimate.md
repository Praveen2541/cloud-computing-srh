# Cost estimate

Launch customer: SHP02 Nordic Home (budget $90 per month)

## What you've spent so far

From **Billing → Reports**: cc-praveen, 16 Nov – 16 Dec 2026, grouped by **Service**, credits unticked. The billing account is in euros. Billing data lags by up to a day, so part of today's work (sessions 8–10) is not in these numbers yet.

| Service | Spent so far | What it was |
|---|---|---|
| Compute Engine | €1.55 | GKE node VM (e2-standard-4) while Kafka ran, its disks, the Dataproc single-node cluster |
| Kubernetes Engine | €9.88 | GKE cluster management fee ($0.10/h), charged even with 0 nodes |
| Dataflow | €0.19 | Streaming job (1 × e2-standard-2) and the Kafka replay |
| Dataproc | €0.00 (in Compute Engine) | Single-node Spark cluster for the batch job, deleted after each run |
| BigQuery | €0.00 | Tables and queries; a few MB, so the cost rounds to zero |
| Cloud Storage | €0.00 | Raw event archive and Dataflow staging |
| Pub/Sub | €0.00 | Air events, dead letter, BigQuery subscription |
| App Engine | €0.00 | Air webhook; a few hours of a small instance, rounds to zero |
| Networking | €1.04 | Traffic and load balancing for GKE and Kafka |
| Cloud Monitoring | €0.10 | Metrics, the alert and the dashboard |
| **Total** | **€12.76** | Real cost of the workshops, with credits excluded |

## What it would cost for a month in production

Everything Nordic Home needs running all 730 hours of the month, at europe-west3 list prices. No free-trial credits and no free tiers are counted: a real company pays all of it.

| Part of your platform | What runs | Per month |
|---|---|---|
| Kafka on GKE | 1 × e2-standard-4 node 24/7 (~$115), 30 GB boot + 3 × 10 GB Kafka disks (~$7), GKE management fee $0.10/h (~$73) | ~$195 |
| Dataflow streaming job | 1 × e2-standard-2 worker 24/7 (vCPU + memory + disk) | ~$135 |
| Batch layer (Lambda) | Dataproc single node, ~10 min a day | ~$2 |
| BigQuery, Cloud Storage, Pub/Sub, App Engine, Monitoring | Small volumes at list price | ~$10 |
| **Total** | | **~$340** |

## Against the budget

- **Over budget:** about $340 against $90, roughly **$250 over (almost 4×)**. The budget's forecast email says the same thing.
- **Most expensive parts:** the always-on Dataflow worker and the GKE node for Kafka. They run 24/7 because the platform is streaming, even though Nordic Home only needs data **1 hour** fresh.
- **What I'd change first:** send ocean events to **Pub/Sub instead of Kafka**, so the GKE cluster and its management fee can go (about -$195). Then replace the always-on Dataflow job with a **Pub/Sub → BigQuery subscription** plus a **scheduled query every 15–30 minutes** for reliability (about -$135). That gets the total down to roughly **$10/month**, under the budget.
- **What Nordic Home would lose:** second-level freshness, which they don't need (1-hour target), and Kafka's replayable 30-day log. Pub/Sub seek and retention (up to 31 days) plus the GCS archive still allow a replay. Dedupe and schema-v2 handling move from the Beam pipeline into SQL, as in the lakehouse silver step.

## Cost at 25 shippers (evolution brief, architecture v2)

The brief's budget rule: the platform may cost on average **half of Nordic Home's budget per shipper**, so **$45 per shipper per month**, or **$1,125 a month for all 25**. Events grow to about 4× today. Prices are estimates at europe-west3 list prices, 730 hours a month, production plus a small staging project, with no free-trial credits or free tiers counted.

| Part | Shared or per shipper | Per month, all 25 | Per shipper |
|---|---|---|---|
| Dataflow streaming (Streaming Engine, 1–3 × e2-standard-2, usually 1–2) | Shared | ~$180 | ~$7.20 |
| Pub/Sub (ocean + air, 4× today's events, dead letter) | Shared | ~$10 | ~$0.40 |
| Nightly Dataproc batch (single node, ~15 min a night) | Shared | ~$5 | ~$0.20 |
| Raw archive, dual-region with turbo replication | Per shipper (grows with data) | ~$15 | ~$0.60 |
| BigQuery storage (shared tables clustered by `shipper_id`) | Per shipper | ~$10 | ~$0.40 |
| BigQuery queries: ops views, benchmark, scheduled queries, BigQuery ML | Per shipper | ~$50 | ~$2.00 |
| API: Cloud Run + API Gateway | Per shipper (usage) | ~$15 | ~$0.60 |
| App Engine air webhook | Shared | ~$10 | ~$0.40 |
| Monitoring, logging, billing export | Shared | ~$15 | ~$0.60 |
| Staging project (pipeline only while testing, ~25% of the time) | Shared | ~$50 | ~$2.00 |
| **Total** | | **~$360** | **~$14.40** |

- **Against the budget:** about **$360 a month against the $1,125 allowed for 25 shippers** (half of Nordic Home's $90, per shipper). That is about $14 per shipper, roughly a third of the allowance. One platform shared 25 ways is what makes this work: today, Nordic Home alone would pay about $340 against $90, about as much as v2 costs for all 25.
- **What got cheaper:** removing Kafka on GKE (ADR 003) saves about $195 a month (node, disks and the GKE management fee); sharing the Dataflow job turns ~$135–180 into ~$7 per shipper.
- **The 26th shipper:** adds only its per-shipper parts, about **$3–4 a month** (archive, BigQuery storage and queries, API use). The Dataflow job has room up to its 3-worker limit; when it needs a fourth worker (around 40–50 shippers at today's volume each), that step adds about $60 a month.
- **Not included:** a second region running all the time (pushed back in `docs/redesign/impact.md`); in a region outage we rebuild in europe-west4 and pay for it only while it runs.

## At 100 shippers (question from the architecture board)

A rough estimate, built from the 25-shipper table above, at the same list prices:

| Part | Per month |
|---|---|
| v2 for 25 shippers (table above) | ~$360 |
| 75 more shippers × ~$3–4 each (archive, BigQuery storage and queries, API use) | ~+$260 |
| Dataflow: about 4 more workers on average (autoscaling raised to 1–8), ~$60 each | ~+$240 |
| **Total for 100 shippers** | **~$860** |

That is about **$9 per shipper against the $45 allowed ($4,500 for 100)**. The per-shipper cost falls as shippers are added, because the shared parts (Dataflow, Pub/Sub, staging, monitoring) are split more ways. If on-demand BigQuery queries grow faster than this, a capacity reservation caps them (see [architecture/v2.md](architecture/v2.md#at-100-shippers-added-after-the-architecture-board)).
