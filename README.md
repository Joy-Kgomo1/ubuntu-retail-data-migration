# Ubuntu Retail Group – Data Migration Project

**A Data Engineering Capstone Project | Witle Academy**

## Project Overview

This project simulates the migration of Ubuntu Retail Group's legacy retail data from an existing operational system (System A) into a modern analytics platform (System B).

The project focuses on designing and implementing a structured data migration pipeline using the Medallion Architecture. It demonstrates how raw legacy data can be ingested, profiled, cleaned, standardised, validated and transformed into reliable datasets suitable for downstream reporting and analytics.

The solution was developed using Databricks, PySpark, SQL and Delta Lake, with GitHub used for version control and project documentation.

## Business Problem

Ubuntu Retail Group's legacy system contains data quality challenges that affect the reliability and usability of its data.

The migration scenario includes:

- Duplicate records and repeated business identifiers.
- Missing mandatory and optional values.
- Inconsistent date formats.
- Inconsistent currency and decimal representations.
- Different naming conventions and text casing.
- Inconsistent status, payment method and Boolean representations.
- Broken relationships between customers, products, orders and transactions.

The objective was to migrate the data while maintaining traceability, documenting transformation decisions and ensuring that the final target datasets meet defined data quality requirements.

## Project Objectives

1. Ingest the four legacy datasets without altering their original values.
2. Profile the source data to identify quality issues.
3. Implement a Bronze, Silver and Gold data architecture.
4. Clean and standardise the legacy datasets.
5. Identify and quarantine records that cannot safely be migrated.
6. Validate primary keys, mandatory fields and referential integrity.
7. Produce source-to-target mapping and data quality documentation.
8. Publish structured Delta tables for System B.

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data engineering development environment |
| PySpark | Data ingestion, transformation and validation |
| Apache Spark SQL | Data querying and validation |
| Delta Lake | Reliable storage and table management |
| GitHub | Version control and project documentation |
| Python | Transformation logic and workflow implementation |

## Architecture

The project follows the Medallion Architecture.

### Bronze Layer – Raw Data Ingestion

The Bronze layer stores the original legacy datasets as Delta tables.

The four source datasets were ingested with their original values preserved. Metadata columns were added to support traceability, including:

- `ingested_at`
- `source_file`
- `batch_id`

**Bronze tables:**

- `bronze_customers`
- `bronze_products`
- `bronze_orders`
- `bronze_transactions`

### Silver Layer – Data Cleaning and Transformation

The Silver layer applies data quality rules and standardisation to the raw datasets.

Key activities include:

- Exact duplicate removal.
- Primary-key conflict detection.
- Missing mandatory field handling.
- Date standardisation.
- Monetary value conversion.
- Text casing and whitespace standardisation.
- Boolean value normalisation.
- Customer phone number standardisation.
- Referential integrity checks.
- Quarantine of rejected records.

Rejected records are retained in the `bad_records` Delta table with source information and rejection details.

### Gold Layer – Target Data

The Gold layer contains the final structured datasets for System B.

| Target table | Description |
|---|---|
| `customers` | Standardised customer information |
| `products` | Cleaned product and pricing information |
| `orders` | Validated order records |
| `transactions` | Validated payment transaction records |

The Gold tables are stored as Delta tables and are intended for downstream reporting and analytics.

## Source Datasets

The migration uses four legacy CSV datasets.

| Dataset | Original records | Business key |
|---|---:|---|
| Customers | 5,140 | `customer_id` |
| Products | 2,070 | `product_id` |
| Orders | 15,220 | `order_id` |
| Transactions | 18,250 | `transaction_id` |
| **Total** | **40,680** | |

### Dataset Relationships

- Customers to Orders: `customer_id`
- Products to Orders: `product_id`
- Orders to Transactions: `order_id`

An order may have multiple associated transactions.

## Data Quality and Transformation Decisions

### Customers

