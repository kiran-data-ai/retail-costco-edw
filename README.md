# Retail Costco EDW
### End-to-End Retail Data Engineering & Enterprise Data Warehouse Portfolio Project

> **Independent portfolio project:** This is an educational data engineering project developed independently using synthetic or publicly available datasets. It is not affiliated with, endorsed by, or connected to Costco Wholesale Corporation in any way.

## 1. Project Overview

**Retail Costco EDW** is an end-to-end retail data engineering project designed to demonstrate the development of a modern, scalable Enterprise Data Warehouse (EDW) and analytical data platform.

The project uses a retail warehouse business scenario to explore how transactional data from different business operations can be ingested, processed, validated, integrated and transformed into trusted analytical datasets.

The solution follows a layered data architecture, combining distributed data processing, cloud data storage, enterprise warehousing, data transformation, orchestration and business intelligence.

The project focuses on engineering practices that are relevant to real-world data platforms, including:

- Scalable data ingestion and processing.
- Data quality validation and reconciliation.
- Idempotent processing and duplicate handling.
- Incremental data pipelines.
- Dimensional modelling and fact-table design.
- Data lineage and traceability.
- Pipeline orchestration and monitoring.
- Reliable delivery of business-ready analytical datasets.

**Project status:** In development.

## 2. Business Scenario

The project models a large membership-based retail warehouse business operating across multiple warehouses and countries.

The business generates transactional data through different operations, including:

- In-store purchases.
- Online purchases.
- Fuel transactions.
- Product and warehouse reference information.
- Membership and customer activity.

The objective is to consolidate these different data sources into an integrated analytical platform that supports business reporting and operational analysis.

### Business Questions

The analytical platform is designed to answer questions such as:

1. What products are purchased, in which warehouses and countries, and when?
2. How much do members spend after discounts and including applicable taxes?
3. Which products are purchased repeatedly, and how frequently?
4. How does product demand vary by region and season?
5. How many retail visits are associated with fuel purchases?
6. What are the petrol and diesel purchasing patterns?
7. Can reported business totals be traced back to the underlying transactions?

## 3. Technology Stack

| Technology | Role in the project |
|---|---|
| Python | Data processing utilities and supporting engineering logic |
| PySpark | Distributed data processing and transformation |
| Databricks | Bronze and Silver data engineering layers |
| Amazon S3 | Cloud object storage for source and data-lake files |
| Delta Lake | Reliable storage and management of processed datasets |
| Snowflake | Enterprise data warehouse and analytical data storage |
| dbt | Transformation, dimensional modelling and data testing |
| Apache Airflow | Pipeline orchestration and scheduling |
| Power BI | Business intelligence and reporting |
| Git / GitHub | Version control and project collaboration |

## 4. High-Level Architecture

The project follows a layered architecture in which Databricks handles ingestion and data preparation, while Snowflake hosts the enterprise warehouse and Gold reporting models.

### Architecture Flow

```text
                 SOURCE DATA
                      |
          +-----------+-----------+
          |           |           |
       Shop Feed   Fuel Feed   Warehouse
                              Reference
          |
          v
      AMAZON S3
     Source Storage
          |
          v
    DATABRICKS
          |
     BRONZE LAYER
   Raw data ingestion
   File metadata and tracking
          |
          v
     SILVER LAYER
   Parsing and standardisation
   Data quality validation
   Deduplication
   Reconciliation
   Data enrichment
          |
          v
      SNOWFLAKE
          |
       STAGING
   Curated Silver datasets
          |
          +------------------+
          |                  |
      REFERENCE          dbt
   Reference mappings      |
          |                |
          +--------+-------+
                   |
               GOLD LAYER
          Facts and dimensions
          Business-ready models
                   |
                   v
                POWER BI
           Analytical Reporting

       APACHE AIRFLOW
   Orchestrates the end-to-end
          pipeline workflow

          GIT / GITHUB
   Version control across project
          code and documentation
```

### Data Architecture Layers

| Layer | Platform | Responsibility |
|---|---|---|
| Source | S3 | Original source files and reference data |
| Bronze | Databricks / Delta Lake | Raw ingestion, source preservation and ingestion metadata |
| Silver | Databricks / Delta Lake | Parsed, standardised, validated and enriched datasets |
| Staging | Snowflake | Landing and managing curated datasets received from Silver |
| Reference | Snowflake | Product, warehouse and other business reference mappings |
| Gold | Snowflake / dbt | Final dimensional models and business-ready analytical datasets |
| Reporting | Power BI | Semantic modelling, dashboards and business analysis |

## 5. Key Engineering Areas

The project is intended to cover more than straightforward file-to-table transformations.

