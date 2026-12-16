# Pub/Sub: air events

Session 6. Airlines call a webhook on App Engine, which publishes to the Pub/Sub topic
`air-events`; a BigQuery subscription writes every message into `freight.air_events_raw`.

## Webhook URL

```
https://cc-praveen.ey.r.appspot.com
```

## Response to the bad (OCEAN) request

```
HTTP/2 400 
{"error":"mode must be AIR: ocean events go to Kafka, not this webhook"}
```

The webhook rejects any event whose `mode` is not `AIR`, because ocean events belong on Kafka.

## Duplicates (step 6)

```
+----------+--------------------+-----------------+
| messages | pubsub_message_ids | distinct_events |
+----------+--------------------+-----------------+
|      564 |                564 |             545 |
+----------+--------------------+-----------------+
```

564 messages with 564 different Pub/Sub message IDs, but only 545 different `event_id`s:
19 duplicates. Pub/Sub gives every message its own ID, so it cannot tell that two messages
carry the same event, and it may also redeliver a message itself (at-least-once delivery).
Whatever reads this stream must deduplicate on `event_id`, so processing is idempotent.

## Pub/Sub or Kafka for my launch customer's air events?

My launch customer, Nordic Home (SHP02), ships by ocean only, so it sends no air events
today; its events go through Kafka. For the platform's air events I would keep Pub/Sub.
**Cost:** App Engine and Pub/Sub scale to zero and charge per message, which fits Nordic
Home's $90-per-month budget far better than more Kafka brokers running all the time.
**Effort:** Google runs it, and the BigQuery subscription loads the table with no code.
**Ordering:** the shipment ID as ordering key keeps each shipment's events in order, like
a Kafka key. **Replay:** weaker than Kafka: only 7 days, and only because retention was set
up in advance; if Nordic Home ever adds air freight and needs long replays, I would revisit this.
