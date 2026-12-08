# 🛍️ Zudio Retail Sales Analysis | SQL & Python

![Project](https://img.shields.io/badge/Project-Retail%20Analytics-blue)
![SQL](https://img.shields.io/badge/SQL-SQLite-orange)
![Python](https://img.shields.io/badge/Python-Data%20Analysis-yellow)
![Status](https://img.shields.io/badge/Status-Academic%20Project-green)

## 📌 Project Overview

This project focuses on retail sales analysis using a cleaned Zudio dataset. It combines SQL querying and Python-based data analytics to explore sales patterns, product demand, pricing, category performance, and relationships between retail business variables.

The project demonstrates how raw retail data can be transformed into meaningful insights using data analysis techniques and statistical modeling.

## 🎯 Project Objectives

- Analyze retail sales and product demand.
- Understand category-wise and clothing-type sales performance.
- Explore monthly and state-wise sales patterns.
- Examine the relationship between price and quantity sold.
- Analyze the impact of store characteristics on retail performance.
- Apply SQL for data retrieval, filtering, and exploration.
- Use statistical techniques to understand business relationships.

## 📂 Dataset Description

The project uses a cleaned retail dataset containing transaction and store-level information.

### Dataset Variables

| Variable | Description |
|---|---|
| Order ID | Identifier for the order |
| Product ID | Product identifier |
| Category | Product category |
| Clothing Type | Type of clothing |
| Price | Product price |
| Quantity | Quantity sold |
| Order Date | Transaction date |
| Month | Month of transaction |
| State | State where the store is located |
| Store Type | Type of retail store |
| Staff Count | Number of staff at the store |
| Selling Area Size (sq ft) | Store selling area |
| Sales Profit | Profit generated from sales |

## 🛠️ Tools & Technologies

- Python
- SQL
- SQLite
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- Microsoft Excel
- Google Colab
- GitHub

## 📊 Project Workflow

1. Dataset loading
2. Data cleaning and preparation
3. Data quality assessment
4. Descriptive statistical analysis
5. Exploratory Data Analysis (EDA)
6. SQL-based data querying
7. Correlation analysis
8. Regression modeling
9. Business interpretation

## 🧮 SQL Analysis

The SQL component focuses on fundamental database operations and business-oriented queries.

### SQL Topics Covered

- CREATE TABLE
- DROP TABLE
- INSERT INTO
- SELECT
- SELECT DISTINCT
- SELECT ALL
- Column Aliases
- WHERE Clause
- AND, OR, NOT
- BETWEEN
- IN
- NOT IN
- Comparison Operators

### Business Questions Explored Using SQL

- What are the distinct product categories?
- Which products fall within a particular price range?
- Which records satisfy multiple filtering conditions?
- How can specific product IDs be retrieved?
- How can retail data be filtered using logical operators?

## 🐍 Python Data Analysis

The Python notebook includes:

### 1. Data Loading and Inspection
- Importing libraries
- Loading Excel data
- Checking dataset dimensions
- Inspecting data types and structure

### 2. Data Quality Assessment
- Missing value analysis
- Duplicate record identification
- Numerical and categorical variable identification
- Blank cell assessment

### 3. Descriptive Statistics
- Mean
- Median
- Standard deviation
- Minimum and maximum
- Quartiles
- Mean-median comparison

### 4. Outlier Analysis
- Interquartile Range (IQR)
- Lower and upper outlier limits
- Boxplot visualization

### 5. Exploratory Data Analysis

Visual analysis of:

- Category-wise quantity sold
- Clothing-type sales
- Monthly sales profit
- State-wise product demand
- Price versus quantity relationship
- Category and clothing-type distribution

### 6. Correlation Analysis

Correlation analysis is used to examine relationships between:

- Price
- Quantity
- Staff Count
- Selling Area Size
- Sales Profit

### 7. Regression Analysis

Ordinary Least Squares (OLS) regression is applied to study the relationship between quantity sold and selected retail variables.

Variables considered include:

- Price
- Staff Count
- Selling Area Size
- Category
- Clothing Type
- State
- Store Type

### 8. Model Evaluation

Regression model evaluation includes:

- R-squared
- Adjusted R-squared
- AIC
- BIC
- Regression coefficients
- P-values
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

## 📈 Key Analytical Questions

- Which product categories generate the highest quantity sold?
- Which clothing types demonstrate stronger demand?
- How does sales profit vary across months?
- Which states show greater product demand?
- Is there a relationship between product price and quantity sold?
- How are staff count and store size associated with sales quantity?
- Which retail variables are statistically associated with quantity sold?

## 📁 Repository Structure

```text
Zudio-Retail-Sales-Analysis/
│
├── Dataset/
│   └── Zudio_Assignment_Cleaned_Data_and_Review.xlsx
│
├── SQL/
│   └── Zudio_Sales_Analysis.sql
│
├── Python/
│   └── Anushka_26PGDM008.ipynb
│
├── README.md
│
└── LICENSE
```

## 🚀 How to Run the Project

### SQL Analysis

1. Open SQLite Online or another SQLite environment.
2. Import the dataset or create the required tables.
3. Execute the SQL queries.
4. Review the outputs and interpret the results.

### Python Analysis

1. Open Google Colab or Jupyter Notebook.
2. Upload the cleaned Excel dataset.
3. Open the project notebook.
4. Run the cells sequentially.
5. Review the statistical outputs and visualizations.

## 💡 Business Value

This project demonstrates how retail data analytics can support:

- Demand analysis
- Product category evaluation
- Pricing analysis
- Store performance assessment
- Operational planning
- Data-driven decision-making

## 🎓 Key Learning Outcomes

- Practical application of SQL
- Retail dataset exploration
- Data quality assessment
- Exploratory data analysis
- Statistical interpretation
- Regression modeling
- Business analytics and insight generation

## 👩‍💻 Author

**Anushka**  
PGDM | Data Analytics

## 📌 Disclaimer

This project is developed for academic and educational purposes. The analysis uses a cleaned dataset for demonstrating retail analytics techniques and should not be interpreted as official Zudio business performance or financial reporting.

---

⭐ If you find this project useful, feel free to explore the SQL queries and Python notebook.
