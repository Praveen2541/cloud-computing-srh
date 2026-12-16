# Prompts

## Review prompts before the board (16 December 2026)

Before the architecture board I asked one question per session, to check that I can explain each choice myself. These were asked on 16 December, not during the sessions.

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
| 10 | My production estimate is $260 against $90. What would I cut first, and what would Nordic Home lose? | Cut Kafka/GKE first (−$120), then the always-on Dataflow (−$135) for a BigQuery subscription and scheduled query: ~$5–10; it loses only freshness it doesn't need and Kafka's 30-day replay. |
| 11 | What is the riskiest step in my migration plan, and how would I roll it back? | Switching Kafka to Pub/Sub: dual-publish and compare for a week, roll back by switching the view while Kafka still holds 30 days. |
