<div align="center">

<img width="900" alt="E-Commerce Enterprise Insights Dashboard" src="assets/dashboard.png" />

# 🛒 E-Commerce Enterprise Insights

### End-to-End Data Engineering, Business Intelligence & Delta Lake Analytics Portfolio Project


---

![Databricks](https://img.shields.io/badge/Databricks-Unity%20Catalog-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-ACID%20Tables-00ADD4?style=for-the-badge)
![Schema Enforcement](https://img.shields.io/badge/Schema-Enforcement-8E44AD?style=for-the-badge)
![Spark SQL](https://img.shields.io/badge/Spark%20SQL-Transformations-E25A1C?style=for-the-badge)
![REST API](https://img.shields.io/badge/REST%20API-JSON%20Ingestion-4B5563?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

> A complete end-to-end data engineering and analytics portfolio project built on the Databricks Lakehouse  
> and delivered across three industry-standard BI platforms.  
> REST API (JSON) → PySpark → Schema Enforcement → Delta Lake (Unity Catalog) → Single-File CSV → Power BI · Tableau · Looker Studio

</div>

## Live Demos

A single-page BI dashboard analysing product pricing, category performance, customer engagement, and review contribution across 5 core e-commerce categories — built in Power BI, Tableau, and Looker Studio from the **same governed Delta table**.

| Platform | Link |
|---|---|
| Power BI | See `/PowerBI` folder (`.pbix` file) |
| Tableau Public | [Add Tableau Public URL](#-project-resources) |
| Looker Studio | [Add Looker Studio URL](#-project-resources) |
| Databricks Notebook | See `/Notebooks` folder (`Ecommerce_ETL_Databricks.py`) |
| Gold Table (Unity Catalog) | `workspace.gold_ecommerce_layer.cleaned_products` |
| GitHub Repo | [Ajitjha3095/Free-ecommerce-databricks-bi-graph-pipeline](https://github.com/Ajitjha3095/Free-ecommerce-databricks-bi-graph-pipeline) |

---

## 📌 Executive Summary

**E-Commerce Enterprise Insights** is an end-to-end data engineering and analytics portfolio project demonstrating how raw API data can be transformed into a governed, high-performance analytics asset and consumed by multiple BI platforms from a single source of truth.

The project uses **Python (`requests`)** for API extraction, **PySpark on Databricks** for schema enforcement and transformation, **Delta Lake with Unity Catalog** for governed storage, **Power BI, Tableau, and Looker Studio** for business intelligence and visualisation, and **Spark SQL** for analytical validation.

The solution covers:

- REST API extraction with strict schema enforcement
- Nested JSON flattening and unit standardisation (`priceCents` → `price_usd`)
- Data quality validation and pipeline assertions
- Delta Lake storage with idempotent `MERGE` upserts
- Unity Catalog governance, lineage, and access control
- Single-file CSV distribution through a UC Volume
- Executive KPI development across three BI platforms
- Category, product, pricing, and engagement analysis

### Headline KPIs

| Metric | Value |
|---|---:|
| 🏷️ Total Products | **50** |
| 💵 Average Price | **$272.92** |
| ⚡ Engagement Score | **9.69** |
| 💬 Total Reviews | **6,948** |
| ⭐ Rating Band | **4.25★ – 4.84★** |
| 🗂️ Categories | **5** (Electronics, Beauty, Fashion, Home, Health) |

---

## 🎯 Business Problem

Catalogue and commercial teams need a consolidated, trustworthy view of product performance across categories, price bands, and customer feedback — without manually reconciling API pulls or spreadsheets.

This project addresses questions such as:

- How is price distributed across the product catalogue?
- Which products and categories sit at the premium end of the price curve?
- Where is customer engagement concentrated — and where is it collapsing?
- Which categories dominate review volume, and which are under-represented?
- Do higher-priced products attract stronger or weaker ratings?
- Is product quality consistent, or does it vary materially by category?
- Can one governed dataset reliably power three different BI platforms?
- How do we guarantee re-runs never duplicate or corrupt reported numbers?

---

## 💼 Project Objectives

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

---

## 🏗️ Solution Architecture

```text
                  REST API (JSON payload)
                            │
                            ▼
                   Python / requests
                            │
                  Schema Enforcement (StructType)
                            │
                            ▼
                       PySpark (df_raw)
                            │
        Cleaning & Transformation (flatten · standardise · derive)
                            │
                            ▼
                  Quality Gates (assertions)
                            │
                            ▼
            Delta Lake · Unity Catalog (MERGE + ZORDER)
                            │
                            ▼
             Single-File CSV Export (UC Volume)
                            │
             ┌──────────────┼──────────────┐
             ▼              ▼              ▼
         Power BI        Tableau     Looker Studio
        (DirectQuery)   (Live/Extract)  (BigQuery sync)
```

### Medallion Layer Mapping

| Layer | Object | Purpose |
|---|---|---|
| **Bronze** | `df_raw` (schema-enforced DataFrame) | Raw API payload, fail-fast validation |
| **Silver** | `df_clean` (flattened + typed) | Nested JSON flattened, units normalised, DQ filters |
| **Gold** | `workspace.gold_ecommerce_layer.cleaned_products` | Governed, analytics-ready Delta table |
| **Serving** | `/Volumes/workspace/gold_ecommerce_layer/exports/cleaned_products_csv` | Single-file CSV for portable distribution |

---

## 🚀 Project Phases

### Phase 1 — Ingestion & Schema Enforcement

Fetches raw JSON data using the `requests` library and converts it into a Spark DataFrame with a **strictly enforced schema** to protect against bad data.

```python
df_raw = spark.createDataFrame(raw_data, schema=schema)
```

**Engineering controls:** explicit `StructType` contract · `response.raise_for_status()` · 30-second request timeout · ingestion logged with HTTP status and record count.

---

### Phase 2 — Cleaning & Transformation

Flattens nested JSON structures, removes unnecessary fields, and divides `priceCents` by 100 to calculate actual dollar amounts (`price_usd`).

```python
.withColumn("price_usd", round(col("priceCents") / 100, 2).alias("price_usd"))
```

**Operations performed:**

| Step | Transformation | Rationale |
|---|---|---|
| 2.1 | `meta` struct expanded → `created_at`, `updated_at` | Nested payload made queryable |
| 2.2 | `initcap(trim(category))` → `category` / `sub_category` | Two-tier taxonomy, standardised casing |
| 2.3 | `priceCents / 100` → `price_usd` (Double) | Integer cents converted to reporting currency |
| 2.4 | Derived `engagement_score` | Rating-weighted, volume-damped engagement metric |
| 2.5 | Column pruning to the Gold contract | Removes `description`, `images`, `thumbnail`, `tags` |
| 2.6 | DQ filters: non-null price > 0, `rating ∈ [0,5]` | Excludes unanalysable records |

---

### Phase 3 — Delta Lake Storage

Creates a dedicated catalog database schema and saves the final, high-performance structured table directly inside the Databricks **Unity Catalog**.

```sql
CREATE SCHEMA IF NOT EXISTS workspace.gold_ecommerce_layer;
CREATE VOLUME  IF NOT EXISTS workspace.gold_ecommerce_layer.exports;

MERGE INTO workspace.gold_ecommerce_layer.cleaned_products AS tgt
USING      workspace.gold_ecommerce_layer.cleaned_products_staging AS src
   ON tgt.product_id = src.product_id
WHEN MATCHED     THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

OPTIMIZE workspace.gold_ecommerce_layer.cleaned_products
ZORDER BY (category, price_usd);
```

> **Key table:** `workspace.gold_ecommerce_layer.cleaned_products`

---

### Phase 4 — Single-File CSV Export

Consolidates Spark's distributed partitions into one node to export a clean, portable CSV file directly into a Databricks storage **Volume**.

```python
(spark.table(GOLD_TABLE)
      .select(*export_cols)
      .coalesce(1)                       # N partitions → exactly 1 file
      .write.mode("overwrite")
      .option("header", "true")
      .csv(EXPORT_PATH))
```

> **Export path:** `/Volumes/workspace/gold_ecommerce_layer/exports/cleaned_products_csv`

**Post-export validation:** the notebook asserts exactly one non-empty `part-*.csv` file exists before reporting success.

---

## 📂 Repository Structure

```text
Free-ecommerce-databricks-bi-graph-pipeline/
│
├── Notebooks/
│   └── Ecommerce_ETL_Databricks.py        ← Phases 1–4, Databricks-source format
│
├── DataSet/
│   └── cleaned_products.csv               ← Published single-file export (header + schema)
│
├── PowerBI/
│   └── PowerBI_Build_Guide.md             ← Connection, DAX measures, canvas spec
│
├── Tableau/
│   └── Tableau_Build_Guide.md             ← Connection, calculated fields, dashboard spec
│
├── Looker/
│   └── Looker_Build_Guide.md              ← BigQuery sync path, report spec, styling
│
├── assets/
│   └── dashboard.png                      ← Dashboard screenshot
│
├── requirements.txt
└── README.md
```

---

## 📊 Dataset Overview

| Attribute | Details |
|---|---|
| Business Context | Multi-category e-commerce product catalogue |
| Source System | Public REST API (JSON payload) |
| Records | 50 unique products |
| Categories | 5 — Electronics, Beauty, Fashion, Home, Health |
| Review Volume | 6,948 total reviews |
| Time Period | 2026 |
| Storage Format | Delta Lake (Unity Catalog) + CSV export |
| Delivery | Power BI · Tableau · Looker Studio |
| Grain | 1 row per product |
| PII | None — product-level data only |

### Category Coverage Snapshot

| Category | Avg Rating | Engagement Score | Review Share |
|---|---:|---:|---:|
| Health & Fitness | 4.54 | 10.99 | 24.60% |
| Electronics & Gadgets | 4.61 | 10.65 | 21.35% |
| Home & Kitchen | 4.84 | 3.55 | 13.40% |
| Fashion & Apparel | 4.25 | 3.51 | 17.82% |
| Beauty & Personal Care | 4.38 | 3.25 | 19.85% |

---

## 📋 Data Dictionary — Transformed Schema Blueprint

| Column | Type | Key | Description |
|---|---|:--:|---|
| `product_id` | String | **PK** | Unique primary product key (from source `id`) |
| `product_name` | String | | Full item name, trimmed |
| `category` | String | FK | Top-tier e-commerce taxonomy tag |
| `sub_category` | String | | Second-tier taxonomy tag |
| `price_usd` | Double | | Standard product price in **US Dollars** (`priceCents / 100`) |
| `rating_stars` | Double | | Customer rating, 0–5 scale |
| `review_count` | Integer | | Number of customer reviews |
| `engagement_score` | Double | | `rating_stars × LOG10(review_count + 1)` |
| `stock` | Integer | | Units available |
| `brand` | String | | Manufacturer / label |
| `sku` | String | | Stock-keeping unit code |
| `discountPercentage` | Double | | Source discount rate |
| `created_at` / `updated_at` | Timestamp | | Record lifecycle stamps from nested `meta` |
| `_ingested_at` | Timestamp | | Pipeline audit column (lineage / freshness) |

**BI-facing export projection (8 columns):**
`product_id`, `product_name`, `category`, `sub_category`, `price_usd`, `rating_stars`, `review_count`, `engagement_score`

---

## 🐼 Data Preparation — Databricks & PySpark

### Workflow

```text
REST API (JSON)
   │
   ▼
requests.get() — HTTP 200 Validation
   │
   ▼
Schema Enforcement (StructType Contract)
   │
   ▼
Spark DataFrame (df_raw)
   │
   ▼
Flatten Nested JSON (meta → columns)
   │
   ▼
Transform (priceCents → price_usd · derive sub_category)
   │
   ▼
Quality Assertions (row count · key uniqueness · null checks)
   │
   ▼
Delta MERGE into Unity Catalog (Gold Table)
   │
   ▼
OPTIMIZE + ZORDER (BI Performance Tuning)
   │
   ▼
coalesce(1) → Single-File CSV (UC Volume)
```

### Preparation Activities

- API ingestion using Python `requests`
- Schema declaration and enforcement
- Nested JSON structure flattening
- Data-type casting and validation
- Cent-to-dollar currency conversion
- Category / sub-category standardisation
- Missing-value and duplicate validation
- Business-rule filtering
- Derived metric generation
- Idempotent Delta table write
- Table optimisation and Z-ordering
- Single-file CSV export and validation

---

## 📁 Data Model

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

**Identity & Taxonomy**

```text
product_id
product_name
category
sub_category
```

**Commercial Measures**

```text
price_usd
discountPercentage
stock
```

**Customer Feedback Measures**

```text
rating_stars
review_count
engagement_score
```

---

# 📊 Power BI — Enterprise Insights Dashboard

The Power BI report provides an executive-level view of catalogue performance using a DirectQuery connection to the Databricks SQL Warehouse.

### Key KPIs

- Total Products
- Average Price (USD)
- Engagement Score
- Total Reviews
- Average Rating

### Key Visuals

- Average Rating Line Chart (by category)
- Top Products by Price — Top 5 horizontal bar
- Engagement Score Line Chart (by category)
- Review Share Contribution (by category)
- Category slicer applied to every visual

### DAX Measures

```dax
Total Products      = DISTINCTCOUNT ( cleaned_products[product_id] )
Average Price       = ROUND ( AVERAGE ( cleaned_products[price_usd] ), 2 )
Total Reviews       = SUM ( cleaned_products[review_count] )
Engagement Score    = ROUND ( AVERAGE ( cleaned_products[engagement_score] ), 2 )
Review Share %      = DIVIDE ( [Total Reviews], CALCULATE ( [Total Reviews], ALLSELECTED ( cleaned_products ) ) )
```

### Analytical Focus

- Pricing distribution and premium SKU concentration
- Category-level rating consistency
- Engagement concentration and drop-off
- Review share contribution
- Top-product ranking
- Interactive category filtering and drill-through

> Full build guide: [`PowerBI/PowerBI_Build_Guide.md`](PowerBI/PowerBI_Build_Guide.md)

---

# 📈 Tableau — Interactive Visual Analytics

Tableau provides an additional interactive visualisation layer using the same governed Delta table through the native Databricks connector.

### Analysis Areas

- Average rating trend by category
- Top 5 products by price
- Engagement score comparison
- Review share contribution
- Category and sub-category drill-down
- Interactive filtering and highlighting

### Calculated Fields

```text
Review Share %     = SUM([Review Count]) / TOTAL(SUM([Review Count]))
Price Rank         = RANK_DENSE(AVG([Price Usd]))
Top 5 Price Flag   = [Price Rank] <= 5
Engagement Score   = ROUND(AVG([Engagement Score]), 2)
```

> Full build guide: [`Tableau/Tableau_Build_Guide.md`](Tableau/Tableau_Build_Guide.md)

---

# 📉 Looker Studio — Web-Based Reporting

Looker Studio provides a browser-based reporting experience served from a BigQuery mirror of the Gold table.

### Analysis Areas

- Price overview and distribution
- Category performance scorecards
- Top-product ranking
- Engagement and review metrics
- Review share contribution
- Interactive drop-down category control
- Scheduled report delivery and monitoring

### Calculated Fields

```text
Total Reviews        = SUM(review_count)
Average Price        = AVG(price_usd)
Engagement Score     = AVG(engagement_score)
Review Share %       = SUM(review_count) / SUM(review_count) OVER ()
```

> Full build guide: [`Looker/Looker_Build_Guide.md`](Looker/Looker_Build_Guide.md)

---

## 🧮 Key Business Metrics

### Total Products

```text
Total Products = COUNT(DISTINCT product_id)
```

### Average Price

```text
Average Price = SUM(price_usd) / COUNT(product_id)
```

### Engagement Score

```text
Engagement Score = AVG(rating_stars × LOG10(review_count + 1))
```

### Total Reviews

```text
Total Reviews = SUM(review_count)
```

### Review Share %

```text
Review Share % = category_reviews / total_reviews
```

Additional metrics include:

- Average Rating
- Price Rank
- Top-N Product Ranking
- Reviews per Product
- Category Review Contribution %
- Discount Rate
- Stock Coverage

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| REST API (JSON) | Source system and raw data extraction |
| Python (`requests`) | API ingestion |
| Databricks Runtime | Managed Spark compute and orchestration |
| PySpark | Schema enforcement, transformation, aggregation |
| Spark SQL | Analytical queries and MERGE operations |
| Delta Lake | ACID storage, upserts, time travel |
| Unity Catalog | Governance, lineage, access control |
| UC Volumes | Single-file CSV distribution |
| Power BI | Executive business intelligence dashboard |
| DAX | KPI and analytical calculations |
| Tableau | Interactive visual analytics |
| Looker Studio | Web-based reporting and sharing |
| CSV | Portable dataset export and distribution |
| GitHub | Version control and documentation |

---

## 📌 Skills Demonstrated

### Data Engineering

- REST API ingestion
- Schema enforcement
- Nested JSON flattening
- Distributed data transformation
- Idempotent pipeline design (`MERGE`)
- Delta Lake table management
- Unity Catalog governance
- Performance tuning (`OPTIMIZE`, `ZORDER`)

### Business Intelligence

- Power BI dashboard development
- DAX measures and KPI design
- Tableau calculated fields
- Looker Studio reporting
- Interactive slicers and filters
- Business storytelling from data

### Data Quality & Analytics

- Data validation and assertions
- Duplicate and null control
- Unit standardisation
- Exploratory and category analysis
- Metric definition and consistency across tools

---

## 🔄 End-to-End Workflow

```text
1.  Call REST API with Python requests
        ↓
2.  Enforce Strict Schema (StructType)
        ↓
3.  Create Spark DataFrame
        ↓
4.  Flatten Nested JSON Structures
        ↓
5.  Convert priceCents → price_usd
        ↓
6.  Derive Categories and Engagement Score
        ↓
7.  Run Quality Gate Assertions
        ↓
8.  MERGE into Delta Table (Unity Catalog)
        ↓
9.  OPTIMIZE + ZORDER for BI Performance
        ↓
10. Export Single-File CSV to UC Volume
        ↓
11. Build Power BI Dashboard
        ↓
12. Build Tableau Dashboard
        ↓
13. Build Looker Studio Report
        ↓
14. Publish Project and Documentation
```

---

## 🔗 Project Resources

Replace the placeholders with your actual links.

| Resource | Link |
|---|---|
| Databricks Notebook | `See /Notebooks/Ecommerce_ETL_Databricks.py` |
| Power BI Dashboard | `Add Power BI URL or file reference` |
| Tableau Public | `Add Tableau URL` |
| Looker Studio | `Add Looker Studio URL` |
| Cleaned Dataset (CSV) | `See /DataSet/cleaned_products.csv` |
| GitHub Repo | [Ajitjha3095/Free-ecommerce-databricks-bi-graph-pipeline](https://github.com/Ajitjha3095/Free-ecommerce-databricks-bi-graph-pipeline) |

---

## 📷 Dashboard Preview

Add screenshots to the `assets` folder and update the filenames below.

```markdown
![Power BI Dashboard](assets/powerbi-dashboard.png)

![Tableau Dashboard](assets/tableau-dashboard.png)

![Looker Studio Dashboard](assets/looker-dashboard.png)

![Enterprise Insights Overview](assets/dashboard.png)
```

---

## 📈 Business Value

Although the dataset is a public product catalogue sample, the project follows a production-grade lakehouse workflow.

It demonstrates how organisations can use:

- Governed data platforms for a single source of truth across BI tools
- Structured transformation layers for reliable, repeatable reporting
- Delta Lake for safe, idempotent data refreshes
- Unity Catalog for lineage, access control, and auditability
- Category and product analytics for pricing and merchandising decisions
- Engagement metrics to prioritise marketing and review-generation investment

The project demonstrates the ability to move from **raw API data to governed business insight**, while keeping metric definitions consistent across three independent BI platforms.

---

## 🔍 Key Insights

| # | Insight | Evidence | Recommended Action |
|:-:|---|---|---|
| 1 | Ratings are consistent, engagement is not | Rating spread only 0.59★ (4.84 → 4.25) vs Engagement Score falling 10.99 → 3.25 | Treat engagement — not quality — as the growth lever |
| 2 | Health & Fitness dominates conversation | 24.60% of all reviews; top two categories ≈ 46.5% | Protect momentum and replicate the review funnel |
| 3 | Engagement cliff after the top two categories | 10.65 (Electronics) → 3.55 (Home & Kitchen) | Audit post-purchase review prompts |
| 4 | Extreme price concentration | One SKU at ~$3.3K against a $272.92 catalogue mean | Review margin and stock exposure |
| 5 | Home & Kitchen leads satisfaction | Highest rating at 4.84★ | Use as the quality benchmark |
| 6 | Fashion & Apparel lags on both axes | Lowest rating (4.25★) and low review share (13.40%) | Prioritise fit/sizing guidance and returns analytics |

---

## ⚠️ Dataset Disclaimer

This dataset is sourced from a public REST API (product catalogue sample) and is used for educational, portfolio, and data analytics practice purposes.

It does not represent real customers, real transactions, or confidential financial information, and it contains **no personally identifiable information (PII)**.

---

## 👨‍💻 Author

### Ajit Jha

**Data Analyst | Data Engineering | Business Intelligence**

If you find the engineering approach useful, feel free to explore the repository and dashboards.

- **GitHub:** [Ajitjha3095](https://github.com/Ajitjha3095)
- **LinkedIn:** [Ajit Jha](https://www.linkedin.com/in/ajitjha01/)

**Core Skills**

`Python` · `PySpark` · `Spark SQL` · `Databricks` · `Delta Lake` · `Unity Catalog` · `Power BI` · `DAX` · `Tableau` · `Looker Studio`

---

## ⭐ Project Highlights

- End-to-end lakehouse workflow on Databricks
- 50 products across 5 categories with 6,948 reviews
- REST API ingestion with strict schema enforcement
- Nested JSON flattening and currency standardisation
- Idempotent Delta Lake writes with `MERGE`
- Unity Catalog governance, lineage, and access control
- `OPTIMIZE` + `ZORDER` performance tuning
- Single-file CSV export into a UC Volume
- Three BI builds — Power BI, Tableau, Looker Studio — from one Gold table
- Portfolio-ready documentation and reproducible notebook

---

## License

This project is licensed under the **MIT License**.
See the [LICENSE](LICENSE) file for details.
