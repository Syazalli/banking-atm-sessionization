# banking-atm-sessionization
PySpark and Delta Lake pipeline for ATM transaction sessionization and fraud detection.


Tech Stack: PySpark, Azure Databricks, Delta Lake, Python.

Project Overview:
Engineered an end-to-end Medallion Architecture (Bronze -> Silver -> Gold) data pipeline to process raw ATM transaction logs. The pipeline handles messy data, late-arriving updates, and complex user behavior analysis (sessionization) to help the fraud team identify rapid, consecutive withdrawals.

Intense Data Cleaning (Silver): Standardized ID columns using trim() and upper(). Handled dirty numeric data by stripping commas and safely casting to doubles, and mapped inconsistent boolean strings (e.g., "Y", "1", "Yes") into strict Boolean types.

Deduplication: Utilized row_number() Window functions partitioned by the transaction ID and ordered by ingestion time to ensure only the latest version of any given transaction was kept.

Top-N Ranking (Gold 1): Used dense_rank() to calculate the top 3 largest ATM withdrawals per account, ensuring that ties in transaction amounts were handled correctly without dropping data.

Sessionization (Gold 2): Implemented a complex Sessionization algorithm using LAG() to calculate the time gap between consecutive swipes. Engineered an is_new_session flag for gaps >30 minutes, and used a cumulative F.sum() window to generate unique session_ids.

Running Totals (Gold 3): Calculated the rolling sum of withdrawals within each session using rowsBetween(Window.unboundedPreceding, Window.currentRow), ensuring proper partitioning by both acc_id and session_id.

Production Delta MERGE: Wrote a robust upsert pipeline for Day 2 data. Utilized whenMatchedUpdate() and whenNotMatchedInsert()

🚀 How to Run
1. Import the `.ipynb` notebook into your Databricks workspace.
2. Ensure you are using a cluster with Delta Lake enabled.
3. Run all cells sequentially to execute the Bronze, Silver, and Gold pipeline logic.
