# Cost estimate

Launch customer: SHP02 Nordic Home (budget $45 per month)

## What you've spent so far

From **Billing → Reports**: cc-praveen, 16 Nov – 16 Dec 2026, grouped by **Service**, credits unticked. The billing account is in euros. Billing data lags by up to a day, so part of today's work (sessions 8–10) is not in these numbers yet.

| Service | Spent so far | What it was |
|---|---|---|
| Compute Engine | €1.55 | GKE node VM (e2-standard-4) while Kafka ran, its disks, the Dataproc single-node cluster |
| Kubernetes Engine | €9.88 | GKE cluster management fee ($0.10/h), charged even with 0 nodes; the GKE free tier credit covers one zonal cluster |
| Dataflow | €0.19 | Streaming job (1 × e2-standard-2) and the Kafka replay |
| Dataproc | €0.00 (in Compute Engine) | Single-node Spark cluster for the batch job, deleted after each run |
| BigQuery | €0.00 | Tables and queries, all inside the free tier |
| Cloud Storage | €0.00 | Raw event archive and Dataflow staging |
| Pub/Sub | €0.00 | Air events, dead letter, BigQuery subscription |
| App Engine | €0.00 | Air webhook, inside the free tier |
| Networking | €1.04 | Traffic and load balancing for GKE and Kafka |
| Cloud Monitoring | €0.10 | Metrics, the alert and the dashboard |
| **Total** | **€12.76** | All covered by free-trial credits, so €0.00 billed |

## What it would cost for a month in production

Everything Nordic Home needs running all 730 hours of the month (estimates, europe-west3 list prices):

| Part of your platform | What runs | Per month |
|---|---|---|
| Kafka on GKE | 1 × e2-standard-4 node 24/7, 30 GB boot + 3 × 10 GB Kafka disks; management fee covered by the free tier | ~$120 |
| Dataflow streaming job | 1 × e2-standard-2 worker 24/7 (vCPU + memory + disk) | ~$135 |
| Batch layer (Lambda) | Dataproc single node, ~10 min a day | ~$2 |
| BigQuery, Cloud Storage, Pub/Sub, App Engine, Monitoring | Small volumes, mostly in free tiers | ~$5 |
| **Total** | | **~$260** |

## Against the budget

- **Over budget:** about $260 against $45, roughly **$215 over (about 6×)**. The budget's forecast email says the same thing.
- **Most expensive parts:** the always-on Dataflow worker and the GKE node for Kafka. They run 24/7 because the platform is streaming, even though Nordic Home only needs data **1 hour** fresh.
- **What I'd change first:** send ocean events to **Pub/Sub instead of Kafka**, so the GKE cluster can go (about -$120). Then replace the always-on Dataflow job with a **Pub/Sub → BigQuery subscription** plus a **scheduled query every 15–30 minutes** for reliability (about -$135). That gets the total down to roughly **$5–10/month**, under the budget.
- **What Nordic Home would lose:** second-level freshness, which they don't need (1-hour target), and Kafka's replayable 30-day log. Pub/Sub seek and retention (up to 31 days) plus the GCS archive still allow a replay. Dedupe and schema-v2 handling move from the Beam pipeline into SQL, as in the lakehouse silver step.
