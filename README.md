# Project 1: AuraRetail BigQuery & BQML Pipeline

End-to-end BigQuery and BigQuery ML implementation for **Skill-Ville Season 17 (Code Vipassana)** using the synthetic **AuraRetail** dataset (`auraretail_ds`, `US` location). Deployed headlessly via `bq` + `sed` to bypass Gemini Code Assist / Gemini CLI licensing blocks (`cloudaicompanion.licenses.selfAssign` / `#3501`) on the temporary event project `gdp-event-rost5s`.

## Verified Artifacts (`gdp-event-rost5s:auraretail_ds`)

| Object | Type / Model Type | Verified Count / Status |
| :--- | :--- | :--- |
| `customers` | `TABLE` | `5,000` rows |
| `orders` | `TABLE` | `29,300` rows |
| `support_tickets` | `TABLE` | `2,493` rows |
| `web_events` | `TABLE` | `43,614` rows |
| `v_customer_churn_features` | `VIEW` | Ready |
| `v_daily_region_revenue` | `VIEW` | Ready |
| `churn_boosted_tree_v1` | `BOOSTED_TREE_CLASSIFIER` | Trained |
| `revenue_arima_plus_v1` | `ARIMA_PLUS` | Trained |

## Model Evaluation (`ML.EVALUATE`)

| Metric | Value |
| :--- | :--- |
| **ROC AUC** | `0.9359` |
| **Accuracy** | `0.8804` |
| **Recall** | `0.8394` |
| **F1 Score** | `0.7304` |
| **Precision** | `0.6464` |
| **Log Loss** | `0.3755` |

## Extensions & Fixes
- **Headless `bq` + `sed` Workflow:** Substitutes `{{PROJECT_ID}}` and `{{BQ_DATASET}}` at runtime and runs SQL scripts without IDE/CLI license assignment.
- **Verification Query Fix:** Replaced reserved `ROWS` alias with `row_count`.
- **Explicit Evaluation:** Passed `(SELECT * FROM ...v_customer_churn_features)` into `ML.EVALUATE` for `churn_boosted_tree_v1`.
- **Secret Hygiene:** Excluded `.env` via `.gitignore`.
