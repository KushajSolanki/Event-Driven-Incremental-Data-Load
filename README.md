# 🚀 Event-Driven Incremental Data Load in Databricks

This project demonstrates an **event-driven incremental data ingestion pipeline** using **Databricks, Delta Lake, Google Cloud Storage, and Dataproc**.  
It ensures reliable **upserts** into a Delta table, while archiving processed source files for reproducibility and governance.

---

## 📌 Architecture Overview

![Data Flow](./databricks1.png)

---

## 🛠️ Tech Stack
- **Databricks** – Distributed data processing & Delta Lake support  
- **Delta Tables** – ACID-compliant incremental loads  
- **Google Cloud Storage (GCS)** – Raw file storage & archive location  
- **Dataproc** – Cluster for executing Databricks jobs on demand  
- **Databricks Jobs & Pipelines** – Workflow orchestration (event-driven execution)  

---

## 🔄 Data Flow

1. **Source Ingestion**  
   - Raw CSV files arrive in GCS `source` bucket.  
   - Databricks reads these into a **staging Delta table**.  

2. **Archival**  
   - After successful ingestion, files are **moved to GCS archive bucket**.  

3. **Stage → Target Merge**  
   - If target table doesn’t exist → create with staging schema.  
   - If exists → perform **Delta MERGE** based on `tracking_num`.  
   - Ensures only the **latest version** of each record is present.  

4. **Event-Driven Execution**  
   - **Databricks Jobs & Pipelines** trigger notebooks automatically when new files arrive.  
   - Dataproc cluster spins up only when needed → cost-efficient.  

---

## 📂 Repository Structure

