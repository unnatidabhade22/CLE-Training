# CLE Data Engineering – Session 2
### Databricks & PySpark | 14 December 2026

## Overview

This repository contains the assignment solutions and practical implementations completed as part of **Session 2 of the CLE (Celebal Learning Engagement) Training**, held on **14 December 2026**.

The session focused on exploring the Databricks platform, performing data processing operations using PySpark, working with Delta tables, and implementing the Medallion Architecture using the Olist Brazilian E-Commerce dataset.

## Repository Structure

```text
CLE-Training/
│
├── Assignment_Report.pdf
│
├── CLE_Session_2_PySpark_Assignment.ipynb
│
├── 01_Bronze.ipynb
│
├── 02_Silver.ipynb
│
├── 03_Gold.ipynb
│
└── README.md
```

## Files Description

| File | Description |
|---|---|
| `Assignment_Report.pdf` | Complete report covering all 15 assignment questions, including explanations, practical outputs and implementation screenshots. |
| `CLE_Session_2_PySpark_Assignment.ipynb` | Main Databricks notebook containing practical solutions for the assignment questions. |
| `01_Bronze.ipynb` | Implements the Bronze layer for raw data ingestion, metadata addition and Delta table creation. |
| `02_Silver.ipynb` | Implements the Silver layer for data cleaning, standardization and joining datasets. |
| `03_Gold.ipynb` | Implements the Gold layer for data aggregation and creation of analytical tables. |

## Technologies Used

- **Databricks:** Cloud-based data engineering and analytics platform.
- **PySpark:** Distributed data processing and transformation.
- **Apache Spark:** Data processing engine.
- **Delta Lake:** Storage format for reliable data management.
- **Unity Catalog:** Data organization and governance.
- **Python & SQL:** Data manipulation and querying.
- **Olist Brazilian E-Commerce Dataset:** Dataset used for practical implementation.

## Key Concepts Covered

- Databricks Workspace, Compute, Catalog and Notebooks.
- Unity Catalog and Three-Level Namespace.
- SparkSession and SparkContext.
- PySpark DataFrame operations and schema management.
- CSV and JSON data ingestion.
- Null handling, duplicate removal and data standardization.
- DataFrame joins, aggregations and window functions.
- Delta tables and different write modes.
- Metadata tracking and data lineage.
- Medallion Architecture – Bronze, Silver and Gold layers.

## Medallion Architecture Implementation

The end-to-end data processing workflow is implemented using three separate Databricks notebooks.

| Layer | Notebook | Purpose |
|---|---|---|
| Bronze | `01_Bronze.ipynb` | Raw data ingestion with metadata. |
| Silver | `02_Silver.ipynb` | Data cleaning, standardization and joining. |
| Gold | `03_Gold.ipynb` | Business-level aggregations and analytical tables. |

### Gold Layer Output Tables

The Gold layer contains the following analytical tables:

- **daily_sales:** Daily order count, quantity sold and revenue summaries.
- **category_sales:** Category-wise sales, revenue and cancellation metrics.
- **customer_summary:** Customer-level order, purchase and spending summaries.

## Dataset

The practical implementation uses the **Olist Brazilian E-Commerce Public Dataset**.

**Dataset Source:** [Kaggle – Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Learning Outcome

Through this session, I gained practical experience with Databricks and PySpark, learned how to ingest and transform datasets, work with Delta tables, and implement an end-to-end data engineering workflow using the Medallion Architecture.

---

**Training:** CLE – Celebal Learning Engagement  
**Session:** 2  
**Date:** 14 December 2026
