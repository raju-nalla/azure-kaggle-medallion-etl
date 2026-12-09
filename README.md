# Azure Medallion Data Engineering Pipeline (ADF + ADLS Gen2 + Databricks)

An end-to-end batch data engineering project built on Microsoft Azure using the **Medallion Architecture** (`Landing -> Bronze -> Silver -> Gold`). The pipeline ingests public Kaggle datasets into Azure Data Lake Storage Gen2 (ADLS Gen2) via Azure Data Factory (ADF) and runs distributed PySpark and Delta Lake transformations in Azure Databricks.

## Architecture Overview

1. **Landing (`datalake/landing/`)**: Raw CSV/JSON datasets staged from Kaggle.
2. **Bronze Layer (`datalake/bronze/`)**: Raw ingestion layer orchestrated by **Azure Data Factory** Copy Activities with ingestion metadata (`ingestion_timestamp`, `source_file`).
3. **Silver Layer (`datalake/silver/`)**: Cleaned, deduplicated, and schema-enforced **Delta Lake** tables built with **PySpark** in Azure Databricks (null handling, data type casting, and business key validation).
4. **Gold Layer (`datalake/gold/`)**: Business-ready aggregated tables and dimensional models optimized for analytics and BI reporting.

## Tech Stack

- **Storage:** Azure Data Lake Storage Gen2 (ADLS Gen2)
- **Orchestration & Ingestion:** Azure Data Factory (ADF)
- **Compute & Processing:** Azure Databricks, PySpark, Spark SQL
- **Storage Format:** Delta Lake
- **Version Control:** GitHub (integrated directly with ADF Studio and Databricks Git Folders)

## Repository Structure

```text
├── adf/                 # Azure Data Factory pipelines, datasets, and linked services (JSON)
├── databricks/          # PySpark notebooks for Bronze -> Silver -> Gold transformations
│   ├── 01_bronze_to_silver.py
│   └── 02_silver_to_gold.py
├── .gitignore
└── README.md
