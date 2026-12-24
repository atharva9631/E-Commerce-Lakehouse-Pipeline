# E-Commerce Lakehouse Pipeline

End-to-end data pipeline on **Databricks** implementing the **Medallion architecture** (Bronze → Silver → Gold) for e-commerce event data.

## What was built

- **Bronze** — raw e-commerce events landed as-is, append-only, never mutated
- **Silver** — cleaned, typed, de-duplicated transaction data via PySpark + SQL transformations
- **Gold** — business-ready marts feeding dashboards and reporting
- **Genie** — natural-language, AI-assisted querying over the built layers
- **Dashboards** — Databricks dashboards for business-facing reporting

## Repo contents

| File | What it holds |
|---|---|
| `Fundamentals.zip` | Setup material: catalog/schema setup and utility notebooks |
| `project codes.zip` | The full pipeline: Bronze/Silver/Gold notebooks and dashboard code |

Unzip the archive into your Databricks workspace (notebook structure is preserved). The code runs on Databricks (PySpark + Delta) and degrades to local PySpark with a Parquet fallback.

## Stack

`Databricks` · `PySpark` · `Delta Lake` · `SQL` · `Genie` · `BI Dashboards`