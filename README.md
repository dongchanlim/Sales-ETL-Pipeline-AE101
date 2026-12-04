# AE101 Sales Analytics Pipeline

[한국어 README](README.ko.md)

**A commercial analytics case study in turning order and payment data into trustworthy sales reporting.** This AE101 portfolio and teaching project uses synthetic data to show how to define business metrics, build a reporting model, and give analysts a way to investigate exceptions when the numbers do not reconcile.

**Stack:** Snowflake SQL · Python · Streamlit in Snowflake · GitHub Actions

## The business problem

Sales and operations teams need the same answer to two questions: **How much did we sell, and why were some orders excluded?** A single order can contain multiple items and payment attempts. Joining those records directly can multiply rows and overstate sales. Dropping invalid orders without recording why makes the numbers difficult to reconcile.

The pipeline models **order lifecycle, order lines, and payment attempts at separate grains**. A completed order counts toward sales only when it has line items, exactly one successful payment, no blocking dependency issues, and matching order, line-item, and payment totals. Excluded orders that can be evaluated remain visible with a reason; malformed or conflicting source rows are traceable in the audit log. This is an operational sales metric for the case study, not an accounting revenue-recognition policy.

## What the analytics solution delivers

| Business question | What the solution provides |
| --- | --- |
| How are sales and customers trending? | Revenue, order count, average order value, customer counts, and period comparisons by region and product category. |
| What is driving exceptions? | Payment success trends, order exclusion reasons, and the value of completed orders excluded by validation. |
| Can stakeholders trust the latest refresh? | Run history, freshness warnings, source issues, and 17 automated quality checks covering areas such as key integrity and amount reconciliation. |
| Can we reproduce historical views? | Type 2 customer and product dimensions retain changes over time. Regional views can use the customer's region at the time of the order or their current region. |

The [Streamlit dashboard](streamlit/streamlit_app.py) reads reporting views rather than redefining metrics. Its five tabs cover the sales overview, products and categories, regions, order and payment quality, and data operations. The design illustrates the work commercial BI teams do to own KPI definitions, integrate source data, and support stakeholder-facing reporting.

## How it works

```text
Synthetic CSV snapshots → RAW → CORE → MART → Reporting views → Streamlit
                                │      │
                                └──────┴──→ Audit issues, quality checks, run history
```

- **RAW:** Ingests customer, product, order, line-item, and payment snapshots with source-file and row identifiers.
- **CORE:** Standardizes records, removes exact duplicates, flags or quarantines invalid records, and evaluates each order against the sales rules.
- **MART:** Builds a star schema with separate fact tables and historical dimensions. Reruns with identical inputs preserve business results. Facts missing from a subsequent full snapshot are marked as deleted rather than physically removed.
- **Operations:** A [Snowflake task graph](orchestration/daily_schedule.sql) defines the daily batch with a failure finalizer and [optional failure or freshness alerts](orchestration/daily_alert.sql). The Python-to-Snowflake path also reconciles the Snowflake CORE summary against the local calculation before updating the mart.

## What was verified

| Validation | Result on the bundled synthetic fixture |
| --- | ---: |
| Source records across five files | **129,618** |
| Validated orders included in the sales metric | **27,055** |
| Simulated sales total | **KRW 2,198,198,700** |
| Automated data quality checks | **17 checks, zero failures** |
| Documented local test suite | **28 passed; 1 optional Snowflake integration test skipped** |

The repository also documents Python-to-SQL comparisons using DuckDB, including customer history changes and soft deletion. These results validate the reference behavior on synthetic data. They do **not** establish a production deployment, measured business impact, or live Snowflake permissions, scheduling, or Streamlit deployment. See the [validation record](docs/validation_results.md) for the evidence and remaining cloud checks.

## Run the local demo

Run these commands from the repository root with Python 3.11 or newer. The local path does not require a Snowflake account or third-party Python packages.

```bash
python -m src.pipeline --dry-run
python -m unittest discover -s tests -v
```

The dry run writes a JSON report to `outputs/<load_id>.json` with headline metrics, exclusion reasons, and quality results. To retain local mart state and inspect history across runs, add `--state outputs/mart_state.json`.

## Explore the implementation

- **Metric definitions and exceptions:** [Business rules](docs/data_rules.md) · [Order validation SQL](sql/04_core_order_quality.sql)
- **Data model and BI layer:** [Entity relationship diagram](docs/erd.md) · [Reporting views](sql/10_report_views.sql) · [Dashboard code](streamlit/streamlit_app.py)
- **Operations and reproducibility:** [Quality checks](sql/08_mart_dq_checks.sql) · [Execution and recovery](docs/execution_flow.md) · [Test suite](tests)
- **Snowflake walkthrough:** [Notebook](notebooks/ae101_enterprise_walkthrough.ipynb) · [Setup and deployment guide (Korean)](README.ko.md)

**Scope:** The reference pipeline uses full snapshots, assumes one run at a time, and does not implement change data capture, refunds, fees, settlements, or multiple currencies. Failed post-load checks are logged; they do not automatically roll back mart changes.
