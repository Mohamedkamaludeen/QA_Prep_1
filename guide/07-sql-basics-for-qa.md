# 7️⃣ SQL Basics for QA

QA Engineers need SQL to verify data in databases. You don't need to be an expert, but basics are essential.

---

## What is Database Testing?

### Definition

**Database Testing**: Verifying that data is correctly stored, retrieved, updated, and deleted by the application. It ensures data integrity, accuracy, and consistency.

### Why QA Needs SQL

1. **Verify backend changes**: UI showed "user created" but is it in the database?
2. **Set up test data**: Create specific data scenarios for testing
3. **Validate calculations**: Check if discounts, totals are correct
4. **Find data issues**: Duplicates, orphaned records, constraint violations
5. **Test integrations**: Data flows between systems correctly

### Real-Life Examples

**Example 1**: After creating an order through UI, verify:
```sql
SELECT * FROM orders WHERE user_id = 123 ORDER BY created_at DESC LIMIT 1;
```
Check if order exists with correct products and amounts.

**Example 2**: Testing "delete account" feature:
```sql
-- Before deletion
SELECT * FROM users WHERE id = 456;

-- After deletion - verify user is removed or anonymized
SELECT * FROM users WHERE id = 456;
```

---

## Database Basics

### Tables, Rows, and Columns

```
TABLE: users
┌────┬──────────┬─────────────────────┬────────────┐
│ id │ name     │ email               │ created_at │
├────┼──────────┼─────────────────────┼────────────┤
│ 1  │ John Doe │ john@example.com    │ 2024-01-15 │
│ 2  │ Jane Doe │ jane@example.com    │ 2024-01-16 │
│ 3  │ Bob Smith│ bob@example.com     │ 2024-01-17 │
└────┴──────────┴─────────────────────┴────────────┘

- Table = Collection of related data (like an Excel sheet)
- Row = One record (one user)
- Column = One attribute (name, email)
```

### Primary Key

**Definition**: A unique identifier for each row in a table.

**Characteristics**:
- Unique for every row
- Cannot be NULL
- Usually auto-incremented

**Example**: `id` column in users table

### Foreign Key

**Definition**: A column that references the primary key of another table. Creates relationships between tables.

**Example**:
```
TABLE: orders
┌────┬─────────┬────────┬────────────┐
│ id │ user_id │ total  │ created_at │
├────┼─────────┼────────┼────────────┤
│ 1  │ 1       │ 99.99  │ 2024-01-20 │
│ 2  │ 1       │ 49.99  │ 2024-01-21 │
│ 3  │ 2       │ 149.99 │ 2024-01-22 │
└────┴─────────┴────────┴────────────┘

user_id is a FOREIGN KEY referencing users.id
```

### Primary Key vs Foreign Key

| Aspect | Primary Key | Foreign Key |
|--------|-------------|-------------|
| Purpose | Uniquely identify row | Link tables together |
| Uniqueness | Must be unique | Can repeat |
| NULL | Cannot be NULL | Can be NULL (optional relationship) |
| Table | One per table | Many allowed |
| Example | users.id | orders.user_id → users.id |

---

## SELECT Statements

### Basic SELECT

**Syntax**:
```sql
SELECT column1, column2 FROM table_name;
```

**Examples**:

```sql
-- Select all columns
SELECT * FROM users;

-- Select specific columns
SELECT name, email FROM users;

-- Select with alias
SELECT name AS user_name, email AS user_email FROM users;
```

### WHERE Clause (Filtering)

**Syntax**:
```sql
SELECT columns FROM table WHERE condition;
```

**Examples**:

```sql
-- Exact match
SELECT * FROM users WHERE id = 1;

-- Text match
SELECT * FROM users WHERE name = 'John Doe';

-- Not equal
SELECT * FROM orders WHERE status != 'cancelled';

-- Greater than / Less than
SELECT * FROM orders WHERE total > 100;
SELECT * FROM products WHERE price <= 50;

-- Between range
SELECT * FROM orders WHERE total BETWEEN 50 AND 100;

-- Multiple conditions (AND)
SELECT * FROM users WHERE status = 'active' AND created_at > '2024-01-01';

-- Multiple conditions (OR)
SELECT * FROM products WHERE category = 'electronics' OR category = 'books';

-- Pattern matching (LIKE)
SELECT * FROM users WHERE email LIKE '%@gmail.com';  -- Ends with @gmail.com
SELECT * FROM users WHERE name LIKE 'John%';         -- Starts with John
SELECT * FROM users WHERE name LIKE '%Doe%';         -- Contains Doe

-- NULL checking
SELECT * FROM users WHERE phone IS NULL;
SELECT * FROM users WHERE phone IS NOT NULL;

-- In a list
SELECT * FROM orders WHERE status IN ('pending', 'processing', 'shipped');
```

