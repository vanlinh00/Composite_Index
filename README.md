A **composite index** (or **multi-column index**) uses two or more columns together to help a database find data faster. First, it sorts the rows by the first column. If two rows have the same value, it uses the next column to sort them—just like sorting a phone book by last name, and then by first name.

## Main Rules

### 1) Leftmost Prefix Rule
If an index uses `(A, B, C)`, it can help searches that check `A`, `(A, B)`, or `(A, B, C)`. It does not work well if you only search by `B` or `C`.

**Example:** Imagine a table called `customers` with a composite index on `(country, city, name)`.
- **Works well (`country`):** `SELECT * FROM customers WHERE country = 'Vietnam';` — This starts from the first column (`country`), so the index helps.
- **Works well (`country` + `city`):** `SELECT * FROM customers WHERE country = 'Vietnam' AND city = 'Hanoi';` — This uses the first two columns in order, so the index helps.
- **Does NOT work well (`city` only):** `SELECT * FROM customers WHERE city = 'Hanoi';` — This skips the first column (`country`), so the database cannot use the index easily.

### 2) ESR Rule (Equality, Sort, and Range)
1. **Equality (`=`) first:** Put columns used with exact matches first.
2. **Sort (`ORDER BY`) second:** Put columns used for ordering next.
3. **Range (`>`, `<`, `BETWEEN`) last:** Put range condition columns at the end, because a range condition stops the index from being used for sorting.

**Example:** If the query is `WHERE status = 'ACTIVE' AND age > 25 ORDER BY created_at`, the index should be `(status, created_at, age)`.


### 3) Covering Index

A **covering index** is an index that already holds every column a query needs, so the database does not have to go back to the main table to fetch extra data.

* **Normal index (extra trip):** Suppose the index only has `Email` and `User id`, and you run `SELECT Name, Role FROM users WHERE Email = 'alice@email.com';`. The database finds `User id = 102` in the secondary index, then jumps to the Base table to read `Name` and `Role`.

* **Covering index (no extra trip):** If the index already includes `Name` and `Role` (or if your query only selects columns already in the index), the database gets everything straight from the index. Many databases call this an **index-only scan**.

#### Normal index (extra trip)

1. **What `CREATE INDEX` Does**

`CREATE INDEX` tells the database to build a sorted lookup structure so searches run faster:

```sql
CREATE INDEX idx_users_email ON users (email);
```

This creates an index named `idx_users_email` on the `email` column.

2. **Query Using a Normal Index**

```sql
SELECT name, role
FROM users
WHERE email = 'alice@example.com';
```

The database uses `idx_users_email` to find Alice's row quickly, then jumps to the main `users` table to read `name` and `role` because those columns are not in the index.

#### Covering Index

Suppose we create an index that also includes `name` and `role` (syntax varies slightly by database, such as `INCLUDE` in PostgreSQL/SQL Server or a composite index in MySQL):

```sql
CREATE INDEX idx_users_email_covering ON users (email) INCLUDE (name, role);

SELECT name, role
FROM users
WHERE email = 'alice@example.com';
```

### 4) Column Cardinality (Uniqueness)

Put high-cardinality columns (many distinct values, like `user_id` or `email`) ahead of very low-cardinality columns (few distinct values, like `is_active` with only true/false).

Checking column/index fit first, and then applying the ESR (Equality, Sort, Range) rule.

#### 1. High Cardinality First (`email` before `is_active`)

```sql
CREATE INDEX idx_users_email_active ON users (email, is_active);

SELECT id, email, is_active
FROM users
WHERE email = 'linh@example.com' AND is_active = true;
```

Here, `email` narrows the search down to one person right away, and `is_active` checks the second column.

#### 2. When Low Cardinality Comes First (ESR / Equality Rule)

Suppose most of your queries filter on `is_active = true` and sort by `created_at` (or filter by `is_active` first):

```sql
CREATE INDEX idx_users_active_created ON users (is_active, created_at);

SELECT id, email, created_at
FROM users
WHERE is_active = true
ORDER BY created_at DESC;
```

Even though `is_active` has low cardinality, putting it first lets the index match the equality condition (`is_active = true`) and keep `created_at` sorted.
Now every column needed (`email`, `name`, and `role`) is already in the index, so the database can read `name` and `role` straight from the index without visiting the main table.
### 6) Functions & Mixed Sort Directions

#### 1. Wrapping a Column in a Function (like `LOWER(city)`)

The index stores raw `city` values (for example, `'Hanoi'`), not `LOWER(city)` (`'hanoi'`). If you write:

```sql
-- Harder for a normal index on (city) to use
SELECT * FROM customers WHERE LOWER(city) = 'hanoi';
```

The database has to apply `LOWER(city)` to rows instead of jumping straight to `'Hanoi'` in the sorted index.

```sql
-- Still works, but may skip a normal index on (city)
SELECT * FROM customers WHERE LOWER(city) = 'hanoi';
-- Can use a normal index on (city) directly
SELECT * FROM customers WHERE city = 'Hanoi';
```

#### 2. Mixing `ASC` and `DESC` Sort Directions

Suppose a composite index sorts `created_at` ascending (`ASC`) and `price` ascending (`ASC`), but your query asks for `ORDER BY created_at ASC, price DESC`. Within each `created_at` group, the index has `price` sorted smallest-to-largest, not largest-to-smallest—so the database may have to do an extra sort step unless the index matches the `ASC` / `DESC` directions.

```sql
-- Example of matching sort directions in the index
CREATE INDEX idx_orders_created_price ON orders (created_at ASC, price DESC);

SELECT * FROM orders
ORDER BY created_at ASC, price DESC;
```

### 7) How Would You Check It's Being Used After You Create It?

![images/Screenshot 2026-12-03 103943.png](./images/evidence.png)


After creating an index, you can verify whether the database actually uses it in two main ways:

#### 1. Check the Query Execution Plan (`EXPLAIN` / `EXPLAIN ANALYZE`)

Run `EXPLAIN` (or `EXPLAIN ANALYZE` to also measure real execution time) in front of your `SELECT` query:

PostgreSQL
![images/Screenshot 2026-12-03 103943.png](./images/1.png)
![images/Screenshot 2026-12-03 103943.png](./images/2.png)
![images/Screenshot 2026-12-03 103943.png](./images/3.png)

What to look for in the output:
- **PostgreSQL:** Look for `Index Scan`, `Index Only Scan`, or `Bitmap Index Scan` mentioning your index name (e.g., `idx_orders_created_price`). If you see `Seq Scan` (Sequential Scan) on a large table, the index was skipped.
- **MySQL:** Look at the `key` column (it should show your index name) and `type` (`ref`, `range`, `index`, or `const` instead of `ALL`, which means a full table scan).
