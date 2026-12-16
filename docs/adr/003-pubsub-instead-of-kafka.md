# ADR 003: Ocean events through Pub/Sub, not Kafka on GKE

## Status
Proposed. Replaces the Kafka part of the session 5 design.

Date: 2026-12-16

## Context
Requirement 3 says the ops view is up 99.5% of every month, one zone going down must not take the platform down, and losing a region costs at most one hour of data. Today ocean events go through Kafka (Strimzi, 3 brokers) on a **zonal** GKE cluster in europe-west3-a: if that zone goes, ocean events stop. Kafka is also the biggest running cost: one e2-standard-4 node around the clock, its disks and the GKE management fee come to about $195 a month, more than twice Nordic Home's whole $90 budget. Air events already use Pub/Sub, so we run two brokers for one job.

## Options considered
1. **Keep Kafka, make GKE regional:** three nodes in three zones, brokers spread across them. Survives a zone, but about $430 a month for Kafka alone (three nodes plus the management fee), plus upgrades and broker operations for a team that is new to Kafka.
2. **Managed Kafka (Google Cloud Managed Service for Apache Kafka):** keeps the Kafka API and replay; zone-redundant; but its minimum size (3 vCPUs plus storage) costs roughly $200 a month or more, far beyond what 4× today's volume needs.
3. **Pub/Sub for ocean events too:** one managed broker, zone-redundant by default, pay per message (4× today's volume is a few dollars a month). Ordering keys keep each shipment's events in order; 7-day retention and seek replace Kafka's replay for recent data.

## Decision
We chose **option 3**. Ocean events are published to an `ocean-events` Pub/Sub topic with the shipment ID as ordering key and a dead-letter topic, as the air events already are. Dataflow reads both topics and runs with Streaming Engine and autoscaling (1–3 workers), so a lost zone or worker is replaced automatically. The raw archive becomes a **dual-region bucket with turbo replication** (data in a second region within 15 minutes), so losing europe-west3 loses at most 15 minutes of events; Terraform rebuilds the platform in europe-west4 and BigQuery is rebuilt from the archive (about 4 hours, written in the DR runbook).

## Consequences
- **Cost:** about -$195 a month (no GKE node, disks or management fee), plus a few dollars for Pub/Sub and about $5 for the dual-region archive.
- **Freshness:** the same: Pub/Sub delivers in seconds; Nordic Home's target is 1 hour.
- **Complexity:** one broker instead of two; no cluster to upgrade. We lose Kafka-specific skills on the team, which is fine.
- **What gets harder:** replaying more than 7 days now means reading the raw archive (as the session 8 batch job did) instead of resetting a Kafka offset. Consumer groups with independent offsets become one subscription per consumer. If a future shipper needs very high throughput or long replay, we would revisit option 2.
