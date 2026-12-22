# Hi, I'm Shrouk Saad 👋

**Data Engineer / Analytics Engineer** · SQL · dbt · Snowflake · Python · Power BI · Git
Paris region, open to **100% remote** roles (permanent or freelance).

About six years in data and BI (work-study included): contributed to a SQL to Snowflake migration
with dbt (versioned models, dbt tests for uniqueness, non-nullity and freshness, daily and monthly
validations), data integration with Alteryx, and Power BI reporting.

## Portfolio: three projects on real open data

Every number below is produced by the code in the repository and can be re-run by anyone, for free.

| Project | What it shows | Headline numbers |
|---|---|---|
| [**Ile-de-France property prices**](https://github.com/shrouk-saad/dvf-idf-dbt-analytics) · [live dashboard](https://shrouk-saad.github.io/dvf-idf-dbt-analytics/) | Analytics engineering with dbt on **DuckDB and Snowflake** (same models, results cross-checked): raw → staging → intermediate → marts, documented grain, tests, docs, CI, KPI dashboard, **Power BI report** (star schema, DAX) reconciled with the dbt marts | 2.43 M raw lines → 998 K transactions → 661 K comparable sales · 37 dbt data tests + 3 dbt unit tests · full build in 32 s · 80/80 dbt KPI rows recomputed exactly in DAX |
| [**NYC taxi data quality**](https://github.com/shrouk-saad/nyc-taxi-data-quality) | Data quality and reconciliation: 16 row checks, quarantine, source-vs-target controls to the cent | 9.55 M rows checked in 17 s · 9 pytest tests, end-to-end run tested · 814 K rows quarantined with reasons · 5/5 reconciliation controls |
| [**Electricity data ingestion**](https://github.com/shrouk-saad/eco2mix-incremental-ingestion) | Python ingestion from a public API, orchestrated with **Apache Airflow**: watermark, lookback, idempotent upsert, data quality gate, audit trail | 4,704 rows initial load · re-runs fetch 5% and change 0 rows · 14 pytest tests + 3 DAG tests · Airflow DAG run end to end in CI |

## Skill → where to see it in my code

| Skill | Where to look |
|---|---|
| **SQL and data modelling** (staging → intermediate → marts, documented grain) | [`models/`](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/tree/main/models) · [`fct_residential_sales.sql`](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/blob/main/models/marts/fct_residential_sales.sql) |
| **dbt** (tests, sources and freshness, macros, docs) | [`_marts.yml`](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/blob/main/models/marts/_marts.yml) · [`_sources.yml`](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/blob/main/models/staging/_sources.yml) · [`macros/`](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/tree/main/macros) · [dbt docs](https://shrouk-saad.github.io/dvf-idf-dbt-analytics/dbt-docs/) |
| **Snowflake** (dedicated role, key-pair user, stage + `COPY INTO`) | [`snowflake_setup.sql`](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/blob/main/scripts/snowflake_setup.sql) · [`load_snowflake.py`](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/blob/main/scripts/load_snowflake.py) · [`profiles.yml`](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/blob/main/profiles.yml) |
| **Power BI** (star schema, DAX measures, reconciliation page) | [`SemanticModel/`](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/tree/main/powerbi/DVF%20Ile-de-France.SemanticModel/definition) · [screenshots](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/tree/main/powerbi/screenshots) |
| **Data quality and reconciliation** | [`checks.py`](https://github.com/shrouk-saad/nyc-taxi-data-quality/blob/main/dq/checks.py) · [`pipeline.py`](https://github.com/shrouk-saad/nyc-taxi-data-quality/blob/main/dq/pipeline.py) · [report](https://github.com/shrouk-saad/nyc-taxi-data-quality/blob/main/reports/data_quality_report.md) |
| **Python ingestion** (incremental watermark, idempotent upsert, audit) | [`pipeline.py`](https://github.com/shrouk-saad/eco2mix-incremental-ingestion/blob/main/ingest/pipeline.py) · [`store.py`](https://github.com/shrouk-saad/eco2mix-incremental-ingestion/blob/main/ingest/store.py) · [`quality.py`](https://github.com/shrouk-saad/eco2mix-incremental-ingestion/blob/main/ingest/quality.py) |
| **Apache Airflow** (DAG, retries, data quality gate) | [`eco2mix_incremental.py`](https://github.com/shrouk-saad/eco2mix-incremental-ingestion/blob/main/dags/eco2mix_incremental.py) · [`test_dag.py`](https://github.com/shrouk-saad/eco2mix-incremental-ingestion/blob/main/tests/test_dag.py) |
| **Testing** (dbt unit and data tests, pytest, coverage gate) | [`tests/`](https://github.com/shrouk-saad/eco2mix-incremental-ingestion/tree/main/tests) · [`test_pipeline.py`](https://github.com/shrouk-saad/nyc-taxi-data-quality/blob/main/tests/test_pipeline.py) · [`test_run.py`](https://github.com/shrouk-saad/nyc-taxi-data-quality/blob/main/tests/test_run.py) · [dbt unit tests](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/blob/main/models/_unit_tests.yml) |
| **CI/CD** (GitHub Actions: ruff lint, tests, coverage floor, GitHub Pages deployment) | [dbt build and deploy](https://github.com/shrouk-saad/dvf-idf-dbt-analytics/blob/main/.github/workflows/ci.yml) · [data quality](https://github.com/shrouk-saad/nyc-taxi-data-quality/blob/main/.github/workflows/ci.yml) · [scheduled ingestion](https://github.com/shrouk-saad/eco2mix-incremental-ingestion/blob/main/.github/workflows/ingest.yml) |

## Toolbox

`SQL` `dbt` `Snowflake` `DuckDB` `Python` `Apache Airflow` `pandas` `pytest` `Power BI` `Alteryx` `Git` `GitHub Actions`

## Contact

[LinkedIn](https://www.linkedin.com/in/s-shrouk/) · [Malt (freelance missions)](https://www.malt.fr/profile/shrouksaad1)
