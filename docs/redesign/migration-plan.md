# Migration plan

From today's platform (v1: Kafka on zonal GKE, one tenant, state in Cloud Shell) to the redesign (v2: `docs/architecture/v2.md`), without losing data.

Rule for every phase: **the old path keeps running until the new one has matched it for a week**, and the raw archive is never deleted before a check proves it was copied.

## Phases

| Phase | What changes | What keeps running meanwhile | How you know it worked | How you'd undo it |
|---|---|---|---|---|
| 0. Foundations (week 1) | Terraform state moves to a GCS bucket (`terraform init -migrate-state`); staging project `cc-praveen-staging`; CD: plan on every PR, apply on merge, via Workload Identity Federation; `main` protected; runbook for each alert | Everything: nothing in the data path changes | `terraform plan` in CI shows **no changes** for every folder; a test PR applies to staging only | Copy state back to local files; disable the CD workflow |
| 1. Tenant-ready storage (week 2) | New dual-region bucket with `shipper=SHPxx/date=…/` layout; copy the old archive into it split by `shipper_id`; `shipper_id` clustering, row access policies and one authorized view per shipper in BigQuery | Old archive stays, read-only; pipeline still writes to it too (dual write) | Per shipper and per day, **event counts in the new archive = old archive** (as in the session 8/9 three-way comparison); querying as SHP02 returns zero SHP03 rows | Point readers back at the old bucket and drop the new views; nothing was deleted |
| 2. Kafka → Pub/Sub (weeks 3–4) | Producers publish ocean events to Kafka **and** Pub/Sub; a second Dataflow job reads Pub/Sub into new tables; after a week of matching results, the ops view switches to the new tables | Kafka, the GKE cluster and the old Dataflow job, all unchanged | Daily `carrier_reliability` from old and new tables matches row for row (same check as session 8); Dataflow lag under 1 minute; no messages in the dead-letter topic | Switch the ops view back to the old tables; Kafka still holds 30 days, so nothing is lost |
| 3. Serving (weeks 5–6) | Market benchmark (≥ 5 shippers per lane); Cloud Run API behind API Gateway with a key and quota per shipper; onboarding/offboarding scripts tested in staging | Dashboards keep working through the authorized views | API returns only the caller's rows (test with two keys); quota test: one key hammering the API doesn't slow the other; offboarding a test shipper leaves 0 rows and 0 objects | Remove the gateway route; the views and data stay |
| 4. Nordic Home features (weeks 5–7, in parallel) | BigQuery ML delay model, 05:00 predictions, monthly accuracy; quarterly scorecard job with snapshots | Everything | Predictions exist for every open container each morning; the Q4 2026 scorecard is produced twice from its snapshot with the **same checksum** | Turn off the scheduled queries; planners fall back to carrier ETAs |
| 5. Clean-up (week 8+) | Stop dual publishing; delete the Kafka topic, the GKE cluster and its disks; old flat archive deleted after its copy is verified | v2 only | One month of v2 inside the 99.5% target; budget alerts quiet | Before deletion: switch back. After: rebuild from the new archive |

## The data

- **What moves, and how:** the raw archive is **copied** (not moved) into the per-shipper layout, then checked; BigQuery tables are **rebuilt from the archive**, as the batch layer did in session 8 and the lakehouse did in session 9; live events are **dual-published** to Kafka and Pub/Sub during phase 2, so nothing is in only one place.
- **How you check nothing was lost:** counts per shipper per day (archive old vs. new), distinct `event_id` counts (bronze 43,483 → silver 43,466 after dedupe in session 9 is the kind of check), and the carrier/day reliability table compared across old and new paths. Schema v2 events (`occurred_at`, `carrier_code`) are checked separately: in session 8 the stream path silently dropped 22 of them, so the new pipeline must keep them (validated, or sent to dead letter, never dropped).
- **What you delete, and when:** the Kafka topic and GKE cluster after phase 2 has run a week without differences; the old flat archive only after its copy matches; a departing shipper's data with `offboard-shipper.sh` (archive prefix, BigQuery rows, scorecards), finished within 14 days thanks to time travel and fail-safe, inside the 30-day promise.

## Riskiest step and rollback

**Phase 2, switching the ops view from Kafka to Pub/Sub.** If ordering or deduplication behaves differently, reliability numbers change without anyone noticing. Mitigation: a week of side-by-side comparison before switching, and the switch is only a view definition, so rollback is one `terraform apply` of the previous version while Kafka still holds 30 days of events.

## Cost while you migrate

Phase 2 runs old and new side by side for about two weeks: today's platform (~$340/month) plus the new Pub/Sub + Dataflow path (~$190/month). The extra is only the new path for half a month: **about $95 in total**. Phase 1 adds the dual-region archive copy (a few dollars). After phase 5 the bill drops to the v2 estimate (~$360/month for 25 shippers).
