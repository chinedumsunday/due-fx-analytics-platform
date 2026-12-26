# Due FX Analytics Platform

> End-to-end data platform for a simulated Nigerian remittance startup — ingesting FX rates, modeling a dimensional warehouse, and serving role-specific analytics dashboards to pricing, operations, and executive stakeholders.

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Stack](https://img.shields.io/badge/stack-Airflow%20%7C%20dbt%20%7C%20BigQuery%20%7C%20Metabase-blue)
![Budget](https://img.shields.io/badge/infra%20budget-%3C%20%2450%2Fmo-green)

---

> **Note:** Due is a simulated company built for this portfolio project. Its transactions, users and business figures are generated. The FX rates come from real sources (CBN and a parallel market aggregator).

## The Problem

**Due** is modelled as a Nigerian remittance startup processing ~₦3 billion in monthly transaction volume. Today, pricing is done by mirroring the general market rate — ignoring that spreads are largely driven by the parallel (black) market rate, which moves intraday. This lag causes:

- **Suppressed margin** from suboptimal spread management (estimated 3–5% of gross margin)
- **Customer churn** as users switch to competitors with tighter, more responsive pricing
- **Manual bottleneck**: the Director of Pricing sets rates by hand, which can't scale with transaction growth

This platform replaces guesswork with data — it was built to deliver a daily-refreshed view of official vs. parallel market rates, corridor-level transaction patterns, and pipeline health. It is not running now: the warehouse was last built on 16 September 2026.

---

## What Gets Built

A production-grade batch data platform that:

1. **Ingests** FX rates from the CBN (official) and a parallel market aggregator, plus internal transaction data via incremental SQL extraction from PostgreSQL
2. **Transforms** raw data into a dimensional warehouse model using dbt on BigQuery
3. **Serves** three role-specific dashboards (Executive, Pricing, Operations) via Metabase
4. **Monitors** data freshness, pipeline health, and alerts via Telegram when SLAs breach

**SLAs:** CBN rates ≤ 24h stale · Parallel market rates ≤ 2h · Transaction data ≤ 2h

---

## Architecture

![Architecture Diagram](docs/architecture.png)

The platform follows a four-lane flow: source systems → Airflow ingestion DAGs landing data to GCS → BigQuery storage with dbt transformations (orchestrated by a master DAG using ExternalTaskSensors) → Metabase serving and Cloud Monitoring / Grafana / Telegram observability.

See [docs/architecture.md](docs/architecture.md) for component-level detail and architectural decisions.

---
## Dashboards

Three Metabase dashboards, one per persona from the project charter.

### Executive
![Executive dashboard](docs/images/executive.png)

Volume, transaction count and fee revenue over the last 30 days, with corridor
mix. NGN_USD accounts for roughly half of all volume.

### Operations
![Operations dashboard](docs/images/operation.png)

Transaction status breakdown, failure trend, and success rate by corridor —
the "what is happening today" view.

### Pricing
![Pricing dashboard](docs/images/pricings.png)

Official (CBN) against parallel market rates by corridor, with computed
absolute and percentage spread. USD trades at roughly a 4% premium on the
parallel market.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Orchestration | Apache Airflow |
| Ingestion | Python (requests, psycopg2) |
| Storage | Google Cloud Storage (raw), BigQuery (warehouse) |
| Transformation | dbt (dbt-bigquery) |
| BI / Serving | Metabase |
| Infrastructure | GCP (Compute Engine, Cloud Storage, BigQuery, Secret Manager) |
| Observability | Cloud Monitoring, Grafana Cloud, Telegram alerts |
| CI/CD | GitHub Actions |

---

## Configuration

Infrastructure provisioned in GCP project `due-fx-analytics`, region `us-central1`.

| Component | Identifier |
|---|---|
| GCP Project | `due-fx-analytics` |
| Region | `us-central1` |
| GCS Bucket (raw data) | `gs://due-fx-data-245535` |
| BigQuery Dataset (raw) | `due-fx-analytics.raw_fx` |
| BigQuery Dataset (staging) | `due-fx-analytics.staging_fx` |
| BigQuery Dataset (marts) | `due-fx-analytics.marts_fx` |
| Service Account (Airflow) | `sa-airflow-runner` |
| Service Account (dbt) | `sa-dbt-runner` |
| Service Account (Metabase, read-only on `marts_fx`) | `sa-metabase-reader` |

**Cost guardrails:**
- Monthly budget: $50 with alerts at $10, $25, $45, $50
- GCS lifecycle: objects deleted after 90 days
- BigQuery: default table expiration on `raw_fx` set to 90 days

---

## Data Sources

| Source | Method | Freshness Target |
|---|---|---|
| Central Bank of Nigeria (CBN) | REST API | ≤ 24 hours |
| Parallel Market Aggregator | JSON API (each response includes the 7 most recent days with a published rate) | ≤ 2 hours |
| Internal Operational DB | PostgreSQL incremental extraction (watermark-based)| ≤ 2 hours |

---

## Repository Structure

```
.
├── docs/               # Project charter, architecture, data model, runbooks
├── airflow/            # DAGs and plugins
├── dbt/                # dbt project (staging + marts)
├── data-generator/     # Postgres transaction simulator
├── infra/              # Reserved for Terraform (not included yet)
├── scripts/            # Utility scripts
├── tests/              # Placeholder (dbt tests live in dbt/due_fx)
└── .github/workflows/  # CI/CD pipelines
```

---

## Build Roadmap

This was an 11-day build. The initial build is complete. [Known limitations](#known-limitations) lists the gaps found since.

| Day | Focus | Status |
|---|---|---|
| 1 | Repo scaffolding, project charter, architecture design | ✅ Done |
| 2 | Data generator — PostgreSQL transaction simulator | ✅ Done |
| 3 | CBN ingestion pipeline (Airflow DAG) | ✅ Done |
| 4 | Parallel market ingestion (JSON API) + rate reconciliation | ✅ Done |
| 5 | GCS raw layer + BigQuery landing zone | ✅ Done |
| 6 | dbt staging models + tests | ✅ Done |
| 7 | dbt mart models (facts + dimensions) | ✅ Done |
| 8 | Metabase dashboards (all 3 personas) | ✅ Done |
| 9 | Observability — freshness alerts, Grafana, Telegram | ✅ Done |
| 10 | CI/CD + full pipeline integration test | ✅ Done |
| 11 | Documentation, runbook, cost audit, final demo | ✅ Done |

---

## Setup

Start the PostgreSQL stack first, because it owns the Docker network the others use. The [runbook](docs/runbook.md) covers start order, common failures and rebuilding the warehouse.

**Prerequisites:**
- Python 3.11+
- Docker (for local Airflow)
- GCP project with BigQuery, GCS, and Secret Manager enabled
- `gcloud` CLI authenticated
- dbt CLI (`dbt-bigquery`)

---

## Cost Target

Infrastructure budget: **< $50 / month** using GCP free tier + minimal chargeable resources.

---

## Known limitations

- **Missed extraction windows are not backfilled.** 1,335 of 100,640 transaction IDs (1.3%) are absent from the 16 September 2026 build. The pattern is consistent with missed windows, but the run logs haven't been checked.
- **A rebuild now would empty the fact tables.** Raw files are the only input to a dbt rebuild and are no longer available, so rebuilding now would empty every table built from them: both fact tables, mart_corridor_daily, dim_user and dim_corridor.
- **`dim_date` starts in 2025.** 16,902 older CBN rates have no matching date, and no test covers this.
- **Planned fixes:** resume from the last successful watermark, reconcile source and warehouse counts, keep raw files longer, and extend and test `dim_date`.

---

## Project Documentation

| Document | Description |
|---|---|
| [Project Charter](docs/project-charter.md) | Business context, scope, personas, SLAs, success criteria |
| Architecture | [Architecture](docs/architecture.md) |
| Data Model | [Data Model](docs/data-model.md) |
| Runbook | [Runbook](docs/runbook.md) |

---

## License

MIT — see [LICENSE](LICENSE)

---

## Author

**Chinedum Sunday**
Data Engineer · [chinedumsunday5@gmail.com](mailto:chinedumsunday5@gmail.com)
