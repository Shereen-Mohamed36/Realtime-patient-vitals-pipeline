# Real-Time Smart Health-Grid & Anomaly Alert System

## 📌 Business Challenge
Briefly describe the ICU monitoring issue, latency risks, and data loss prevention...

##  Architecture & Tech Stack
- **Ingestion:** Apache Kafka (Topic: `patient-vitals`, `acks=all`)
- **Processing:** PySpark Streaming (Complex Event Processing for Alerts)
- **Data Lake (Cold Storage):** HDFS (Partitioned Parquet files)
- **Data Warehouse:** Apache Hive (SQL Analytics for Doctors)

##  Business & Engineering KPIs
- **Latency:** Real-time alert trigger (< 1 second)
- **Storage Optimization:** Raw JSON vs. Parquet compression ratio
- **Resilience:** Zero Data Loss guarantee via Kafka Checkpointing

## How to Run (TBD)
*Will be updated during implementation*
