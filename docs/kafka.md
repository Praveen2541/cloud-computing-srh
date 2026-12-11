# Kafka on GKE

Session 5. Strimzi 1.3.0, Kafka 4.3.1, 3 brokers (each also a controller), topic `ocean-events`:
3 partitions, replication factor 3, `min.insync.replicas=2`, retention 30 days.
Producer: `generator:v2`, ocean events, key = shipment ID.

## Topic while broker 1 was down

```
Topic: ocean-events	TopicId: Zsbz3WbZR4KbVrOrzD4qtA	PartitionCount: 3	ReplicationFactor: 3	Configs: min.insync.replicas=2,retention.ms=2592000000
	Topic: ocean-events	Partition: 0	Leader: 0	Replicas: 0,1,2	Isr: 0,2	Elr: 	LastKnownElr: 
	Topic: ocean-events	Partition: 1	Leader: 2	Replicas: 1,2,0	Isr: 2,0	Elr: 	LastKnownElr: 
	Topic: ocean-events	Partition: 2	Leader: 2	Replicas: 2,0,1	Isr: 2,0	Elr: 	LastKnownElr: 
```

Before the failure every partition had `Isr` 0,1,2 and partition 1 was led by broker 1.

## Consumer group `ops-dashboard` before the reset

```

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID     HOST            CLIENT-ID
ops-dashboard   ocean-events    0          0               109             109             -               -               -
ops-dashboard   ocean-events    1          0               90              90              -               -               -
ops-dashboard   ocean-events    2          50              65              15              -               -               -
```

## Consumer group `ops-dashboard` after `--reset-offsets --to-earliest`

```

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID     HOST            CLIENT-ID
ops-dashboard   ocean-events    0          0               205             205             -               -               -
ops-dashboard   ocean-events    1          0               227             227             -               -               -
ops-dashboard   ocean-events    2          0               253             253             -               -               -
```

## Which partition did my shipment land on, and why?

I followed `LIVE-SHP02-a77104-000019` (Nordic Home, SGSIN → BEANR, carrier NWL). All seven of
its events (BOOKED, GATE_IN, LOADED, DEPARTED, ARRIVED, DISCHARGED, GATE_OUT) landed on
**partition 2**, in that order. The producer uses the shipment ID as the message key, and
Kafka picks the partition from a hash of the key, so every event with the same key goes to
the same partition. Kafka only guarantees order within a partition, so this keeps one
shipment's events in order; across partitions there is no order.

## What happened when the broker died, and why didn't the producer fail?

When I deleted `freight-dual-1`, broker 1 dropped out of the `Isr` of all three partitions,
and partition 1, which broker 1 had led, got a new leader (broker 2) automatically. The
producer kept writing the whole time (its log went from 380 to 460 events sent). Every
partition has 3 replicas and a write only needs 2 in-sync copies (`min.insync.replicas=2`),
so with one broker down writes were still accepted. About a minute later Strimzi had
restarted the broker on its old disk; it caught up and rejoined the `Isr` (0,1,2 again),
with no data lost and no manual restart.

## Producer log while broker 1 was down

```
kafka sink: 380 events sent to ocean-events
kafka sink: 400 events sent to ocean-events
kafka sink: 420 events sent to ocean-events
kafka sink: 440 events sent to ocean-events
kafka sink: 460 events sent to ocean-events
```
