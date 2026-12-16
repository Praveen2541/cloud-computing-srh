# ADR 001: Use a Lambda architecture for Nordic Home

## Status
Accepted

Date: 2026-12-11

## Context
Launch customer: **SHP02 · Nordic Home**, a furniture chain that plans store openings
around container arrivals. Focus: reliability. Ocean only, four lanes.

Targets:
- **Freshness:** the ops view may be at most 1 hour behind reality.
- **Reliability:** at least 75% of shipments on time (no more than 24 h late) on every lane.
- **Budget:** $45 per month for all cloud resources.

Evidence (`docs/metrics.md`, October 2026): 3 of 4 lanes miss the 75% target.
KRPUS → USLGB 45.7%, NLRTM → USHOU 63.2%, DEHAM → USNYC 63.3%; only SGSIN → BEANR
meets it (100%). Average delay on the failing lanes is 42–56 hours.

The data arrives in two forms: shipment events arrive continuously, while rate and
schedule files arrive once a day from the carriers.

## Options considered
1. **Lambda:** two paths. Shipment events go through a live path (Pub/Sub → Dataflow →
   BigQuery live tables) for the ops view and delay alerts; daily files go through a
   batch path (Cloud Storage → BigQuery load jobs → curated tables) for the
   reliability and exec views.
2. **Kappa:** one streaming path for everything. Daily files are also fed in as
   events, and history is rebuilt by replaying the stream.

## Decision
We chose **Lambda**, because:
- **Budget:** $45 per month is tight. A streaming pipeline costs money every hour of
  the month, while a daily batch load costs almost nothing. We stream only the data
  that must be live (shipment events) and batch the rest.
- **Freshness:** 1 hour is a relaxed target. Rate and schedule files only change once a
  day, so streaming them would not make the data any fresher.
- **Reliability:** the per-lane on-time rate is a daily measurement and fits the batch
  path. What must be live is the early warning when a vessel slips, so store
  planners can react before opening day. That stays on the live path.

## Consequences
- **Cost:** batch path close to $0 (BigQuery load jobs are free; storage and queries
  cost cents at these volumes). The live path is the main cost: one small streaming job and
  Pub/Sub. To be checked against the $45 budget with the pricing calculator.
- **Freshness:** live path within minutes, well inside the 1-hour target; batch views
  are up to one day old, which is acceptable for rates and reliability reports.
- **Complexity:** two pipelines to build, run and monitor instead of one.
- **What gets harder:** the same logic (for example "on time = no more than 24 h late")
  exists in two places and must stay identical, or the live and batch numbers will
  disagree. If Nordic Home later needs the reliability numbers live, we would need to
  revisit this decision (a new ADR).

## Update 2026-12-16
The course raised Nordic Home's budget from $45 to $90 a month (`project/shippers.md`). The decision stands: a streaming pipeline around the clock still costs more than the whole budget for one shipper (`docs/cost-estimate.md`), so the batch path stays cheap and only the data that must be live streams.