- Duplicate customer records were removed.
- Conflicting customer identifiers were investigated.
- Full names were split into first and last names.
- Email addresses were trimmed and converted to lowercase.
- Registration dates were standardised.
- Account types and loyalty tiers were standardised.
- South African phone numbers were converted to international format using the `+27` country code where valid.
- Marketing opt-in values were converted to Boolean values.

### Products

- Exact duplicates were removed.
- Product identifiers were checked for conflicts.
- Product categories and sub-categories were standardised.
- Pricing fields were converted to decimal values.
- A derived `below_cost_flag` was used to identify products where retail price is lower than cost price.

### Orders

- Duplicate and conflicting order records were handled.
- Order dates were standardised.
- Order status codes were mapped to descriptive values.
- Monetary amounts were converted to decimal values.
- Customer and product references were validated.

### Transactions

- Duplicate transaction records were handled.
- Transaction dates and monetary values were standardised.
- Payment method representations were normalised.
- Successful payment indicators were converted to Boolean values.
- Order references were validated against the target Orders dataset.

## Data Quality Results

The final quarantine table contains **6,345 records**.

| Source dataset | Quarantined records |
|---|---:|
| Customers | 167 |
| Products | 0 |
| Orders | 2,349 |
| Transactions | 3,829 |
| **Total** | **6,345** |

Quarantine records are categorised by reason code, including:

- `MISSING_CUSTOMER_NAME`
- `INVALID_ORDER_AMOUNT`
- `ORPHAN_CUSTOMER_REFERENCE`
- `ORPHAN_PRODUCT_REFERENCE`
- `INVALID_TRANSACTION_AMOUNT`
- `MISSING_MANDATORY_TRANSACTION_FIELD`
- `ORPHAN_ORDER_REFERENCE`

The quarantine dataset preserves rejected records for traceability and further investigation.

## Migration Validation

The Gold layer was evaluated using the following checks:

| Validation | Result |
|---|---|
| Primary-key uniqueness | PASS |
| Mandatory-field null checks | PASS |
| Customer referential integrity | PASS |
| Product referential integrity | PASS |
| Transaction-to-order referential integrity | PASS |
| Missing mandatory records | 0 |

Row counts were also compared across Bronze, Silver and Gold to support migration reconciliation.

## Project Structure

The project notebooks are organised by migration stage:

```text
ubuntu-retail-data-migration/
│
├── 01_data_profiling
│
├── 02_bronze_ingestion
│
├── 03_silver_transformations
│
├── 04_gold_layer
│
├── 05_migration_validation
│
├── 06_source_to_target_mapping
│
├── 07_data_quality_report
│
└── README.md
```


## Key Engineering Concepts Demonstrated

- Medallion Architecture.
- ETL and data migration.
- Data profiling and quality assessment.
- PySpark DataFrame transformations.
- Spark SQL.
- Delta Lake tables and transaction history.
- Data deduplication and conflict resolution.
- Data type standardisation.
- Data quarantine and error handling.
- Referential integrity validation.
- Source-to-target mapping.
- Version control using Git and GitHub.

## How to Explore the Project

1. Clone or open the repository.
2. Review the data profiling notebook to understand the original data quality issues.
3. Explore Bronze ingestion to see how the source datasets were ingested.
4. Review Silver transformations to understand the cleaning and quarantine logic.
5. Explore the Gold layer to inspect the final target tables.
6. Review the source-to-target mapping and data quality report for documentation and validation evidence.

The project was developed in Databricks. Access to the original CSV datasets and the Databricks workspace may be required to reproduce the full pipeline.

## Data and Privacy

The project uses legacy retail datasets supplied for the capstone exercise. Raw source files are not included in this public repository.

## Author

**Joy Kgomo**

Computer Science Honours Student | Aspiring Data Engineer

GitHub: [Joy-Kgomo1](https://github.com/Joy-Kgomo1)

LinkedIn: [Joy Kgomo](https://www.linkedin.com/in/joy-kgomo-787284293/)

---

*This project was completed as part of the Witle Academy Data Engineering Capstone.*
