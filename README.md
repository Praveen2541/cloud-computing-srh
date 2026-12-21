# Nordic Home freight platform

**Praveen · Google Cloud project `cc-praveen` · launch customer SHP02 Nordic Home**

This fork of the SRH Hamburg course repo (Cloud Computing and Data Architectures, Winter 2026) holds the freight-analytics platform I built for my launch customer, my redesign for the evolution brief, and my report.

## What the platform does for Nordic Home

Nordic Home is a furniture chain that plans store openings around container arrivals: a late ship means an empty showroom on opening day. It ships by ocean on four lanes (NLRTM → USHOU, DEHAM → USNYC, KRPUS → USLGB, SGSIN → BEANR) and its targets are **freshness 1 hour**, **75% on time on every lane** and **$90 a month**.

The platform gives its planners a live view of every shipment (where it is, whether it reported a delay) and gives its buyers carrier reliability per lane, so they can see which carriers make the lanes miss the target.

| Target | Measured | Result |
|---|---|---|
| Freshness: 1 hour | Dataflow lag **32 s** (session 7) | ✅ Met |
| Reliability: 75% on every lane | 3 of 4 lanes below (45.7%, 63.2%, 63.3%; SGSIN → BEANR 100%) | ❌ Carriers miss it; the platform measures and warns |
| Budget: $90 a month | **~$340** a month if run 24/7 at list price | ❌ Over; the redesign fixes it |

Details: [docs/metrics.md](docs/metrics.md), [docs/cost-estimate.md](docs/cost-estimate.md), [docs/report.md](docs/report.md).

## Architecture

```mermaid
flowchart LR
  prod["Producers on GKE"] --> kafka["Kafka (Strimzi) on GKE"] --> df["Dataflow streaming<br/>validate, dedupe"]
  air["App Engine webhook"] --> ps["Pub/Sub air-events"] --> df
  df --> live["BigQuery live tables"] --> ops["Ops view"]
  df --> arch["Raw archive (Cloud Storage)"] --> dp["Dataproc Spark, daily"] --> rel["Carrier reliability per lane"]
```

- Version 1, as built, with one event end to end: [docs/architecture/README.md](docs/architecture/README.md)
- Version 2, the redesign for 25 shippers: [docs/architecture/v2.md](docs/architecture/v2.md)
- Decisions: [docs/adr/](docs/adr/) (001 Lambda, 002 multi-tenancy, 003 Pub/Sub instead of Kafka, 004 predictions and scorecards, 005 BigQuery not Databricks)

## Deploy it from scratch

Region `europe-west3`, zone `europe-west3-a`. In Cloud Shell, with Terraform 1.9.8 in `~/bin` and `gcloud config set project cc-praveen`. In each Terraform folder: `cp terraform.tfvars.example terraform.tfvars`, fill it in, then `terraform init && terraform apply`.

