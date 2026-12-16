# Metrics: delay per lane

Launch customer: **SHP02 · Nordic Home** (focus: reliability, ocean only)
Targets: freshness 1 hour · reliability **75% on time on every lane** · budget $90 per month

Data: October 2026 bookings joined to schedules on `schedule_id`
(`sessions/03-batch-streams-and-architecture-patterns/starter/delay_per_lane.sql`).
On time = arrived no more than 24 hours after the planned arrival. Bookings whose
sailing departs after October drop out of the join.

## Delay and on-time rate per lane

| Lane | Trade lane | Shipments | Avg delay (h) | On time | Target | Meets target? |
|---|---|---|---|---|---|---|
| KRPUS → USLGB | Transpacific | 35 | 55.5 | 45.7% | 75% | ❌ No |
| NLRTM → USHOU | Transatlantic | 38 | 42.3 | 63.2% | 75% | ❌ No |
| DEHAM → USNYC | Transatlantic | 30 | 53.8 | 63.3% | 75% | ❌ No |
| SGSIN → BEANR | Asia-North Europe | 28 | 6.6 | 100.0% | 75% | ✅ Yes |

**3 of 4 lanes miss the 75% target.** Only Singapore → Antwerp meets it.

## Which carriers serve the failing lanes

| Lane | Carrier | Shipments | On time |
|---|---|---|---|
| KRPUS → USLGB | HRZ | 21 | 61.9% |
| KRPUS → USLGB | NWL | 9 | 0.0% |
| KRPUS → USLGB | KST | 3 | 66.7% |
| KRPUS → USLGB | BLC | 1 | 0.0% |
| KRPUS → USLGB | ORS | 1 | 100.0% |
| NLRTM → USHOU | HRZ | 22 | 77.3% |
| NLRTM → USHOU | NWL | 6 | 66.7% |
| NLRTM → USHOU | ORS | 4 | 0.0% |
| NLRTM → USHOU | BLC | 3 | 66.7% |
| NLRTM → USHOU | KST | 2 | 50.0% |
| NLRTM → USHOU | ATL | 1 | 0.0% |
| DEHAM → USNYC | HRZ | 16 | 50.0% |
| DEHAM → USNYC | KST | 6 | 50.0% |
| DEHAM → USNYC | NWL | 5 | 100.0% |
| DEHAM → USNYC | BLC | 2 | 100.0% |
| DEHAM → USNYC | ATL | 1 | 100.0% |

## What this means

- Nordic Home already books mostly HRZ, the most reliable ocean carrier overall,
  yet HRZ is only 50–62% on time on the Transpacific and DEHAM → USNYC lanes.
- NWL on KRPUS → USLGB was never on time (0 of 9): the main drag on that lane.
- Average delays on the failing lanes are 42–56 hours, so store-opening plans
  need about two days of buffer, or early warning when a vessel slips.
- Some carrier/lane pairs have only 1–9 shipments: treat them as signals, not proof.

## Against Nordic Home's targets (all measured in cc-praveen)

| Target | Measured | How I measured it | Result |
|---|---|---|---|
| **Freshness:** ops view at most 1 hour behind | **32 s** behind | `seconds_behind` on `live_events` while the Dataflow job `freight-live` ran (session 7, `docs/dataflow.md`) | ✅ Met, about 1% of the allowance |
| **Reliability:** 75% on time on every lane | KRPUS → USLGB **45.7%**, NLRTM → USHOU **63.2%**, DEHAM → USNYC **63.3%**, SGSIN → BEANR **100%** | October bookings joined to schedules, on time = ≤ 24 h late (`delay_per_lane.sql`, table above) | ❌ 3 of 4 lanes miss it |
| **Reliability, live data:** on-time share per carrier | HRZ **100%**, NWL 75–94%, KST 57–80%, ORS 43–70%, BLC 32–42%, ATL **15–20%** (11–16 Dec) | `reliability.sql` over the live events, batch and replay (`docs/lambda-vs-kappa.md`) | Carrier choice decides the lane |
| **Budget:** $90 a month | **~$340** a month if everything ran 24/7 at list price; €12.76 real cost for the workshops | Billing → Reports, credits excluded, plus a 730-hour estimate (`docs/cost-estimate.md`) | ❌ Over by about $250 |
| **Staying fresh:** I hear before the target breaks | Alert at **45 min**; test email arrived **~6 min** after a test event | Session 10 drill with a 3-minute threshold | ✅ Works |

**What I'd change for the misses.** Reliability is a carrier problem, not a platform one: the platform can't make ships faster, but it shows Nordic Home which carriers sink each lane (ATL and BLC on most days) and, in the redesign, predicts each container's arrival so planners get warning (ADR 004). The budget miss comes from running Kafka on GKE and an always-on Dataflow worker for one shipper: dropping Kafka for Pub/Sub saves about $195 a month (ADR 003), and sharing the platform across 25 shippers brings it to about $14 per shipper (`docs/cost-estimate.md`).
