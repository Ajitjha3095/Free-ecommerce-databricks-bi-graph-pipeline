<div align="center">

<img width="754" height="468" alt="image" src="https://github.com/user-attachments/assets/fdf4d6b5-1207-41ee-8100-b59c6727778e" />


# 🛒 E-Commerce Analytics Pipeline & Dashboard

### End-to-End BI Project — Data Extraction → Cleaning → Power BI · Tableau · Looker Studio

![API](https://img.shields.io/badge/API-Products_REST-orange?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-Databricks-red?style=for-the-badge)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366?style=for-the-badge&logo=delta&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-KPI%20Measures-5E5E5E?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Relationships-2F855A?style=for-the-badge)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)



> A complete end-to-end analyst portfolio project built across three industry-standard BI platforms.
> E-Commerce product REST API → Raw data → Cleaning → Modeling → Power BI · Tableau · Looker Studio

</div>

---


## Table of Contents

- [Live Demos](#live-demos)
- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Data Source](#data-source)
- [Dataset Overview](#dataset-overview)
- [Category Coverage Snapshot](#category-coverage-snapshot)
- [ETL Workflow](#etl-workflow)
- [Project Phases](#project-phases)
- [Data Architecture](#data-architecture)
- [Data Storage](#data-storage)
- [Transformed Schema Blueprint](#transformed-schema-blueprint)
- [Data Model](#data-model)
- [Dashboard Features](#dashboard-features)
- [Key Business Metrics](#key-business-metrics)
- [Key Insights](#key-insights)
- [Tech Stack](#tech-stack)
- [Skills Demonstrated](#skills-demonstrated)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Author](#author)
- [License](#license)

---

## Live Demos

A single-page BI dashboard analysing product pricing, category performance, customer engagement, and review contribution across 5 core categories — built in Power BI, Tableau, and Looker Studio from the **same governed Delta table**.

| Platform | Link |
|---|---|
| Power BI | See `dashboards/powerbi/` folder (`.pbix` file + build guide) |
| Tableau Public | [E-Commerce Enterprise Insights Dashboard](https://public.tableau.com/app/profile/ajit.jha/viz/E-CommerceEnterpriseInsightsDashboard/Dashboard1) |
| Looker Studio | [E-Commerce Enterprise Insights Dashboard](https://datastudio.google.com/s/i38b0fMWlwE) |
| GitHub Repo | [Ajitjha3095/Free-ecommerce-databricks-bi-graph-pipeline](https://github.com/Ajitjha3095/Free-ecommerce-databricks-bi-graph-pipeline) |

## Project Overview

This project demonstrates an end-to-end data engineering and business intelligence workflow using Databricks, PySpark, Delta Lake, and modern visualization tools.
The pipeline extracts product data from a public e-commerce REST API, enforces a strict schema on ingestion, performs data cleaning and transformation in Databricks, stores the processed data as Unity Catalog Delta Tables, and delivers interactive dashboards using Power BI, Tableau, and Google Looker Studio.
The project showcases practical data engineering concepts including API ingestion, schema enforcement, nested JSON flattening, idempotent loading, and business intelligence reporting.

### Headline KPIs

| Metric | Value | Definition |
|---|---:|---|
| Total Products | **50** | Distinct `product_id` in the Gold layer |
| Average Price | **$272.92** | `AVG(price_usd)` across the catalogue |
| Engagement Score | **9.69** | `AVG(rating_stars × LOG10(review_count + 1))` |
| Total Reviews | **6,948** | `SUM(review_count)` |
| Rating Band | **4.25★ – 4.84★** | Lowest / highest category-level rating |
| Categories | **5** | Electronics, Beauty, Fashion, Home, Health |

## Business Problem

E-commerce catalogue teams generate large volumes of product, pricing, and customer-feedback data across multiple categories. Stakeholders require a centralized analytical view to understand:

- Price distribution across the product catalogue
- Category and sub-category performance
- Customer engagement concentration and drop-off
- Review share contribution by category
- Relationship between price, rating, and review volume
- Consistency of reported KPIs across multiple BI platforms

This project builds a scalable analytics pipeline to transform raw API data into meaningful business insights.

## Project Objectives

1. Extract raw product data from a live REST API using Python `requests`.
2. Enforce a strict schema on ingestion to protect against bad data.
3. Flatten nested JSON structures and prune unnecessary fields with PySpark.
4. Convert integer `priceCents` into analytical `price_usd` values.
5. Validate data quality through fail-fast pipeline assertions.
6. Persist a governed Delta table inside the Databricks Unity Catalog.
7. Implement idempotent `MERGE` upserts for safe, repeatable re-runs.
8. Optimise the Gold table with `OPTIMIZE ... ZORDER` for BI performance.
9. Export a single-file, portable CSV into a Unity Catalog Volume.
10. Build Power BI, Tableau, and Looker Studio dashboards from the same Gold table.
11. Publish the project, dataset, and documentation through GitHub.

## DATA

Overview of the dataset used in this project.

### Data Source

This project uses a public e-commerce products REST API, which provides comprehensive information about products across multiple categories, brands, and price points.

API Endpoint

```text
https://dummyjson.com/products?limit=50
```

### Dataset Overview

The dataset contains product metadata, including:

| Column Name        | Data Type | Description                                  |
|--------------------|-----------|----------------------------------------------|
| `id`               | Integer   | Unique identifier for each product           |
| `title`            | String    | Name of the product                          |
| `description`      | Text      | Short product description                    |
| `category`         | String    | Product category (e.g., Electronics, Beauty)  |
| `priceCents`       | Integer   | Product price stored in cents                |
| `discountPercentage`| Double   | Discount applied to the product              |
| `rating`           | Double    | Average customer rating (0–5)                |
| `reviewCount`      | Integer   | Number of customer reviews                   |
| `stock`            | Integer   | Units available in inventory                 |
| `brand`            | String    | Company or label that produced the product   |
| `sku`              | String    | Stock-keeping unit code                      |
| `meta`             | Struct    | Nested object with barcode and timestamps    |
| `thumbnail`        | URL       | Link to product thumbnail image              |
| `images`           | Array     | List of product image URLs                   |

### Dataset Attributes

| Attribute | Details |
|---|---|
| Business Context | Multi-category e-commerce product catalogue |
| Source System | Public REST API (JSON payload) |
| Time Period | 2026 |
| Records | 50 unique products |
| Raw Columns | 14 |
| Categories | 5 — Electronics, Beauty, Fashion, Home, Health |
| Review Volume | 6,948 total reviews |
| Dataset Type | Public product catalogue sample |
| File Format | JSON (source) · Delta Lake + CSV (curated) |
| Grain | 1 row per product |
| PII | None — product-level data only |

### Category Coverage Snapshot

| Category | Avg Rating | Engagement Score | Review Share |
|---|---:|---:|---:|
| Health & Fitness | 4.54 | 10.99 | 24.60% |
| Electronics & Gadgets | 4.61 | 10.65 | 21.35% |
| Beauty & Personal Care | 4.38 | 3.25 | 19.85% |
| Fashion & Apparel | 4.25 | 3.51 | 17.82% |
| Home & Kitchen | 4.84 | 3.55 | 13.40% |

### Data Quality & Cleaning

The following data preparation steps were performed using PySpark:

- Removed duplicate records based on product ID
- Enforced a strict schema at ingestion to reject malformed records
- Flattened nested JSON structures into queryable columns
- Standardized and trimmed all text fields
- Converted `priceCents` into analytical `price_usd` values
- Validated null and missing values
- Filtered records with non-positive prices or ratings outside the 0–5 range
- Derived an engagement score metric for ranking analysis

### Dataset Disclaimer

This dataset is sourced from a public REST API (product catalogue sample) and is used for educational, portfolio, and data analytics practice purposes.
It does not represent real customers, real transactions, or confidential financial information, and it contains **no personally identifiable information (PII)**.

## ETL Workflow

### Extract

Data was extracted from the e-commerce products REST API using Python and loaded into a Spark DataFrame within Databricks, with a strictly enforced schema to protect against bad data.

```python
df_raw = spark.createDataFrame(raw_data, schema=schema)
```

### Transform

Data transformation activities included:

- Nested JSON flattening
- Duplicate removal
- Data validation
- Currency standardization (cents to dollars)
- Text standardization
- Category and sub-category derivation
- Engagement score calculation
- Data quality checks

```python
.withColumn("price_usd", round(col("priceCents") / 100, 2).alias("price_usd"))
```

### Load

The cleaned dataset was stored as a Delta Table in Databricks Unity Catalog using idempotent MERGE upserts, then optimized for analytical query performance.

```sql
MERGE INTO workspace.gold_ecommerce_layer.cleaned_products AS tgt
USING      workspace.gold_ecommerce_layer.cleaned_products_staging AS src
   ON tgt.product_id = src.product_id
WHEN MATCHED     THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

OPTIMIZE workspace.gold_ecommerce_layer.cleaned_products
ZORDER BY (category, price_usd);
```

A single-file CSV was also exported to a Unity Catalog Volume for portable distribution:

```python
(spark.table(GOLD_TABLE)
      .select(*export_cols)
      .coalesce(1)                       # consolidate partitions into one file
      .write.mode("overwrite")
      .option("header", "true")
      .csv(EXPORT_PATH))
```

## Project Phases

| Phase | Activity | Key Code |
|---|---|---|
| **1. Ingestion & Schema Enforcement** | Raw JSON fetched with `requests` and cast into an explicit schema to protect against bad data | `df_raw = spark.createDataFrame(raw_data, schema=schema)` |
| **2. Cleaning & Transformation** | Nested JSON flattened, redundant fields removed, `priceCents` converted to dollars | `round(col("priceCents") / 100, 2).alias("price_usd")` |
| **3. Delta Lake Storage** | Governed table written to the Unity Catalog schema with idempotent upserts | `MERGE INTO ...gold_ecommerce_layer.cleaned_products` |
| **4. Single-File CSV Export** | Partitions consolidated into one node and exported to a UC Volume | `coalesce(1)` → `/Volumes/.../cleaned_products_csv` |

### Phase Transformation Detail

| Step | Transformation | Rationale |
|---|---|---|
| 2.1 | `meta` struct expanded → `created_at`, `updated_at` | Nested payload made queryable |
| 2.2 | `initcap(trim(category))` → `category` / `sub_category` | Two-tier taxonomy, standardised casing |
| 2.3 | `priceCents / 100` → `price_usd` (Double) | Integer cents converted to reporting currency |
| 2.4 | Derived `engagement_score` | Rating-weighted, volume-damped engagement metric |
| 2.5 | Column pruning to the Gold contract | Removes `description`, `images`, `thumbnail`, `tags` |
| 2.6 | DQ filters: non-null price > 0, `rating ∈ [0,5]` | Excludes unanalysable records |

## Data Architecture

```mermaid
flowchart TD
    A[🌐 E-Commerce Products API] --> B[🐍 Python Requests]
    B --> C[🔒 Schema Enforcement]
    C --> D[⚡ PySpark DataFrame]
    D --> E[🧹 Data Cleaning & Flattening]
    E --> F[🗄️ Unity Catalog]
    F --> G[📦 Delta Table]
    G --> H[📁 UC Volume CSV Export]
    G --> I[📊 Power BI / Tableau / Looker Studio]
    H --> I

    style A fill:#4CAF50,color:#fff,stroke:#388E3C
    style B fill:#2196F3,color:#fff,stroke:#1565C0
    style C fill:#8E44AD,color:#fff,stroke:#6A1B9A
    style D fill:#FF9800,color:#fff,stroke:#E65100
    style E fill:#9C27B0,color:#fff,stroke:#6A1B9A
    style F fill:#F44336,color:#fff,stroke:#B71C1C
    style G fill:#009688,color:#fff,stroke:#00695C
    style H fill:#607D8B,color:#fff,stroke:#455A64
    style I fill:#3F51B5,color:#fff,stroke:#1A237E
```

### Medallion Layer Mapping

| Layer | Object | Purpose |
|---|---|---|
| **Bronze** | `df_raw` (schema-enforced DataFrame) | Raw API payload, fail-fast validation |
| **Silver** | `df_clean` (flattened + typed) | Nested JSON flattened, units normalised, DQ filters |
| **Gold** | `workspace.gold_ecommerce_layer.cleaned_products` | Governed, analytics-ready Delta table |
| **Serving** | `/Volumes/workspace/gold_ecommerce_layer/exports/cleaned_products_csv` | Single-file CSV for portable distribution |

## Data Storage

Platform: Databricks Free Edition

Catalog: workspace

Schema: gold_ecommerce_layer

Table: cleaned_products

Storage Format: Delta Lake

Export Volume: /Volumes/workspace/gold_ecommerce_layer/exports/cleaned_products_csv

The final cleaned dataset is stored as a managed Delta Table within Unity Catalog, enabling efficient querying and reporting. The table is optimized with Z-ordering on category and price to accelerate BI aggregations, and the CSV export is consolidated to a single file inside a Unity Catalog Volume for portable distribution.

### Transformed Schema Blueprint

| Column | Type | Key | Description |
|---|---|:--:|---|
| `product_id` | String | PK | Unique primary product key (from source `id`) |
| `product_name` | String | | Full item name, trimmed |
| `category` | String | FK | Top-tier e-commerce taxonomy tag |
| `sub_category` | String | | Second-tier taxonomy tag |
| `price_usd` | Double | | Standard product price in US Dollars (`priceCents / 100`) |
| `rating_stars` | Double | | Customer rating, 0–5 scale |
| `review_count` | Integer | | Number of customer reviews |
| `engagement_score` | Double | | `rating_stars × LOG10(review_count + 1)` |
| `stock` | Integer | | Units available |
| `brand` | String | | Manufacturer / label |
| `sku` | String | | Stock-keeping unit code |
| `discountPercentage` | Double | | Source discount rate |
| `created_at` / `updated_at` | Timestamp | | Record lifecycle stamps from nested `meta` |
| `_ingested_at` | Timestamp | | Pipeline audit column (lineage / freshness) |

## Data Model

The Gold table acts as a single governed serving object; the CSV export is projected to the exact columns required by the BI layer.

```text
cleaned_products (Delta · Unity Catalog)
              │
              ├── Governance & Audit Columns
              │      product_id · _ingested_at · created_at
              │
              └── BI Export Projection (8 columns)
                     product_id · product_name · category · sub_category
                     price_usd · rating_stars · review_count · engagement_score
```

### Column Groups

| Group | Columns |
|---|---|
| Identity & Taxonomy | `product_id`, `product_name`, `category`, `sub_category` |
| Commercial Measures | `price_usd`, `discountPercentage`, `stock` |
| Customer Feedback Measures | `rating_stars`, `review_count`, `engagement_score` |
| Audit & Lineage | `created_at`, `updated_at`, `_ingested_at` |

## Dashboard Features

### Google Looker Studio

Interactive dashboard providing:

- Price Overview and Distribution
- Category Performance Scorecards
- Top Product Ranking
- Engagement and Review Metrics
- Review Share Contribution
- Interactive Category Filtering

Dashboard: _Add your Looker Studio live report link_

### Tableau Dashboard

Interactive visual analytics including:

- Average Rating Trend by Category
- Top 5 Products by Price
- Engagement Score Comparison
- Review Share Contribution
- Category and Sub-Category Drill-Down
- Dynamic Filtering and Highlighting

Dashboard: _Add your Tableau Public link_

### Power BI Dashboard

Developed using Microsoft Power BI Desktop.

- KPI Cards — Total Products, Average Price, Engagement Score, Total Reviews
- Top Products by Price
- Average Rating Line Chart
- Engagement Score Line Chart
- Review Share Contribution by Category
- Category Slicer applied across all visuals
- DAX measures for KPI consistency

| Visual | Type | Encoding |
|---|---|---|
| KPI band | Card × 4 | Total Products · Average Price · Engagement Score · Total Reviews |
| Average Rating Line Chart | Line | `category` → `AVG(rating_stars)` |
| Top Products by Price | Horizontal bar | `product_name` (Top 5) → `AVG(price_usd)` |
| Engagement Score Line Chart | Line | `category` → `AVG(engagement_score)` |
| Review Share Contribution | Column | `category` → `review_count / TOTAL(review_count)` |
| Category | Slicer | `category`, applied to the full page |

## Key Business Metrics

| Metric | Formula |
|---|---|
| Total Products | `COUNT(DISTINCT product_id)` |
| Average Price | `SUM(price_usd) / COUNT(product_id)` |
| Engagement Score | `AVG(rating_stars × LOG10(review_count + 1))` |
| Total Reviews | `SUM(review_count)` |
| Review Share % | `category_reviews / total_reviews` |
| Average Rating | `AVG(rating_stars)` |
| Price Rank | `RANK_DENSE(AVG(price_usd))` |
| Reviews per Product | `SUM(review_count) / COUNT(DISTINCT product_id)` |

## Key Insights

| # | Insight | Evidence | Recommended Action |
|:-:|---|---|---|
| 1 | Ratings are consistent, engagement is not | Rating spread only 0.59★ (4.84 → 4.25) vs Engagement Score falling 10.99 → 3.25 | Treat engagement — not quality — as the growth lever |
| 2 | Health & Fitness dominates conversation | 24.60% of all reviews; top two categories ≈ 46.5% | Protect momentum and replicate the review funnel |
| 3 | Engagement cliff after the top two categories | 10.65 (Electronics) → 3.55 (Home & Kitchen) | Audit post-purchase review prompts |
| 4 | Extreme price concentration | One SKU at ~$3.3K against a $272.92 catalogue mean | Review margin and stock exposure |
| 5 | Home & Kitchen leads satisfaction | Highest rating at 4.84★ | Use as the quality benchmark |
| 6 | Fashion & Apparel lags on both axes | Lowest rating (4.25★) and low review share (17.82%) | Prioritise fit/sizing guidance and returns analytics |

## Tech Stack

### Data Engineering

| Technology | Purpose |
|---|---|
| Databricks Free Edition | Managed Spark compute and orchestration |
| PySpark | Schema enforcement, transformation, aggregation |
| Python (`requests`) | API ingestion |
| Spark SQL | Analytical queries and MERGE operations |
| Unity Catalog | Governance, lineage, access control |
| Delta Lake | ACID storage, upserts, time travel |
| UC Volumes | Single-file CSV distribution |
| REST API (JSON) | Source system and raw data extraction |

### Data Visualization

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Executive business intelligence dashboard |
| DAX | KPI and analytical calculations |
| Tableau Public | Interactive visual analytics |
| Google Looker Studio | Web-based reporting and sharing |
| CSV | Portable dataset export and distribution |

## Skills Demonstrated

### Data Engineering

- REST API Integration
- Data Ingestion
- Schema Enforcement
- PySpark Transformations
- Nested JSON Flattening
- Delta Lake Storage
- Unity Catalog Management
- Data Quality Validation
- Idempotent Pipeline Design (MERGE)
- Performance Tuning (OPTIMIZE, ZORDER)

### Analytics Engineering

- Data Modeling
- KPI Development
- Business Metrics Design
- Unit Standardization
- Metric Consistency Across BI Tools

### Business Intelligence

- Power BI
- DAX Measures
- Tableau
- Looker Studio
- Interactive Dashboard Development
- Data Storytelling

## Repository Structure

```text
Free-ecommerce-databricks-bi-graph-pipeline/
│
├── Dataset/                        # Dataset
│   └── cleaned_products.csv        # Cleaned product dataset (single-file export)
│
├── notebooks/                      # ETL Pipeline
│   └── ecommerce_data_pipeline.py  # API extraction, cleaning, storage, and export
│
├── dashboards/                     # Business Intelligence Dashboards
│   ├── powerbi/                    # Power BI build guide and DAX measures
│   ├── tableau/                    # Tableau build guide and calculated fields
│   
├── assets/                         # Dashboard previews and documentation assets
│   └── dashboard.png               # Dashboard screenshot
│
├── LICENSE                         # Project license
└── README.md                       # Project documentation
```

### Folder Description

| Folder/File        | Purpose                                                                         |
| ------------------ | ------------------------------------------------------------------------------- |
| **Dataset/**       | Contains the cleaned dataset exported from the Databricks pipeline.             |
| **notebooks/**     | Contains the Databricks ETL pipeline used to extract, clean, and store data.    |
| **dashboards/**    | Stores BI build guides and dashboard specifications for all three platforms.    |
| **assets/**        | Contains dashboard screenshots and images used in documentation.                |
| **requirements.txt**| Lists the Python packages required to run the pipeline locally.                |
| **LICENSE**        | Defines the project's usage and distribution terms.                             |
| **README.md**      | Provides project overview, architecture, setup instructions, and documentation. |


## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/Ajitjha3095/Free-ecommerce-databricks-bi-graph-pipeline.git
cd Free-ecommerce-databricks-bi-graph-pipeline
```

### 2. Open Databricks

* Sign in to Databricks Free Edition.
* Create a new notebook.
* Upload or copy the ETL script from `notebooks/ecommerce_data_pipeline.py`.

### 3. Execute the ETL Pipeline

Run the notebook to:

* Extract data from the e-commerce products API
* Create a PySpark DataFrame with an enforced schema
* Clean and transform the data
* Save the processed dataset to Unity Catalog
* Export a single-file CSV to a Unity Catalog Volume

### 4. Verify Data Storage

Confirm that the table has been successfully created:

```text
Catalog: workspace
Schema : gold_ecommerce_layer
Table  : cleaned_products
```

### 5. Explore Dashboards

Open the dashboards to analyze product and category insights:

* Power BI Desktop
* Tableau Public
* Looker Studio

### 6. Review Results

Use the dashboards to explore:

* Price distribution
* Category performance
* Top product ranking
* Engagement and review trends
* Review share contribution
* Interactive filtering and reporting



---

## Author

**Ajit Jha**
*Data Analytics & Data Engineering Portfolio Project*

- **GitHub:** [Ajitjha3095](https://github.com/Ajitjha3095)
- **LinkedIn:** [Ajit Jha](https://www.linkedin.com/in/ajitjha01/)

---

## License

This project is licensed under the **MIT License**.
See the [LICENSE](LICENSE) file for details.
