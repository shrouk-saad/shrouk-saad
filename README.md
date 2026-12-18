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
| [**Ile-de-France property prices**](https://github.com/shrouk-saad/dvf-idf-dbt-analytics) · [live dashboard](https://shrouk-saad.github.io/dvf-idf-dbt-analytics/) | Analytics engineering with dbt on **DuckDB and Snowflake** (same models, results cross-checked): raw → staging → intermediate → marts, documented grain, tests, docs, CI, KPI dashboard, **Power BI report** (star schema, DAX) reconciled with the dbt marts | 2.43 M raw lines → 998 K transactions → 661 K comparable sales · 37 dbt tests · full build in 32 s · 80/80 dbt KPI rows recomputed exactly in DAX |
| [**NYC taxi data quality**](https://github.com/shrouk-saad/nyc-taxi-data-quality) | Data quality and reconciliation: 16 row checks, quarantine, source-vs-target controls to the cent | 9.55 M rows checked in 17 s · 814 K rows quarantined with reasons · 5/5 reconciliation controls |
| [**Electricity data ingestion**](https://github.com/shrouk-saad/eco2mix-incremental-ingestion) | Python ingestion from a public API, orchestrated with **Apache Airflow**: watermark, lookback, idempotent upsert, data quality gate, audit trail | 4,704 rows initial load · re-runs fetch 5% and change 0 rows · 14 pytest tests + 3 DAG tests · Airflow DAG run end to end in CI |

## Toolbox

`SQL` `dbt` `Snowflake` `DuckDB` `Python` `Apache Airflow` `pandas` `pytest` `Power BI` `Alteryx` `Git` `GitHub Actions`

## Contact

[LinkedIn](https://www.linkedin.com/in/s-shrouk/) · [Malt (freelance missions)](https://www.malt.fr/profile/shrouksaad1)
