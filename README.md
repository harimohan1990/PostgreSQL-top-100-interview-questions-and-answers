# PostgreSQL-top-100-interview-questions-and-answers



# PostgreSQL — Top 50 Theoretical Interview Questions & Answers

## 🟢 Beginner Level

### 1. What is PostgreSQL?

**Answer:**
PostgreSQL is an **open-source, object-relational database management system (ORDBMS)**.

It supports:

* SQL
* ACID transactions
* Foreign keys
* Indexes
* Views
* Stored procedures/functions
* Triggers
* JSON/JSONB
* Arrays
* Full-text search
* Window functions
* Common Table Expressions (CTEs)
* Partitioning
* Replication

It is widely used for transactional applications and systems requiring strong data consistency.

---

### 2. What is the difference between PostgreSQL and MySQL?

| PostgreSQL                   | MySQL                                |
| ---------------------------- | ------------------------------------ |
| Object-relational DB         | Relational DB                        |
| Strong SQL standards support | SQL support varies by engine/version |
| Excellent JSONB support      | JSON support                         |
| Advanced indexing            | Good indexing                        |
| Powerful extensions          | Large ecosystem                      |
| Advanced query capabilities  | Often simpler for common workloads   |
| MVCC                         | MVCC/InnoDB implementation           |

**Interview answer:** PostgreSQL is generally preferred when applications need **advanced SQL, complex queries, extensibility, strong data types, and sophisticated transactional workloads**.

---

### 3. What is a database schema?

A **schema** is a logical namespace inside a PostgreSQL database.

For example:

```sql
CREATE SCHEMA sales;
```

You can then have:

```text
sales.orders
sales.customers
sales.products
```

Schemas help organize objects and control permissions.

---

### 4. What is a table?

A table stores data in **rows and columns**.

Example:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name TEXT,
    email TEXT
);
```

Each row represents a record, while each column represents an attribute.

---

### 5. What is a primary key?

A primary key uniquely identifies every row.

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email TEXT
);
```

A primary key:

* Must be unique
* Cannot contain NULL
* Identifies a row
* Creates a unique B-tree index automatically

---

### 6. What is a foreign key?

A foreign key establishes a relationship between tables.

```sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id)
);
```

It ensures that `user_id` references a valid user, unless the constraint behavior permits otherwise.

---

### 7. What is a UNIQUE constraint?

A UNIQUE constraint ensures that values are not duplicated.

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email TEXT UNIQUE
);
```

Unlike a primary key, a table can have multiple UNIQUE constraints.

---

### 8. What is a NOT NULL constraint?

It prevents a column from containing NULL.

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL
);
```

---

### 9. What is NULL in PostgreSQL?

`NULL` means **unknown or missing value**.

It is not:

```text
0
''
FALSE
```

You should use:

```sql
WHERE name IS NULL
```

rather than:

```sql
WHERE name = NULL
```

---

### 10. What are PostgreSQL data types?

PostgreSQL provides many data types.

Examples:

```text
INTEGER
BIGINT
NUMERIC
TEXT
VARCHAR
BOOLEAN
DATE
TIMESTAMP
TIMESTAMPTZ
UUID
JSON
JSONB
ARRAY
BYTEA
ENUM
```

PostgreSQL also allows custom data types.

---

# 🟡 Intermediate Level

### 11. What is the difference between DELETE, TRUNCATE and DROP?

| Command  | Effect                       |
| -------- | ---------------------------- |
| DELETE   | Removes selected rows        |
| TRUNCATE | Removes all rows efficiently |
| DROP     | Removes the table itself     |

Example:

```sql
DELETE FROM users WHERE id = 10;
```

```sql
TRUNCATE TABLE users;
```

```sql
DROP TABLE users;
```

`DELETE` can use a `WHERE` clause; `TRUNCATE` cannot.

---

### 12. What is a transaction?

A transaction is a group of operations treated as a single logical unit.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

If something goes wrong:

```sql
ROLLBACK;
```

---

### 13. What are ACID properties?

**A — Atomicity**
All operations succeed or none do.

**C — Consistency**
Data remains valid according to constraints.

**I — Isolation**
Concurrent transactions should not improperly interfere with each other.

**D — Durability**
Committed changes survive failures.

---

### 14. What is MVCC?

MVCC stands for **Multi-Version Concurrency Control**.

PostgreSQL uses MVCC to allow multiple transactions to work concurrently without requiring every reader to block writers.

Conceptually:

```text
Transaction A → sees version X
Transaction B → creates version Y
```

This is one of the most important concepts for PostgreSQL interviews.

---

### 15. What are transaction isolation levels?

PostgreSQL supports:

```text
READ COMMITTED
REPEATABLE READ
SERIALIZABLE
```

It also recognizes `READ UNCOMMITTED`, but PostgreSQL treats it effectively as `READ COMMITTED`.

### READ COMMITTED

Each statement sees a snapshot based on the transaction state when that statement starts.

### REPEATABLE READ

The transaction works with a consistent snapshot.

### SERIALIZABLE

Provides the strongest isolation and prevents serialization anomalies, potentially requiring transactions to retry.

---

### 16. What is a deadlock?

A deadlock happens when transactions wait for each other indefinitely.

Example:

```text
Transaction A locks Row 1
Transaction B locks Row 2

A waits for Row 2
B waits for Row 1
```

PostgreSQL detects deadlocks and aborts one transaction.

**How to reduce deadlocks:**

* Lock resources in a consistent order
* Keep transactions short
* Avoid unnecessary locks
* Properly index queries

---

### 17. What is an index?

An index is a data structure that helps PostgreSQL locate rows faster without scanning the entire table.

Example:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Without an appropriate index:

```text
Table Scan
```

With an index:

```text
Index Scan → matching rows
```

Indexes improve reads but add:

* Storage cost
* Write overhead
* Maintenance cost

---

### 18. What is a B-tree index?

B-tree is PostgreSQL's default index type.

It is useful for:

```sql
=
<
>
<=
>=
BETWEEN
ORDER BY
```

Example:

```sql
CREATE INDEX idx_users_age
ON users(age);
```

---

### 19. What is a composite index?

An index involving multiple columns.

```sql
CREATE INDEX idx_orders_user_status
ON orders(user_id, status);
```

The **column order matters**.

For example, this can efficiently support queries filtering by:

```sql
WHERE user_id = 10
```

and:

```sql
WHERE user_id = 10
AND status = 'PAID'
```

But it isn't generally equivalent to having a separate index beginning with `status`.

---

### 20. What is a partial index?

A partial index indexes only rows satisfying a condition.

```sql
CREATE INDEX idx_active_users
ON users(email)
WHERE active = true;
```

Useful when only a subset of rows is frequently queried.

---

### 21. What is a unique index?

A unique index prevents duplicate indexed values.

```sql
CREATE UNIQUE INDEX idx_users_email
ON users(email);
```

It can enforce uniqueness while also supporting lookups.

---

### 22. What is a covering index?

A covering index contains all columns needed for a particular query, potentially allowing PostgreSQL to answer it without fetching the table heap.

Example:

```sql
CREATE INDEX idx_users_email_name
ON users(email)
INCLUDE (name);
```

This can enable an **Index Only Scan** when visibility information and other conditions allow it.

---

### 23. What is EXPLAIN?

`EXPLAIN` shows PostgreSQL's planned execution strategy.

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'a@example.com';
```

You might see:

```text
Seq Scan
Index Scan
Bitmap Heap Scan
Nested Loop
Hash Join
Merge Join
```

---

### 24. What is EXPLAIN ANALYZE?

`EXPLAIN ANALYZE` actually executes the query and reports runtime statistics.

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'a@example.com';
```

Important warning:

> `EXPLAIN ANALYZE` executes the statement.

Therefore, be careful when using it with `UPDATE`, `DELETE`, or other modifying statements.

---

### 25. What is VACUUM?

PostgreSQL uses MVCC, so old row versions can remain after updates/deletes.

