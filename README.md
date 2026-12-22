# Databricks-sales-medallion
# Sales Data Pipeline (Databricks)

Medallion architecture (Bronze, Silver, Gold) built with PySpark.

- **Bronze:** raw sales CSV loaded into a table
- **Silver:** data types fixed and data cleaned
- **Gold:** summaries by item code, item type, supplier and month
- **Orchestration:** scheduled Databricks Job
- **Dashboard:** built on the gold tables
