# 📊 Walmart Sales Analytics

## 🚀 Overview

End-to-end sales analytics project built using Python and PostgreSQL.
The objective was to clean raw transactional data, store it in a structured
database, and generate advanced business insights using SQL.

---

## 🛠 Tech Stack

- Python (Pandas)
- PostgreSQL
- SQLAlchemy
- Advanced SQL (CTE, Window Functions)
- Power BI

---

## 🔄 Project Pipeline

CSV Dataset  
    ↓  
Python Data Cleaning  
    ↓  
PostgreSQL Data Warehouse  
    ↓  
Advanced SQL Analytics  
    ↓  
Power BI Dashboard  

---

## 🧹 Data Cleaning (Python)

- Standardized column names
- Converted date & time fields
- Fixed numeric data types
- Removed inconsistencies
- Exported clean dataset

---

## 🗄 Database Layer

- Created database: `walmart_db`
- Loaded cleaned data into table: `walmart`
- Applied indexing on:
    - branch
    - date
- Used SQLAlchemy for ingestion

---

## 📊 Business Problems Solved

### 1. Payment Method Analysis
- Count of transactions per payment method
- Total quantity sold per payment type

### 2. Highest Rated Category per Branch
- Used `RANK()` window function

### 3. Busiest Day per Branch
- Transaction-based ranking

### 4. Revenue & Profit Analysis
- Calculated total revenue
- Computed profit using:
    total_profit = unit_price * quantity * profit_margin

### 5. Branch Revenue Ranking
- Ranked branches using window functions

### 6. Year-over-Year Revenue Decline
- Compared 2022 vs 2023 revenue
- Calculated revenue decrease ratio

### 7. Shift-Based Sales Analysis
- Categorized into:
    - Morning
    - Afternoon
    - Evening

---

## 🧠 Advanced SQL Concepts Used

- CTE (Common Table Expressions)
- Window Functions (`RANK`, `LAG`)
- Partition-based analytics
- Time-series revenue comparison
- Revenue decline detection

---

## 📈 Key Insights

- Identified top-performing branches
- Detected declining branches
- Evaluated category profitability
-<img width="1920" height="1080" alt="visual2" src="https://github.com/user-attachments/assets/d6c3118b-6d7e-45a1-8bf9-526eeec38322" />
<img width="1920" height="1080" alt="visual" src="https://github.com/user-attachments/assets/b8522cb6-b9dd-414d-b602-bba7505014c2" />
<img width="1920" height="1080" alt="visual3" src="https://github.com/user-attachments/assets/3738e7dc-326b-4147-92cd-1df3d57d993f" />
 Analyzed payment behavior trends
- Determined peak operational hours




---

## 🎯 Outcome

Built a production-style analytics pipeline integrating Python and PostgreSQL,
generating actionable KPIs for revenue growth, operational efficiency,
and performance monitoring.
