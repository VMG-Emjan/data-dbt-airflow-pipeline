# Run it locally

[← Back to README](../README.md)

## Run it locally

Requires Python 3.11+.

```bash
# dbt environment
python -m venv .venv
.venv/bin/pip install -r requirements-dbt.txt      # Windows: .venv\Scripts\pip

# build and test the warehouse
dbt seed --project-dir . --profiles-dir .
dbt run  --project-dir . --profiles-dir .
dbt test --project-dir . --profiles-dir .
dbt docs generate --project-dir . --profiles-dir .

# query the result
python scripts/query_warehouse.py
```

Airflow does not run natively on Windows; the DAG import tests run on Linux (locally or in CI):

```bash
pip install -r requirements-airflow.txt \
  -c https://raw.githubusercontent.com/apache/airflow/constraints-3.3.0/constraints-3.11.txt
pytest tests_dag/ -v
```


## Sample output

`python scripts/query_warehouse.py` after a build:

```
=== Monthly revenue report (rpt_monthly_revenue) ===
┌─────────────────────┬─────────────┬───────────────┬─────────────────┐
│    revenue_month    │ order_count │ total_revenue │ avg_order_value │
├─────────────────────┼─────────────┼───────────────┼─────────────────┤
│ 2025-02-01 00:00:00 │           4 │         276.5 │           69.13 │
│ 2025-03-01 00:00:00 │           5 │         578.0 │           115.6 │
│ 2025-04-01 00:00:00 │           5 │         504.0 │           100.8 │
│ 2025-05-01 00:00:00 │           4 │         532.0 │           133.0 │
│ 2025-06-01 00:00:00 │           3 │         166.0 │           55.33 │
└─────────────────────┴─────────────┴───────────────┴─────────────────┘

=== Top 5 customers by lifetime value (dim_customers) ===
┌─────────────┬──────────────┬─────────┬─────────────┬────────────────┐
│ customer_id │  full_name   │ country │ order_count │ lifetime_value │
├─────────────┼──────────────┼─────────┼─────────────┼────────────────┤
│           2 │ Burak Yilmaz │ TR      │           2 │          339.0 │
│          15 │ Omar Ali     │ UK      │           1 │          250.0 │
└─────────────┴──────────────┴─────────┴─────────────┴────────────────┘
```
