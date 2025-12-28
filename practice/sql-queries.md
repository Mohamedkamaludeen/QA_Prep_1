# 🗃️ SQL Queries for QA - Practice Exercise

> Essential SQL queries every QA engineer should know

---

## Database Schema for Practice

### Sample E-commerce Database

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     USERS       │     │     ORDERS      │     │   ORDER_ITEMS   │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ user_id (PK)    │────<│ order_id (PK)   │────<│ item_id (PK)    │
│ username        │     │ user_id (FK)    │     │ order_id (FK)   │
│ email           │     │ order_date      │     │ product_id (FK) │
│ password_hash   │     │ total_amount    │     │ quantity        │
│ created_at      │     │ status          │     │ unit_price      │
│ is_active       │     │ shipping_addr   │     │ subtotal        │
│ last_login      │     │ created_at      │     └─────────────────┘
└─────────────────┘     └─────────────────┘
                                                 ┌─────────────────┐
                                                 │    PRODUCTS     │
                                                 ├─────────────────┤
                                                 │ product_id (PK) │
                                                 │ name            │
                                                 │ description     │
                                                 │ price           │
                                                 │ stock_quantity  │
                                                 │ category_id(FK) │
                                                 │ is_active       │
                                                 └─────────────────┘
```

---

## Sample Data (SQL CREATE & INSERT)

```sql
-- Create Tables
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    last_login DATETIME
);

CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    stock_quantity INT DEFAULT 0,
    category_id INT,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10,2),
    status VARCHAR(20) DEFAULT 'pending',
    shipping_address TEXT,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE order_items (
    item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    subtotal DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

-- Insert Sample Data
INSERT INTO users (username, email, password_hash, is_active) VALUES
('john_doe', 'john@email.com', 'hash123', TRUE),
('jane_smith', 'jane@email.com', 'hash456', TRUE),
('bob_wilson', 'bob@email.com', 'hash789', FALSE),
('alice_brown', 'alice@email.com', 'hash012', TRUE),
('charlie_davis', 'charlie@email.com', 'hash345', TRUE);

INSERT INTO products (name, price, stock_quantity, category_id, is_active) VALUES
('Laptop', 999.99, 50, 1, TRUE),
('Mouse', 29.99, 200, 1, TRUE),
('Keyboard', 79.99, 150, 1, TRUE),
('Monitor', 299.99, 75, 1, TRUE),
('Headphones', 149.99, 100, 2, TRUE),
('Webcam', 89.99, 0, 1, FALSE),
('USB Cable', 9.99, 500, 3, TRUE);

INSERT INTO orders (user_id, total_amount, status) VALUES
(1, 1029.98, 'completed'),
(1, 299.99, 'shipped'),
(2, 159.98, 'pending'),
(3, 999.99, 'cancelled'),
(4, 79.99, 'completed');
```

---

## Basic SELECT Queries

### Query 1: Select All Records

```sql
-- Get all users
SELECT * FROM users;

-- Get all products
SELECT * FROM products;
```

**QA Use Case:** Verify all expected records exist after data migration.

---

### Query 2: Select Specific Columns

```sql
-- Get user names and emails only
SELECT username, email FROM users;

-- Get product name and price
SELECT name, price FROM products;
```

**QA Use Case:** Verify specific fields are populated correctly.

---

### Query 3: Filter with WHERE

```sql
-- Get active users only
SELECT * FROM users WHERE is_active = TRUE;

-- Get products with price > $100
SELECT * FROM products WHERE price > 100;

-- Get pending orders
SELECT * FROM orders WHERE status = 'pending';
```

**QA Use Case:** Verify filter functionality in application.

---

### Query 4: Multiple Conditions (AND, OR)

```sql
-- Active users created in 2024
SELECT * FROM users 
WHERE is_active = TRUE 
AND created_at >= '2024-01-01';

-- Products that are active OR have high stock
SELECT * FROM products 
WHERE is_active = TRUE 
OR stock_quantity > 100;

-- Expensive electronics
SELECT * FROM products 
WHERE category_id = 1 
AND price > 200;
```

**QA Use Case:** Verify combined filter logic.

---

### Query 5: Sorting (ORDER BY)

```sql
-- Products sorted by price (ascending - default)
SELECT * FROM products ORDER BY price;

-- Products sorted by price (descending)
SELECT * FROM products ORDER BY price DESC;

-- Users sorted by username alphabetically
SELECT * FROM users ORDER BY username ASC;

-- Orders by date, newest first
SELECT * FROM orders ORDER BY order_date DESC;
```

**QA Use Case:** Verify sort functionality in product listings.

---

### Query 6: Limiting Results

```sql
-- Top 5 most expensive products
SELECT * FROM products 
ORDER BY price DESC 
LIMIT 5;

-- First 10 users
SELECT * FROM users LIMIT 10;

-- Pagination: Page 2 with 10 items per page
SELECT * FROM products 
LIMIT 10 OFFSET 10;
```

**QA Use Case:** Verify pagination implementation.

---

## Aggregate Functions

### Query 7: COUNT

```sql
-- Total number of users
SELECT COUNT(*) AS total_users FROM users;

-- Count of active users
SELECT COUNT(*) AS active_users 
FROM users 
WHERE is_active = TRUE;

-- Count of products per category
SELECT category_id, COUNT(*) AS product_count 
FROM products 
GROUP BY category_id;
```

**QA Use Case:** Verify dashboard counts, statistics.

---

### Query 8: SUM

```sql
-- Total value of all orders
SELECT SUM(total_amount) AS total_revenue FROM orders;

-- Total revenue from completed orders
SELECT SUM(total_amount) AS completed_revenue 
FROM orders 
WHERE status = 'completed';

-- Total stock value
SELECT SUM(price * stock_quantity) AS inventory_value 
FROM products;
```

**QA Use Case:** Verify financial reports.

---

### Query 9: AVG, MIN, MAX

```sql
-- Average order value
SELECT AVG(total_amount) AS avg_order FROM orders;

-- Cheapest and most expensive product
SELECT MIN(price) AS min_price, MAX(price) AS max_price 
FROM products;

-- Average product price per category
SELECT category_id, AVG(price) AS avg_price 
FROM products 
GROUP BY category_id;
```

**QA Use Case:** Verify analytics, price ranges.

---

### Query 10: GROUP BY with HAVING

```sql
-- Categories with more than 2 products
SELECT category_id, COUNT(*) AS count 
FROM products 
GROUP BY category_id 
HAVING COUNT(*) > 2;

-- Users with more than 1 order
SELECT user_id, COUNT(*) AS order_count 
FROM orders 
GROUP BY user_id 
HAVING COUNT(*) > 1;
```

**QA Use Case:** Verify group-based filtering.

---

## JOIN Queries

### Query 11: INNER JOIN

```sql
-- Orders with user information
SELECT 
    o.order_id,
    u.username,
    u.email,
    o.total_amount,
    o.status
FROM orders o
INNER JOIN users u ON o.user_id = u.user_id;
```

**Result:** Returns only orders that have matching users.

---

### Query 12: LEFT JOIN

```sql
-- All users and their orders (including users with no orders)
SELECT 
    u.username,
    o.order_id,
    o.total_amount
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id;
```

**Result:** All users, NULL for those without orders.

**QA Use Case:** Find users who haven't placed orders.

---

### Query 13: Multiple JOINs

```sql
-- Order details with product information
SELECT 
    o.order_id,
    u.username,
    p.name AS product_name,
    oi.quantity,
    oi.unit_price,
    oi.subtotal
FROM orders o
INNER JOIN users u ON o.user_id = u.user_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
INNER JOIN products p ON oi.product_id = p.product_id;
```

**QA Use Case:** Verify complete order display on order history page.

---

### Query 14: Self JOIN (Finding Duplicates)

```sql
-- Find users with duplicate emails (data quality check)
SELECT 
    a.user_id AS user1,
    b.user_id AS user2,
    a.email
FROM users a
INNER JOIN users b ON a.email = b.email
WHERE a.user_id < b.user_id;
```

**QA Use Case:** Data integrity verification.

---

## Data Verification Queries

### Query 15: Check for NULL Values

```sql
-- Find users with missing email
SELECT * FROM users WHERE email IS NULL;

-- Find products with no price
SELECT * FROM products WHERE price IS NULL;

-- Find orders with no shipping address
SELECT * FROM orders WHERE shipping_address IS NULL;
```

**QA Use Case:** Verify required fields are populated.

---

### Query 16: Check for Empty Strings

```sql
-- Find users with empty username
SELECT * FROM users 
WHERE username = '' OR username IS NULL;

-- Find products with empty description
SELECT * FROM products 
WHERE description = '' OR description IS NULL;
```

**QA Use Case:** Distinguish between NULL and empty string.

---

### Query 17: Check Referential Integrity

```sql
-- Find orders with invalid user_id (orphan records)
SELECT o.* 
FROM orders o
LEFT JOIN users u ON o.user_id = u.user_id
WHERE u.user_id IS NULL;

-- Find order_items with invalid product_id
SELECT oi.* 
FROM order_items oi
LEFT JOIN products p ON oi.product_id = p.product_id
WHERE p.product_id IS NULL;
```

**QA Use Case:** Verify foreign key integrity after data migration.

---

### Query 18: Find Duplicate Records

```sql
-- Find duplicate email addresses
SELECT email, COUNT(*) AS count 
FROM users 
GROUP BY email 
HAVING COUNT(*) > 1;

-- Find duplicate product names
SELECT name, COUNT(*) AS count 
FROM products 
GROUP BY name 
HAVING COUNT(*) > 1;
```

**QA Use Case:** Data quality validation.

---

### Query 19: Data Range Validation

```sql
-- Find products with negative price (invalid)
SELECT * FROM products WHERE price < 0;

-- Find products with negative stock (invalid)
SELECT * FROM products WHERE stock_quantity < 0;

-- Find orders with zero or negative amount
SELECT * FROM orders WHERE total_amount <= 0;
```

**QA Use Case:** Business rule validation.

---

### Query 20: Date Range Queries

```sql
-- Orders from last 7 days
SELECT * FROM orders 
WHERE order_date >= DATE_SUB(NOW(), INTERVAL 7 DAY);

-- Users created this month
SELECT * FROM users 
WHERE MONTH(created_at) = MONTH(NOW()) 
AND YEAR(created_at) = YEAR(NOW());

-- Orders between specific dates
SELECT * FROM orders 
WHERE order_date BETWEEN '2024-01-01' AND '2024-01-31';
```

**QA Use Case:** Verify date filter functionality.

---

## Advanced Queries for QA

### Query 21: Subqueries

```sql
-- Users who have placed orders
SELECT * FROM users 
WHERE user_id IN (SELECT DISTINCT user_id FROM orders);

-- Products that have been ordered
SELECT * FROM products 
WHERE product_id IN (SELECT DISTINCT product_id FROM order_items);

-- Users with above-average order amounts
SELECT * FROM users 
WHERE user_id IN (
    SELECT user_id FROM orders 
    WHERE total_amount > (SELECT AVG(total_amount) FROM orders)
);
```

---

### Query 22: CASE Statements

```sql
-- Categorize products by price range
SELECT 
    name,
    price,
    CASE 
        WHEN price < 50 THEN 'Budget'
        WHEN price BETWEEN 50 AND 200 THEN 'Mid-range'
        ELSE 'Premium'
    END AS price_category
FROM products;

-- Order status display
SELECT 
    order_id,
    status,
    CASE status
        WHEN 'pending' THEN '⏳ Pending'
        WHEN 'shipped' THEN '📦 Shipped'
        WHEN 'completed' THEN '✅ Completed'
        WHEN 'cancelled' THEN '❌ Cancelled'
    END AS status_display
FROM orders;
```

**QA Use Case:** Verify status display logic.

---

### Query 23: String Functions

```sql
-- Find users with email containing 'gmail'
SELECT * FROM users WHERE email LIKE '%gmail%';

-- Convert username to uppercase
SELECT UPPER(username) AS upper_name FROM users;

-- Get email domain
SELECT 
    email,
    SUBSTRING_INDEX(email, '@', -1) AS domain
FROM users;

-- Trim whitespace
SELECT TRIM(username) FROM users;
```

**QA Use Case:** Verify search functionality, data formatting.

---

### Query 24: UNION Queries

```sql
-- Combine active products and recently ordered products
SELECT product_id, name, 'active' AS source 
FROM products WHERE is_active = TRUE
UNION
SELECT DISTINCT p.product_id, p.name, 'ordered' AS source 
FROM products p
INNER JOIN order_items oi ON p.product_id = oi.product_id;
```

---

### Query 25: Verification After CRUD Operations

```sql
-- After INSERT: Verify record was created
SELECT * FROM users 
WHERE email = 'newuser@email.com' 
ORDER BY created_at DESC 
LIMIT 1;

-- After UPDATE: Verify record was modified
SELECT * FROM users 
WHERE user_id = 5;

-- After DELETE: Verify record was removed
SELECT COUNT(*) FROM users 
WHERE user_id = 10;  -- Should return 0
```

---

## Practical QA Scenarios

### Scenario 1: User Registration Verification

**Test:** User registers with email "test@example.com"

```sql
-- Verify user was created
SELECT * FROM users WHERE email = 'test@example.com';

-- Verify timestamp is recent
SELECT * FROM users 
WHERE email = 'test@example.com' 
AND created_at >= DATE_SUB(NOW(), INTERVAL 5 MINUTE);

-- Verify password is hashed (not plain text)
SELECT password_hash FROM users WHERE email = 'test@example.com';
-- Should NOT equal "password123" - should be hashed value
```

---

### Scenario 2: Order Placement Verification

**Test:** User places order for 2 items

```sql
-- Step 1: Find the new order
SELECT * FROM orders 
WHERE user_id = 1 
ORDER BY order_date DESC 
LIMIT 1;

-- Step 2: Verify order items
SELECT 
    o.order_id,
    COUNT(oi.item_id) AS item_count,
    SUM(oi.subtotal) AS calculated_total,
    o.total_amount AS stored_total
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_id = [new_order_id]
GROUP BY o.order_id;

-- Step 3: Verify stock was reduced
SELECT product_id, stock_quantity 
FROM products 
WHERE product_id IN (1, 2);  -- Ordered products
```

---

### Scenario 3: Data Migration Verification

```sql
-- Compare record counts
SELECT 'Source' AS db, COUNT(*) AS count FROM source_db.users
UNION ALL
SELECT 'Target' AS db, COUNT(*) AS count FROM target_db.users;

-- Find records in source but not target
SELECT * FROM source_db.users s
LEFT JOIN target_db.users t ON s.user_id = t.user_id
WHERE t.user_id IS NULL;

-- Compare data in specific columns
SELECT 
    s.user_id,
    s.email AS source_email,
    t.email AS target_email,
    CASE WHEN s.email = t.email THEN 'Match' ELSE 'Mismatch' END AS status
FROM source_db.users s
JOIN target_db.users t ON s.user_id = t.user_id;
```

---

## Query Summary

| Category | Count | Query Numbers |
|----------|-------|---------------|
| Basic SELECT | 6 | Q1-Q6 |
| Aggregate Functions | 4 | Q7-Q10 |
| JOIN Queries | 4 | Q11-Q14 |
| Data Verification | 10 | Q15-Q24 |
| CRUD Verification | 1 | Q25 |
| **TOTAL** | **25** | |

---

## Practice Platforms

| Platform | URL | Features |
|----------|-----|----------|
| SQL Fiddle | http://sqlfiddle.com | Free online SQL |
| DB Fiddle | https://www.db-fiddle.com | Multiple DBs |
| SQLZoo | https://sqlzoo.net | Interactive tutorials |
| Mode Analytics | https://mode.com/sql-tutorial | Practice problems |
| LeetCode | https://leetcode.com/problemset/database/ | SQL challenges |

---

## Interview Questions

**Q: "Why does QA need SQL?"**
> "QA needs SQL to verify data at the database level, not just the UI. I use SQL to:
> - Verify CRUD operations actually persisted correctly
> - Check data integrity after migrations
> - Find edge cases by analyzing real data
> - Debug issues by checking actual data state"

**Q: "How do you verify a record was created?"**
> "I query the table with a WHERE clause matching unique fields like email or ID, check the record exists, and verify the timestamp is recent. For example: `SELECT * FROM users WHERE email = 'test@email.com' AND created_at > NOW() - INTERVAL 5 MINUTE`"

**Q: "What's the difference between WHERE and HAVING?"**
> "WHERE filters rows before grouping, HAVING filters after grouping. For example, to find categories with more than 10 products, I use `GROUP BY category_id HAVING COUNT(*) > 10` because I need to count first, then filter."

---

*Practice File Version: 1.0 | Ready for Portfolio*