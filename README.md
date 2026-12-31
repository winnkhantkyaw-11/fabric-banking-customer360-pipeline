# Banking Customer 360 Data Pipeline (Microsoft Fabric)

An end-to-end, synthetic enterprise banking ETL pipeline built in **Microsoft Fabric** using **PySpark**, **Delta Lake**, and a **Medallion Architecture** (Bronze → Silver → Gold). This project processes over **500,000 rows** across multiple banking domains into a unified Customer 360 analytical layer with automated data quality checks, quarantine handling, and audit logging.

## Architecture Overview

```text
Raw Synthetic Data
      │
      ▼
  [ Bronze ]   card_transactions │ loans │ support_tickets
      │
      ▼  (Validation, Schema Enforcement, Deduplication & Quarantine)
  [ Silver ]   Clean, standardized domain tables
      │        └── quarantine_events (invalid/rejected records)
      ▼  (Aggregations & Customer 360 Joins)
  [  Gold  ]   gold_customer_360
               banking_etl_audit_log (run metrics & row reconciliation)