### Data Ingestion
- File discovery and ingestion.
- Source-file metadata management.
- File fingerprinting and duplicate delivery detection.
- Incremental ingestion.
- Handling late-arriving files.
- Idempotent ingestion and recovery.

### Data Processing
- Parsing structured and semi-structured source files.
- Handling country-specific formats and conventions.
- Standardising dates, currencies and tax information.
- Data validation and exception handling.
- Deduplication at file and transaction levels.
- Quarantine of invalid or suspicious records.

### Data Reconciliation
- Reconciliation of calculated and source-reported receipt totals.
- Validation of item counts.
- Coupon and discount allocation.
- Tax and financial calculations.
- Investigation of discrepancies and rejected records.

### Enterprise Data Modelling
- Defining fact and dimension table grains.
- Designing primary and foreign keys.
- Building reusable dimensional models.
- Managing product and warehouse reference mappings.
- Supporting analytical queries across multiple business processes.

### Pipeline Engineering
- Orchestration of end-to-end workflows.
- Dependency management.
- Failure detection and recovery.
- Incremental processing.
- Monitoring and operational visibility.

## 6. Target Enterprise Data Model

The Gold layer will contain the core dimensional models required for retail analytics.

### Fact Tables

| Table | Grain | Purpose |
|---|---|---|
| FACT_SALES_LINE | One row per product sales line on a shop receipt | Product-level sales and spending analysis |
| FACT_RECEIPT | One row per shop receipt | Receipt-level financial reconciliation and visit analysis |
| FACT_FUEL | One row per fuel transaction | Fuel purchasing and expenditure analysis |
| FACT_COUPON | One row per coupon application | Discount and coupon analysis |

### Dimension Tables

| Table | Purpose |
|---|---|
| DIM_PRODUCT | Product descriptions and classifications |
| DIM_WAREHOUSE | Warehouse, country and regional information |
| DIM_MEMBER | Protected membership identifiers and membership types |
| DIM_DATE | Calendar and seasonal reporting attributes |

The model will retain transaction-level traceability so that analytical totals can be investigated back to their source receipts.

Currency values will retain their currency identifiers. Cross-currency aggregation will require an explicitly defined conversion policy.

## 7. Repository Structure

```text
retail-costco-edw/
│
├── README.md
│
├── databricks/
│   ├── notebooks/
│   ├── src/
│   └── tests/
│
├── snowflake/
│   ├── schemas/
│   ├── sql/
│   └── scripts/
│
├── dbt/
│   ├── models/
│   │   ├── staging/
│   │   ├── intermediate/
│   │   └── marts/
│   ├── tests/
│   ├── macros/
│   └── seeds/
│
├── airflow/
│   ├── dags/
│   └── plugins/
│
├── powerbi/
│
├── documentation/
│   ├── architecture/
│   ├── data_model/
│   ├── business_requirements/
│   └── operational_runbooks/
│
├── config/
│
└── .gitignore
```

## 8. Expected Project Deliverables

The completed portfolio project will include:

- End-to-end architecture documentation.
- Source data profiling and business-rule documentation.
- Databricks ingestion and transformation pipelines.
- Delta Lake Bronze and Silver datasets.
- Snowflake staging, reference and Gold models.
- dbt transformations and automated data tests.
- Apache Airflow orchestration workflows.
- SQL validation and reconciliation examples.
- Power BI analytical reports.
- Pipeline monitoring and recovery documentation.
- Technical decisions and implementation explanations.

## 9. Engineering Principles

The project will follow these principles throughout development:

1. **Data integrity:** Preserve source information and avoid silent data loss.
2. **Idempotency:** Reprocessing data must not create unintended duplicate results.
3. **Traceability:** Maintain the ability to trace analytical outputs to their source.
4. **Data quality:** Validate data before publishing it to downstream consumers.
5. **Scalability:** Design processing patterns that can support significant growth in data volume.
6. **Maintainability:** Use modular code, version control and reusable components.
7. **Recoverability:** Design pipelines to handle failures, retries and late-arriving data.
8. **Separation of concerns:** Keep ingestion, processing, warehouse modelling and reporting responsibilities clearly defined.

## 10. Portfolio Objective

This project is being developed as a professional data engineering portfolio demonstrating practical understanding of modern data engineering and enterprise data warehousing.

It is intended to demonstrate the ability to:

- Design an end-to-end data platform.
- Build and maintain reliable data pipelines.
- Work with distributed processing technologies.
- Develop enterprise dimensional data models.
- Implement data quality and reconciliation controls.
- Orchestrate and monitor data workflows.
- Deliver trusted datasets for business intelligence.

The implementation and documentation will evolve as each project component is completed.

---

**Disclaimer:** Costco is referenced solely as an illustrative retail business scenario. This independent educational project does not represent Costco's actual systems, architecture, data, operations or business processes.
