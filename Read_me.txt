# Business Sales Performance Analytics

## Overview

This project was completed as part of the **Data Science & Analytics Internship Program** by Future Interns.

The objective of this project is to analyze business sales data and identify revenue trends, top-selling products, customer behavior, and regional performance. The analysis was performed using Tableau and the Online Retail Dataset to generate business insights and actionable recommendations.

---

## Project Objective

The goal of this analysis is to answer key business questions:

* Which products generate the highest revenue?
* How do sales change over time?
* Which countries contribute the most sales?
* Who are the most valuable customers?
* What opportunities exist for business growth?

---

## Dataset

**Dataset Used:** Online Retail Dataset

Source:
https://www.kaggle.com/datasets/ulrikthygepedersen/online-retail-dataset

The dataset contains real-world e-commerce transaction records including:

* Invoice Number
* Product Description
* Quantity Sold
* Invoice Date
* Unit Price
* Customer ID
* Country

---

## Tools Used

* Tableau
* Microsoft Excel (for data inspection)
* GitHub

---

## Data Cleaning Process

The following preprocessing steps were performed:

1. Removed cancelled transactions (Invoice numbers beginning with "C")
2. Removed records with negative quantities
3. Removed records with negative unit prices
4. Created a Sales field using:

Sales = Quantity × Unit Price

5. Verified data types and cleaned missing values where necessary

---

## Dashboard Components

The Tableau dashboard includes:

### KPI Cards

* Total Revenue
* Total Orders
* Total Customers

### Visualizations

* Revenue Trend Over Time
* Top Revenue-Generating Products
* Most Sold Products
* Revenue by Country
* Global Sales Map
* Top Customers Analysis

### Filters

* Country
* Year
* Month

---

## Key Insights

### Revenue Trends

Sales showed significant variation across different periods, indicating seasonal purchasing patterns and peak demand periods.

### Product Performance

A small group of products contributed a large percentage of total revenue, demonstrating the importance of key product categories.

### Geographic Performance

Certain countries generated significantly higher sales than others, highlighting strong market opportunities.

### Customer Analysis

A limited number of customers contributed a substantial share of revenue, emphasizing the value of customer retention strategies.

---

## Recommendations

1. Increase focus on top-performing products to maximize revenue.
2. Develop targeted marketing campaigns in high-revenue countries.
3. Implement customer loyalty programs for high-value customers.
4. Optimize inventory planning during peak sales periods.
5. Investigate low-performing products and consider promotional strategies.

---

## Project Files

├── Dataset
│   └── online_retail.csv

├── Tableau Dashboard
│   └── FUTURE_DS_01.twbx

├── Screenshots
│   └── dashboard.png

├── README.md

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Data Cleaning and Preparation
* Business KPI Analysis
* Sales Trend Analysis
* Customer Analytics
* Data Visualization using Tableau
* Business Storytelling and Reporting

---

## Internship Information

**Internship:** Data Science & Analytics Internship

**Task:** Business Sales Performance Analytics (Task 1)

**Organization:** Future Interns

---

## Author

Shashikant Ghate

Data Science & Analytics Intern

Future Interns
