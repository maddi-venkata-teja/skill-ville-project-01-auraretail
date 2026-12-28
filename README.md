```markdown
# Project 1: AuraRetail BigQuery & BQML Data Science Pipeline

End-to-end Google Cloud BigQuery and BigQuery ML (BQML) solution for **Skill-Ville Season 17 (Code Vipassana)** built on the synthetic **AuraRetail** retail dataset (`auraretail_ds`, `US` multi-region). Deployed headlessly via `bq` + `sed` on the temporary event project `gdp-event-rost5s` to bypass Gemini Code Assist / Gemini CLI license self-assignment blocks (`cloudaicompanion.licenses.selfAssign` / `#3501`).

## Table of Contents

- [Executive Summary](#executive-summary)
- [Architecture & Data Flow](#architecture--data-flow)
- [Repository Structure](#repository-structure)
- [Verified BigQuery Artifacts](#verified-bigquery-artifacts)
- [Model Evaluation & Visual Diagnostics](#model-evaluation--visual-diagnostics)
- [Revenue Forecasting (`ARIMA_PLUS`)](#revenue-forecasting-arima_plus)
- [Engineering Extensions, Fixes & Workarounds](#engineering-extensions-fixes--workarounds)
- [Reproducibility & Cloud Shell Workflow](#reproducibility--cloud-shell-workflow)
- [Ubuntu / Local Linux Setup](#ubuntu--local-linux-setup)
- [Security, Hygiene & Submission Notes](#security-hygiene--submission-notes)

## Executive Summary

This project delivers a reproducible customer churn and revenue forecasting pipeline in BigQuery ML:

- **Customer Churn Classification (`churn_boosted_tree_v1`):** `BOOSTED_TREE_CLASSIFIER` trained on customer RFM metrics, support ticket escalations, CSAT/resolution latency, and 90-day web telemetry.
- **Regional Revenue Forecasting (`revenue_arima_plus_v1`):** `ARIMA_PLUS` time-series model trained on daily regional net revenue aggregations.
- **Headless Execution Path:** Substitutes `{{PROJECT_ID}}` and `{{BQ_DATASET}}` at runtime with `sed`, submits training jobs asynchronously (`--nosync` + `bq wait`), and evaluates models explicitly without IDE/CLI license dependencies.

## Architecture & Data Flow

```text
Synthetic Generator (infra/02_load_bigquery_dataset.sh)
  ├── customers.csv       (5,000 rows)   ──► BigQuery TABLE: customers
  ├── orders.csv          (29,300 rows)  ──► BigQuery TABLE: orders
  ├── support_tickets.csv (2,493 rows)   ──► BigQuery TABLE: support_tickets
  └── web_events.csv      (43,614 rows)  ──► BigQuery TABLE: web_events
                │
                ▼
Analytics Views (sql/01_create_analytics_views.sql)
  ├── v_customer_churn_features  ──► BQML MODEL: churn_boosted_tree_v1 (BOOSTED_TREE_CLASSIFIER)
  └── v_daily_region_revenue     ──► BQML MODEL: revenue_arima_plus_v1 (ARIMA_PLUS)
                │
                ▼
Verification & Reporting
  ├── ML.EVALUATE / ML.CONFUSION_MATRIX / ML.ROC_CURVE / ML.FORECAST
  ├── reports/bqml_metrics.json
  └── assets/*.png (embedded in README.md)

```

## Repository Structure

```text
project-01-data-science-agent/
├── .agents/skills/auraretail-dsa-lab   # Skill definition and lab metadata
├── assets/                             # Generated BQML evaluation & forecast charts
│   ├── churn_metrics_overview.png
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   ├── feature_importance.png
│   └── revenue_forecast.png
├── config/                             # Project configuration files
├── data/                               # Sample and generated CSV datasets
├── docs/                               # Lab documentation
├── infra/                              # Setup and dataset-loading scripts
├── notebooks/                          # Reference notebooks
├── reports/                            # Saved JSON exports (bqml_metrics.json)
├── sql/                                # Views, churn model, and forecast SQL
├── tests/                              # Validation checks
├── .env.example                        # Environment variable template
├── .gitignore                          # Excludes .env and local secrets
└── README.md                           # Project documentation

```

## Verified BigQuery Artifacts

* **Project:** `gdp-event-rost5s`
* **Dataset:** `auraretail_ds`
* **Location:** `US`

| Object | Type / Model Type | Verified Count / Status | Purpose |
| --- | --- | --- | --- |
| `customers` | `TABLE` | `5,000` rows | Customer attributes & churn labels (~19.3% churn rate) |
| `orders` | `TABLE` | `29,300` rows | Order history, net amounts, and revenue adjustment flags |
| `support_tickets` | `TABLE` | `2,493` rows | Ticket counts, escalations, resolution hours, CSAT scores |
| `web_events` | `TABLE` | `43,614` rows | Session duration, add-to-cart, and checkout telemetry |
| `v_customer_churn_features` | `VIEW` | Ready | Unified customer-level churn feature engineering view |
| `v_daily_region_revenue` | `VIEW` | Ready | Daily net revenue and order counts by region |
| `churn_boosted_tree_v1` | `BOOSTED_TREE_CLASSIFIER` | Trained | Churn probability scoring |
| `revenue_arima_plus_v1` | `ARIMA_PLUS` | Trained | Multi-region daily revenue forecasting |

## Model Evaluation & Visual Diagnostics

Evaluated explicitly against `v_customer_churn_features` using `ML.EVALUATE`:

| Metric | Value | Practical Interpretation |
| --- | --- | --- |
| **ROC AUC** | `0.9359` | Strong ranking separation between churners and retained customers |
| **Accuracy** | `0.8804` | High overall classification accuracy across 5,000 customers |
| **Recall** | `0.8394` | Captures ~83.9% of churning customers for proactive retention |
| **F1 Score** | `0.7304` | Solid precision/recall balance under class imbalance |
| **Precision** | `0.6464` | Acceptable false-positive rate for targeted outreach campaigns |
| **Log Loss** | `0.3755` | Reasonably calibrated probability estimates |

### Metrics Overview

### Confusion Matrix

### ROC Curve

### Feature Importance

## Revenue Forecasting (`ARIMA_PLUS`)

Horizon forecasts generated from `revenue_arima_plus_v1` via `ML.FORECAST`:

## Engineering Extensions, Fixes & Workarounds

1. **Headless `bq` + `sed` Execution:** Replaced `{{PROJECT_ID}}` and `{{BQ_DATASET}}` tokens at runtime and coordinated BQML jobs with `--nosync` and `bq wait` to bypass `cloudaicompanion.licenses.selfAssign` (`#3501`) on event-provisioned projects.
2. **Reserved Keyword Fix:** Replaced `AS rows` with `AS row_count` in BigQuery verification queries where `ROWS` caused syntax errors.
3. **Explicit `ML.EVALUATE` Input:** Passed `(SELECT * FROM ...v_customer_churn_features)` explicitly into `ML.EVALUATE` because `churn_boosted_tree_v1` was trained without an internal split table.
4. **Fault-Tolerant Chart Export:** Guarded optional BQML explainability calls (`ML.FEATURE_IMPORTANCE` / `ML.GLOBAL_EXPLAIN`) so chart generation and JSON exports complete across BQML versions.
5. **Shallow-Clone Push Recovery:** Reinitialized a clean local Git history when GitHub's `index-pack` rejected shallow-clone delta objects during initial push.

## Reproducibility & Cloud Shell Workflow

```bash
cd ~/project-01-data-science-agent && source .env
chmod +x infra/*.sh
./infra/02_load_bigquery_dataset.sh

for sql_file in sql/01_create_analytics_views.sql sql/02_bqml_churn_model.sql sql/03_bqml_revenue_forecast.sql; do
  sed -e "s/{{PROJECT_ID}}/$PROJECT_ID/g" -e "s/{{BQ_DATASET}}/$BQ_DATASET/g" "$sql_file" \
    | bq query --use_legacy_sql=false --project_id="$PROJECT_ID" --location="$BQ_LOCATION"
done

bq query --use_legacy_sql=false --project_id="$PROJECT_ID" --location="$BQ_LOCATION" \
  "SELECT * FROM ML.EVALUATE(
     MODEL \`$PROJECT_ID.$BQ_DATASET.churn_boosted_tree_v1\`,
     (SELECT * FROM \`$PROJECT_ID.$BQ_DATASET.v_customer_churn_features\`)
   )"

```

## Ubuntu / Local Linux Setup

```bash
sudo apt-get update && sudo apt-get install -y git curl apt-transport-https ca-certificates gnupg python3-pip
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] [https://packages.cloud.google.com/apt](https://packages.cloud.google.com/apt) cloud-sdk main" \
  | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list
curl -fsSL [https://packages.cloud.google.com/apt/doc/apt-key.gpg](https://packages.cloud.google.com/apt/doc/apt-key.gpg) \
  | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
sudo apt-get update && sudo apt-get install -y google-cloud-cli

gcloud auth login
gcloud auth application-default login
gcloud config set project gdp-event-rost5s

git clone [https://github.com/maddi-venkata-teja/skill-ville-project-01-auraretail.git](https://github.com/maddi-venkata-teja/skill-ville-project-01-auraretail.git)
cd skill-ville-project-01-auraretail

```

## Security, Hygiene & Submission Notes

* **Never commit `.env`**, service account keys, or local credentials (`.env` is listed in `.gitignore`).
* **Submission Target:** `https://github.com/maddi-venkata-teja/skill-ville-project-01-auraretail` for the Skill-Ville Challenge.
* **Cleanup:** Review and clean up temporary event datasets/credits after evaluation concludes.

```

```