`VACUUM` helps reclaim/reuse dead tuple space and maintains visibility information.

```sql
VACUUM users;
```

PostgreSQL also has:

```text
autovacuum
```

which automatically performs vacuuming and analysis based on configured thresholds.

---

### 26. What is VACUUM FULL?

`VACUUM FULL` rewrites the table and can return unused space to the operating system.

However, it requires a much stronger lock and can be expensive.

Therefore:

```text
VACUUM
```

and:

```text
VACUUM FULL
```

are **not interchangeable**.

---

### 27. What is ANALYZE?

`ANALYZE` collects statistics about table data.

```sql
ANALYZE users;
```

PostgreSQL's query planner uses these statistics to estimate:

* Number of rows
* Selectivity
* Data distribution
* Join cardinality

Good statistics help PostgreSQL choose better execution plans.

---

### 28. What is autovacuum?

Autovacuum automatically performs maintenance operations such as:

```text
VACUUM
ANALYZE
```

It is essential for healthy PostgreSQL databases.

Disabling it without a very good reason can cause serious problems such as:

* Table/index bloat
* Poor query planning
* Transaction ID wraparound risks

---

### 29. What is a view?

A view is a stored SQL query that behaves like a virtual table.

```sql
CREATE VIEW active_users AS
SELECT id, name
FROM users
WHERE active = true;
```

Then:

```sql
SELECT *
FROM active_users;
```

A normal view doesn't store the query result as physical table data.

---

### 30. What is a materialized view?

A materialized view stores the query result physically.

```sql
CREATE MATERIALIZED VIEW sales_summary AS
SELECT product_id, SUM(amount)
FROM sales
GROUP BY product_id;
```

Refresh it with:

```sql
REFRESH MATERIALIZED VIEW sales_summary;
```

Useful for expensive analytical queries where slightly stale data is acceptable.

---

# 🟠 Advanced Level

### 31. What is JSON vs JSONB?

`JSON` stores JSON text.

`JSONB` stores JSON in a decomposed binary format optimized for processing.

For most querying applications:

```sql
JSONB
```

is generally preferred.

Example:

```sql
CREATE TABLE events (
    id BIGSERIAL,
    data JSONB
);
```

JSONB also supports powerful indexing options such as GIN.

---

### 32. What is a GIN index?

GIN stands for **Generalized Inverted Index**.

It is particularly useful for composite values such as:

* JSONB
* Arrays
* Full-text search

Example:

```sql
CREATE INDEX idx_events_data
ON events
USING GIN(data);
```

---

### 33. What is a GiST index?

GiST stands for **Generalized Search Tree**.

It is a flexible index framework used for specialized data and operators, including many geometric and range-related use cases.

PostgreSQL extensions such as PostGIS make extensive use of GiST.

---

### 34. What is a BRIN index?

BRIN stands for **Block Range Index**.

It stores summary information about ranges of table blocks rather than indexing every row individually.

It can be highly effective for very large tables where physical row order correlates strongly with the queried column.

Example:

```sql
CREATE INDEX idx_logs_timestamp
ON logs
USING BRIN(timestamp);
```

Typical use case:

```text
Huge append-only time-series/log table
```

---

### 35. What is partitioning?

Partitioning divides a large logical table into smaller physical pieces called partitions.

Example:

```text
orders
 ├── orders_2024
 ├── orders_2025
 └── orders_2026
```

Common partitioning methods:

```text
RANGE
LIST
HASH
```

Example:

```sql
CREATE TABLE orders (
    id BIGINT,
    order_date DATE
) PARTITION BY RANGE (order_date);
```

Benefits include:

* Partition pruning
* Easier maintenance
* Better management of very large tables

---

### 36. What is partition pruning?

Partition pruning means PostgreSQL avoids scanning partitions that cannot contain matching rows.

Suppose:

```text
orders_2025
orders_2026
orders_2027
```

Query:

```sql
SELECT *
FROM orders
WHERE order_date >= '2026-01-01'
AND order_date < '2027-01-01';
```

PostgreSQL may scan only the relevant partition.

---

### 37. What is a CTE?

CTE means **Common Table Expression**.

Example:

```sql
WITH active_users AS (
    SELECT *
    FROM users
    WHERE active = true
)
SELECT *
FROM active_users;
```

CTEs improve query readability and can also support recursive queries.

Modern PostgreSQL can inline eligible CTEs, so a CTE is not automatically an optimization barrier in all cases.

---

### 38. What is a recursive CTE?

A recursive CTE allows a query to reference its own result.

Useful for:

* Organizational hierarchies
* File systems
* Graph-like relationships
* Parent-child trees

Example:

```sql
WITH RECURSIVE employee_tree AS (
    SELECT id, name, manager_id
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id, e.name, e.manager_id
    FROM employees e
    JOIN employee_tree t
      ON e.manager_id = t.id
)
SELECT *
FROM employee_tree;
```

---

### 39. What are window functions?

Window functions calculate values across related rows without collapsing them into a single row.

Example:

```sql
SELECT
    employee_id,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Common functions:

```text
ROW_NUMBER()
RANK()
DENSE_RANK()
LAG()
LEAD()
SUM()
AVG()
```

---

### 40. What is the difference between RANK, DENSE_RANK and ROW_NUMBER?

Suppose salaries are:

```text
100
100
90
```

`ROW_NUMBER()`:

```text
1
2
3
```

`RANK()`:

```text
1
1
3
```

`DENSE_RANK()`:

```text
1
1
2
```

This is a **very common SQL interview question**.

---

### 41. What is a stored procedure?

A stored procedure is server-side executable logic.

Example:

```sql
CREATE PROCEDURE update_user()
LANGUAGE SQL
AS $$
    UPDATE users
    SET active = true;
$$;
```

Procedures can be invoked using:

```sql
CALL update_user();
```

Unlike functions, procedures can support transaction control in contexts where PostgreSQL permits it.

---

### 42. What is a PostgreSQL function?

A function returns a value and can be used in SQL expressions depending on its definition.

Example:

```sql
CREATE FUNCTION add_numbers(a INT, b INT)
RETURNS INT
LANGUAGE SQL
AS $$
    SELECT a + b;
$$;
```

Usage:

```sql
SELECT add_numbers(10, 20);
```

---

### 43. What is a trigger?

A trigger automatically executes a function when an event occurs.

For example:

```text
INSERT
UPDATE
DELETE
```

A common use case is auditing.

```text
users
   ↓
UPDATE
   ↓
trigger
   ↓
audit_log
```

Triggers should be used carefully because they introduce implicit behavior.

---

### 44. What is WAL?

WAL means **Write-Ahead Logging**.

Before PostgreSQL writes a changed data page to the data files, the corresponding WAL information is persisted according to PostgreSQL's durability rules.

WAL supports:

* Crash recovery
* Replication
* Point-in-time recovery
* Durability

This is a critical PostgreSQL architecture concept.

---

### 45. What is PostgreSQL replication?

Replication copies database changes from one PostgreSQL server to another.

Common concepts include:

```text
Primary
   ↓
Standby
```

PostgreSQL supports **physical streaming replication** and also **logical replication**.

Use cases:

* High availability
* Disaster recovery
* Read scaling
* Data integration

---

### 46. What is logical replication?

Logical replication replicates changes based on logical representations of database changes rather than copying the physical storage state.

It is useful for:

* Selective table replication
* Data migration
* Upgrades
* Integrating databases
* Replicating between different database configurations

It uses concepts such as:

```text
PUBLICATION
SUBSCRIPTION
```

Example:

```sql
CREATE PUBLICATION my_publication
FOR TABLE users;
```

---

### 47. What is connection pooling?

Creating a database connection has overhead.

Instead of creating a new PostgreSQL connection for every request:

```text
Request
   ↓
New DB connection
   ↓
Query
   ↓
Close
```

use a pool:

```text
Application
     ↓
Connection Pool
 ┌───┼───┐
 C1  C2  C3
