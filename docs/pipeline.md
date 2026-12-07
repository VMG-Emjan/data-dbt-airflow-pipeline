# Pipeline and CI

[← Back to README](../README.md)

## Stack

| Layer | Tool | Cost |
|---|---|---|
| Transformation | dbt Core 1.11 | free (OSS) |
| Warehouse | DuckDB (file-based) | free (OSS) |
| Orchestration | Apache Airflow 3.3 (DAG validated in CI) | free (OSS) |
| CI | GitHub Actions (public repo) | free |


## Pipeline

```mermaid
graph LR
    seeds[/"seeds/ (raw CSVs)"/] --> stg_customers & stg_orders & stg_payments
    stg_orders --> fct_orders
    stg_payments --> fct_orders
    stg_customers --> dim_customers
    fct_orders --> dim_customers
    fct_orders --> rpt_monthly_revenue
```

- **Staging** (`models/staging/`): typed, renamed views over the raw seeds.
- **Marts** (`models/marts/`): `fct_orders` (orders + payment totals), `dim_customers` (order history aggregates, lifetime value), `rpt_monthly_revenue` (monthly report).
- **Tests**: 22 dbt tests — `unique`, `not_null`, `accepted_values`, `relationships`, plus a singular test (`tests/assert_no_negative_order_totals.sql`).
- **Orchestration**: `dags/dbt_pipeline_dag.py` defines a linear Airflow DAG `dbt_seed → dbt_run → dbt_test → dbt_docs_generate`. CI validates the DAG imports cleanly and has the expected task order (`tests_dag/`).


## CI

Three independent jobs on every push and pull request:

1. **dbt build** — installs `dbt-duckdb`, runs `dbt seed / run / test / docs generate`, queries the built warehouse as a smoke test, and uploads the dbt docs (`index.html`, `catalog.json`, `manifest.json`) as an artifact.
2. **Airflow DAG validation** — installs Airflow 3.3 with the official constraints file (kept in a separate environment from dbt to avoid dependency conflicts) and runs `pytest` DagBag import tests.
3. **Lint** — `ruff check` over all Python.

## Original introduction

A small, fully working analytics pipeline built with **dbt Core**, **Apache Airflow 3** and **DuckDB**, validated end-to-end by **GitHub Actions**. Everything runs on free, open-source tooling — no dbt Cloud, no managed Airflow, no paid warehouse, no API keys.

The goal is not a production system. It is a compact, verifiable demonstration of standard data engineering practice: layered models, data tests, orchestration, docs and CI.
