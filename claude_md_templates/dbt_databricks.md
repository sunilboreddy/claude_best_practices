# [Project Name]

dbt project targeting Databricks (Delta Lake).

## Warehouse
Databricks SQL / Delta Lake. Always write SQL optimised for Databricks. Use Spark SQL native functions where available. Prefer Delta-native operations (`MERGE INTO`, `OPTIMIZE`, `ZORDER`) over generic equivalents.

## Directory layout

```
models/
  staging/       stg_<source>__<entity>.sql
  intermediate/  int_<entity>__<verb>.sql
  marts/         fct_<entity>.sql / dim_<entity>.sql
tests/
macros/
seeds/
dbt_project.yml
profiles.yml     (local only, not committed)
```

## How to run

```bash
dbt run
dbt run -s staging
dbt test
dbt run -s +fct_orders
dbt compile -s my_model
```

## Naming conventions
- Staging: `stg_<source>__<entity>`
- Intermediate: `int_<entity>__<verb>`
- Facts: `fct_<entity>`
- Dimensions: `dim_<entity>`

## Databricks-specific notes
- Models materialise as Delta tables by default
- Use `OPTIMIZE` + `ZORDER BY` for frequently filtered columns
- Use `VACUUM` to clean up old Delta versions (default retention 7 days)
- Incremental models: prefer `merge` strategy with a unique key
- Use Unity Catalog three-part names: `catalog.schema.table`
- Avoid `SELECT *` in production models — column pruning matters for performance

## Ignore
- `target/`
- `.dbt/`
- `logs/`
- `dbt_packages/`
