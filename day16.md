# Day 16 — SQL JOINs

## Learning Objective

Understand how to combine data from multiple relational database tables using SQL JOINs. Learn different types of JOINs, table relationships, and how to solve real-world business analysis problems.

---

## 1. What are SQL JOINs?

SQL JOINs are used to combine rows from two or more tables based on a related column between them.

In real-world databases, information is usually stored in multiple tables instead of one large table.

**Example:**

An e-commerce company may store:
- Customer details in the Customers table.
- Order details in the Orders table.
- Product details in the Products table.
- Order item details in the Order_Items table.

JOINs help analysts combine this information to generate meaningful reports.

---

## 2. Understanding Table Relationships

Consider the following database structure:

```text
CUSTOMERS
    |
    | customer_id (PK)
    |
    v
ORDERS
    |
    | order_id (PK)
    | customer_id (FK)
    |
    v
ORDER_ITEMS
    |
    | order_id (FK)
    | product_id (FK)
    |
    v
PRODUCTS
    |
    | product_id (PK)
```

### Primary Key (PK)
A Primary Key uniquely identifies each record in a table.

### Foreign Key (FK)
A Foreign Key references a key in another table and establishes a relationship between tables.

**Business Example:** One customer can place multiple orders, and each order can contain multiple products.

---

## 3. INNER JOIN

INNER JOIN returns only those records that have matching values in both tables.

### Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.common_column = table2.common_column;
```

### Example

```sql
SELECT
    customers.customer_name,
    orders.order_id
FROM customers
INNER JOIN orders
ON customers.customer_id = orders.customer_id;
```

### Explanation

This query displays customer names along with their order IDs.

Only customers having matching orders are returned.

### Business Use
- Find customers who have placed orders.
- Analyse customer purchase history.
- Connect employee and department information.

---

## 4. LEFT JOIN

LEFT JOIN returns all records from the left table and matching records from the right table.

If no matching record exists, the right table columns contain NULL.

### Syntax

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.common_column = table2.common_column;
```

### Example

```sql
SELECT
    customers.customer_name,
    orders.order_id
FROM customers
LEFT JOIN orders
ON customers.customer_id = orders.customer_id;
```

### Explanation

This query returns all customers, including customers who have never placed an order.

### Business Use
- Identify customers who have never purchased anything.
- Analyse inactive customers.
- Find missing relationships between business records.

### Find Customers Without Orders

```sql
SELECT
    customers.customer_name
FROM customers
LEFT JOIN orders
ON customers.customer_id = orders.customer_id
WHERE orders.order_id IS NULL;
```

This query identifies customers who do not have any matching orders.

---

## 5. RIGHT JOIN

RIGHT JOIN returns all records from the right table and matching records from the left table.

Unmatched columns from the left table contain NULL.

### Example

```sql
SELECT
    customers.customer_name,
    orders.order_id
FROM customers
RIGHT JOIN orders
ON customers.customer_id = orders.customer_id;
```

### Explanation

This query returns
