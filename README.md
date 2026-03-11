**📊 Brazilian E-Commerce Sales Analytics Dashboard**

An end-to-end data analytics project analyzing Brazilian e-commerce sales data using PostgreSQL and Power BI.
The project integrates multiple datasets to uncover insights on sales performance, customer behavior, seller efficiency, logistics performance, and review sentiment.

**🚀 Project Highlights**

✔ Built an analytics pipeline from raw CSV data → PostgreSQL → Power BI dashboards
✔ Processed 100K+ e-commerce orders from the Olist dataset
✔ Created optimized BI views and indexes for fast analytical queries
✔ Developed interactive dashboards using DirectQuery and advanced DAX metrics

**🧰 Tech Stack**
Category	Tools
Database	PostgreSQL
Query Language	SQL
Visualization	Power BI
Analytics	DAX
Data Source	Kaggle Olist Dataset
Data Connection	DirectQuery

📂** Project Architecture**
Kaggle Dataset (CSV)
        │
        ▼
PostgreSQL Database
(Data Modeling + Indexing)
        │
        ▼
BI Views (Optimized Analytics Layer)
        │
        ▼
Power BI (DirectQuery)
        │
        ▼
Interactive Sales Analytics Dashboard

**📊 Dashboard Insights**

The Power BI dashboard provides insights across multiple business dimensions.

**💰 Sales Overview**

Revenue

GMV

Orders

Average Order Value (AOV)

Revenue Growth (YoY)

Rolling 30-day revenue

**🛍 Product Analytics**

Revenue by product category

Top performing products

Product sales distribution

**👥 Customer Analytics**

Unique customers

Customer geographic distribution

Orders per customer

**🚚 Logistics Performance**

Average delivery time

On-time delivery rate

Late delivery percentage

**⭐ Reviews & Sentiment**

Average rating

Positive / Neutral / Negative review distribution

**🏪 Seller Performance**

Total sellers

Revenue per seller

Seller contribution analysis

**📈 Key Business Metrics**
Metric	Description
Revenue	Total sales value
GMV	Gross Merchandise Value
AOV	Average Order Value
Orders	Total distinct orders
Customers	Unique buyers
On-time %	Percentage of orders delivered on time
Review Sentiment	Positive / Neutral / Negative classification
**🧠 Important DAX Measures**

Examples of analytical calculations used in the dashboard:

Revenue

GMV

Orders

Customers

Average Order Value (AOV)

Revenue YTD

Revenue Last Year

YoY Growth

Rolling 30 Day Revenue

On-time Delivery %

Review Sentiment %

**🗂 Project Structure**
Brazilian-E-Commerce-Sales-Analytics-Dashboard
│
├── data_model
│   └── dim_date.sql
│
├── dax
│   └── measures.dax
│
├── images
│   ├── dashboard_overview.png
│   ├── sales_page.png
│   └── logistics_page.png
│
├── powerbi
│   └── ecommerce_dashboard.pbix
│
├── sql
│   ├── 01_create_tables.sql
│   ├── 02_copy_csv.sql
│   ├── 03_foreign_keys.sql
│   ├── 04_indexes.sql
│   └── 05_bi_views.sql
│
├── dataset_link.txt
├── README.md
└── LICENSE
**📦 Dataset**

Source: Olist Brazilian E-Commerce Dataset

🔗 https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Dataset includes:

Customers

Orders

Products

Sellers

Payments

Reviews

Geolocation data

Total records: 100K+ orders

**⚙️ How to Run the Project**

1️⃣ Download the dataset from Kaggle
2️⃣ Create a PostgreSQL database
3️⃣ Run SQL scripts to create tables
4️⃣ Import CSV files into PostgreSQL
5️⃣ Execute BI view scripts
6️⃣ Open Power BI file
7️⃣ Connect to PostgreSQL using DirectQuery

**🔮 Future Improvements**

Deploy dashboard on Power BI Service

Implement automated ETL pipeline

Add sales forecasting models

Perform customer segmentation analysis
👨‍💻 Author

Yash Pratap Rai

💼 Data Analytics | Machine Learning | AI Projects
