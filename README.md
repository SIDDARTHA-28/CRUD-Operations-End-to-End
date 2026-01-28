# CRUD-Operations-End-to-End
Intern masters daily SQL operations.
-- Create a new database (run once)
CREATE DATABASE IF NOT EXISTS crud_demo;
USE crud_demo;

-- Create a simple products table
CREATE TABLE products (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    category    VARCHAR(50) DEFAULT 'General',
    price       DECIMAL(10, 2) NOT NULL,
    stock       INT DEFAULT 0,
    created_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Optional: see what we created
DESCRIBE products;
-- =============================================
-- DATABASE SETUP (already done above, for reference)
-- USE crud_demo;

-- =============================================
-- C: CREATE (INSERT new records)
INSERT INTO products (name, category, price, stock) VALUES
    ('Wireless Mouse', 'Electronics', 24.99, 150),
    ('Mechanical Keyboard', 'Electronics', 89.50, 45),
    ('Coffee Mug', 'Kitchen', 12.00, 320),
    ('Notebooks Pack (5 pcs)', 'Stationery', 8.75, 200),
    ('USB-C Cable 2m', 'Electronics', 7.99, 80);

-- Check what we inserted
SELECT * FROM products;


-- =============================================
-- R: READ (SELECT / query data)

-- All products
SELECT * FROM products;

-- Only electronics
SELECT name, price, stock 
FROM products 
WHERE category = 'Electronics';

-- Products under ₹50, sorted by price
SELECT name, price 
FROM products 
WHERE price < 50 
ORDER BY price ASC;

-- Most stocked items (top 3)
SELECT name, stock 
FROM products 
ORDER BY stock DESC 
LIMIT 3;


-- =============================================
-- U: UPDATE (modify existing data)

-- Increase price of all Electronics by 10%
UPDATE products 
SET price = price * 1.10 
WHERE category = 'Electronics';

-- Fix specific record (change stock)
UPDATE products 
SET stock = 100 
WHERE name = 'USB-C Cable 2m';

-- Update multiple columns at once
UPDATE products 
SET 
    price = 9.99,
    stock = stock + 50 
WHERE name = 'Coffee Mug';

-- Verify updates
SELECT * FROM products;


-- =============================================
-- D: DELETE (remove records)

-- Delete one specific product
DELETE FROM products 
WHERE name = 'Notebooks Pack (5 pcs)';

-- Delete low-stock items (example: stock < 50)
DELETE FROM products 
WHERE stock < 50;

-- Delete everything (careful! - usually only for testing)
-- DELETE FROM products;    -- uncomment only if you want to empty table

-- Verify after deletions
SELECT * FROM products;


-- =============================================
-- BONUS: Reset / clean up for next practice (optional)
-- TRUNCATE TABLE products;   -- faster than DELETE, removes all rows but keeps structure
-- DROP TABLE products;       -- removes table completely
-- DROP DATABASE crud_demo;   -- removes entire database (last resort)
