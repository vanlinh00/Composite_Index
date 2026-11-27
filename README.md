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