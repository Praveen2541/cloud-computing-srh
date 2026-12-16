# ADR 002: One shared dataset with row-level security, not a dataset or project per shipper

## Status
Proposed

Date: 2026-12-16

## Context
The evolution brief turns the platform into a product for 25 shippers (requirement 1). Each shipper may see only its own shipments, rates and results, including in shared tables and dashboards; any shipper can leave and have all its data deleted within 30 days; onboarding the 25th must be routine. The average cost per shipper must stay under half of Nordic Home's budget: $45 a month.

Today everything is in one `freight` dataset, every event already carries `shipper_id` (the generator's bookings use SHP01–SHP07), and the raw archive is one flat prefix that has never been changed or deleted. Event volume is small: 43,483 events in the session 9 bronze table, so 4× is still well under a gigabyte a day.

## Options considered
1. **One project per shipper:** the strongest isolation and a per-shipper bill for free, but 25 copies of Pub/Sub, Dataflow and the pipeline. Dataflow alone is about $135 a month per copy, so $3,000+ in total: far over budget. Every change has to be rolled out 25 times.
2. **One shared pipeline, one BigQuery dataset per shipper:** the pipeline routes each event to `freight_shp02`, `freight_shp03`, and so on. Clear isolation and easy deletion (drop the dataset), but the benchmark needs to read all 25 datasets, every schema change is applied 25 times, and the pipeline needs one sink per shipper.
3. **One shared pipeline and dataset, `shipper_id` on every row, BigQuery row-level access policies plus one authorized view per shipper:** one copy of everything; isolation is enforced by BigQuery, not by the application; the benchmark is a normal query over one table.

## Decision
We chose **option 3**. Tables are partitioned by date and **clustered by `shipper_id`**, so a shipper's queries and its deletion only touch its own blocks. Every shipper reads through its own authorized view and service account; a row access policy (`FILTER USING (shipper_id = "SHP02")`) is the second lock, so even a wrong query on the base table returns nothing from another shipper. The raw archive moves to `gs://<project>-raw/shipper=SHPxx/date=YYYY-MM-DD/`.

Onboarding is one Terraform module call (`module "shipper" { id = "SHP26" }`): service account, row access policy, view, API key. It runs through the CD pipeline in about 15 minutes. Offboarding is a script: delete the archive prefix, `DELETE FROM ... WHERE shipper_id = "SHPxx"` on each table, delete its scorecards and the module. BigQuery time travel (7 days) and fail-safe (7 days) mean the data is fully gone in 14 days, inside the 30-day limit.

## Consequences
- **Cost:** no extra running cost: policies and views are free. Shared parts are split 25 ways (about $14 per shipper in total, see `docs/cost-estimate.md`), well under $45.
- **Freshness:** unchanged. Nordic Home still gets the ops view within minutes (Dataflow lag was 32 s in session 7), against a 1-hour target.
- **Complexity:** every new table must get `shipper_id`, the clustering and a row access policy; CI checks that no table is created without one. Deletion scripts need testing in staging.
- **What gets harder:** a mistake in a policy or view is a data leak for everyone at once, so policies live in Terraform, reviewed in pull requests, with a test that queries as SHP02 and expects zero rows from SHP03. A shipper that later demands physical isolation would need option 2 just for them.
