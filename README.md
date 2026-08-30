# Building a Walmart Retail Data Pipeline

An end-to-end ETL (Extract, Transform, Load) data pipeline built in Python to process and analyze Walmart's e-commerce and retail store sales data. The project merges relational database records with parquet-formatted complementary data to assess supply, demand, and monthly sales trends surrounding major public holidays.

---

## 📌 Project Overview

With e-commerce representing over $80 billion in sales for Walmart, understanding sales fluctuations around key public holidays (e.g., Super Bowl, Labor Day, Thanksgiving, Christmas) is critical for supply chain planning. 

This project implements a modular ETL architecture that:
1. **Extracts** transactional grocery sales data from a PostgreSQL database and merges it with secondary macroeconomic and store metric data stored in Parquet format.
2. **Transforms** raw dataset fields, handling missing values, standardizing dates, extracting monthly trends, and selecting key performance indicators.
3. **Aggregates** sales metrics to evaluate average weekly sales on a per-month basis.
4. **Loads** processed and aggregated datasets into standard CSV formats.
5. **Validates** saved output files to ensure data pipeline integrity.

---

## 🛠️ Data Architecture & Tech Stack

* **Language**: Python 3.x
* **Primary Libraries**: `pandas`, `os`, `pyarrow` / `fastparquet`
* **Database / Input Formats**: PostgreSQL (`grocery_sales`), Parquet (`extra_data.parquet`)
* **Environment**: Jupyter Notebook / Python Scripts

### Data Sources & Schema

#### 1. Primary Source: `grocery_sales` (PostgreSQL Table)
| Field | Type | Description |
| :--- | :--- | :--- |
| `index` | Integer | Unique identifier for row merging |
| `Store_ID` | Integer | Store identification number |
| `Date` | String / Date | Specific week of sales (`YYYY-MM-DD`) |
| `Dept` | Integer | Department number in each store |
| `Weekly_Sales` | Float | Total sales recorded for the week |

#### 2. Complementary Source: `extra_data.parquet`
| Field | Type | Description |
| :--- | :--- | :--- |
| `index` | Integer | Primary key matching `grocery_sales` |
| `IsHoliday` | Integer | Holiday flag (`1` if holiday week, `0` otherwise) |
| `Temperature` | Float | Average temperature on the sale date |
| `Fuel_Price` | Float | Regional cost of fuel |
| `CPI` | Float | Prevailing Consumer Price Index |
| `Unemployment` | Float | Regional unemployment rate |
| `MarkDown1`–`4` | Float | Promotional markdown data |
| `Size` | Integer | Store size footprint |
| `Type` | String | Categorical store type based on size |

---

## 🏗️ ETL Pipeline Architecture

The pipeline is organized into five core functional stages:

```text
[ PostgreSQL (grocery_sales) ] \
                               ==> [ Extract ] ==> [ Transform ] ==> [ Aggregate ] ==> [ Load (CSV) ] ==> [ Validate ]
[ Parquet (extra_data)      ] /
```

### Pipeline Functions

1. **`extract(store_data, extra_data_path)`**
   * Reads parquet data and performs an inner merge with PostgreSQL store sales data on the key column `index`.
2. **`transform(raw_data)`**
   * Cleans merged data, converts date types to extract `Month`, filters required columns (`Store_ID`, `Month`, `Dept`, `IsHoliday`, `Weekly_Sales`, `CPI`, `Unemployment`), handles missing values, and formats numeric thresholds.
3. **`avg_weekly_sales_per_month(clean_data)`**
   * Groups transformed data by `Month` to compute the mean `Weekly_Sales`, rounded to 2 decimal places.
4. **`load(full_data, full_data_file_path, agg_data, agg_data_file_path)`**
   * Exports both cleaned detail dataset (`clean_data.csv`) and monthly aggregates (`agg_data.csv`) without dataframe index columns.
5. **`validation(file_path)`**
   * Verifies that target files exist in the designated output paths and checks for non-empty file contents.

---

## 📊 Sample Pipeline Output

### Monthly Aggregated Sales Structure (`agg_data`)

| Month | Weekly_Sales |
| :--- | :--- |
| `1.0` | 33,174.18 |
| `2.0` | 34,333.33 |
| `...` | ... |

---

## 🚀 How to Run

1. **Clone the repository**:
   ```bash
   git clone [https://github.com/jess-christine/Building-Walmart-Retail-Data-Pipeline.git](https://github.com/jess-christine/Building-Walmart-Retail-Data-Pipeline.git)
   cd Building-Walmart-Retail-Data-Pipeline