```

Benefits:

* Lower connection overhead
* Better throughput
* Controlled database connections

Common solutions include:

```text
PgBouncer
Application-level pools
```

For FastAPI applications, connection pooling is particularly important.

---

### 48. What is a query planner?

The PostgreSQL query planner determines how a SQL query should execute.

For example, it may choose:

```text
Sequential Scan
Index Scan
Bitmap Index Scan
Nested Loop
Hash Join
Merge Join
```

It estimates the cost of different plans using:

* Table statistics
* Index information
* Selectivity
* Estimated row counts
* Configuration parameters

The planner then chooses what it estimates to be the cheapest plan.

---

### 49. Why might PostgreSQL not use an index?

This is a **very common senior-level interview question**.

Possible reasons:

1. The table is small.
2. Most rows match the condition.
3. Sequential scanning is estimated to be cheaper.
4. Statistics are stale.
5. The query uses a function that prevents normal index use.
6. Data type conversion/casting interferes with index matching.
7. The index is poorly designed.
8. The query's selectivity is low.
9. Planner cost settings influence the choice.
10. The query accesses a large portion of the table.

Example:

```sql
WHERE LOWER(email) = 'test@example.com'
```

A normal index on:

```sql
email
```

may not support this efficiently.

An expression index can help:

```sql
CREATE INDEX idx_users_lower_email
ON users(LOWER(email));
```

---

### 50. How would you optimize a slow PostgreSQL query?

This is one of the **most important senior/staff-level PostgreSQL questions**.

A strong answer should follow a systematic process:

```text
Slow Query
    ↓
EXPLAIN ANALYZE
    ↓
Identify bottleneck
    ↓
Check row estimates
    ↓
Check indexes
    ↓
Check joins
    ↓
Check filtering
    ↓
Check statistics
    ↓
Check locks
    ↓
Check I/O
    ↓
Optimize
    ↓
EXPLAIN ANALYZE again
```

I would investigate:

### 1. Execution plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT ...
```

### 2. Missing or incorrect indexes

Check whether filtering/join columns have appropriate indexes.

### 3. Bad joins

Look for:

```text
Nested Loop
Hash Join
Merge Join
```

and whether estimated vs actual row counts differ substantially.

### 4. Stale statistics

Run:

```sql
ANALYZE table_name;
```

### 5. Excessive data retrieval

Avoid:

```sql
SELECT *
```

when only a few columns are needed.

### 6. Large OFFSET pagination

Instead of:

```sql
LIMIT 100 OFFSET 1000000
```

consider **keyset/cursor pagination**.

### 7. Lock contention

Check whether the query is waiting for another transaction.

### 8. Table/index bloat

Investigate vacuum/autovacuum and storage behavior.

### 9. Application behavior

Check:

```text
Connection pool
N+1 queries
Repeated queries
Transaction duration
Caching
```

### 10. Measure again

After optimization:

```sql
EXPLAIN (ANALYZE, BUFFERS)
```

should be run again to verify that the change actually improved the query.

---

# 🔥 10 Questions You Should Master for Senior Interviews

If you're preparing for **Senior/Staff Backend or AI Platform roles**, prioritize these:

1. **How does MVCC work in PostgreSQL?**
2. **Explain PostgreSQL transaction isolation levels.**
3. **How does PostgreSQL execute a query?**
4. **How do B-tree, GIN, GiST and BRIN differ?**
5. **Why might PostgreSQL ignore an index?**
6. **How would you optimize a slow query?**
7. **How does VACUUM/autovacuum work?**
8. **Explain WAL and crash recovery.**
9. **Explain PostgreSQL replication and logical replication.**
10. **How would you design PostgreSQL for millions/billions of rows?**




# coding

# PostgreSQL — Top 50 SQL Interview Problems

We’ll progress like this:

| #     | Area                            | Level                   |
| ----- | ------------------------------- | ----------------------- |
| 1–10  | SQL fundamentals                | Beginner                |
| 11–20 | JOINs & aggregations            | Beginner → Intermediate |
| 21–30 | Subqueries & advanced filtering | Intermediate            |
| 31–40 | CTEs & window functions         | Advanced                |
| 41–45 | Complex analytics               | Advanced                |
| 46–50 | FAANG/Product-level SQL         | Expert                  |

---

# 1. Find the Second-Highest Salary

### Problem

Given:

```sql
employees
---------
id
name
department
salary
```

Find the **second-highest distinct salary**.

### Sample data

```sql
CREATE TABLE employees (
    id BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    department TEXT,
    salary NUMERIC
);

INSERT INTO employees (name, department, salary)
VALUES
('Alice', 'Engineering', 80000),
('Bob', 'Engineering', 100000),
('Charlie', 'HR', 70000),
('David', 'Engineering', 100000),
('Eva', 'Finance', 90000);
```

### Solution 1 — `MAX()`

```sql
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

### Output

```text
second_highest_salary
---------------------
90000
```

### How it works

First:

```sql
SELECT MAX(salary)
FROM employees;
```

returns:

```text
100000
```

Then:

```sql
WHERE salary < 100000
```

removes the highest salary.

Finally:

```sql
MAX(salary)
```

returns:

```text
90000
```

### Solution 2 — `DENSE_RANK()`

```sql
SELECT salary
FROM (
    SELECT
        salary,
        DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
    FROM employees
) ranked
WHERE salary_rank = 2;
```

Output:

```text
90000
```

### Why `DENSE_RANK()` is important

Suppose salaries are:

```text
100000
100000
90000
80000
```

`DENSE_RANK()` produces:

```text
salary | rank
-------+-----
100000 | 1
100000 | 1
90000  | 2
80000  | 3
```

So the second-highest **distinct** salary is correctly `90000`.

### Interview trap

Don't use:

```sql
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

blindly.

With duplicate salaries:

```text
100000
100000
90000
```

that query returns `100000`, not `90000`.

### Follow-up

**How would you find the Nth-highest salary?**

```sql
SELECT salary
FROM (
    SELECT
        salary,
        DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) x
WHERE rnk = 5;
```

---

# 2. Find Employees Earning More Than Their Manager

### Schema

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name TEXT,
    salary NUMERIC,
    manager_id INT
);
```

Sample:

```text
id | name    | salary | manager_id
---+---------+--------+-----------
1  | Alice   | 100000 | NULL
2  | Bob     | 120000 | 1
3  | Charlie | 90000  | 1
4  | David   | 130000 | 2
```

### Query

This is a classic **self-join**.

```sql
SELECT
    e.name AS employee,
    e.salary AS employee_salary,
    m.name AS manager,
    m.salary AS manager_salary
FROM employees e
JOIN employees m
    ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

### Output

```text
employee | employee_salary | manager | manager_salary
---------+-----------------+---------+---------------
Bob      | 120000          | Alice   | 100000
```

### Why?

We're treating the same table as two logical tables:

```text
employees e
employees m
```

`e` represents the employee.

`m` represents the manager.

Relationship:

```sql
e.manager_id = m.id
```

### Interview concept

This tests whether you understand **self joins** and hierarchical relationships.

### Follow-up

What if managers don't exist in the table?

Use:

```sql
LEFT JOIN
```

instead of:

```sql
JOIN
```

---

# 3. Find Duplicate Emails

### Problem

Find emails appearing more than once.

```sql
users
-----
id
name
email
```

### Solution