| Step | Where | What it creates or runs |
|---|---|---|
| 1 | `sessions/01-cloud-architecture-and-gcp-fundamentals/starter` | APIs, the raw bucket `cc-praveen-raw`, viewer access for one neighbour |
| 2 | `event-generator`, then `sessions/02-storing-data-in-the-cloud/starter` | Generate October data (`python3 -m generator batch …`), copy it to the bucket, `terraform apply`, then `./load.sh` loads rates, bookings and schedules into BigQuery `freight` |
| 3 | `sessions/04-docker-and-kubernetes-on-gke/starter` | Artifact Registry and the zonal GKE cluster `freight` (1 × e2-standard-4); build the generator image with `gcloud builds submit --tag europe-west3-docker.pkg.dev/cc-praveen/freight/generator:v3 .` from `event-generator` |
| 4 | `sessions/05-kafka-on-gke/starter` | `./install-strimzi.sh`, then `kubectl apply -f kafka/kafka-cluster.yaml -f kafka/topic-ocean-events.yaml -f kafka/client.yaml` (3 brokers, topic `ocean-events`) |
| 5 | `sessions/06-pub-sub-and-app-engine/starter` | `gcloud app create --region=europe-west3` (once, can't be undone), `terraform apply` (topics, dead letter, BigQuery subscription), then `gcloud app deploy` in `app/` |
| 6 | `sessions/07-dataflow/starter` | `terraform apply` (Dataflow bucket, subscription, service account), `kafka/open-kafka-to-vpc.sh`, then in `pipeline/`: `source ~/beam/bin/activate` and `./run-on-dataflow.sh --enable_artifact_caching` |
| 7 | `sessions/08-spark-on-dataproc/starter` | `kubectl apply -f kafka/producers.yaml` (ocean producer and partner feed), `terraform apply`, create the single-node cluster `freight-spark` as in the workshop, then `./run-batch.sh` (daily batch) or `./run-replay.sh` + `./build-stream-table.sh` (replay) |
| 8 | `sessions/10-production-readiness-and-project-lab/starter` | Alert on stale air events (45 min), dashboard, $90 budget |

CI (`.github/workflows/ci.yml`) checks every push and pull request: `terraform fmt` and `validate` for every folder, and the generator and pipeline tests.

## Switch it off

Everything that bills by the hour, in this order:

```bash
gcloud dataflow jobs list --region europe-west3 --status=active      # drain each: gcloud dataflow jobs drain JOB_ID --region europe-west3
gcloud dataproc clusters delete freight-spark --region europe-west3 --quiet
kubectl -n kafka scale deployment --all --replicas=0                  # producers off
cd sessions/04-docker-and-kubernetes-on-gke/starter && terraform apply -var node_count=0
gcloud compute instances list                                         # should be empty
```

At zero nodes the GKE management fee and the Kafka disks still bill; to stop everything, `terraform destroy` in each folder in reverse order (8 → 1). The alert, dashboard and budget cost nothing and stay.

## Not in Terraform, and why

| Created by hand | Why |
|---|---|
| App Engine application | Created once with `gcloud app create`; Google does not allow deleting it, so it stays out of `terraform destroy` |
| Strimzi, Kafka cluster, topic, producers | Kubernetes manifests in `sessions/05…/kafka/` and `sessions/08…/kafka/`, applied with `kubectl`: in code, but not Terraform |
| Dataproc cluster `freight-spark` | Created with `gcloud` because it is short-lived: it deletes itself after 30 idle minutes |
| Databricks workspace (session 9) | A trial workspace for the lakehouse experiment, not part of the production platform (ADR 005) |
| GitHub token and Actions settings | Secrets and repo settings, deliberately not in code |

## Monitoring: how I'd hear the platform has stopped being fresh

A Cloud Monitoring alert (session 10 Terraform) watches the age of the oldest unread event on the `air-events-dataflow` subscription. If it goes over **45 minutes**, below Nordic Home's **1-hour** freshness target, an email goes to the on-call address with what to check first: is the Dataflow job running, and if so its logs and system lag. Tested on 16 Dec 2026 with a 3-minute threshold: the email arrived about 6 minutes after a test event was published. A $90/month budget emails at 50%, 90% and when the month's forecast passes 100%.

On-call steps for each alert: [docs/runbook.md](docs/runbook.md).

## Repo map

| Where | What |
|---|---|
| `docs/report.md` | My report, sections 1–5 |
| `docs/report.pdf`, `docs/report.docx` | The same report as PDF and Word, with both diagrams |
| `docs/architecture/` | v1 (as built) and v2 (redesign) diagrams |
| `docs/adr/` | Architecture decisions 001–005 |
| `docs/redesign/` | Impact of the evolution brief, migration plan |
| `docs/cost-estimate.md` | Spend so far, one month in production, cost at 25 shippers |
| `docs/metrics.md` | Measured results against Nordic Home's targets |
| `docs/*.md` (kubernetes, kafka, pubsub, dataflow, lambda-vs-kappa, week-3) | What I measured in each workshop |
| `project/prompts/` | The AI prompts I used |
| `project/presentation/` | The slides I presented at the architecture board (18 December) |

## The course

1. Read the [course overview](COURSE_OVERVIEW.md)
2. [Set up Google Cloud](setup/gcp.md)
3. [Set up Databricks Free Edition](setup/databricks.md)
4. Fork this repo in session 3: your fork holds your own project, and it's what you hand in.

## Schedule
| # | Date | Session |
|---|---|---|
| 01 | 2026-11-16 | [Cloud architecture and GCP fundamentals](sessions/01-cloud-architecture-and-gcp-fundamentals) |
| 02 | 2026-11-18 | [Storing data in the cloud](sessions/02-storing-data-in-the-cloud) |
| 03 | 2026-11-20 | [Batch, streams and architecture patterns](sessions/03-batch-streams-and-architecture-patterns) |
| 04 | 2026-11-23 | [Docker and Kubernetes on GKE](sessions/04-docker-and-kubernetes-on-gke) |
| 05 | 2026-11-25 | [Kafka on GKE](sessions/05-kafka-on-gke) |
| 06 | 2026-11-30 | [Pub/Sub and App Engine](sessions/06-pub-sub-and-app-engine) |
| 07 | 2026-12-02 | [Dataflow](sessions/07-dataflow) |
| 08 | 2026-12-03 | [Spark on Dataproc](sessions/08-spark-on-dataproc) |
| 09 | 2026-12-04 | [Databricks](sessions/09-databricks) |
| 10 | 2026-12-09 | [Production readiness and project lab](sessions/10-production-readiness-and-project-lab) |
| 11 | 2026-12-10 | [Evolution brief](sessions/11-evolution-brief) |
| 12 | 2026-12-11 | [Redesign lab](sessions/12-redesign-lab) |
| 13 | 2026-12-14 | [AI foundations and project lab](sessions/13-ai-foundations-and-project-lab) |
| 14 | 2026-12-16 | [Architecture board: shippers 1-3](sessions/14-architecture-board-shippers-1-3) |
| 15 | 2026-12-18 | [Architecture board: shippers 4-7](sessions/15-architecture-board-shippers-4-7) |

## Repo layout
- `setup/` — account setup guides
- `sessions/` — one folder per session: slides, workshop, starter code, notes
- `project/` — brief, report template, marking criteria
- `architecture/` — reference architecture
- `event-generator/` — the shipment event generator used from session 2
