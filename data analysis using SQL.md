 SQL Customer & Sales Analysis

Project Goal
Demonstrate SQL skills by analyzing customers, orders, products, and revenue using SQL queries with meaningful insights.



 Queries & Insights

 1?? Customer Names & Country
**Question:** Which customers exist and what are their countries?  
**SQL Query:**
```sql
SELECT customer_name, country
FROM customers;
Insight: Shows all customers in the dataset and their respective countries.

2?? First JOIN – Customers & Orders
Question: Which customers placed orders and on what dates?
SQL Query:
SQL
SELECT c.customer_name, c.country, o.order_id, o.order_date
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id;
Insight: Only customers who placed orders appear here, showing engagement.

3?? Aggregation – Total Products Ordered
Question: What is the total quantity of products each customer has ordered?
SQL Query:
SQL
SELECT c.customer_name, SUM(oi.quantity) AS total_quantity
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY c.customer_name
ORDER BY total_quantity DESC;
Insight: Highlights top buyers in terms of quantity of products purchased.


4?? Aggregation – Total Revenue per Customer
Question: How much revenue did each customer generate?
SQL Query:
SQL
SELECT 
    c.customer_name,
    SUM(oi.quantity * p.price) AS total_revenue
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
GROUP BY c.customer_name
ORDER BY total_revenue DESC;
Insight: Shows which customers contribute most to revenue, revealing key accounts.


5?? Top 5 Customers by Revenue
Question: Who are the top 5 customers by revenue?
SQL Query:
SQL
SELECT 
    c.customer_name,
    SUM(oi.quantity * p.price) AS total_revenue
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
GROUP BY c.customer_name
ORDER BY total_revenue DESC
LIMIT 5;
Insight: Alice is the top customer by revenue, followed by others, highlighting the most valuable clients.