```sql
SELECT
    email,
    COUNT(*) AS occurrence_count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

### Key concept

`WHERE` filters rows **before grouping**.

`HAVING` filters groups **after grouping**.

Therefore:

```sql
HAVING COUNT(*) > 1
```

is correct.

### Wrong

```sql
WHERE COUNT(*) > 1
```

This is invalid because aggregation hasn't happened yet.

### Find the actual duplicate rows

```sql
SELECT *
FROM users
WHERE email IN (
    SELECT email
    FROM users
    GROUP BY email
    HAVING COUNT(*) > 1
);
```

---

# 4. Delete Duplicate Users but Keep One

Assume:

```text
id | email
---+----------------
1  | a@example.com
2  | a@example.com
3  | b@example.com
4  | b@example.com
```

Keep the smallest `id`.

### Solution

```sql
DELETE FROM users
WHERE id IN (
    SELECT id
    FROM (
        SELECT
            id,
            ROW_NUMBER() OVER (
                PARTITION BY email
                ORDER BY id
            ) AS rn
        FROM users
    ) x
    WHERE rn > 1
);
```

### Result

```text
id | email
---+----------------
1  | a@example.com
3  | b@example.com
```

### Why `ROW_NUMBER()`?

For:

```text
a@example.com
```

we get:

```text
id | rn
---+---
1  | 1
2  | 2
```

`rn = 1` is preserved.

`rn > 1` is deleted.

### Production warning

Before deleting:

```sql
SELECT *
FROM (
    SELECT
        id,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY id
        ) AS rn
    FROM users
) x
WHERE rn > 1;
```

Always verify the rows first.

---

# 5. Find Customers With No Orders

Tables:

```text
customers
---------
id
name

orders
------
id
customer_id
```

### Solution

```sql
SELECT c.*
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
WHERE o.id IS NULL;
```

### Why?

`LEFT JOIN` preserves every customer.

If a customer has no matching order:

```text
o.id = NULL
```

Therefore:

```sql
WHERE o.id IS NULL
```

finds customers with no orders.

### Alternative — `NOT EXISTS`

```sql
SELECT c.*
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

### Which is better?

Both can be excellent.

For interview purposes, understand both.

`NOT EXISTS` is often particularly natural when expressing:

> Give me rows for which no related row exists.

---

# 6. Find Customers With More Than 5 Orders

```sql
SELECT
    customer_id,
    COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5;
```

### Important distinction

This:

```sql
WHERE order_count > 5
```

doesn't work because `order_count` is created after aggregation.

Correct:

```sql
HAVING COUNT(*) > 5
```

---

# 7. Find the Highest Salary in Each Department

### Solution

```sql
SELECT
    department,
    MAX(salary) AS highest_salary
FROM employees
GROUP BY department;
```

Output conceptually:

```text
department   | highest_salary
-------------+---------------
Engineering  | 100000
Finance      | 90000
HR           | 70000
```

### But what if we need the employee?

`MAX()` alone doesn't tell us which employee earned it.

Use:

```sql
SELECT *
FROM (
    SELECT
        e.*,
        RANK() OVER (
            PARTITION BY department
            ORDER BY salary DESC
        ) AS rnk
    FROM employees e
) x
WHERE rnk = 1;
```

### Why `RANK()`?

It preserves ties.

If two Engineering employees earn:

```text
100000
100000
```

both are returned.

---

# 8. Top 3 Salaries in Every Department

This is one of the most important window-function interview problems.

```sql
SELECT *
FROM (
    SELECT
        e.*,
        DENSE_RANK() OVER (
            PARTITION BY department
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees e
) x
WHERE salary_rank <= 3;
```

### Why `PARTITION BY`?

Without it:

```sql
DENSE_RANK() OVER (
    ORDER BY salary DESC
)
```

ranks everyone globally.

With:

```sql
PARTITION BY department
```

ranking restarts for each department.

Conceptually:

```text
Engineering
-----------
100000 → 1
90000  → 2
80000  → 3

Finance
-------
120000 → 1
110000 → 2
90000  → 3
```

---

# 9. Find the Latest Order for Every Customer

### Solution

```sql
SELECT *
FROM (
    SELECT
        o.*,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY created_at DESC
        ) AS rn
    FROM orders o
) x
WHERE rn = 1;
```

### Why `ROW_NUMBER()`?

We need exactly one row per customer.

If two orders have the same timestamp, `ROW_NUMBER()` still gives one row.

For deterministic results, use:

```sql
ORDER BY created_at DESC, id DESC
```

---

# 10. Find Products Never Ordered

```sql
SELECT p.*
FROM products p
WHERE NOT EXISTS (
    SELECT 1
    FROM order_items oi
    WHERE oi.product_id = p.id
);
```

### Why `NOT EXISTS`?

We're asking:

> Does a matching order item NOT exist?

This is a classic anti-join problem.

---

# 11. INNER JOIN vs LEFT JOIN

### INNER JOIN

Returns only matching records.

```sql
SELECT
    c.name,
    o.id
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

If a customer has no order, they disappear.

### LEFT JOIN

Returns every customer.

```sql
SELECT
    c.name,
    o.id
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

Customers without orders get:

```text
o.id = NULL
```

### Interview question

**Find customers without orders.**

Use:

```sql
LEFT JOIN ... IS NULL
```

or:

```sql
NOT EXISTS
```

---

# 12. Find Monthly Revenue

Assume:

```text
orders
-------
id
amount
created_at
status
```

### Query

```sql
SELECT
    DATE_TRUNC('month', created_at) AS month,
    SUM(amount) AS revenue
FROM orders
WHERE status = 'completed'
GROUP BY DATE_TRUNC('month', created_at)
ORDER BY month;
```

### Example

```text
month       | revenue
------------+--------
2026-01-01  | 500000
2026-02-01  | 650000
2026-03-01  | 720000
```

### PostgreSQL-specific concept

```sql
DATE_TRUNC()
```

is extremely useful for time-series aggregation.

---

# 13. Month-over-Month Revenue Growth

First calculate monthly revenue.

Then use `LAG()`.

```sql
WITH monthly_revenue AS (
    SELECT
        DATE_TRUNC('month', created_at) AS month,
        SUM(amount) AS revenue
    FROM orders
    WHERE status = 'completed'
    GROUP BY 1
)
SELECT
    month,
    revenue,
    LAG(revenue) OVER (
        ORDER BY month
    ) AS previous_month_revenue,
    ROUND(
        100.0 *
        (revenue - LAG(revenue) OVER (ORDER BY month))
        / NULLIF(
            LAG(revenue) OVER (ORDER BY month),
            0
        ),
        2
    ) AS growth_percentage
FROM monthly_revenue
ORDER BY month;
```

### Why `LAG()`?

It lets us access the previous row without joining the table to itself.

### Formula

```text
Growth %
=
(current - previous)
/
previous
× 100
```

---

# 14. Running Total of Revenue

```sql
SELECT
    created_at,
    amount,
    SUM(amount) OVER (
        ORDER BY created_at
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_revenue
FROM orders
ORDER BY created_at;
```

Example:

```text
amount | running_revenue
-------+----------------
100    | 100
200    | 300
150    | 450
300    | 750
```

### Important

This is a **window aggregate**.

Unlike:

```sql
GROUP BY
```

it doesn't collapse rows.

---

# 15. 7-Day Rolling Revenue

```sql
SELECT
    order_date,
    SUM(revenue) OVER (
        ORDER BY order_date
        RANGE BETWEEN INTERVAL '6 days' PRECEDING
        AND CURRENT ROW
    ) AS rolling_7_day_revenue
FROM daily_revenue
ORDER BY order_date;
```

This is useful for:

* dashboards
* business analytics
* monitoring
* revenue trends

### Interview follow-up

What's the difference between:

```sql
ROWS
```

and:

```sql
RANGE
```

This is an important advanced PostgreSQL/window-function concept.

---

# 16. Find Users Who Logged In 3 Consecutive Days

Assume:

```text
logins
------
user_id
login_date
```

### Approach

First remove duplicate login dates:

