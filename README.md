# 🛒 Brazilian E-Commerce Sales Analytics Dashboard

> End-to-end analytics pipeline transforming 100K+ raw e-commerce orders into interactive Power BI dashboards — uncovering insights on revenue, customer behavior, logistics, and seller performance.

<br>

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Dashboard Insights](#-dashboard-insights)
- [Key Metrics & DAX Measures](#-key-metrics--dax-measures)
- [Project Structure](#-project-structure)
- [Dataset](#-dataset)
- [Getting Started](#-getting-started)
- [Future Roadmap](#-future-roadmap)
- [Author](#-author)

<br>

## 🔍 Project Overview

This project builds a complete analytics solution on top of the **Olist Brazilian E-Commerce Dataset** — one of the richest public e-commerce datasets available, covering 100,000+ real orders across multiple dimensions.

**What this project does:**

- Ingests raw CSV data into a structured **PostgreSQL** database
- Applies **data modeling, indexing, and BI-optimized views** for performant queries
- Connects Power BI via **DirectQuery** for live, interactive reporting
- Delivers dashboards spanning sales, product performance, logistics, customer behavior, and review sentiment

**Key Highlights:**

| | |
|---|---|
| 📦 Orders Analyzed | 100,000+ |
| 🗃️ Data Sources Integrated | 7 (customers, orders, products, sellers, payments, reviews, geolocation) |
| 📊 Dashboard Pages | 5 (Sales, Products, Customers, Logistics, Reviews & Sellers) |
| ⚡ Query Mode | DirectQuery (live PostgreSQL connection) |

<br>

## 🧰 Tech Stack

| Layer | Tools |
|---|---|
| **Database** | PostgreSQL |
| **Query Language** | SQL |
| **Visualization** | Power BI Desktop |
| **Analytics** | DAX (Data Analysis Expressions) |
| **Data Source** | Kaggle — Olist Brazilian E-Commerce Dataset |
| **Connection Mode** | DirectQuery |

<br>

## 🏗️ Architecture

```
Kaggle Dataset (CSV Files)
         │
         ▼
 ┌───────────────────┐
 │  PostgreSQL DB    │  ← Raw tables + foreign keys + indexes
 └───────────────────┘
         │
         ▼
 ┌───────────────────┐
 │    BI Views       │  ← Optimized analytical layer (05_bi_views.sql)
 └───────────────────┘
         │
         ▼
 ┌───────────────────┐
 │  Power BI         │  ← DirectQuery connection
 │  (DAX Measures)   │
 └───────────────────┘
         │
         ▼
 Interactive Sales Analytics Dashboard
```

<br>

## 📊 Dashboard Insights

The dashboard is organized into five analytical pages:

### 💰 Sales Overview
Revenue and growth trends at a glance — GMV, AOV, rolling 30-day revenue, and YoY growth to monitor business health over time.

| Metric | Description |
|---|---|
| Revenue | Total sales value from completed orders |
| GMV | Gross Merchandise Value across all transactions |
| AOV | Average Order Value |
| YoY Growth | Revenue growth compared to the previous year |
| Rolling 30-Day Revenue | Moving revenue window for trend analysis |

### 🛍️ Product Analytics
Category-level revenue breakdown, top-performing products, and sales distribution across the product catalog.

### 👥 Customer Analytics
Unique customer counts, geographic distribution across Brazilian states, and purchase frequency analysis.

### 🚚 Logistics Performance
End-to-end delivery tracking — average delivery times, on-time delivery rate, and late delivery identification.

### ⭐ Reviews & Seller Performance
Review sentiment classification (Positive / Neutral / Negative), average ratings, and seller-level revenue contribution analysis.

<br>

## 📈 Key Metrics & DAX Measures

```dax
-- Core KPIs
Revenue          = SUMX(orders, orders[payment_value])
GMV              = SUM(order_items[price]) + SUM(order_items[freight_value])
Orders           = DISTINCTCOUNT(orders[order_id])
Customers        = DISTINCTCOUNT(orders[customer_id])
AOV              = [Revenue] / [Orders]

-- Time Intelligence
Revenue YTD      = TOTALYTD([Revenue], dim_date[date])
Revenue LY       = CALCULATE([Revenue], SAMEPERIODLASTYEAR(dim_date[date]))
YoY Growth %     = DIVIDE([Revenue] - [Revenue LY], [Revenue LY])
Rolling 30D Rev  = CALCULATE([Revenue], DATESINPERIOD(dim_date[date], LASTDATE(dim_date[date]), -30, DAY))

-- Operations
On-Time %        = DIVIDE(COUNTROWS(FILTER(orders, orders[delivery_status] = "On Time")), [Orders])
Sentiment %      = DIVIDE(COUNTROWS(FILTER(reviews, reviews[sentiment] = "Positive")), COUNTROWS(reviews))
```

<br>

## 📂 Project Structure

```
Brazilian-E-Commerce-Sales-Analytics-Dashboard/
│
├── data_model/
│   └── dim_date.sql              # Date dimension table
│
├── dax/
│   └── measures.dax              # All DAX measures
│
├── images/
│   ├── dashboard_overview.png
│   ├── sales_page.png
│   └── logistics_page.png
│
├── powerbi/
│   └── ecommerce_dashboard.pbix  # Power BI report file
│
├── sql/
│   ├── 01_create_tables.sql      # Schema creation
│   ├── 02_copy_csv.sql           # Data ingestion
│   ├── 03_foreign_keys.sql       # Referential integrity
│   ├── 04_indexes.sql            # Performance indexes
│   └── 05_bi_views.sql           # Analytical views
│
├── dataset_link.txt
├── README.md
└── LICENSE
```

<br>

## 📦 Dataset

**Source:** [Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle

This dataset contains real, anonymized commercial data provided by Olist — Brazil's largest department store marketplace.

| File | Description |
|---|---|
| `olist_customers_dataset.csv` | Customer IDs and location |
| `olist_orders_dataset.csv` | Order lifecycle and timestamps |
| `olist_order_items_dataset.csv` | SKU-level order line items |
| `olist_order_payments_dataset.csv` | Payment methods and values |
| `olist_order_reviews_dataset.csv` | Customer ratings and comments |
| `olist_products_dataset.csv` | Product catalog and categories |
| `olist_sellers_dataset.csv` | Seller IDs and location |
| `olist_geolocation_dataset.csv` | ZIP code → lat/lng mapping |

> **Total records:** 100,000+ orders | **Time range:** 2016–2018

<br>

## ⚙️ Getting Started

### Prerequisites
- PostgreSQL 13+
- Power BI Desktop (latest)
- Python 3.x (optional, for data validation)

### Step-by-Step Setup

**1. Download the dataset**
```
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
```

**2. Create the PostgreSQL database**
```sql
CREATE DATABASE olist_ecommerce;
```

**3. Run the SQL scripts in order**
```bash
psql -d olist_ecommerce -f sql/01_create_tables.sql
psql -d olist_ecommerce -f sql/02_copy_csv.sql
psql -d olist_ecommerce -f sql/03_foreign_keys.sql
psql -d olist_ecommerce -f sql/04_indexes.sql
psql -d olist_ecommerce -f sql/05_bi_views.sql
```

**4. Build the date dimension**
```bash
psql -d olist_ecommerce -f data_model/dim_date.sql
```

**5. Connect Power BI**
- Open `powerbi/ecommerce_dashboard.pbix`
- Go to **Transform Data → Data Source Settings**
- Update the PostgreSQL server and database credentials
- Refresh all tables

<br>

## 🔮 Future Roadmap

- [ ] **Power BI Service deployment** — Publish to cloud for shareable, always-on dashboards
- [ ] **Automated ETL pipeline** — Schedule data refresh with Apache Airflow or dbt
- [ ] **Sales forecasting** — ARIMA / Prophet models for demand prediction
- [ ] **Customer segmentation** — RFM analysis and K-means clustering
- [ ] **Real-time streaming** — Kafka integration for live order tracking

<br>

## 👨‍💻 Author

**Yash Pratap Rai**

*Data Analytics · Machine Learning · AI Projects*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com)
[![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?style=flat&logo=kaggle)](https://kaggle.com)

---

<p align="center">
  <sub>Built with ❤️ using PostgreSQL, SQL, DAX, and Power BI</sub>
</p>
