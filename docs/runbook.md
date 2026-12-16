# Runbook

What to do when something fires, without asking me. Project `cc-praveen`, region `europe-west3`.

## Alert: "Air events are waiting too long"

The oldest unread event on `air-events-dataflow` is older than 45 minutes. Nordic Home's ops view must be at most 1 hour behind, so there are about 15 minutes before the target breaks.

1. **Is the Dataflow job running?**
   `gcloud dataflow jobs list --region europe-west3 --status=active`
   - Nothing listed: start it. In `sessions/07-dataflow/starter/pipeline`: `source ~/beam/bin/activate && ./run-on-dataflow.sh --enable_artifact_caching`. Check first that the GKE node is up (`kubectl -n kafka get pods`), because the job also reads Kafka.
   - Listed: open it in the console, check **Logs** for errors and **System lag**. A parse error on every message usually means a new schema version: look in the dead-letter subscription.
2. **Is it a test or old events?** If the backlog is old messages nobody needs, `gcloud pubsub subscriptions seek air-events-dataflow --time=$(date -u +%Y-%m-%dT%H:%M:%SZ)` clears it. Only do this when you are sure: the events are skipped, not processed.
3. The incident closes by itself a few minutes after the backlog is gone.

## Email: budget at 50%, 90% or "100% expected"

1. Billing → Reports, project `cc-praveen`, group by **Service**, credits unticked.
2. Usual causes: a Dataflow job left running, a Dataproc cluster not deleted, the GKE node left at 1.
3. Switch off what isn't needed: see "Switch it off" in the README.

## Kafka broker down

1. `kubectl -n kafka get pods`: a `freight-dual-N` pod not Running.
2. Strimzi restarts it; producers keep writing because `min.insync.replicas=2` needs only two brokers.
3. If two brokers are down, writes stop: check the node with `kubectl get nodes` and bring the node pool back to 1 in `sessions/04-docker-and-kubernetes-on-gke/starter` with `terraform apply`.