```sql
WITH distinct_logins AS (
    SELECT DISTINCT
        user_id,
        login_date::date AS login_date
    FROM logins
),
numbered AS (
    SELECT
        user_id,
        login_date,
        login_date
        - ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY login_date
        )::int AS grp
    FROM distinct_logins
)
SELECT
    user_id,
    MIN(login_date) AS start_date,
    MAX(login_date) AS end_date,
    COUNT(*) AS consecutive_days
FROM numbered
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

### Core idea

This is the classic **gaps-and-islands** technique.

For consecutive dates:

```text
Jan 1
Jan 2
Jan 3
```

subtracting row numbers creates the same grouping value.

---

# 17. Longest Login Streak

Building on the previous problem:

```sql
WITH distinct_logins AS (
    SELECT DISTINCT
        user_id,
        login_date::date AS login_date
    FROM logins
),
islands AS (
    SELECT
        user_id,
        login_date,
        login_date
        - ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY login_date
        )::int AS grp
    FROM distinct_logins
),
streaks AS (
    SELECT
        user_id,
        MIN(login_date) AS start_date,
        MAX(login_date) AS end_date,
        COUNT(*) AS streak_length
    FROM islands
    GROUP BY user_id, grp
)
SELECT *
FROM (
    SELECT
        s.*,
        ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY streak_length DESC, end_date DESC
        ) AS rn
    FROM streaks s
) x
WHERE rn = 1;
```

### Interview level

⭐⭐⭐⭐⭐

This is a very strong interview problem because it combines:

* CTE
* `DISTINCT`
* window functions
* date arithmetic
* gaps and islands
* ranking

---

# 18. Find Employees Earning Above Department Average

```sql
SELECT *
FROM employees e
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
    WHERE department = e.department
);
```

This is a **correlated subquery**.

### Better window-function approach

```sql
SELECT *
FROM (
    SELECT
        e.*,
        AVG(salary) OVER (
            PARTITION BY department
        ) AS department_avg
    FROM employees e
) x
WHERE salary > department_avg;
```

### Why is this interesting?

It tests whether you understand two different ways to solve the same problem.

---

# 19. Find Customers Whose Spending Increased Every Month

This is an advanced analytical problem.

First:

```sql
WITH monthly AS (
    SELECT
        customer_id,
        DATE_TRUNC('month', created_at) AS month,
        SUM(amount) AS spending
    FROM orders
    WHERE status = 'completed'
    GROUP BY customer_id, 2
),
with_previous AS (
    SELECT
        *,
        LAG(spending) OVER (
            PARTITION BY customer_id
            ORDER BY month
        ) AS previous_spending
    FROM monthly
)
SELECT customer_id
FROM with_previous
WHERE previous_spending IS NOT NULL
GROUP BY customer_id
HAVING BOOL_AND(spending > previous_spending);
```

### PostgreSQL-specific feature

```sql
BOOL_AND()
```

returns true only if every condition is true.

---

# 20. Find Missing IDs

Suppose IDs should be sequential.

```text
1
2
3
5
6
8
```

Missing:

```text
4
7
```

### PostgreSQL solution

```sql
SELECT gs
FROM generate_series(
    (SELECT MIN(id) FROM employees),
    (SELECT MAX(id) FROM employees)
) AS gs
LEFT JOIN employees e
    ON e.id = gs
WHERE e.id IS NULL;
```

### PostgreSQL-specific feature

```sql
generate_series()
```

is extremely useful for:

* dates
* numbers
* missing records
* time-series generation

---

# 21. Find the Second Order of Every Customer

```sql
SELECT *
FROM (
    SELECT
        o.*,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY created_at
        ) AS order_number
    FROM orders o
) x
WHERE order_number = 2;
```

### Interview extension

Find:

* first order
* second order
* latest order
* third order
* first order after signup

All are variations of the same window-function pattern.

---

# 22. Find Users With More Than One Order on the Same Day

```sql
SELECT
    customer_id,
    created_at::date AS order_date,
    COUNT(*) AS order_count
FROM orders
GROUP BY customer_id, created_at::date
HAVING COUNT(*) > 1;
```

### Important PostgreSQL syntax

```sql
created_at::date
```

casts the timestamp to a date.

Equivalent:

```sql
CAST(created_at AS DATE)
```

---

# 23. Find the Most Expensive Product in Each Category

```sql
SELECT *
FROM (
    SELECT
        p.*,
        ROW_NUMBER() OVER (
            PARTITION BY category_id
            ORDER BY price DESC
        ) AS rn
    FROM products p
) x
WHERE rn = 1;
```

If ties must all be returned:

```sql
RANK()
```

instead of:

```sql
ROW_NUMBER()
```

---

# 24. Find Products With Revenue Above Average

```sql
WITH product_revenue AS (
    SELECT
        product_id,
        SUM(quantity * unit_price) AS revenue
    FROM order_items
    GROUP BY product_id
)
SELECT *
FROM product_revenue
WHERE revenue > (
    SELECT AVG(revenue)
    FROM product_revenue
);
```

### Concepts tested

* CTE
* aggregation
* arithmetic
* subquery
* business analytics

---

# 25. Top 3 Products by Revenue

```sql
SELECT
    product_id,
    SUM(quantity * unit_price) AS revenue
FROM order_items
GROUP BY product_id
ORDER BY revenue DESC
LIMIT 3;
```

### Product-company variation

Find top 3 **per category**:

```sql
WITH revenue AS (
    SELECT
        p.category_id,
        p.id AS product_id,
        SUM(oi.quantity * oi.unit_price) AS revenue
    FROM products p
    JOIN order_items oi
        ON oi.product_id = p.id
    GROUP BY p.category_id, p.id
),
ranked AS (
    SELECT
        *,
        DENSE_RANK() OVER (
            PARTITION BY category_id
            ORDER BY revenue DESC
        ) AS rnk
    FROM revenue
)
SELECT *
FROM ranked
WHERE rnk <= 3;
```

---

# 26. Find Customers Who Purchased Every Product in a Category

This tests **relational division**.

One approach:

```sql
SELECT customer_id
FROM purchases p
JOIN products pr
    ON pr.id = p.product_id
WHERE pr.category_id = 10
GROUP BY customer_id
HAVING COUNT(DISTINCT p.product_id) = (
    SELECT COUNT(*)
    FROM products
    WHERE category_id = 10
);
```

The customer must have purchased the same number of distinct products as exist in the category.

---

# 27. Find Orders Larger Than the Customer's Average Order

```sql
SELECT *
FROM (
    SELECT
        o.*,
        AVG(amount) OVER (
            PARTITION BY customer_id
        ) AS customer_avg
    FROM orders o
) x
WHERE amount > customer_avg;
```

This is much cleaner than repeatedly calculating the average with correlated subqueries.

---

# 28. Find the First Purchase for Each Customer

```sql
SELECT *
FROM (
    SELECT
        o.*,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY created_at, id
        ) AS rn
    FROM orders o
) x
WHERE rn = 1;
```

### Why include `id`?

If two orders have identical timestamps:

```sql
ORDER BY created_at
```

may not provide deterministic ordering.

Use:

```sql
ORDER BY created_at, id
```

---

# 29. Find Customers Who Have Not Ordered in the Last 30 Days

```sql
SELECT c.*
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
      AND o.created_at >= CURRENT_DATE - INTERVAL '30 days'
);
```

### Why `NOT EXISTS`?

We don't care about old orders.

We specifically want:

> No order during the last 30 days.

---

# 30. Find Repeat Customers

Customers who placed at least two orders:

```sql
SELECT
    customer_id,
    COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) >= 2;
```

### Product analytics variation

Repeat purchase rate:

```sql
SELECT
    COUNT(*) FILTER (
        WHERE order_count >= 2
    ) * 100.0 / COUNT(*) AS repeat_customer_percentage
FROM (
    SELECT
        customer_id,
        COUNT(*) AS order_count
    FROM orders
    GROUP BY customer_id
) x;
```

### PostgreSQL-specific feature

```sql
FILTER (WHERE ...)
```

is extremely useful for conditional aggregates.

---

# 31. Find the Most Recent Status of an Order

Suppose:

```text
order_status_history
--------------------
order_id
status
changed_at
```

### Query

```sql
SELECT *
FROM (
    SELECT
        osh.*,
        ROW_NUMBER() OVER (
            PARTITION BY order_id
            ORDER BY changed_at DESC
        ) AS rn
    FROM order_status_history osh
) x
WHERE rn = 1;
```

This pattern is extremely common in production systems.

---

# 32. Get the Latest Record Using PostgreSQL `DISTINCT ON`

PostgreSQL gives us a special solution:

```sql
SELECT DISTINCT ON (customer_id)
    customer_id,
    id,
    amount,
    created_at
