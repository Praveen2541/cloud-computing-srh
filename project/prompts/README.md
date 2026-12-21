# Prompts

I used Claude (Anthropic) during the workshops. Below is the key prompt from each session, summarised in clear wording, and what I did with the answer. Every command ran in my own project `cc-praveen`, and every number in my docs comes from it.

## During the workshops

| Session | Key prompt | What I did with the answer |
|---|---|---|
| 1 | Guide me step by step through setting up my project, budget, Cloud Shell and Terraform for the first workshop. | Set up `cc-praveen`, installed Terraform 1.9.8 (Cloud Shell's built-in one didn't work), enabled the Resource Manager API and gave the neighbour a viewer role in Terraform. |
| 2 | Walk me through adding a schedules table in Terraform with partitioning and clustering, and help me record my answers. | Added `schedules` partitioned on `planned_departure` and clustered on `carrier_code`, checked bytes scanned with dry runs, and saved `answers.md`. |
| 3 | Help me fork the repo, write my metrics and architecture diagram, and decide between Lambda and Kappa for Nordic Home. | Ran `delay_per_lane.sql` for SHP02 (3 of 4 lanes below 75%), drew the diagram and chose Lambda in ADR 001 because of the budget and the 1-hour target. |
| 4 | Walk me through building the generator image, deploying it to GKE, and fixing the IAM API error in `terraform apply`. | Enabled the IAM API, pushed `generator:v1` to Artifact Registry, deployed it and scaled the node pool to 0 after the session. |
| 5 | Guide me through deploying Kafka with Strimzi on GKE and reading consumer groups and lag. | Ran 3 brokers with topic `ocean-events` (3 partitions, RF 3, min ISR 2), watched lag and reset offsets; wrote `docs/kafka.md`. |
| 6 | Help me finish the webhook TODO, and check I'm in `cc-praveen` before creating App Engine, since that can't be undone. | Made the webhook reject non-AIR events with a 400, deployed it, and measured Pub/Sub duplicates (564 / 564 / 545). |
| 7 | Help me complete the `transforms.py` TODOs and debug the Dataflow staging upload that fails with "Bytes stream is in unexpected state". | 13/13 tests passed; uploaded the 279 MB jar with `gcloud storage cp` and launched with `--enable_artifact_caching`; measured 32 s lag. |
| 8 | Docker Hub is too slow from Cloud Shell. I want v3 built properly, not re-tagged: how do I do that with Cloud Build? | Rejected re-tagging v2, built v3 with Cloud Build in 23 s, then compared batch and stream reliability and found 22 schema-v2 shipments missing. |
| 9 | Guide me through the lakehouse notebook: how should silver handle the schema-v2 fields, and how do I compare the MLflow runs? | Used `COALESCE` for the renamed fields, recovered the 22 shipments in gold, restored silver with time travel, and compared lane-only (0.552) with carrier (0.731). |
| 10 | Walk me through CI, the alert drill and the budget, and help me turn my billing export into a cost estimate. | PR went red then green and was merged; the test alert emailed in about 6 minutes; exported billing myself (€12.76) and corrected the budget from $45 to $90 when the course changed it. |
| 11 | Using my own measured numbers, help me draft the impact table, v2 diagram, ADRs, cost at 25 shippers and migration plan. | Used the drafts as a starting point, checked each figure against my own project, and corrected the v1 diagram to what I actually built (Kafka and Dataproc). |

## Checking my understanding (16 December 2026)

Before the architecture board I asked one question per session to check I can explain each choice myself.

| Session | Prompt | What I took from the answer |
|---|---|---|
| 1 | Why does my Terraform give the neighbour only a viewer role instead of editor, and what is least privilege? | Viewer can look but not change; least privilege = only the access a job needs, so nobody else can delete data or run up my bill. |
| 2 | Why did I partition the schedules table on planned_departure and cluster it on carrier_code? What would a query cost without them? | Partitioning limits a date query to its partitions, clustering cuts the blocks read for one carrier; BigQuery bills per byte scanned, which matters at 25 shippers. |
| 3 | Explain my ADR 001: why Lambda and not Kappa for Nordic Home, and what would change my mind? | Budget and the relaxed 1-hour target favour Lambda; session 8 showed both paths lost the 22 schema-v2 shipments, so schema handling matters more than the pattern. |
| 4 | Why did I scale the GKE node pool to 0 after each workshop, and what still costs money at 0 nodes? | 0 nodes stops VM cost, but the GKE management fee (€9.88, my biggest line) and Kafka's disks keep billing. |
| 5 | In my Kafka topic, what do 3 partitions, replication factor 3 and min ISR 2 protect against? | Parallel reads, ordering per key, and losing one broker without losing confirmed writes; but all brokers were in one zone, which led to ADR 003. |
| 6 | Why does my App Engine webhook reject ocean events, and why did Pub/Sub deliver duplicates? | One path per event avoids double counting; Pub/Sub is at-least-once, so Dataflow dedupes on event_id. |
| 7 | What did my Dataflow lag of 32 seconds measure, and how does it compare to Nordic Home's 1-hour target? | How far behind the newest events the output was: 32 s against 3,600 s, so an always-on pipeline is more than Nordic Home needs. |
| 8 | Why did batch and stream disagree on 22 shipments, and which one was right? | Schema v2 renamed fields; batch produced a NULL row, stream dropped them; neither was right, the lakehouse COALESCE recovered all 22. |
| 9 | Why did the lane-only model score exactly the always-on-time baseline, and is the with-carrier model useful to Nordic Home? | Lane-only predicted "on time" for everyone (0.552, balanced 0.5); with carrier 0.731 helps choose carriers but can't date a container at sea, hence ADR 004. |
| 10 | My production estimate is $340 against $90. What would I cut first, and what would Nordic Home lose? | Cut Kafka/GKE first (−$195 with the management fee), then the always-on Dataflow (−$135) for a BigQuery subscription and scheduled query: ~$10; it loses only freshness it doesn't need and Kafka's 30-day replay. |
| 11 | What is the riskiest step in my migration plan, and how would I roll it back? | Switching Kafka to Pub/Sub: dual-publish and compare for a week, roll back by switching the view while Kafka still holds 30 days. |

## Preparing for the board and after it

| When | Prompt | What I took from the answer |
|---|---|---|
| Board prep | Explain my whole project in simple English: what should I say on each slide, in 10 minutes? | A slide-by-slide script with timings; lead every slide with Nordic Home's three targets (1 hour, 75% per lane, $90). |
| Board prep | Nordic Home ships only by ocean, so why are air events on my architecture slide? | The air path serves other shippers on the shared platform; Nordic Home's events only use the ocean path, and I say so on the slide. |
| Board prep | Why didn't I test 10× the events? | v2 is a design, and load-testing v1 at 10× would cost money for an architecture I am replacing; I say honestly that the first test is in staging. |
| Board prep | Which questions might the board ask, and how do I answer each in one line? | One-line answers with a number and a slide for each board question (trace an event, Lambda vs Kappa, 10×, 30% over budget, migration). |
| After the board | The board asked what changes if 25 shippers become 100. What are the three changes and how does my diagram change? | Dataflow autoscaling 1–3 → 1–8, onboarding as a Terraform module per shipper, precomputed summary tables plus a capacity reservation; about $860 a month, ~$9 per shipper. Added to v2.md, cost-estimate.md and report section 5. |
