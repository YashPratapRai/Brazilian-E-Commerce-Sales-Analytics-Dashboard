Brazilian E-Commerce Sales Analytics Dashboard
Project Overview

This project analyzes the Brazilian E-Commerce dataset from Olist to generate business insights related to sales performance, customer behavior, seller performance, delivery efficiency, and product reviews.

An end-to-end data analytics pipeline was built using PostgreSQL for data modeling and Power BI for interactive dashboards. The project integrates multiple datasets and applies advanced DAX measures and BI views to support data-driven decision making.

The dashboard provides key business metrics such as Revenue, Orders, Customers, Average Order Value (AOV), Delivery Performance, and Review Sentiment Analysis.

Dataset

Source: Brazilian E-Commerce Public Dataset by Olist

Dataset Link:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The dataset contains 100K+ orders with information about:

Customers

Orders

Products

Sellers

Payments

Reviews

Geolocation

Tech Stack

PostgreSQL – Data storage, schema design, indexing, BI views

SQL – Data transformation and analytics queries

Power BI – Interactive dashboard creation

DAX – Analytical measures and KPI calculations

DirectQuery – Live connection between Power BI and PostgreSQL
Data Pipeline Architecture
Kaggle Dataset (CSV Files)
        ↓
PostgreSQL Database
        ↓
Data Cleaning & BI Views
        ↓
Power BI (DirectQuery)
        ↓
Interactive Analytics Dashboard
Database Design

The PostgreSQL database integrates multiple relational tables including:

customers

orders

order_items

products

sellers

payments

reviews

geolocation

category_translation

Indexes were created on important columns such as:

order_id

customer_id

product_id

seller_id

purchase_timestamp

This improves query performance for analytical workloads.

Key BI Views

A central fact table view (bi_fact_sales) was created by joining multiple datasets.
This optimized view powers all analytics in Power BI.

Key fields included:

order information

product category

seller details

payment information

review score

delivery time metrics

logistics performance indicators

Power BI Dashboard

The Power BI report contains multiple analytical pages:

Sales Overview

Revenue

Orders

GMV

AOV

YoY Revenue Growth

Rolling 30-day Revenue

Product Analytics

Top performing product categories

Revenue by category

Product sales distribution

Customer Analytics

Unique customers

Orders per customer

Customer distribution by region

Seller Performance

Total sellers

Revenue per seller

Seller contribution analysis

Logistics & Delivery

Average delivery days

Late delivery percentage

On-time delivery rate

Reviews & Sentiment

Average review rating

Positive / Neutral / Negative review distribution

Key DAX Measures

Some of the important analytical metrics implemented using DAX include:

Revenue

GMV

Orders

Customers

Average Order Value (AOV)

Items per Order

Revenue YTD

Revenue Last Year

Year-over-Year Growth

Rolling 30 Day Revenue

On-time Delivery %

Review Sentiment %

Dashboard Features

KPI cards for business metrics

Drill-through analysis for category-level insights

Time intelligence analysis (YTD, YoY, Rolling revenue)

Customer and seller performance analysis

Delivery performance and logistics insights

Review sentiment analysis
Project Structure
ecommerce-sales-analytics
│
├── images
├── powerbi
│   └── ecommerce_dashboard.pbix
│
├── sql
│   ├── create_tables.sql
│   ├── copy_csv.sql
│   ├── foreign_keys.sql
│   ├── indexes.sql
│   └── bi_views.sql
│
├── dax
│   └── measures.dax
│
├── dataset_link.txt

How to Run the Project

Download the dataset from Kaggle.

Create a PostgreSQL database.

Execute SQL scripts to create tables and indexes.

Import CSV files into PostgreSQL.

Run BI view scripts.

Open the Power BI file.

Connect Power BI to PostgreSQL using DirectQuery.
Future Improvements

Deploy dashboard to Power BI Service

Add automated ETL pipeline

Implement advanced forecasting models

Build customer segmentation analysis
Author

Yash Pratap Rai

Data Analytics | Machine Learning | AI Projects