FROM orders
ORDER BY customer_id, created_at DESC, id DESC;
```

### Why is this PostgreSQL-specific?

`DISTINCT ON` is PostgreSQL-specific.

It is often extremely convenient for:

> Latest row per group.

### Important rule

The `ORDER BY` must begin with the `DISTINCT ON` expressions:

```sql
ORDER BY customer_id, created_at DESC
```

---

# 33. Find Employees With the Same Salary

```sql
SELECT
    salary,
    COUNT(*) AS employee_count
FROM employees
GROUP BY salary
HAVING COUNT(*) > 1;
```

To return employees:

```sql
SELECT e.*
FROM employees e
JOIN (
    SELECT salary
    FROM employees
    GROUP BY salary
    HAVING COUNT(*) > 1
) duplicates
ON e.salary = duplicates.salary;
```

---

# 34. Find Departments With No Employees

```sql
SELECT d.*
FROM departments d
LEFT JOIN employees e
    ON e.department_id = d.id
WHERE e.id IS NULL;
```

Alternative:

```sql
SELECT d.*
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

---

# 35. Find the Percentage of Orders That Were Cancelled

```sql
SELECT
    COUNT(*) FILTER (
        WHERE status = 'cancelled'
    ) * 100.0 / COUNT(*) AS cancellation_percentage
FROM orders;
```

### Why `100.0`?

Using:

```sql
100
```

can lead to integer arithmetic in some contexts.

Using:

```sql
100.0
```

ensures decimal calculation.

---

# 36. Find Orders With Duplicate Order Numbers

If:

```sql
order_number
```

should be unique:

```sql
SELECT
    order_number,
    COUNT(*)
FROM orders
GROUP BY order_number
HAVING COUNT(*) > 1;
```

### Production fix

After cleaning duplicates:

```sql
CREATE UNIQUE INDEX idx_orders_order_number
ON orders(order_number);
```

This prevents future duplicates.

---

# 37. Find the Top Customer by Revenue

```sql
SELECT
    customer_id,
    SUM(amount) AS total_revenue
FROM orders
WHERE status = 'completed'
GROUP BY customer_id
ORDER BY total_revenue DESC
LIMIT 1;
```

### If ties matter

```sql
WITH revenue AS (
    SELECT
        customer_id,
        SUM(amount) AS total_revenue
    FROM orders
    WHERE status = 'completed'
    GROUP BY customer_id
)
SELECT *
FROM (
    SELECT
        *,
        RANK() OVER (
            ORDER BY total_revenue DESC
        ) AS rnk
    FROM revenue
) x
WHERE rnk = 1;
```

---

# 38. Find Customers Whose First Order Was More Than ₹10,000

```sql
WITH first_orders AS (
    SELECT *
    FROM (
        SELECT
            o.*,
            ROW_NUMBER() OVER (
                PARTITION BY customer_id
                ORDER BY created_at, id
            ) AS rn
        FROM orders o
    ) x
    WHERE rn = 1
)
SELECT *
FROM first_orders
WHERE amount > 10000;
```

This is a realistic product analytics question.

---

# 39. Find Inactive Customers

Assume customer activity means an order.

```sql
SELECT c.id, c.name
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.id
GROUP BY c.id, c.name
HAVING MAX(o.created_at) <
       CURRENT_TIMESTAMP - INTERVAL '90 days'
    OR MAX(o.created_at) IS NULL;
```

This captures:

1. Customers who ordered but haven't ordered in 90 days.
2. Customers who have never ordered.

---

# 40. Calculate Customer Lifetime Value

A simple SQL version:

```sql
SELECT
    customer_id,
    SUM(amount) AS lifetime_value
FROM orders
WHERE status = 'completed'
GROUP BY customer_id
ORDER BY lifetime_value DESC;
```

A more useful version can include:

```text
total orders
total revenue
average order value
first order
last order
```

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders,
    SUM(amount) AS lifetime_value,
    AVG(amount) AS average_order_value,
    MIN(created_at) AS first_order,
    MAX(created_at) AS last_order
FROM orders
WHERE status = 'completed'
GROUP BY customer_id;
```

---

# 41. Find Consecutive Days With Revenue

Suppose:

```text
daily_revenue
------------
date
revenue
```

Find consecutive days where revenue exceeded ₹100,000.

```sql
WITH filtered AS (
    SELECT
        revenue_date,
        revenue
    FROM daily_revenue
    WHERE revenue > 100000
),
numbered AS (
    SELECT
        *,
        revenue_date
        - ROW_NUMBER() OVER (
            ORDER BY revenue_date
        )::int AS grp
    FROM filtered
)
SELECT
    MIN(revenue_date) AS start_date,
    MAX(revenue_date) AS end_date,
    COUNT(*) AS days
FROM numbered
GROUP BY grp
ORDER BY days DESC;
```

Again:

**gaps and islands.**

This is a very important advanced SQL pattern.

---

# 42. Find Users Who Bought Product A but Never Product B

```sql
SELECT DISTINCT customer_id
FROM purchases
WHERE product_id = 'A'
AND customer_id NOT IN (
    SELECT customer_id
    FROM purchases
    WHERE product_id = 'B'
);
```

### But beware!

`NOT IN` + `NULL` can produce surprising results.

Safer:

```sql
SELECT DISTINCT p.customer_id
FROM purchases p
WHERE p.product_id = 'A'
AND NOT EXISTS (
    SELECT 1
    FROM purchases p2
    WHERE p2.customer_id = p.customer_id
      AND p2.product_id = 'B'
);
```

### Interview trap

Your uploaded prompt explicitly identifies **`NOT IN` with NULL** as a common interview trap. 

---

# 43. Find the Median Salary

PostgreSQL provides:

```sql
PERCENTILE_CONT()
```

Example:

```sql
SELECT
    PERCENTILE_CONT(0.5)
    WITHIN GROUP (
        ORDER BY salary
    ) AS median_salary
FROM employees;
```

### Why this is powerful

Unlike:

```sql
AVG()
```

the median isn't affected as strongly by extreme values.

Example:

```text
50k
60k
70k
80k
1,000,000
```

Average becomes heavily distorted.

Median remains:

```text
70k
```

---

# 44. Find the 90th Percentile of Order Value

```sql
SELECT
    PERCENTILE_CONT(0.90)
    WITHIN GROUP (
        ORDER BY amount
    ) AS p90_order_value
FROM orders;
```

This is very relevant to:

* analytics
* payments
* e-commerce
* observability
* capacity planning

### Product-company thinking

If average API latency is 200 ms but:

```text
P95 = 2 seconds
P99 = 5 seconds
```

average performance alone hides the real problem.

---

# 45. Find Users With Increasing Order Values

```sql
WITH ordered AS (
    SELECT
        customer_id,
        created_at,
        amount,
        LAG(amount) OVER (
            PARTITION BY customer_id
            ORDER BY created_at
        ) AS previous_amount
    FROM orders
)
SELECT customer_id
FROM ordered
WHERE previous_amount IS NOT NULL
GROUP BY customer_id
HAVING BOOL_AND(amount > previous_amount);
```

This combines:

* `LAG`
* `PARTITION BY`
* `GROUP BY`
* `BOOL_AND`

---

# 46. Find the First and Last Order Amount for Each Customer

```sql
SELECT DISTINCT
    customer_id,
    FIRST_VALUE(amount) OVER (
        PARTITION BY customer_id
        ORDER BY created_at
    ) AS first_order_amount,
    LAST_VALUE(amount) OVER (
        PARTITION BY customer_id
        ORDER BY created_at
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND UNBOUNDED FOLLOWING
    ) AS last_order_amount
