-- ============================================
-- Sales Data Analysis - SQL Project
-- Focus: B2B vs B2C Revenue Performance
-- Database: PostgreSQL
-- ============================================

-- =========================
-- TABLE CREATION
-- =========================

CREATE TABLE sales (
    order_id INT,
    order_date DATE,
    customer VARCHAR(50),
    product VARCHAR(50),
    category VARCHAR(50),
    quantity INT,
    price NUMERIC,
    country VARCHAR(50)
);

CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    customer_name VARCHAR(50) UNIQUE,
    segment VARCHAR(30)
);

CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    product_name VARCHAR(50) UNIQUE,
    category VARCHAR(50)
);

-- =========================
-- DATA INSERTION
-- =========================

INSERT INTO customers (customer_name, segment) VALUES
('ACME Corp','B2B'),
('Blue BV','SMB'),
('Delta NV','Enterprise'),
('Omega GmbH','B2B');

INSERT INTO products (product_name, category) VALUES
('Laptop','Electronics'),
('Mouse','Electronics'),
('Keyboard','Electronics'),
('Monitor','Electronics'),
('Office Chair','Furniture'),
('Desk','Furniture');

-- =========================
-- BASIC ANALYSIS
-- =========================

-- Total number of orders
SELECT COUNT(*) AS total_orders
FROM sales;

-- Total revenue
SELECT SUM(quantity * price) AS total_revenue
FROM sales;

-- Revenue by country
SELECT country, SUM(quantity * price) AS revenue
FROM sales
GROUP BY country
ORDER BY revenue DESC;

-- =========================
-- JOIN ANALYSIS
-- =========================

-- Sales with customer segment
SELECT s.order_id,
       s.order_date,
       s.customer,
       c.segment,
       s.product,
       s.quantity,
       s.price,
       (s.quantity * s.price) AS revenue
FROM sales s
JOIN customers c
  ON s.customer = c.customer_name
ORDER BY s.order_id;

-- Revenue by customer segment
SELECT c.segment,
       SUM(s.quantity * s.price) AS revenue
FROM sales s
JOIN customers c
  ON s.customer = c.customer_name
GROUP BY c.segment
ORDER BY revenue DESC;

-- =========================
-- PRODUCT PERFORMANCE
-- =========================

SELECT s.product,
       p.category,
       SUM(s.quantity) AS total_quantity,
       SUM(s.quantity * s.price) AS revenue
FROM sales s
JOIN products p
  ON s.product = p.product_name
GROUP BY s.product, p.category
ORDER BY revenue DESC;

-- =========================
-- CASE STATEMENT ANALYSIS
-- =========================

-- Order value classification
SELECT order_id,
       (quantity * price) AS revenue,
       CASE
           WHEN (quantity * price) >= 1000 THEN 'High Value'
           WHEN (quantity * price) >= 300 THEN 'Medium Value'
           ELSE 'Low Value'
       END AS order_class
FROM sales
ORDER BY revenue DESC;

-- Orders per segment and value class
SELECT c.segment,
       CASE
           WHEN (s.quantity * s.price) >= 1000 THEN 'High Value'
           WHEN (s.quantity * s.price) >= 300 THEN 'Medium Value'
           ELSE 'Low Value'
       END AS order_class,
       COUNT(*) AS orders_count,
       SUM(s.quantity * s.price) AS revenue
FROM sales s
JOIN customers c
  ON s.customer = c.customer_name
GROUP BY c.segment, order_class
ORDER BY c.segment, revenue DESC;

-- =========================
-- FINAL BUSINESS SUMMARY
-- =========================

SELECT
  c.segment,
  COUNT(*) AS orders,
  SUM(s.quantity) AS total_units,
  ROUND(AVG(s.price), 2) AS avg_unit_price,
  SUM(s.quantity * s.price) AS revenue,
  ROUND(AVG(s.quantity * s.price), 2) AS avg_order_value
FROM sales s
JOIN customers c
  ON s.customer = c.customer_name
GROUP BY c.segment
ORDER BY revenue DESC;
