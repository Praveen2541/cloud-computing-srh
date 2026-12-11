# Metrics: delay per lane

Launch customer: **SHP02 · Nordic Home** (focus: reliability, ocean only)
Targets: freshness 1 hour · reliability **75% on time on every lane** · budget $45 per month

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