FROM orders;
```

### Important interview trap

`LAST_VALUE()` can behave unexpectedly because of the default window frame.

That's why we explicitly use:

```sql
ROWS BETWEEN UNBOUNDED PRECEDING
AND UNBOUNDED FOLLOWING
```

---

# 47. Find the Best-Selling Product in Every Month

```sql
WITH monthly_product_sales AS (
    SELECT
        DATE_TRUNC('month', o.created_at) AS month,
        oi.product_id,
        SUM(oi.quantity) AS units_sold
    FROM orders o
    JOIN order_items oi
        ON oi.order_id = o.id
    WHERE o.status = 'completed'
    GROUP BY 1, 2
),
ranked AS (
    SELECT
        *,
        RANK() OVER (
            PARTITION BY month
            ORDER BY units_sold DESC
        ) AS rnk
    FROM monthly_product_sales
)
SELECT *
FROM ranked
WHERE rnk = 1;
```

### Interview concepts

This tests:

* joins
* date aggregation
* aggregation
* CTE
* ranking
* partitioned windows

---

# 48. Find Users Who Placed Orders on Three Consecutive Days

A cleaner production-style version:

```sql
WITH days AS (
    SELECT DISTINCT
        customer_id,
        created_at::date AS order_date
    FROM orders
),
groups AS (
    SELECT
        customer_id,
        order_date,
        order_date
        - ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_date
        )::int AS grp
    FROM days
),
streaks AS (
    SELECT
        customer_id,
        MIN(order_date) AS start_date,
        MAX(order_date) AS end_date,
        COUNT(*) AS consecutive_days
    FROM groups
    GROUP BY customer_id, grp
)
SELECT *
FROM streaks
WHERE consecutive_days >= 3;
```

This is one of the **must-master SQL interview patterns**.

---

# 49. Optimize "Latest 10 Orders for a Customer"

### Slow/naive query

```sql
SELECT *
FROM orders
WHERE customer_id = 100
ORDER BY created_at DESC
LIMIT 10;
```

The query itself is correct.

The question is:

> What index should we create?

### Index

```sql
CREATE INDEX idx_orders_customer_created
ON orders(customer_id, created_at DESC);
```

Now PostgreSQL can efficiently locate:

```text
customer_id = 100
```

and read the newest records in the desired order.

### Why column order matters

This:

```sql
(customer_id, created_at DESC)
```

matches:

```sql
WHERE customer_id = ?
ORDER BY created_at DESC
```

Very naturally.

But:

```sql
(created_at DESC, customer_id)
```

is not equivalent for this access pattern.

### Interview lesson

Index design should follow the **query access pattern**, not simply the columns appearing in the table.

Your uploaded prompt specifically calls out composite indexes, column order, sequential scans, index scans, bitmap scans, and `EXPLAIN ANALYZE`. 

---

# 50. Find Top 3 Customers by Revenue Per Month

This is a strong **FAANG/product-company level** query because it combines multiple concepts.

```sql
WITH monthly_customer_revenue AS (
    SELECT
        DATE_TRUNC('month', created_at) AS month,
        customer_id,
        SUM(amount) AS revenue
    FROM orders
    WHERE status = 'completed'
    GROUP BY 1, 2
),
ranked AS (
    SELECT
        month,
        customer_id,
        revenue,
        DENSE_RANK() OVER (
            PARTITION BY month
            ORDER BY revenue DESC
        ) AS rnk
    FROM monthly_customer_revenue
)
SELECT
    month,
    customer_id,
    revenue
FROM ranked
WHERE rnk <= 3
ORDER BY month, rnk;
```

### Execution logic

Think about the query in stages:

```text
orders
   ↓
filter completed orders
   ↓
group by month + customer
   ↓
calculate revenue
   ↓
rank customers within each month
   ↓
keep top 3
```

### Why `DENSE_RANK()`?

Suppose:

```text
Customer A → ₹100,000
Customer B → ₹90,000
Customer C → ₹90,000
Customer D → ₹80,000
```

Ranking:

```text
A → 1
B → 2
C → 2
D → 3
```

`rnk <= 3` returns all three ranking positions.

If the interviewer wants **exactly three customers**, use:

```sql
ROW_NUMBER()
```

instead.

---

# 🔥 The 10 Patterns You Must Master

If your goal is **FAANG/Product-company SQL interviews**, don't just memorize these 50 queries.

Master these underlying patterns:

### 1. Aggregation

```sql
GROUP BY
HAVING
COUNT
SUM
AVG
MIN
MAX
```

### 2. JOIN

```sql
INNER JOIN
LEFT JOIN
SELF JOIN
```

### 3. Anti-join

```sql
NOT EXISTS
```

### 4. Ranking

```sql
ROW_NUMBER()
RANK()
DENSE_RANK()
```

### 5. Previous/next row

```sql
LAG()
LEAD()
```

### 6. Top-N per group

```sql
DENSE_RANK() OVER (
    PARTITION BY ...
    ORDER BY ...
)
```

### 7. Gaps and islands

```text
date - ROW_NUMBER()
```

### 8. Running analytics

```sql
SUM() OVER (...)
AVG() OVER (...)
```

### 9. Time-series analytics

```sql
DATE_TRUNC()
INTERVAL
LAG()
```

### 10. PostgreSQL-specific power tools

```sql
DISTINCT ON
generate_series()
FILTER
BOOL_AND()
PERCENTILE_CONT()
JSONB
```

# PostgreSQL Basics — Beginner Roadmap

If you're starting PostgreSQL from zero, learn it in this order.

## 1. What is PostgreSQL?

PostgreSQL is an **open-source relational/object-relational database** used to store and query structured data.

Example:

```text
Application
    ↓
PostgreSQL
    ↓
Tables
 ├── users
 ├── products
 └── orders
```

You interact with PostgreSQL primarily using **SQL**.

---

# 2. PostgreSQL Architecture Basics

Understand these terms first:

```text
PostgreSQL Server
      │
      ├── Database
      │      │
      │      ├── Schema
      │      │      │
      │      │      ├── Table
      │      │      │    ├── Rows
      │      │      │    └── Columns
      │      │      │
      │      │      ├── View
      │      │      └── Function
      │      │
      │      └── Extensions
      │
      └── Users / Roles
