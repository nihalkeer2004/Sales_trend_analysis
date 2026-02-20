Sales Trend Analysis Using SQL
About This Project

This project is about understanding how sales change over time.
I used SQL to analyze sales data and find monthly revenue and number of orders per month.

Dataset

I used the Superstore Sales Dataset from Kaggle.
It contains order details such as order date, sales amount, and product information.

Tools Used
VS Code
SQLite
DB Browser for SQLite

What I Did
Imported the CSV dataset into SQLite
Cleaned the data and kept only required columns
Fixed the date format for correct monthly analysis
Wrote SQL queries to calculate monthly sales and order count

SQL Query
SELECT
    strftime('%Y', order_date) AS year,
    strftime('%m', order_date) AS month,
    SUM(amount) AS total_revenue,
    COUNT(DISTINCT order_id) AS total_orders
FROM online_sales_final
GROUP BY year, month
ORDER BY year, month;
Result

The result shows:

Year and month
Total revenue for each month
Total number of orders for each month
A screenshot of the output is included in this repository.

Conclusion

This project helped me understand how to use SQL aggregation functions like SUM and COUNT to analyze sales trends over time.