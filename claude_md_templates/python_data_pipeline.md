# [Project Name]

Python data pipeline / ETL project.

## Stack
- Python [version]
- Orchestrator: [Airflow / Prefect / none]
- Target warehouse: [Snowflake / Databricks / other]

## Directory layout

```
src/
  pipelines/       one file per pipeline or domain
  transforms/      reusable transformation logic
  utils/           shared helpers (connections, logging, etc.)
tests/
  unit/
  integration/
config/
  settings.py      environment-aware config (reads from env vars)
requirements.txt
pyproject.toml
```

## How to run

```bash
python -m src.pipelines.my_pipeline   # run a pipeline
pytest tests/unit                     # unit tests
pytest tests/integration              # integration tests (needs real connections)
```

## Conventions
- Config via environment variables, never hardcoded credentials
- Use context managers for all DB connections
- Log to stdout; structured JSON preferred for prod
- Raise exceptions early; don't silently swallow errors
- Type hints on all public functions

## Ignore
- `__pycache__/`
- `*.pyc`
- `.env`
- `venv/`
- `.venv/`