```

### Important terminology

| Term       | Meaning                        |
| ---------- | ------------------------------ |
| Server     | PostgreSQL database service    |
| Database   | Container for database objects |
| Schema     | Namespace inside a database    |
| Table      | Stores structured data         |
| Row        | One record                     |
| Column     | Attribute of a record          |
| Role       | User/group with permissions    |
| Index      | Helps speed up searches        |
| Constraint | Enforces data rules            |

---

# 3. Connect to PostgreSQL

Using `psql`:

```bash
psql -U postgres
```

Connect to a specific database:

```bash
psql -U postgres -d mydb
```

Common commands:

```sql
\l
```

List databases.

```sql
\c mydb
```

Connect to database.

```sql
\dt
```

List tables.

```sql
\d users
```

Describe a table.

```sql
\du
```

List roles/users.

```sql
\q
```

Exit PostgreSQL.

---

# 4. Create a Database

```sql
CREATE DATABASE ecommerce;
```

Connect:

```sql
\c ecommerce
```

Delete:

```sql
DROP DATABASE ecommerce;
```

⚠️ `DROP DATABASE` permanently removes the database.

---

# 5. Create a Table

```sql
CREATE TABLE users (
    id INTEGER,
    name VARCHAR(100),
    email VARCHAR(255),
    age INTEGER
);
```

Insert data:

```sql
INSERT INTO users (id, name, email, age)
VALUES
(1, 'Hari', 'hari@example.com', 30),
(2, 'John', 'john@example.com', 28);
```

---

# 6. Read Data — SELECT

Get everything:

```sql
SELECT *
FROM users;
```

Specific columns:

```sql
SELECT name, email
FROM users;
```

---

# 7. WHERE

Filter records:

```sql
SELECT *
FROM users
WHERE age > 25;
```

Multiple conditions:

```sql
SELECT *
FROM users
WHERE age > 25
AND name = 'Hari';
```

Using `OR`:

```sql
SELECT *
FROM users
WHERE age > 25
OR name = 'Hari';
```

---

# 8. ORDER BY

Ascending:

```sql
SELECT *
FROM users
ORDER BY age ASC;
```

Descending:

```sql
SELECT *
FROM users
ORDER BY age DESC;
```

---

# 9. LIMIT

Get first 10 records:

```sql
SELECT *
FROM users
LIMIT 10;
```

---

# 10. DISTINCT

Remove duplicates:

```sql
SELECT DISTINCT age
FROM users;
```

---

# 11. UPDATE

```sql
UPDATE users
SET age = 31
WHERE id = 1;
```

**Always be careful with `UPDATE` without `WHERE`.**

```sql
UPDATE users
SET age = 31;
```

This updates **every row**.

---

# 12. DELETE

Delete one record:

```sql
DELETE FROM users
WHERE id = 1;
```

Delete all rows:

```sql
DELETE FROM users;
```

The table still exists.

---

# 13. Data Types

Learn these first:

### Numbers

```sql
INTEGER
BIGINT
NUMERIC
DECIMAL
REAL
DOUBLE PRECISION
```

### Text

```sql
TEXT
VARCHAR
CHAR
```

### Boolean

```sql
BOOLEAN
```

Example:

```sql
is_active BOOLEAN
```

### Date/time

```sql
DATE
TIME
TIMESTAMP
TIMESTAMPTZ
```

### Other important PostgreSQL types

```sql
UUID
JSONB
ARRAY
BYTEA
ENUM
```

---

# 14. Constraints

Constraints enforce rules on your data.

## PRIMARY KEY

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name TEXT
);
```

The ID must be:

```text
Unique
NOT NULL
```

---

## NOT NULL

```sql
name TEXT NOT NULL
```

The column cannot contain NULL.

---

## UNIQUE

```sql
email TEXT UNIQUE
```

Two users cannot have the same email.

---

## DEFAULT

```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

If you don't provide a value, PostgreSQL generates one.

---

## CHECK

```sql
age INTEGER CHECK (age >= 18)
```

---

# 15. Foreign Key

Suppose we have:

```text
users
  │
  │ id
  ↓
orders
  │
  │ user_id
```

Create:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name TEXT NOT NULL
);
```

Then:

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    amount NUMERIC
);
```

Now `orders.user_id` references `users.id`.

---

# 16. Relationships

You should understand three basic relationships.

### One-to-One

```text
User ─── Profile
```

### One-to-Many

```text
User
 ├── Order
 ├── Order
 └── Order
```

Most common in applications.

### Many-to-Many

```text
Students
   ↕
Student_Courses
   ↕
Courses
```

Usually implemented using a **junction/association table**.

---

# 17. SQL Joins

This is extremely important.

Suppose:

```text
users
orders
```

### INNER JOIN

Returns matching rows.

```sql
SELECT
    u.name,
    o.amount
FROM users u
INNER JOIN orders o
    ON u.id = o.user_id;
```

### LEFT JOIN

Returns all users and matching orders.

```sql
SELECT
    u.name,
    o.amount
FROM users u
LEFT JOIN orders o
    ON u.id = o.user_id;
```

Also learn:

```text
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL OUTER JOIN
CROSS JOIN
SELF JOIN
```

---

# 18. Aggregate Functions

Learn:

```text
COUNT()
SUM()
AVG()
MIN()
MAX()
```

Example:

```sql
SELECT COUNT(*)
FROM users;
```

Average:

```sql
SELECT AVG(age)
FROM users;
```

---

# 19. GROUP BY

Example:

```sql
SELECT age, COUNT(*)
FROM users
GROUP BY age;
```

Result conceptually:

```text
age    count
----   -----
25       5
30       8
35       3
```

---

# 20. HAVING

`WHERE` filters rows **before grouping**.

`HAVING` filters groups **after grouping**.

Example:

```sql
SELECT age, COUNT(*)
FROM users
GROUP BY age
HAVING COUNT(*) > 5;
```

Remember:

```text
WHERE
  ↓
GROUP BY
  ↓
HAVING
```

---

# 21. LIKE

Search patterns:

```sql
SELECT *
FROM users
WHERE name LIKE 'Har%';
```

Meaning:

```text
Har...
```

PostgreSQL also provides:

```sql
ILIKE
```

for case-insensitive pattern matching.

```sql
SELECT *
FROM users
WHERE name ILIKE 'hari%';
```

---

# 22. IN

Instead of:

```sql
WHERE age = 20
OR age = 25
OR age = 30
```

use:

```sql
WHERE age IN (20, 25, 30);
```

---

# 23. BETWEEN

```sql
SELECT *
FROM users
WHERE age BETWEEN 20 AND 30;
```

---

# 24. NULL Handling

Incorrect:

```sql
WHERE email = NULL
```

Correct:

```sql
WHERE email IS NULL
```

Not null:

```sql
WHERE email IS NOT NULL
```

Also learn:

```sql
COALESCE()
NULLIF()
```

Example:

```sql
SELECT COALESCE(phone, 'Not Available')
FROM users;
```

---

# 25. Aliases

Table alias:

```sql
SELECT u.name
FROM users AS u;
```

Column alias:

```sql
SELECT
    name AS username
FROM users;
```

Aliases make complex queries easier to read.

---

# 26. Transactions

Basic transaction:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

If something goes wrong:

```sql
ROLLBACK;
```

Learn:

```text
BEGIN
COMMIT
ROLLBACK
SAVEPOINT
```

---

# 27. Index Basics

Suppose:

```sql
SELECT *
FROM users
WHERE email = 'hari@example.com';
```

Create an index:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

The index can make lookups faster.

But indexes aren't free.

They consume:

```text
Storage
+
Memory/cache
+
Write/update overhead
```

---

# 28. Sequences and Identity Columns

PostgreSQL can generate IDs automatically.

Modern approach:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    name TEXT
);
```

Then:

```sql
INSERT INTO users (name)
VALUES ('Hari');
```

PostgreSQL generates the ID.

You should understand both:

```text
IDENTITY
SERIAL
```

but prefer understanding modern `IDENTITY` for new designs.

---

# 29. PostgreSQL Functions

Example:

```sql
CREATE FUNCTION add_numbers(a INTEGER, b INTEGER)
RETURNS INTEGER
LANGUAGE SQL
AS $$
    SELECT a + b;
$$;
```

Use:

```sql
SELECT add_numbers(10, 20);
```

Result:

```text
30
```

---

# 30. PostgreSQL Basics — What to Learn Next

Your beginner → advanced progression should be:

```text
POSTGRESQL
│
├── 1. Database & Schema
│
├── 2. Tables
│
├── 3. Data Types
│
├── 4. INSERT
│
├── 5. SELECT
│
├── 6. WHERE
│
├── 7. ORDER BY
│
├── 8. LIMIT / OFFSET
│
├── 9. UPDATE
│
├── 10. DELETE
│
├── 11. Constraints
│
├── 12. Primary Key
│
├── 13. Foreign Key
│
├── 14. Relationships
│
├── 15. JOINs
│
├── 16. GROUP BY
│
├── 17. HAVING
│
├── 18. Subqueries
│
├── 19. CTEs
│
├── 20. Window Functions
│
├── 21. Transactions
│
├── 22. ACID
│
├── 23. MVCC
│
├── 24. Indexes
│
├── 25. EXPLAIN
│
├── 26. EXPLAIN ANALYZE
│
├── 27. VACUUM
│
├── 28. Autovacuum
│
├── 29. Query Optimization
│
├── 30. JSONB
│
├── 31. Partitioning
│
├── 32. Replication
│
└── 33. PostgreSQL System Design
```






