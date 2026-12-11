# Session 2 workshop: my answers

Launch data: October 2026, default seed (14,136 rates, 1,261 schedules, 1,140 bookings).

## Step 5: dry-run and compare

| Query | `rates_unpartitioned` | `rates` (partitioned) | Ratio |
|---|---|---|---|
| `trade_lane, rate_usd` | 576,228 bytes | 18,588 bytes (upper bound) | **31×** |
| `SELECT *` | 1,576,784 bytes | 50,864 bytes (upper bound) | **31×** |

- The partitioned table scans **31× fewer bytes**: a filter on `rate_date` reads only the 15 October partition, 1 of October's 31 days.
- With `SELECT *`, both queries read about **2.7× more bytes**: BigQuery stores data by column and charges for every column it reads.
- "Upper bound": `rates` is also clustered, and BigQuery can't predict that saving in advance.
- Lesson: filter on the partition column, and select only the columns you need.

## Checkpoint

### 1. Spend per trade lane, October

```sql
SELECT trade_lane, ROUND(SUM(total_cost_usd), 2) AS total_spend_usd
FROM freight.bookings
WHERE booking_date BETWEEN '2026-10-01' AND '2026-10-31'
GROUP BY trade_lane
ORDER BY total_spend_usd DESC;
```

| trade_lane | total_spend_usd |
|---|---|
| Asia-North Europe | 2,728,168.62 |
| Transatlantic | 2,570,552.11 |
| Transpacific | 2,507,620.44 |
| Asia-Europe | 1,496,974.96 |
| Asia-Mediterranean | 698,134.23 |
| North Europe-Asia | 355,246.04 |
| Middle East-Europe | 284,223.00 |

Highest: **Asia-North Europe** (about $2.73M). The top three lanes make up about 74% of all spend.

### 2. Cheapest average spot rate, 40HC, Asia-North Europe, October

```sql
SELECT carrier_code, carrier_name, ROUND(AVG(rate_usd), 2) AS avg_spot_rate_usd
FROM freight.rates
WHERE mode = 'OCEAN'
  AND contract_type = 'spot'
  AND equipment = '40HC'
  AND trade_lane = 'Asia-North Europe'
  AND rate_date BETWEEN '2026-10-01' AND '2026-10-31'
GROUP BY carrier_code, carrier_name
ORDER BY avg_spot_rate_usd;
```

| carrier_code | carrier_name | avg_spot_rate_usd |
|---|---|---|
| ATL | Atlas Ocean | 2,262.19 |
| BLC | Blue Crest Shipping | 2,326.54 |
| ORS | Orion Sea Freight | 2,404.25 |
| NWL | Northwind Lines | 2,454.41 |
| KST | Kestrel Maritime | 2,502.63 |
| HRZ | Horizon Container Line | 2,644.35 |

Cheapest: **ATL (Atlas Ocean)** at $2,262.19. HRZ is about 17% ($382) more per container.

### 3. Share of ocean sailings no more than 24 hours late

```sql
SELECT
  carrier_code,
  COUNT(*) AS sailings,
  ROUND(100 * COUNTIF(DATETIME_DIFF(actual_arrival, planned_arrival, HOUR) <= 24) / COUNT(*), 1) AS pct_on_time
FROM freight.schedules
WHERE mode = 'OCEAN'
GROUP BY carrier_code
ORDER BY pct_on_time DESC;
```

| carrier_code | sailings | pct_on_time |
|---|---|---|
| HRZ | 45 | 75.6 |
| ORS | 45 | 57.8 |
| BLC | 45 | 55.6 |
| KST | 42 | 54.8 |
| NWL | 44 | 50.0 |
| ATL | 48 | 35.4 |

Most reliable: **HRZ** (75.6%). Least: **ATL** (35.4%).

### What I would tell a shipper

The cheapest carrier is the least reliable. ATL has the lowest 40HC spot rate on Asia-North Europe ($2,262) but only 35% of its sailings arrive within 24 hours of schedule. HRZ costs about 17% more ($2,644) but is on time 76% of the time. Choose based on what a delay costs you:

- **Time-critical cargo:** HRZ. A late container can cost far more than the $382 saved.
- **Cargo that can wait:** ATL saves money, but plan for delays.
- **Middle option:** ORS or BLC cost only 3–6% more than ATL and are much more reliable (56–58%).

Caveat: Q2 covers only Asia-North Europe, while Q3 covers all lanes. For a stricter comparison, add `AND trade_lane = 'Asia-North Europe'` to Q3.
