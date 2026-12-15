# 📊 End-to-End Sales Performance Analysis (Python, SQL, Power BI & Excel)

## 📌 Project Overview

This repository showcases a complete, end-to-end **Data Analytics & Business Intelligence** workflow. Starting from a raw, messy sales dataset (`unclean_sales_dataset_project.xlsx`), the data undergoes automated cleaning and imputation via **Python (Pandas)**, relational querying and exploratory analysis in **MySQL**, and executive reporting across two distinct BI platforms: **Microsoft Power BI** and **Microsoft Excel**.

The objective is to uncover revenue drivers, regional performance, seasonal sales trends, and top-performing product categories to support data-driven business decisions.

## 🏗️ Data Architecture & Workflow

```
[Raw Excel Data] ──▶ [Python ETL & Imputation] ──▶ [Cleaned CSV] ──▶ [MySQL EDA & Ranking]
                                                         │
                                                         ├──▶ [Power BI Interactive Dashboard]
                                                         └──▶ [Excel Pivot & Slicer Dashboard]

```

1. **Data Extraction & Cleaning (Python):** Handled missing values, standardized text casing, removed corrupted columns, and mathematically derived missing financial figures (`Sales`, `Quantity`, `Price`).

2. **Database & Exploratory Data Analysis (MySQL):** Loaded cleaned records into a relational database (`Techpanda_Assignment`) and wrote analytical SQL queries utilizing aggregations, filtering, and window functions (`RANK()`, `OVER()`).

3. **Data Visualization (Power BI & Excel):** Built two synchronized, interactive executive dashboards featuring dynamic slicers, KPI cards, trend lines, and comparative breakdowns.

## 📈 Key Business Metrics & Insights

Based on the cleaned dataset of **249 orders** across **720 units sold**:

| Metric | Value | Key Takeaway | 
| ----- | ----- | ----- | 
| **Total Revenue** | **₹8,694,000** (8.69M) | Strong baseline revenue across Electronics & Accessories | 
| **Total Orders** | **249** | Consistent order volume across 4 primary regions | 
| **Total Units Sold** | **720** | Average of \~2.89 units per order | 
| **Average Order Value (AOV)** | **₹34,916** (34.9K) | Driven by high-ticket items like Laptops and Monitors | 

### 🔍 Actionable Findings:

* **Top Revenue Generators:** **Laptops** (₹2.14M, 172 units) and **Monitors** (₹1.96M, 148 units) account for nearly **47%** of total revenue.

* **Regional Dominance:** The **South** region leads all territories with **₹3.26M** in revenue, followed by the **East** (**₹2.31M**). Together, they generate over 64% of company sales.

* **Seasonality Trends:** Revenue peaks in **February** (₹0.99M) and **December** (₹0.92M), while experiencing a noticeable mid-year/Q3 dip in **July** (₹0.54M) and **October** (₹0.47M)—highlighting opportunities for targeted Q3 promotional campaigns.

* **Category Split:** **Electronics** leads at **36.89%**, followed by **Accessories** at **30.57%** (with 32.54% uncategorized/unknown legacy entries).

## 🛠️ Technical Implementation Details

### 1. Data Cleaning & Imputation (`Sales_Cleaning.ipynb`)

The raw dataset contained significant data quality issues, including null values across 9 columns, inconsistent text casing (`south` vs. `South`, `laptop` vs. `Laptop`), and an extraneous `Unnamed: 9` column.

* **Mathematical Derivation:** Reconstructed missing `Sales`, `Quantity`, and `Price` values using the relationship $\text{Sales} = \text{Quantity} \times \text{Price}$ prior to statistical imputation.

* **Targeted Imputation:** Filled remaining missing `Quantity` with the dataset median, and imputed missing `Price` using **product-level median prices** to preserve pricing integrity.

