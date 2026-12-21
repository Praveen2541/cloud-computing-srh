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
