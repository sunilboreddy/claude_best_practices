# [Project Name]

dbt project targeting Snowflake.

## Warehouse
Snowflake. Always write SQL optimised for Snowflake. Use native Snowflake functions over generic SQL equivalents (e.g. `FLATTEN`, `OBJECT_CONSTRUCT`, `QUALIFY`, `ILIKE`, window functions with `QUALIFY`).

## Directory layout

```
models/
  staging/     stg_<source>__<entity>.sql  — raw source cleaning, 1:1 with source tables
  intermediate/ int_<entity>__<verb>.sql   — joins, business logic
  marts/       fct_<entity>.sql / dim_<entity>.sql — final consumption layer
tests/
macros/
seeds/
snapshots/
dbt_project.yml
profiles.yml        (local only, not committed)
```

## How to run

```bash
dbt run                        # run all models
dbt run -s staging             # run a specific directory
dbt test                       # run all tests
dbt run -s +fct_orders         # run a model and all its upstream deps
dbt compile -s my_model        # inspect compiled SQL without running
```

## Naming conventions
- Staging: `stg_<source>__<entity>` (double underscore separates source from entity)
- Intermediate: `int_<entity>__<verb>` (e.g. `int_orders__joined`)
- Facts: `fct_<entity>`
- Dimensions: `dim_<entity>`
- Snapshots: `<entity>_snapshot`

## Snowflake-specific notes
- Default warehouse/database/schema are set in `profiles.yml`
- Use `{{ target.schema }}` for dynamic schema references in macros
- Prefer `MERGE` over `DELETE + INSERT` for incremental models
- Use `COPY INTO` for bulk loads from stage
- Clustering keys: only add when query patterns clearly benefit

## Ignore
- `target/`
- `.dbt/`
- `logs/`
- `dbt_packages/`
