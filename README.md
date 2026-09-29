
## 🛠️ Project Phases

### 1. Ingestion & Schema Enforcement
Fetches raw JSON data using the `requests` library and converts it into a Spark DataFrame with a strictly enforced schema to protect against bad data.
* **Key Code:** `df_raw = spark.createDataFrame(raw_data, schema=schema)`

### 2. Cleaning & Transformation
Flattens nested JSON structures, removes unnecessary fields, and divides `priceCents` by 100 to calculate actual dollar amounts (`price_usd`).
* **Key Code:** `round(col("priceCents") / 100, 2).alias("price_usd")`

### 3. Delta Lake Storage
Creates a dedicated catalog database schema and saves the final, high-performance structured table directly inside the Databricks **Unity Catalog**.
* **Key Table:** `gold_ecommerce_layer.cleaned_products`

### 4. Single-File CSV Export
Consolidates Spark's distributed partitions into one node to export a clean, portable CSV file directly into a Databricks storage Volume.
* **Export Path:** `/Volumes/workspace/gold_ecommerce_layer/exports/cleaned_products_csv`

---

## 📊 Data & Insights Profile
The target dataset covers exactly **50 unique products** evenly spread across **5 core categories** (Electronics, Beauty, Fashion, Home, and Health). 

### Transformed Schema Blueprint:
* `product_id` (String) - Unique primary product key.
* `product_name` (String) - Full item name.
* `category` / `sub_category` (String) - Two-tier e-commerce taxonomy tags.
* `price_usd` (Double) - Standard product price in US Dollars.
* `rating_stars` (Double) / `review_count` (Integer) - Extracted customer feedback data.


## 🛠️ Tech Stack & Core Architecture
*   **Orchestration & Compute:** Databricks Runtime (Apache Spark / PySpark)
*   **Source Infrastructure:** REST API (JSON payload)
*   **Storage Layer:** Delta Lake (Unity Catalog Managed Tables)
*   **File Distribution:** Databricks Unity Catalog Volumes (CSV Export)
*   **Language:** Python / Spark SQL