### ORDER BY (Sorting)

```sql
-- Ascending (default)
SELECT * FROM products ORDER BY price;
SELECT * FROM products ORDER BY price ASC;

-- Descending
SELECT * FROM products ORDER BY price DESC;

-- Multiple columns
SELECT * FROM products ORDER BY category ASC, price DESC;
```

### LIMIT (Restricting Results)

```sql
-- Get first 10 rows
SELECT * FROM products LIMIT 10;

-- Get rows 11-20 (pagination)
SELECT * FROM products LIMIT 10 OFFSET 10;

-- SQL Server syntax
SELECT TOP 10 * FROM products;
```

### Combining Clauses

```sql
-- Complete query
SELECT id, name, price 
FROM products 
WHERE category = 'electronics' 
  AND price > 100 
ORDER BY price DESC 
LIMIT 5;
```

---

## JOIN Operations

### What are JOINs?

**Definition**: JOINs combine rows from two or more tables based on a related column (usually foreign key).

### Types of JOINs

```
┌─────────────────────────────────────────────────────────────────┐
│                          JOIN TYPES                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INNER JOIN        LEFT JOIN         RIGHT JOIN      FULL JOIN  │
│    ┌───┐             ┌───┐             ┌───┐           ┌───┐    │
│   /█████\           /█████\           /█████\         /█████\   │
│  │███████│         │███░░░│         │░░░███│         │███████│  │
│   \█████/           \█████/           \█████/         \█████/   │
│    └───┘             └───┘             └───┘           └───┘    │
│  Both match       All left +       All right +     All from     │
│                   matching         matching         both        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Sample Data for Examples

```
TABLE: users                     TABLE: orders
┌────┬──────────┐                ┌────┬─────────┬────────┐
│ id │ name     │                │ id │ user_id │ total  │
├────┼──────────┤                ├────┼─────────┼────────┤
│ 1  │ John     │                │ 1  │ 1       │ 100    │
│ 2  │ Jane     │                │ 2  │ 1       │ 200    │
│ 3  │ Bob      │                │ 3  │ 2       │ 150    │
└────┴──────────┘                │ 4  │ 4       │ 75     │ (user 4 doesn't exist!)
                                 └────┴─────────┴────────┘
```

### INNER JOIN

Returns only matching rows from both tables.

```sql
SELECT users.name, orders.total
FROM users
INNER JOIN orders ON users.id = orders.user_id;
```

**Result**:
```
┌──────┬────────┐
│ name │ total  │
├──────┼────────┤
│ John │ 100    │
│ John │ 200    │
│ Jane │ 150    │
└──────┴────────┘
```
(Bob has no orders, so not included. Order 4 has no matching user, so not included.)

### LEFT JOIN

Returns all rows from left table, plus matching rows from right.

```sql
SELECT users.name, orders.total
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```

**Result**:
```
┌──────┬────────┐
│ name │ total  │
├──────┼────────┤
│ John │ 100    │
│ John │ 200    │
│ Jane │ 150    │
│ Bob  │ NULL   │  ← Bob included even with no orders
└──────┴────────┘
```

### RIGHT JOIN

Returns all rows from right table, plus matching rows from left.

```sql
SELECT users.name, orders.total
FROM users
RIGHT JOIN orders ON users.id = orders.user_id;
```

**Result**:
```
┌──────┬────────┐
│ name │ total  │
├──────┼────────┤
│ John │ 100    │
│ John │ 200    │
│ Jane │ 150    │
│ NULL │ 75     │  ← Order 4 included even with no matching user
└──────┴────────┘
```

### Practical QA Use Cases

**1. Find users without orders (LEFT JOIN + NULL check)**
```sql
SELECT users.id, users.name, users.email
FROM users
LEFT JOIN orders ON users.id = orders.user_id
WHERE orders.id IS NULL;
```

**2. Find orphaned orders (orders with non-existent users)**
```sql
SELECT orders.*
FROM orders
LEFT JOIN users ON orders.user_id = users.id
WHERE users.id IS NULL;
```

**3. Get order details with user info**
```sql
SELECT 
    orders.id AS order_id,
    users.name AS customer_name,
    users.email,
    orders.total,
    orders.created_at
FROM orders
INNER JOIN users ON orders.user_id = users.id
WHERE orders.status = 'completed'
ORDER BY orders.created_at DESC;
```

---

## Aggregate Functions

### Common Aggregates

| Function | Description | Example |
|----------|-------------|---------|
| COUNT() | Count rows | COUNT(*) |
| SUM() | Add values | SUM(total) |
| AVG() | Average | AVG(price) |
| MIN() | Minimum | MIN(price) |
| MAX() | Maximum | MAX(price) |

### Examples

```sql
-- Count total users
SELECT COUNT(*) FROM users;

-- Count active users
SELECT COUNT(*) FROM users WHERE status = 'active';

-- Sum of all orders
SELECT SUM(total) FROM orders;

-- Average order value
SELECT AVG(total) FROM orders;

-- Min and max prices
SELECT MIN(price), MAX(price) FROM products;
```

### GROUP BY

Group rows and apply aggregates to each group.

```sql
-- Count orders per user
SELECT user_id, COUNT(*) AS order_count
FROM orders
GROUP BY user_id;

-- Total spent per user
SELECT user_id, SUM(total) AS total_spent
FROM orders
GROUP BY user_id;

-- Orders per status
SELECT status, COUNT(*) AS count
FROM orders
GROUP BY status;
```

### HAVING (Filter Groups)

```sql
-- Users with more than 5 orders
SELECT user_id, COUNT(*) AS order_count
FROM orders
GROUP BY user_id
HAVING COUNT(*) > 5;

-- Users who spent more than $500
SELECT user_id, SUM(total) AS total_spent
FROM orders
GROUP BY user_id
HAVING SUM(total) > 500;
```

### WHERE vs HAVING

| WHERE | HAVING |
|-------|--------|
| Filters rows before grouping | Filters groups after grouping |
| Can't use aggregate functions | Uses aggregate functions |

```sql
-- Filter rows first, then group
SELECT user_id, SUM(total)
FROM orders
WHERE status = 'completed'  -- Filter rows
GROUP BY user_id
HAVING SUM(total) > 100;    -- Filter groups
```

---

## Practical SQL for QA

### Common QA Queries

**1. Verify user registration**
```sql
-- After registering user "newuser@test.com"
SELECT id, name, email, created_at 
FROM users 
WHERE email = 'newuser@test.com';
```

**2. Check for duplicate emails**
```sql
SELECT email, COUNT(*) AS count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

**3. Find recent orders for a user**
```sql
SELECT * 
FROM orders 
WHERE user_id = 123 
ORDER BY created_at DESC 
LIMIT 5;
```

**4. Verify order total calculation**
```sql
-- Compare stored total with calculated total
SELECT 
    o.id,
    o.total AS stored_total,
    SUM(oi.quantity * oi.price) AS calculated_total
FROM orders o
JOIN order_items oi ON o.id = oi.order_id
WHERE o.id = 456
GROUP BY o.id, o.total;
```

**5. Check for orphaned records**
```sql
-- Order items with no parent order
SELECT oi.*
FROM order_items oi
LEFT JOIN orders o ON oi.order_id = o.id
WHERE o.id IS NULL;
```

**6. Validate status transitions**
```sql
-- Find orders that went from 'pending' directly to 'shipped' (skipping 'processing')
SELECT * FROM order_status_history
WHERE order_id IN (
    SELECT order_id FROM order_status_history
    WHERE old_status = 'pending' AND new_status = 'shipped'
);
```

**7. Data cleanup queries (be careful!)**
```sql
-- Find test data to clean up
SELECT * FROM users WHERE email LIKE '%@test.com';
SELECT * FROM orders WHERE user_id IN (SELECT id FROM users WHERE email LIKE '%@test.com');
```

---

## SQL Interview Questions

### Basic Questions

**Q: What is SQL?**
> A: SQL (Structured Query Language) is a standard language for managing and querying relational databases. It's used to create, read, update, and delete data (CRUD operations). As a QA, I use SQL to verify data is correctly stored and to set up test data.

**Q: What is PRIMARY KEY?**
> A: A primary key is a column (or combination of columns) that uniquely identifies each row in a table. It must be unique and cannot be NULL. For example, `user_id` in a users table ensures each user has a unique identifier.

**Q: What is FOREIGN KEY?**
> A: A foreign key is a column that references the primary key of another table, creating a relationship between tables. For example, `user_id` in an orders table references `id` in the users table, linking orders to their owners. It enforces referential integrity.

**Q: Difference between WHERE and HAVING?**
> A: WHERE filters individual rows before grouping; HAVING filters groups after GROUP BY. WHERE can't use aggregate functions; HAVING typically uses them. For example:
> ```sql
> SELECT user_id, COUNT(*) 
> FROM orders
> WHERE status = 'completed'  -- Filter rows first
> GROUP BY user_id
> HAVING COUNT(*) > 5;        -- Filter groups
> ```

**Q: Difference between INNER JOIN and LEFT JOIN?**
> A: INNER JOIN returns only rows that have matches in both tables. LEFT JOIN returns all rows from the left table plus matching rows from the right (with NULL for non-matches). Use LEFT JOIN when you want to see all records from one table even if there's no match.

### Practical Questions

**Q: Write a query to find duplicate emails in users table.**
> A:
> ```sql
> SELECT email, COUNT(*) AS count
> FROM users
> GROUP BY email
> HAVING COUNT(*) > 1;
> ```
> This groups by email and shows only those appearing more than once.

**Q: Write a query to find users who have never placed an order.**
> A:
> ```sql
> SELECT u.*
> FROM users u
> LEFT JOIN orders o ON u.id = o.user_id
> WHERE o.id IS NULL;
> ```
> LEFT JOIN includes all users; WHERE o.id IS NULL filters to those with no matching order.

**Q: How would you verify data after a feature test?**
> A: After testing a "create order" feature through the UI, I would:
> 1. Note the order details entered
> 2. Query the database:
>    ```sql
>    SELECT * FROM orders 
>    WHERE user_id = [test_user] 
>    ORDER BY created_at DESC LIMIT 1;
>    ```
> 3. Verify the order exists with correct: user_id, total, status, items
> 4. Check related tables (order_items) for correct line items
> 5. Verify timestamps are reasonable

---

## Quick Reference Card

```
┌───────────────────────────────────────────────────────────────┐
│                      SQL BASICS FOR QA                        │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  BASIC SELECT:                                                │
│  SELECT column1, column2 FROM table WHERE condition;          │
│                                                               │
│  FILTERING:                                                   │
│  WHERE column = 'value'                                       │
│  WHERE column > 100                                           │
│  WHERE column LIKE '%pattern%'                                │
│  WHERE column IN ('a', 'b', 'c')                              │
│  WHERE column IS NULL                                         │
│                                                               │
│  SORTING: ORDER BY column DESC                                │
│  LIMIT: LIMIT 10 OFFSET 20                                    │
│                                                               │
│  JOINS:                                                       │
│  INNER JOIN: Only matching rows                               │
│  LEFT JOIN: All left + matching right (NULL if no match)      │
│                                                               │
│  AGGREGATES:                                                  │
│  COUNT(*), SUM(col), AVG(col), MIN(col), MAX(col)             │
│                                                               │
│  GROUPING:                                                    │
│  GROUP BY column HAVING COUNT(*) > 1                          │
│                                                               │
│  PRIMARY KEY: Unique identifier for row                       │
│  FOREIGN KEY: Links tables together                           │
│                                                               │
│  COMMON QA QUERIES:                                           │
│  • Find duplicates (GROUP BY + HAVING)                        │
│  • Find orphans (LEFT JOIN + IS NULL)                         │
│  • Verify data exists after UI action                         │
│  • Check data integrity and calculations                      │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```