* **Chronological & Categorical Standardization:** Applied forward/backward fill on sorted `Order_ID` dates, standardized string formatting using `.title()`, and optimized memory usage by casting columns to `Int64`, `category`, and `datetime64`.

### 2. SQL Analysis (`sql_query.sql`)

Performed structured business analysis in MySQL:

* **Data Quality Auditing:** Verified row counts, date ranges, and zero remaining nulls in critical fields.

* **High-Value Order Filtering:** Isolated orders exceeding `₹50,000` to identify enterprise/bulk purchasing behavior.

* **Customer Retention:** Identified repeat buyers with `>= 3` orders using `GROUP BY` and `HAVING`.

* **Regional Product Ranking:** Used SQL Window Functions (`RANK() OVER (PARTITION BY region ORDER BY SUM(sales) DESC)`) to calculate each product's revenue share and rank within every territory.

### 3. Dual-Platform Dashboards

Both dashboards share a cohesive, executive-friendly warm gold/earth-tone aesthetic and include interactive filtering by **Category**, **Region**, **Year**, and **Product**:

#### 🔹 Power BI Dashboard (`Sales_Dashboard.pbix`)

* **Features:** Custom navigation buttons (`Dashboard` / `Data`), KPI cards with visual accent bars, combo line-and-column chart for *Revenue & Units by Product*, area line chart for *Monthly Revenue Trend*, and dynamic cross-filtering across all visuals.

*(Tip: Replace the path below with your actual screenshot path in the repo)*

#### 🔹 Microsoft Excel Dashboard (`Sales Perform Dashboard.xlsx`)

* **Features:** Built entirely with Pivot Tables, Pivot Charts, custom macro/hyperlink navigation buttons (`DASHBOARD`, `DATA`, `PIVOT TABLE`, `RESET`), custom KPI cards with icons, and synchronized Excel Slicers.

*(Tip: Replace the path below with your actual screenshot path in the repo)*

## 📂 Repository Structure

```
├── data/
│   ├── unclean_sales_dataset_project.xlsx   # Raw input dataset
│   └── cleaned_sales_data.csv               # Processed & imputed dataset ready for BI
├── notebooks/
│   └── data_cleaning_etl.ipynb              # Python script for cleaning, derivation & MySQL export
├── sql/
│   └── sql_query.sql                        # MySQL database setup & analytical queries
├── dashboards/
│   ├── Sales Performance Power BI Dashboard.pbix     # Microsoft Power BI report file
│   └── Sales Performance Excel Dashboard.xlsx        # Microsoft Excel interactive workbook
├── assets/
│   ├── powerbi_dashboard.png                # Screenshot of Power BI dashboard
│   └── excel_dashboard.png                  # Screenshot of Excel dashboard
└── README.md                                # Project documentation

```

## 🚀 How to Run This Project

1. **Clone the Repository:**

   ```
   git clone https://github.com/your-username/sales-performance-analysis.git
   cd sales-performance-analysis
   
   ```

2. **Run the Python ETL Pipeline:**

   * Open `notebooks/data_cleaning_etl.ipynb` in Jupyter Notebook or Google Colab.

   * Ensure `pandas`, `numpy`, `sqlalchemy`, and `pymysql` are installed.

   * *(Note: Update database credentials using environment variables before pushing to production).*

3. **Execute SQL Queries:**

   * Import `cleaned_sales_data.csv` into your MySQL server and run `sql/sql_query.sql`.

4. **Explore the Dashboards:**

   * Open `.pbix` using **Power BI Desktop** or `.xlsx` using **Microsoft Excel** to interact with the slicers.

## 🔒 Security Note

*Database credentials used during local development in the notebook should be stored in environment variables (`.env`) rather than hardcoded prior to deploying in a shared environment.*

## 👤 Author

**\[Your Name\]**

*Data Analyst | SQL • Python • Power BI • Excel*

[LinkedIn](https://linkedin.com/in/your-profile) • [Portfolio](https://your-portfolio-link.com)