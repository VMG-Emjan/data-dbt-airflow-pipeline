# Proof checklist, cost and layout

[← Back to README](../README.md)

## Proof checklist

- [x] `dbt seed` — 3 seeds loaded into DuckDB
- [x] `dbt run` — 6 models built (3 staging views, 3 mart tables)
- [x] `dbt test` — 22/22 tests pass
- [x] `dbt docs generate` — catalog + docs site produced (CI artifact)
- [x] Airflow DAG imports cleanly, correct task order, retries configured
- [x] Green GitHub Actions run (dbt build + DAG validation + lint)
- [x] Zero cost: no cloud services, no secrets, no API keys


## Cost note

This is a free / open-source proof by design. DuckDB replaces a paid warehouse; the same dbt project structure ports to Snowflake, BigQuery or Redshift by swapping the profile. Airflow is validated via CI DAG tests rather than a permanently deployed scheduler.


## Layout

```
├── dags/                 # Airflow DAG (dbt orchestration)
├── models/
│   ├── staging/          # views over raw seeds + schema tests
│   └── marts/            # fact / dimension / report tables + tests
├── seeds/                # raw CSV inputs
├── tests/                # singular dbt tests
├── tests_dag/            # pytest DagBag validation
├── scripts/              # warehouse smoke-test query
├── .github/workflows/    # CI pipeline
├── dbt_project.yml
├── profiles.yml          # DuckDB profile (no secrets)
├── requirements-dbt.txt
└── requirements-airflow.txt
```
