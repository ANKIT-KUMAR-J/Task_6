# SQL Sales Trend Analysis Project 📊

A project focused on analyzing **monthly revenue** and **order volume** from an online sales dataset.  
This repository contains the **SQL scripts**, **sample outputs**, and **key learnings** from the analysis process.

---

## 📝 About The Project
The main objective of this project is to perform **time-series analysis** on sales data.  
We extract meaningful insights by calculating:

- ✅ Total Revenue (per month)  
- ✅ Number of Orders (per month)  

This helps in understanding **sales patterns**, **growth trends**, and **business seasonality**.

The analysis was performed in **SQL**, with queries written for **SQLite** to ensure easy execution on online SQL tools.

---

## 🗃️ Dataset
The project uses a relational dataset (CSV files). The key files are:

- **orders.csv** → Order-level info (orderID, orderDate, customerID, etc.)  
- **ordersdetails.csv** → Line-item details (orderID, productID, quantity)  
- **products.csv** → Product-level info (productID, price, category, etc.)  

---

## 🚀 Tasks & Solutions

### **Task 1: Data Import & Basic Querying**
**Problem:**  
- Errors like `table already exists` while creating tables manually.  
- `SELECT` queries returned no data.  

**Solution & Key Learning:**  
- Use the **Import Tool** of online editors like [sqliteonline.com](https://sqliteonline.com).  
- After import, run a quick check:  

```sql
SELECT * FROM orders LIMIT 10;
Task 2: Monthly Sales Trend Analysis
Objective:

Calculate total revenue per month

Count unique orders per month

Group by year + month

Final SQL Script (SQLite Compatible):

sql
Copy code
SELECT
    strftime('%Y', o.orderDate) AS sales_year,
    strftime('%m', o.orderDate) AS sales_month,
    SUM(od.quantity * p.price) AS total_revenue,
    COUNT(DISTINCT o.orderID) AS number_of_orders
FROM
    orders AS o
JOIN
    ordersdetails AS od ON o.orderID = od.orderID
JOIN
    products AS p ON od.productID = p.productID
GROUP BY
    sales_year, sales_month
ORDER BY
    sales_year, sales_month;
Expected Output Table:

sales_year	sales_month	total_revenue	number_of_orders
2014	07	15783.45	28
2014	08	16347.80	30
2014	09	22105.70	35
...	...	...	...
2015	11	95431.90	115
2015	12	110245.20	142

💡 Key Learnings & Common Pitfalls
SQL Dialect Differences Matter

EXTRACT(YEAR FROM orderDate) works in PostgreSQL/MySQL.

SQLite does not support EXTRACT() → use strftime('%Y', orderDate) instead.

Revenue Calculation

Revenue not in a single column → must JOIN tables.

Formula:

sql
Copy code
SUM(od.quantity * p.price)
Workflow in Online Tools

Always use built-in import features instead of manual CREATE TABLE.

Prevents common errors and speeds up workflow.

⚙️ How To Use
Open sqliteonline.com (or any SQLite environment).

Import CSVs: orders.csv, ordersdetails.csv, products.csv.

Copy & run the final SQL script.

Analyze the output table to identify sales trends.

📈 Outcome
Generated clear monthly sales reports.

Identified growth trends and seasonal patterns.

Learned how to group, aggregate, and analyze data using SQL.

🤝 Contributions
Pull requests are welcome! If you have additional queries or want to extend the analysis (e.g., product/category trends, customer segmentation), feel free to contribute.
