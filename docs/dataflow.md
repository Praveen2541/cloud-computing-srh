# Dataflow: the speed layer

Session 7. One Apache Beam pipeline on Dataflow (job `freight-live`, one e2-standard-2 worker).
My finished transforms are in `docs/transforms.py`.

## What the pipeline does, box by box

1. **Read:** ocean events from Kafka (topic `ocean-events`, through the VPC listener) and air
   events from Pub/Sub (subscription `air-events-dataflow`), merged into one stream of raw messages.
2. **Archive:** every raw message, exactly as it arrived, is written to files in
   `gs://cc-praveen-raw/events/`, per 5 minutes of arrival. Broken lines and duplicates included,
   so nothing is ever lost and later jobs can reprocess it.
3. **Parse:** each message becomes an event, or is dropped if it is broken JSON, not an object,
   missing a required field or has an unknown event type (TODO 1), so one bad message can't stall the stream.
4. **Dedupe:** events are keyed by `event_id` (TODO 3) and the first copy is kept; repeats seen
   within 10 minutes are dropped.
5. **Event time:** each event is stamped with its own `event_time` (TODO 2), not the time it
   reached the pipeline, so windows reflect when things really happened.
6. **live_events:** every good event, once, is written to BigQuery; the `live_status` view picks
   each shipment's latest event for the ops view.
7. **Departures per port:** DEPARTED events are counted per port in 5-minute event-time windows
   and written to `departures_by_port` once the watermark passes the end of each window.

## Freshness: target vs measured

Nordic Home's freshness target is **1 hour** (3600 seconds). I measured
`seconds_behind = 32` seconds on `live_events`, far inside the target. Data freshness on the
job's metrics tracks this number, because both compare each event's own time with now;
system latency only counts the time spent inside the pipeline.

## One thing I would change for Nordic Home

I would not run this pipeline as an always-on streaming job for Nordic Home. Its freshness
target is 1 hour and its budget is $90 per month, while a streaming worker bills every hour of
the month and would use up the budget on its own. Running the same Beam pipeline as a batch job
every 15 to 30 minutes over the archive and the Kafka log would still meet the 1-hour target at
a fraction of the cost, which fits ADR 001 (Lambda, stream only what must be live). The one part
that must be fast is the delay alert for store planners, and that could read `live_status` on a schedule.
