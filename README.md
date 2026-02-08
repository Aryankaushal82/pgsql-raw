# PostgreSQL Comprehensive Guide

## 1. Installation on Windows

### Download and Install
1. Visit [PostgreSQL Official Download Page](https://www.postgresql.org/download/windows/)
2. Download the installer (recommended: latest stable version)
3. Run the installer and follow these steps:
   - Choose installation directory (default: `C:\Program Files\PostgreSQL\16`)
   - Select components: PostgreSQL Server, pgAdmin 4, Command Line Tools
   - Set data directory (default: `C:\Program Files\PostgreSQL\16\data`)
   - **Set superuser password** (remember this!)
   - Set port (default: 5432)
   - Set locale (default is fine)

### Verify Installation
```bash
# Open Command Prompt or PowerShell
psql --version
# Should output: psql (PostgreSQL) 16.x
```

### First Time Setup
```bash
# Connect to PostgreSQL as superuser
psql -U postgres

# You'll be prompted for the password you set during installation
```

---

## 2. Basic psql Commands (Interactive Terminal)

### Meta-Commands (start with backslash)
```sql
\l                    -- List all databases
\l+                   -- List databases with additional info
\c database_name      -- Connect to a database
\dt                   -- List all tables in current database
\dt+                  -- List tables with additional info
\d table_name         -- Describe table structure
\du                   -- List all users/roles
\dn                   -- List all schemas
\df                   -- List all functions
\dv                   -- List all views
\q                    -- Quit psql
\?                    -- Help on meta-commands
\h                    -- Help on SQL commands
\h CREATE TABLE       -- Help on specific SQL command

-- Windows-specific commands
\! cls                -- Clear screen (Windows)
\! dir                -- Run Windows dir command
```

---

## 3. Database Operations

### Creating a Database
```sql
-- Basic creation
CREATE DATABASE company_db;

-- With specific owner
CREATE DATABASE company_db OWNER postgres;

-- With encoding and collation
CREATE DATABASE company_db
    OWNER postgres
    ENCODING 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8'
    TEMPLATE template0;
```

### Connecting to a Database
```sql
-- From psql
\c company_db

-- From command line
psql -U postgres -d company_db
```

### Listing Databases
```sql
-- Using meta-command
\l

-- Using SQL query
SELECT datname FROM pg_database;

-- Detailed information
SELECT 
    datname AS database_name,
    pg_size_pretty(pg_database_size(datname)) AS size,
    datcollate AS collation
FROM pg_database;
```

### Dropping a Database
```sql
-- Must disconnect from the database first
\c postgres  -- Switch to another database

DROP DATABASE company_db;

-- With IF EXISTS clause (no error if doesn't exist)
DROP DATABASE IF EXISTS company_db;
```

---

## 4. Table Operations (CRUD)

### CREATE - Creating Tables

#### Basic Table Creation
```sql
CREATE TABLE employees (
    emp_id INTEGER,
    fname VARCHAR(50),
    lname VARCHAR(50),
    email VARCHAR(100),
    dept VARCHAR(50),
    salary NUMERIC(10, 2),
    hire_date DATE
);
```

#### Table with Constraints
```sql
CREATE TABLE employees (
    emp_id SERIAL PRIMARY KEY,
    fname VARCHAR(50) NOT NULL,
    lname VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    dept VARCHAR(50) DEFAULT 'General',
    salary NUMERIC(10, 2) CHECK (salary > 0),
    hire_date DATE NOT NULL DEFAULT CURRENT_DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Table with Foreign Key
```sql
-- Parent table
CREATE TABLE departments (
    dept_id SERIAL PRIMARY KEY,
    dept_name VARCHAR(50) UNIQUE NOT NULL,
    location VARCHAR(100)
);

-- Child table with foreign key
CREATE TABLE employees (
    emp_id SERIAL PRIMARY KEY,
    fname VARCHAR(50) NOT NULL,
    lname VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    dept_id INTEGER REFERENCES departments(dept_id) ON DELETE SET NULL,
    salary NUMERIC(10, 2),
    hire_date DATE NOT NULL
);
```

### READ - Selecting Data

#### Basic SELECT
```sql
-- Select all columns
SELECT * FROM employees;

-- Select specific columns
SELECT fname, lname, email FROM employees;

-- With WHERE clause
SELECT * FROM employees WHERE dept = 'Engineering';

-- With multiple conditions
SELECT * FROM employees 
WHERE dept = 'Engineering' AND salary > 50000;

-- Pattern matching
SELECT * FROM employees WHERE email LIKE '%@company.com';

-- Sorting
SELECT * FROM employees ORDER BY hire_date DESC;

-- Limiting results
SELECT * FROM employees LIMIT 10;

-- With offset (pagination)
SELECT * FROM employees LIMIT 10 OFFSET 20;
```

#### Advanced SELECT
```sql
-- Aggregate functions
SELECT COUNT(*) FROM employees;
SELECT AVG(salary) FROM employees;
SELECT MAX(salary), MIN(salary) FROM employees;

-- GROUP BY
SELECT dept, COUNT(*), AVG(salary) 
FROM employees 
GROUP BY dept;

-- HAVING (filter after grouping)
SELECT dept, AVG(salary) 
FROM employees 
GROUP BY dept 
HAVING AVG(salary) > 60000;

-- JOINs
SELECT e.fname, e.lname, d.dept_name 
FROM employees e
INNER JOIN departments d ON e.dept_id = d.dept_id;

-- Subqueries
SELECT * FROM employees 
WHERE salary > (SELECT AVG(salary) FROM employees);
```

### UPDATE - Modifying Data

```sql
-- Update single column
UPDATE employees 
SET salary = 55000 
WHERE emp_id = 1;

-- Update multiple columns
UPDATE employees 
SET salary = 60000, dept = 'Senior Engineering'
WHERE emp_id = 1;

-- Update with calculation
UPDATE employees 
SET salary = salary * 1.10 
WHERE dept = 'Engineering';

-- Update all rows (be careful!)
UPDATE employees SET updated_at = CURRENT_TIMESTAMP;

-- Update with subquery
UPDATE employees 
SET salary = (SELECT AVG(salary) FROM employees WHERE dept = 'Engineering')
WHERE emp_id = 5;

-- RETURNING clause (PostgreSQL specific)
UPDATE employees 
SET salary = 65000 
WHERE emp_id = 1
RETURNING *;
```

### DELETE - Removing Data

```sql
-- Delete specific row
DELETE FROM employees WHERE emp_id = 1;

-- Delete with condition
DELETE FROM employees WHERE hire_date < '2020-01-01';

-- Delete all rows (be very careful!)
DELETE FROM employees;

-- TRUNCATE (faster for deleting all rows)
TRUNCATE TABLE employees;

-- TRUNCATE with cascade
TRUNCATE TABLE employees CASCADE;

-- DELETE with RETURNING
DELETE FROM employees 
WHERE emp_id = 1
RETURNING *;
```

---

## 5. Data Types in PostgreSQL

### Numeric Types
```sql
-- Integer types
SMALLINT          -- 2 bytes, -32768 to +32767
INTEGER or INT    -- 4 bytes, -2147483648 to +2147483647
BIGINT            -- 8 bytes, very large integers
SERIAL            -- Auto-incrementing INTEGER
BIGSERIAL         -- Auto-incrementing BIGINT

-- Decimal types
DECIMAL(p, s)     -- Exact numeric, p=precision, s=scale
NUMERIC(p, s)     -- Same as DECIMAL
REAL              -- 6 decimal digits precision
DOUBLE PRECISION  -- 15 decimal digits precision

-- Example
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    price NUMERIC(10, 2),  -- Max 10 digits, 2 after decimal
    quantity INTEGER
);
```

### Character Types
```sql
CHAR(n)           -- Fixed-length, padded with spaces
VARCHAR(n)        -- Variable-length with limit
TEXT              -- Unlimited length

-- Example
CREATE TABLE users (
    username VARCHAR(50),      -- Max 50 characters
    bio TEXT,                  -- Unlimited length
    country_code CHAR(2)       -- Exactly 2 characters
);
```

### Date/Time Types
```sql
DATE              -- Date only (YYYY-MM-DD)
TIME              -- Time only (HH:MM:SS)
TIMESTAMP         -- Date and time
TIMESTAMPTZ       -- Timestamp with timezone
INTERVAL          -- Time interval

-- Example
CREATE TABLE events (
    event_date DATE,
    event_time TIME,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    scheduled_at TIMESTAMPTZ,
    duration INTERVAL
);

-- Usage
INSERT INTO events (event_date, event_time, duration) 
VALUES ('2025-12-31', '14:30:00', INTERVAL '2 hours');
```

### Boolean Type
```sql
BOOLEAN           -- TRUE, FALSE, or NULL

CREATE TABLE tasks (
    task_id SERIAL PRIMARY KEY,
    task_name VARCHAR(100),
    is_completed BOOLEAN DEFAULT FALSE
);
```

### JSON Types
```sql
JSON              -- Text-based JSON
JSONB             -- Binary JSON (faster, recommended)

CREATE TABLE api_logs (
    log_id SERIAL PRIMARY KEY,
    request_data JSONB,
    response_data JSONB
);

-- Inserting JSON
INSERT INTO api_logs (request_data) 
VALUES ('{"user": "john", "action": "login"}');

-- Querying JSON
SELECT request_data->>'user' FROM api_logs;
```

### Array Types
```sql
-- Any type can be an array
INTEGER[]
TEXT[]
VARCHAR(50)[]

CREATE TABLE posts (
    post_id SERIAL PRIMARY KEY,
    tags TEXT[],
    ratings INTEGER[]
);

-- Inserting arrays
INSERT INTO posts (tags, ratings) 
VALUES (ARRAY['tech', 'programming'], ARRAY[5, 4, 5]);

-- Or using curly braces
INSERT INTO posts (tags) VALUES ('{"tech", "programming"}');
```

---

## 6. Constraints

### PRIMARY KEY
```sql
-- Single column
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(50)
);

-- Composite primary key
CREATE TABLE order_items (
    order_id INTEGER,
    product_id INTEGER,
    quantity INTEGER,
    PRIMARY KEY (order_id, product_id)
);
```

### FOREIGN KEY
```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(user_id),
    order_date DATE
);

-- With referential actions
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(user_id) 
        ON DELETE CASCADE          -- Delete orders when user is deleted
        ON UPDATE CASCADE,         -- Update if user_id changes
    order_date DATE
);
```

### UNIQUE
```sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    email VARCHAR(100) UNIQUE,
    username VARCHAR(50) UNIQUE
);

-- Multi-column unique constraint
CREATE TABLE user_roles (
    user_id INTEGER,
    role_id INTEGER,
    UNIQUE (user_id, role_id)
);
```

### NOT NULL
```sql
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    price NUMERIC(10, 2) NOT NULL
);
```

### CHECK
```sql
CREATE TABLE employees (
    emp_id SERIAL PRIMARY KEY,
    age INTEGER CHECK (age >= 18 AND age <= 65),
    salary NUMERIC(10, 2) CHECK (salary > 0),
    email VARCHAR(100) CHECK (email LIKE '%@%')
);

-- Named constraint
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    price NUMERIC(10, 2),
    CONSTRAINT positive_price CHECK (price > 0)
);
```

### DEFAULT
```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    order_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### SERIAL and Auto-increment

```sql
-- SERIAL is shorthand for:
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY
);

-- Which is equivalent to:
CREATE SEQUENCE users_user_id_seq;
CREATE TABLE users (
    user_id INTEGER NOT NULL DEFAULT nextval('users_user_id_seq'),
    PRIMARY KEY (user_id)
);

-- Manual sequence control
CREATE SEQUENCE emp_id_seq START 1000 INCREMENT 1;

CREATE TABLE employees (
    emp_id INTEGER DEFAULT nextval('emp_id_seq') PRIMARY KEY,
    fname VARCHAR(50)
);

-- Get next value
SELECT nextval('emp_id_seq');

-- Get current value
SELECT currval('emp_id_seq');

-- Reset sequence
ALTER SEQUENCE emp_id_seq RESTART WITH 1;
```

---

## 7. Advanced Operations

### Indexes
```sql
-- Create index
CREATE INDEX idx_employees_email ON employees(email);

-- Unique index
CREATE UNIQUE INDEX idx_employees_email ON employees(email);

-- Multi-column index
CREATE INDEX idx_employees_name ON employees(fname, lname);

-- Partial index
CREATE INDEX idx_high_salary ON employees(salary) WHERE salary > 100000;

-- List indexes
\di

-- Drop index
DROP INDEX idx_employees_email;
```

### Views
```sql
-- Create view
CREATE VIEW employee_summary AS
SELECT emp_id, fname, lname, dept, salary
FROM employees
WHERE salary > 50000;

-- Query view
SELECT * FROM employee_summary;

-- Materialized view (cached results)
CREATE MATERIALIZED VIEW dept_stats AS
SELECT dept, COUNT(*), AVG(salary)
FROM employees
GROUP BY dept;

-- Refresh materialized view
REFRESH MATERIALIZED VIEW dept_stats;
```

### Transactions
```sql
-- Start transaction
BEGIN;

-- Execute queries
UPDATE accounts SET balance = balance - 100 WHERE user_id = 1;
UPDATE accounts SET balance = balance + 100 WHERE user_id = 2;

-- Commit (save changes)
COMMIT;

-- Or rollback (undo changes)
ROLLBACK;

-- Savepoints
BEGIN;
UPDATE employees SET salary = salary * 1.1;
SAVEPOINT before_delete;
DELETE FROM employees WHERE emp_id = 5;
ROLLBACK TO before_delete;  -- Undo delete but keep update
COMMIT;
```

---

## 8. Useful Queries and Tips

### Getting Table Information
```sql
-- Table structure
\d employees

-- Table size
SELECT pg_size_pretty(pg_total_relation_size('employees'));

-- All tables with sizes
SELECT 
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### Backup and Restore
```bash
# Backup database (from command line)
pg_dump -U postgres company_db > backup.sql

# Backup with custom format
pg_dump -U postgres -Fc company_db > backup.dump

# Restore from SQL file
psql -U postgres company_db < backup.sql

# Restore from custom format
pg_restore -U postgres -d company_db backup.dump
```

### Connection String Format
```
postgresql://username:password@localhost:5432/database_name
```

---

## 9. Best Practices

1. **Always use SERIAL for auto-incrementing IDs**
2. **Add NOT NULL constraints to required fields**
3. **Create indexes on frequently queried columns**
4. **Use transactions for multiple related operations**
5. **Use TIMESTAMPTZ over TIMESTAMP for timezone awareness**
6. **Name constraints explicitly for easier debugging**
7. **Use VARCHAR over CHAR unless fixed-length is required**
8. **Regular backups using pg_dump**
9. **Use prepared statements to prevent SQL injection**
10. **Keep PostgreSQL updated to latest stable version**

---

## 10. Common Errors and Solutions

### "database does not exist"
```sql
-- Create it first
CREATE DATABASE company_db;
```

### "relation already exists"
```sql
-- Drop and recreate, or use IF NOT EXISTS
CREATE TABLE IF NOT EXISTS employees (...);
```

### "permission denied"
```sql
-- Grant permissions
GRANT ALL PRIVILEGES ON DATABASE company_db TO username;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO username;
```

### "cannot drop database because it is being accessed"
```sql
-- Disconnect all users first
SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'company_db';

DROP DATABASE company_db;
```

---

## Quick Reference Card

```sql
-- Database
CREATE DATABASE dbname;
\c dbname
DROP DATABASE dbname;

-- Table
CREATE TABLE tbl (...);
\d tbl
DROP TABLE tbl;

-- CRUD
INSERT INTO tbl VALUES (...);
SELECT * FROM tbl WHERE condition;
UPDATE tbl SET col=val WHERE condition;
DELETE FROM tbl WHERE condition;

-- Constraints
PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK, DEFAULT

-- Types
SERIAL, INTEGER, VARCHAR(n), TEXT, DATE, TIMESTAMP, BOOLEAN, JSONB
```



# 📊 Sample Table (Single Source of Truth)

We will use **one table** so students don’t get confused.

### 🎓 Course Platform Example

```sql
CREATE TABLE course_enrollments (
  enrollment_id SERIAL PRIMARY KEY,

  student_name VARCHAR(50) NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,

  course_name VARCHAR(50) NOT NULL,
  level VARCHAR(20),

  price NUMERIC(8,2) CHECK (price > 0),

  enrolled_on DATE DEFAULT CURRENT_DATE,
  completion_status BOOLEAN DEFAULT FALSE,

  rating INT CHECK (rating BETWEEN 1 AND 5),

  course_meta JSONB,
  skills TEXT[],
  embedding VECTOR(3)
);

INSERT INTO course_enrollments (student_name, email, course_name, level, price, enrolled_on, completion_status, rating, course_meta, skills) VALUES
('Suraj Jha', 'suraj@chaicode.com', 'Next.js Mastery', 'Advanced', 299.99, '2025-12-01', TRUE, 5, '{"duration": "30 hours", "instructor": "Suraj"}', ARRAY['React','Next.js','TypeScript']),
('Priya Singh', 'priya@example.com', 'React Native Basics', 'Beginner', 149.00, '2025-11-15', FALSE, NULL, '{"duration": "20 hours", "platform": "Expo"}', ARRAY['React Native','JavaScript']),
('Amit Kumar', 'amit.dev@outlook.com', 'Node.js APIs', 'Intermediate', 249.50, '2025-12-20', TRUE, 4, '{"duration": "25 hours", "tools": ["Prisma","Express"]}', ARRAY['Node.js','Prisma','REST']),
('Neha Patel', 'neha@tech.com', 'Full-Stack React', 'Advanced', 399.99, '2025-11-10', TRUE, 5, '{"duration": "40 hours", "projects": 5}', ARRAY['React','Next.js','PostgreSQL']),
('Rahul Gupta', 'rahul.gupta@gmail.com', 'Python for AI', 'Intermediate', 199.00, '2025-12-05', FALSE, 3, '{"duration": "22 hours", "libs": ["LangChain"]}', ARRAY['Python','AI/ML']),
('Deepika Rani', 'deepika.rani@yahoo.com', 'Docker Essentials', 'Beginner', 129.99, '2025-11-25', TRUE, 4, '{"duration": "15 hours", "cloud": "Cloudflare"}', ARRAY['Docker','DevOps']),
('Vikram Singh', 'vikram@codearmy.com', 'Advanced SQL', 'Intermediate', 179.50, '2025-12-15', FALSE, NULL, '{"duration": "18 hours", "db": "PostgreSQL"}', ARRAY['SQL','PostgreSQL','Indexes']),
('Anita Joshi', 'anita.joshi@edu.in', 'TypeScript Pro', 'Advanced', 279.00, '2025-11-30', TRUE, 5, '{"duration": "28 hours", "focus": "Generics"}', ARRAY['TypeScript','Advanced JS']),
('Karan Mehra', 'karan.mehra@freelancer.com', 'Cloudflare Workers', 'Intermediate', 225.75, '2025-12-10', TRUE, 4, '{"duration": "24 hours", "serverless": true}', ARRAY['Cloudflare','Workers','Edge']),
('Sonia Verma', 'sonia.verma@startup.in', 'AI Integration', 'Advanced', 349.99, '2025-12-25', FALSE, 2, '{"duration": "35 hours", "apis": ["OpenAI"]}', ARRAY['AI','LangChain','Vercel']);

```

---

# 1️⃣ Datatypes in PostgreSQL (Core + Modern)

PostgreSQL supports **multiple data models**.

---

## 🔹 Core Datatypes (Most Used)

| Type         | Use Case                           |
| ------------ | ---------------------------------- |
| SERIAL       | Auto-increment IDs                 |
| INT          | Counts, ratings                    |
| NUMERIC(p,s) | Money (exact)                      |
| VARCHAR(n)   | Limited text                       |
| TEXT         | Unlimited text                     |
| BOOLEAN      | true / false                       |
| DATE         | Date only                          |
| TIMESTAMP    | Date + time                        |
| JSONB        | Semi-structured data, querying     |
| ARRAY        | Lists of values (e.g., tags[])     |
| ENUM         | Fixed set of values (e.g., status) |

```sql
price NUMERIC(8,2)
rating INT
completion_status BOOLEAN
```

---

## 🔹 JSON / JSONB (Modern Backend)

### JSON vs JSONB

| Feature  | JSON | JSONB  |
| -------- | ---- | ------ |
| Storage  | Text | Binary |
| Speed    | Slow | Fast   |
| Indexing | ❌    | ✅      |

✅ **Always use JSONB**

### Insert JSON Data

```sql
UPDATE course_enrollments
SET course_meta = '{
  "duration": "8 weeks",
  "mentor": "Hitesh",
  "projects": 5
}'
WHERE course_name = 'JavaScript Mastery';
```

### Query JSON

```sql
SELECT course_meta->>'mentor'
FROM course_enrollments;
```

```sql
SELECT *
FROM course_enrollments
WHERE course_meta->>'projects' = '5';
```

📌 Use cases:

* Metadata
* Feature flags
* API configs

---

## 🔹 ARRAY Type

```sql
UPDATE course_enrollments
SET skills = ARRAY['JavaScript', 'Async', 'DOM']
WHERE course_name = 'JavaScript Mastery';
```

```sql
SELECT *
FROM course_enrollments
WHERE 'React' = ANY(skills);
```

📌 Use cases:

* Tags
* Small fixed lists

⚠️ Not for large relations.

---

## 🔹 ENUM (Controlled Values)

```sql
CREATE TYPE course_level AS ENUM
('Beginner', 'Intermediate', 'Advanced');

ALTER TABLE course_enrollments
ALTER COLUMN level TYPE course_level
USING level::course_level;
```

📌 Safer than VARCHAR for states.

---


# 2️⃣ Constraints (Data Safety)

Constraints **prevent bad data**.

| Constraint    | Purpose        |
| ------------- | -------------- |
| `PRIMARY KEY` | Unique row     |
| `NOT NULL`    | Mandatory      |
| `UNIQUE`      | No duplicates  |
| `CHECK`       | Business rules |
| `DEFAULT`     | Auto value     |

```sql
email VARCHAR(100) UNIQUE NOT NULL
price CHECK (price > 0)
rating CHECK (rating BETWEEN 1 AND 5)
```

---

# 3️⃣ SELECT & Clauses

## 🔹 WHERE (Filtering rows based on conditions)
Filters rows returned by SELECT to match specified criteria, using operators like =, >, AND, OR.[1]

```sql
SELECT * FROM course_enrollments
WHERE level = 'Beginner';
```

## 🔹 DISTINCT (Removing duplicate rows)
Eliminates duplicate values from the result set, applied to all selected columns or specific ones.[1]

```sql
SELECT DISTINCT course_name
FROM course_enrollments;
```

## 🔹 ORDER BY (Sorting results)
Sorts the result set by one or more columns in ascending (ASC) or descending (DESC) order.[1]

```sql
SELECT student_name, price
FROM course_enrollments
ORDER BY price DESC;
```

## 🔹 LIMIT (Restricting number of rows)
Limits the number of rows returned, often combined with ORDER BY for pagination; OFFSET skips rows.[1]

```sql
SELECT *
FROM course_enrollments
ORDER BY enrolled_on DESC
LIMIT 5;
```

## 🔹 LIKE (Pattern matching in strings)
Matches text patterns using wildcards % (zero or more chars) and _ (single char), case-sensitive by default.[1]

```sql
-- Names starting with 'A'
SELECT *
FROM course_enrollments
WHERE student_name LIKE 'A%';

-- Names ending with 'son'
SELECT *
FROM course_enrollments
WHERE student_name LIKE '%son';

-- Names containing 'an' anywhere
SELECT *
FROM course_enrollments
WHERE student_name LIKE '%an%';

-- Names with exactly 5 characters (4 any + 'a')
SELECT *
FROM course_enrollments
WHERE student_name LIKE '____a';

-- Names starting with 'A' or 'B', 3 chars long
SELECT *
FROM course_enrollments
WHERE student_name LIKE '[AB]__';

-- Case-insensitive (PostgreSQL uses ILIKE)
SELECT *
FROM course_enrollments
WHERE student_name ILIKE 'a%';

-- Exclude names starting with 'Z'
SELECT *
FROM course_enrollments
WHERE student_name NOT LIKE 'Z%';

```

| Pattern | Meaning          |
|---------|------------------|
| `%`     | Any characters   |
| `_`     | One character    |


# 4️⃣ Conditions & Operators

## 🔹 Comparison (Evaluating relational values)
Uses operators like = (equal), != or <> (not equal), > (greater), < (less), >=, <= to compare values.[1]

```sql
price > 3000
rating >= 4
```

## 🔹 Logical Operators (Combining conditions)
AND requires all to be true; OR needs at least one true; NOT inverts a condition for complex filtering.[1]

```sql
SELECT *
FROM course_enrollments
WHERE level = 'Intermediate'
AND completion_status = true;
```

```sql
SELECT *
FROM course_enrollments
WHERE level = 'Beginner'
OR level = 'Advanced';
```

## 🔹 IN (Checking membership in a set)
Tests if a value matches any in a list, shorthand for multiple OR conditions; efficient for fixed lists.[1]

```sql
SELECT *
FROM course_enrollments
WHERE course_name IN ('React Bootcamp', 'Node.js Pro');
```

## 🔹 BETWEEN (Range testing inclusive)
Checks if a value lies within a range (inclusive), equivalent to col >= min AND col <= max; works on dates too.[1]

```sql
SELECT *
FROM course_enrollments
WHERE price BETWEEN 3000 AND 5000;
```


# 5️⃣ Aggregate Functions

Aggregates work on **multiple rows → single result**.

| Function  | Use          |
|-----------|--------------|
| `COUNT()` | Total rows   |
| `SUM()`   | Total value  |
| `AVG()`   | Average      |
| `MIN()`   | Lowest       |
| `MAX()`   | Highest      |

## Examples
```sql
-- Total enrollments
SELECT COUNT(*) FROM course_enrollments;
```

```sql
-- Total revenue
SELECT SUM(price) FROM course_enrollments;
```

```sql
-- Average price
SELECT AVG(price) FROM course_enrollments;
```

```sql
-- Cheapest course price
SELECT MIN(price) FROM course_enrollments;
```

```sql
-- Most expensive course price
SELECT MAX(price) FROM course_enrollments;
```

## Grouping Tip
Combine with GROUP BY for per-group stats, like `SELECT level, AVG(price) FROM course_enrollments GROUP BY level;`.[1]


# 6️⃣ GROUP BY (Analytics Core)

Groups rows with identical values in specified columns into summary rows for aggregate computations. Used **only with aggregates**.[1]

## Revenue Per Course
```sql
SELECT course_name, SUM(price) AS revenue
FROM course_enrollments
GROUP BY course_name;
```

## Average Rating Per Course
```sql
SELECT course_name, AVG(rating)
FROM course_enrollments
GROUP BY course_name;
```

## Completion Status Count
```sql
SELECT completion_status, COUNT(*)
FROM course_enrollments
GROUP BY completion_status;
```

⚠️ Rule:

> Any column in `SELECT` without aggregate → must be in `GROUP BY`


# 7️⃣ String Functions

## 🔹 UPPER / LOWER (Case conversion)
Converts strings to uppercase (UPPER) or lowercase (LOWER) for consistent comparisons or display.

```sql
SELECT UPPER(student_name)
FROM course_enrollments;
```

## 🔹 LENGTH (String length)
Returns the number of characters in a string.

```sql
SELECT student_name, LENGTH(student_name)
FROM course_enrollments;
```

## 🔹 CONCAT (String concatenation)
Joins two or more strings into one; use `||` operator alternatively.

```sql
SELECT CONCAT(student_name, ' enrolled in ', course_name)
FROM course_enrollments;
```

## 🔹 SUBSTRING (Extract part of string)
Extracts a substring starting at position, for length chars, or using patterns like regex.

```sql
SELECT SUBSTRING(email FROM 1 FOR 5)
FROM course_enrollments;
```

## 🔹 TRIM (Remove whitespace)
Removes leading/trailing spaces (TRIM), or specific sides (LTRIM/RTRIM).

```sql
SELECT TRIM('   PostgreSQL   ');
```


# 🧠 PostgreSQL Coding Exercises (With Answers)


## 🧩 Exercise 1: Filter + Sorting

### ❓ Problem

Get the **top 3 most expensive enrollments** where the course level is **Intermediate**.

### 🔍 Concepts Tested

* `WHERE`
* `ORDER BY`
* `LIMIT`

### ✅ Answer

```sql
SELECT student_name, course_name, price
FROM course_enrollments
WHERE level = 'Intermediate'
ORDER BY price DESC
LIMIT 3;
```

---

## 🧩 Exercise 2: Aggregate + GROUP BY

### ❓ Problem

Find the **total revenue generated by each course**.

### 🔍 Concepts Tested

* `SUM()`
* `GROUP BY`

### ✅ Answer

```sql
SELECT course_name, SUM(price) AS total_revenue
FROM course_enrollments
GROUP BY course_name;
```

---

## 🧩 Exercise 3: JSONB Query

### ❓ Problem

Fetch all enrollments where the **mentor name is "Hitesh"** from `course_meta`.

### 🔍 Concepts Tested

* `JSONB`
* `->>` operator
* Filtering JSON data

### ✅ Answer

```sql
SELECT student_name, course_name
FROM course_enrollments
WHERE course_meta->>'mentor' = 'Hitesh';
```

---

## 🧩 Exercise 4: ARRAY Condition

### ❓ Problem

Find all students enrolled in courses that include **"JavaScript"** in the `skills` array.

### 🔍 Concepts Tested

* `ARRAY`
* `ANY()`

### ✅ Answer

```sql
SELECT student_name, course_name
FROM course_enrollments
WHERE 'JavaScript' = ANY(skills);
```

---

## 🧩 Exercise 5: GROUP BY + Condition

### ❓ Problem

For **completed enrollments only**, find the **average rating per course**, sorted by highest rating first.

### 🔍 Concepts Tested

* `WHERE`
* `AVG()`
* `GROUP BY`
* `ORDER BY`

### ✅ Answer

```sql
SELECT course_name, AVG(rating) AS avg_rating
FROM course_enrollments
WHERE completion_status = true
GROUP BY course_name
ORDER BY avg_rating DESC;
```

---

# 🏁 Bonus Challenge (Optional – Interview Level)

### ❓ Problem

Find the **course name that has the highest number of enrollments**.

### ✅ Answer

```sql
SELECT course_name, COUNT(*) AS total_enrollments
FROM course_enrollments
GROUP BY course_name
ORDER BY total_enrollments DESC
LIMIT 1;
```

# PostgreSQL: ALTER, CASE Expressions, and Database Relationships

A comprehensive guide with practical examples using a **Movie Streaming Platform** database.

---

## 1. ALTER TABLE Commands

The `ALTER TABLE` command modifies existing table structures without losing data.

### 1.1 Adding Columns

```sql
-- Create our base table
CREATE TABLE movies (
    movie_id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    release_year INTEGER
);

-- Add a new column
ALTER TABLE movies
ADD COLUMN director VARCHAR(100);

-- Add multiple columns at once
ALTER TABLE movies
ADD COLUMN budget DECIMAL(12, 2),
ADD COLUMN box_office DECIMAL(12, 2);

-- Add column with default value
ALTER TABLE movies
ADD COLUMN rating VARCHAR(10) DEFAULT 'PG-13';

-- Add column with NOT NULL constraint (must provide default or populate existing rows)
ALTER TABLE movies
ADD COLUMN duration_minutes INTEGER NOT NULL DEFAULT 120;
```

### 1.2 Dropping Columns

```sql
-- Drop a single column
ALTER TABLE movies
DROP COLUMN budget;

-- Drop multiple columns
ALTER TABLE movies
DROP COLUMN box_office,
DROP COLUMN duration_minutes;

-- Drop column with CASCADE (removes dependent objects)
ALTER TABLE movies
DROP COLUMN director CASCADE;
```

### 1.3 Renaming Columns

```sql
-- Rename a column
ALTER TABLE movies
RENAME COLUMN release_year TO year_released;

-- Rename multiple times to fix naming
ALTER TABLE movies
RENAME COLUMN title TO movie_title;

ALTER TABLE movies
RENAME COLUMN movie_title TO film_title;
```

### 1.4 Modifying Column Data Types

```sql
-- Change column type
ALTER TABLE movies
ALTER COLUMN year_released TYPE SMALLINT;

-- Change with USING clause for complex conversions
ALTER TABLE movies
ALTER COLUMN rating TYPE VARCHAR(20)
USING rating::VARCHAR(20);

-- Change column to allow more precision
ALTER TABLE movies
ALTER COLUMN year_released TYPE NUMERIC(4, 0);
```

### 1.5 Setting and Dropping DEFAULT Values

```sql
-- Set a default value
ALTER TABLE movies
ALTER COLUMN rating SET DEFAULT 'Not Rated';

-- Drop default value
ALTER TABLE movies
ALTER COLUMN rating DROP DEFAULT;

-- Set default with expression
ALTER TABLE movies
ADD COLUMN added_date DATE DEFAULT CURRENT_DATE;

-- Drop and reset default
ALTER TABLE movies
ALTER COLUMN added_date DROP DEFAULT;

ALTER TABLE movies
ALTER COLUMN added_date SET DEFAULT NOW();
```

### 1.6 Adding and Dropping NOT NULL Constraints

```sql
-- Add NOT NULL constraint (ensure no existing NULL values first)
ALTER TABLE movies
ALTER COLUMN film_title SET NOT NULL;

-- Drop NOT NULL constraint
ALTER TABLE movies
ALTER COLUMN rating DROP NOT NULL;

-- Example workflow: handle existing NULLs before adding constraint
UPDATE movies SET director = 'Unknown' WHERE director IS NULL;

ALTER TABLE movies
ALTER COLUMN director SET NOT NULL;

-- Set default for "unknown" and make NOT NULL
ALTER TABLE movies
ALTER COLUMN director SET DEFAULT 'Unknown';

ALTER TABLE movies
ALTER COLUMN director SET NOT NULL;
```

### 1.7 Renaming Tables

```sql
-- Rename the entire table
ALTER TABLE movies
RENAME TO films;

-- Rename it back
ALTER TABLE films
RENAME TO movies;
```

### 1.8 Complete Example: Building a Streaming Platform

```sql
-- Start with basic table
CREATE TABLE streaming_users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(50)
);

-- Expand the structure
ALTER TABLE streaming_users
ADD COLUMN email VARCHAR(100),
ADD COLUMN signup_date DATE DEFAULT CURRENT_DATE,
ADD COLUMN subscription_type VARCHAR(20) DEFAULT 'free';

-- Make email required
ALTER TABLE streaming_users
ALTER COLUMN email SET NOT NULL;

-- Add payment information
ALTER TABLE streaming_users
ADD COLUMN payment_method VARCHAR(50),
ADD COLUMN last_payment_date DATE;

-- Rename for clarity
ALTER TABLE streaming_users
RENAME COLUMN subscription_type TO plan_type;

-- Drop unnecessary column
ALTER TABLE streaming_users
DROP COLUMN payment_method;

-- Change data type for optimization
ALTER TABLE streaming_users
ALTER COLUMN username TYPE VARCHAR(30);
```

---

## 2. CASE Expressions

CASE expressions allow conditional logic in SQL queries - like if/else statements.

### 2.1 Simple CASE Syntax

```sql
-- Create sample data
CREATE TABLE viewer_activity (
    activity_id SERIAL PRIMARY KEY,
    user_id INTEGER,
    movie_id INTEGER,
    watch_percentage INTEGER,
    watched_date DATE
);

INSERT INTO viewer_activity (user_id, movie_id, watch_percentage, watched_date) VALUES
(1, 101, 100, '2025-01-01'),
(2, 102, 45, '2025-01-02'),
(3, 103, 75, '2025-01-02'),
(4, 104, 20, '2025-01-03'),
(5, 105, 90, '2025-01-03');

-- Simple CASE: categorize viewing behavior
SELECT 
    activity_id,
    user_id,
    watch_percentage,
    CASE 
        WHEN watch_percentage >= 90 THEN 'Completed'
        WHEN watch_percentage >= 50 THEN 'Partial'
        WHEN watch_percentage >= 20 THEN 'Started'
        ELSE 'Barely Watched'
    END AS viewing_status
FROM viewer_activity;
```

### 2.2 CASE in SELECT with Multiple Conditions

```sql
-- Create movies table with ratings
CREATE TABLE platform_movies (
    movie_id SERIAL PRIMARY KEY,
    title VARCHAR(200),
    genre VARCHAR(50),
    rating DECIMAL(3, 1),
    release_year INTEGER,
    content_rating VARCHAR(10)
);

INSERT INTO platform_movies (title, genre, rating, release_year, content_rating) VALUES
('Stellar Voyage', 'Sci-Fi', 8.7, 2023, 'PG-13'),
('Dark Alley', 'Thriller', 7.2, 2022, 'R'),
('Laugh Factory', 'Comedy', 6.5, 2024, 'PG'),
('Epic Quest', 'Fantasy', 9.1, 2023, 'PG-13'),
('True Crime Story', 'Documentary', 8.0, 2024, 'R');

-- Complex CASE with multiple conditions
SELECT 
    title,
    rating,
    content_rating,
    CASE 
        WHEN rating >= 9.0 THEN 'Must Watch'
        WHEN rating >= 8.0 AND content_rating IN ('PG', 'PG-13') THEN 'Family Friendly Hit'
        WHEN rating >= 7.0 THEN 'Worth Watching'
        WHEN rating >= 6.0 THEN 'Average'
        ELSE 'Skip'
    END AS recommendation,
    CASE 
        WHEN release_year >= 2024 THEN 'New Release'
        WHEN release_year >= 2022 THEN 'Recent'
        ELSE 'Catalog'
    END AS recency
FROM platform_movies;
```

### 2.3 CASE in WHERE Clause

```sql
-- Find movies based on conditional criteria
SELECT 
    title,
    genre,
    rating
FROM platform_movies
WHERE 
    CASE 
        WHEN genre = 'Documentary' THEN rating >= 7.5
        WHEN genre = 'Comedy' THEN rating >= 6.0
        ELSE rating >= 8.0
    END;
```

### 2.4 CASE in ORDER BY

```sql
-- Custom sorting logic
SELECT 
    title,
    genre,
    rating
FROM platform_movies
ORDER BY 
    CASE 
        WHEN genre = 'Fantasy' THEN 1
        WHEN genre = 'Sci-Fi' THEN 2
        WHEN genre = 'Thriller' THEN 3
        ELSE 4
    END,
    rating DESC;
```

### 2.5 CASE in Aggregations

```sql
-- Count movies by category
SELECT 
    COUNT(*) AS total_movies,
    COUNT(CASE WHEN rating >= 8.0 THEN 1 END) AS highly_rated,
    COUNT(CASE WHEN rating < 7.0 THEN 1 END) AS low_rated,
    COUNT(CASE WHEN content_rating = 'R' THEN 1 END) AS mature_content
FROM platform_movies;

-- Calculate average rating by content category
SELECT 
    content_rating,
    AVG(CASE WHEN genre = 'Sci-Fi' THEN rating END) AS avg_scifi_rating,
    AVG(CASE WHEN genre = 'Comedy' THEN rating END) AS avg_comedy_rating,
    AVG(rating) AS overall_avg
FROM platform_movies
GROUP BY content_rating;
```

### 2.6 Nested CASE Expressions

```sql
-- Complex recommendation engine
SELECT 
    title,
    genre,
    rating,
    release_year,
    CASE 
        WHEN rating >= 8.5 THEN
            CASE 
                WHEN release_year >= 2024 THEN 'Trending Masterpiece'
                WHEN release_year >= 2022 THEN 'Recent Classic'
                ELSE 'Timeless Gem'
            END
        WHEN rating >= 7.0 THEN
            CASE 
                WHEN genre IN ('Sci-Fi', 'Fantasy') THEN 'Solid Genre Pick'
                ELSE 'Good Watch'
            END
        ELSE 'Filler Content'
    END AS platform_tag
FROM platform_movies;
```

### 2.7 CASE with UPDATE

```sql
-- Update records conditionally
UPDATE platform_movies
SET content_rating = 
    CASE 
        WHEN rating >= 8.0 AND content_rating = 'R' THEN 'R - Premium'
        WHEN rating < 6.5 THEN content_rating || ' - Limited'
        ELSE content_rating
    END;

-- Verify the update
SELECT title, rating, content_rating FROM platform_movies;
```

### 2.8 CASE with INSERT

```sql
-- Insert with conditional values
INSERT INTO platform_movies (title, genre, rating, release_year, content_rating)
VALUES 
    ('New Action Film', 'Action', 7.5, 2025,
     CASE 
         WHEN 7.5 >= 8.0 THEN 'Premium'
         ELSE 'Standard'
     END);
```

---

## 3. Understanding Database Relationships

Relationships define how tables connect to each other using PRIMARY KEY and FOREIGN KEY constraints.

### 3.1 ONE-TO-ONE Relationship

**Definition:** One record in Table A relates to exactly **one** record in Table B.

**Example:** Each user has one profile with detailed settings.

```sql
CREATE TABLE stream_users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE user_preferences (
    preference_id SERIAL PRIMARY KEY,
    user_id INTEGER UNIQUE NOT NULL,  -- UNIQUE makes it one-to-one
    theme VARCHAR(20) DEFAULT 'dark',
    autoplay BOOLEAN DEFAULT true,
    subtitle_language VARCHAR(20) DEFAULT 'English',
    FOREIGN KEY (user_id) REFERENCES stream_users(user_id) ON DELETE CASCADE
);

-- Insert data
INSERT INTO stream_users (username, email) VALUES
('cinephile_jane', 'jane@email.com'),
('binge_watcher_bob', 'bob@email.com');

INSERT INTO user_preferences (user_id, theme, autoplay) VALUES
(1, 'dark', true),
(2, 'light', false);

-- View user with their preferences
SELECT * FROM stream_users;
SELECT * FROM user_preferences;
```

**Key Points:**
- The `UNIQUE` constraint on `user_id` in `user_preferences` ensures each user can have only ONE preference record
- `ON DELETE CASCADE` means if a user is deleted, their preferences are automatically deleted too

**Mermaid Diagram:**

```mermaid
erDiagram
    STREAM_USERS ||--|| USER_PREFERENCES : has
    STREAM_USERS {
        int user_id PK
        varchar username
        varchar email
    }
    USER_PREFERENCES {
        int preference_id PK
        int user_id FK "UNIQUE"
        varchar theme
        boolean autoplay
        varchar subtitle_language
    }
```

### 3.2 ONE-TO-MANY Relationship

**Definition:** One record in Table A relates to **multiple** records in Table B.

**Example:** One director creates many movies.

```sql
CREATE TABLE directors (
    director_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    birth_year INTEGER,
    nationality VARCHAR(50)
);

CREATE TABLE director_movies (
    movie_id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    director_id INTEGER NOT NULL,  -- No UNIQUE here, allows multiple movies per director
    release_year INTEGER,
    budget DECIMAL(12, 2),
    FOREIGN KEY (director_id) REFERENCES directors(director_id) ON DELETE RESTRICT
);

-- Insert directors
INSERT INTO directors (name, birth_year, nationality) VALUES
('Christopher Nolan', 1970, 'British-American'),
('Greta Gerwig', 1983, 'American'),
('Denis Villeneuve', 1967, 'Canadian');

-- Insert movies (multiple movies per director)
INSERT INTO director_movies (title, director_id, release_year, budget) VALUES
('Inception', 1, 2010, 160000000),
('Interstellar', 1, 2014, 165000000),
('Dunkirk', 1, 2017, 100000000),
('Lady Bird', 2, 2017, 10000000),
('Little Women', 2, 2019, 40000000),
('Arrival', 3, 2016, 47000000),
('Blade Runner 2049', 3, 2017, 150000000);

-- View all directors
SELECT * FROM directors;

-- View all movies
SELECT * FROM director_movies;

-- Count movies per director
SELECT 
    director_id,
    COUNT(*) AS movie_count
FROM director_movies
GROUP BY director_id;
```

**Key Points:**
- No `UNIQUE` constraint on `director_id` in `director_movies` - allows multiple movies per director
- `ON DELETE RESTRICT` prevents deleting a director if they have movies
- One director (parent) can have many movies (children)

**Mermaid Diagram:**

```mermaid
erDiagram
    DIRECTORS ||--o{ DIRECTOR_MOVIES : creates
    DIRECTORS {
        int director_id PK
        varchar name
        int birth_year
        varchar nationality
    }
    DIRECTOR_MOVIES {
        int movie_id PK
        varchar title
        int director_id FK
        int release_year
        decimal budget
    }
```

### 3.3 MANY-TO-MANY Relationship

**Definition:** Multiple records in Table A relate to multiple records in Table B.

**Example:** Movies have multiple actors, and actors appear in multiple movies.

**Important:** Many-to-many relationships require a **junction table** (also called bridge/linking table) that sits between the two main tables.

```sql
-- First main table
CREATE TABLE actors (
    actor_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    birth_year INTEGER,
    country VARCHAR(50)
);

-- Second main table
CREATE TABLE films (
    film_id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    release_year INTEGER,
    genre VARCHAR(50)
);

-- Junction table (bridges the many-to-many relationship)
CREATE TABLE film_cast (
    cast_id SERIAL PRIMARY KEY,
    film_id INTEGER NOT NULL,
    actor_id INTEGER NOT NULL,
    character_name VARCHAR(100),
    role_type VARCHAR(20) DEFAULT 'supporting',
    FOREIGN KEY (film_id) REFERENCES films(film_id) ON DELETE CASCADE,
    FOREIGN KEY (actor_id) REFERENCES actors(actor_id) ON DELETE CASCADE,
    UNIQUE(film_id, actor_id)  -- Prevents same actor being cast twice in same film
);

-- Insert actors
INSERT INTO actors (name, birth_year, country) VALUES
('Leonardo DiCaprio', 1974, 'USA'),
('Marion Cotillard', 1975, 'France'),
('Tom Hardy', 1977, 'UK'),
('Anne Hathaway', 1982, 'USA'),
('Matthew McConaughey', 1969, 'USA');

-- Insert films
INSERT INTO films (title, release_year, genre) VALUES
('Inception', 2010, 'Sci-Fi'),
('The Dark Knight Rises', 2012, 'Action'),
('Interstellar', 2014, 'Sci-Fi'),
('Dunkirk', 2017, 'War');

-- Create the many-to-many relationships through the junction table
INSERT INTO film_cast (film_id, actor_id, character_name, role_type) VALUES
-- Inception has 3 actors
(1, 1, 'Dom Cobb', 'lead'),
(1, 2, 'Mal Cobb', 'supporting'),
(1, 3, 'Eames', 'supporting'),
-- The Dark Knight Rises has 2 actors
(2, 3, 'Bane', 'lead'),
(2, 4, 'Catwoman', 'lead'),
-- Interstellar has 2 actors
(3, 4, 'Brand', 'supporting'),
(3, 5, 'Cooper', 'lead'),
-- Dunkirk has 1 actor
(4, 3, 'Farrier', 'supporting');

-- View all actors
SELECT * FROM actors;

-- View all films
SELECT * FROM films;

-- View all casting relationships
SELECT * FROM film_cast;

-- Find how many films each actor has
SELECT 
    actor_id,
    COUNT(*) AS film_count
FROM film_cast
GROUP BY actor_id
ORDER BY film_count DESC;

-- Find how many actors each film has
SELECT 
    film_id,
    COUNT(*) AS actor_count
FROM film_cast
GROUP BY film_id
ORDER BY actor_count DESC;
```

**Key Points:**
- `film_cast` is the junction table that connects `films` and `actors`
- Junction table has foreign keys to both main tables
- Junction table can store additional information (like `character_name`, `role_type`)
- `UNIQUE(film_id, actor_id)` prevents duplicate casting
- Allows many-to-many: one actor in many films, one film with many actors

**Mermaid Diagram:**

```mermaid
erDiagram
    ACTORS ||--o{ FILM_CAST : appears_in
    FILMS ||--o{ FILM_CAST : features
    
    ACTORS {
        int actor_id PK
        varchar name
        int birth_year
        varchar country
    }
    
    FILM_CAST {
        int cast_id PK
        int film_id FK
        int actor_id FK
        varchar character_name
        varchar role_type
    }
    
    FILMS {
        int film_id PK
        varchar title
        int release_year
        varchar genre
    }
```

---

## 4. PRIMARY KEY and FOREIGN KEY

### 4.1 PRIMARY KEY

A PRIMARY KEY uniquely identifies each record in a table.

**Rules:**
- Must contain **unique** values (no duplicates)
- Cannot contain **NULL** values
- Each table can have only **ONE** primary key
- Can consist of single or multiple columns (composite key)

**Why use Primary Keys?**
- Ensures each row is unique
- Provides fast data lookup
- Used by Foreign Keys to create relationships

```sql
-- Single column primary key (most common)
CREATE TABLE streaming_platforms (
    platform_id SERIAL PRIMARY KEY,  -- Auto-incrementing primary key
    platform_name VARCHAR(50) NOT NULL,
    founded_year INTEGER
);

INSERT INTO streaming_platforms (platform_name, founded_year) VALUES
('StreamFlix', 2010),
('WatchNow', 2015),
('VideoHub', 2018);

SELECT * FROM streaming_platforms;

-- Composite primary key (multiple columns together form the key)
CREATE TABLE subscription_history (
    user_id INTEGER,
    plan_change_date DATE,
    new_plan VARCHAR(30),
    PRIMARY KEY (user_id, plan_change_date)  -- Both columns together are unique
);

INSERT INTO subscription_history VALUES
(1, '2024-01-15', 'Basic'),
(1, '2024-06-20', 'Premium'),  -- Same user, different date (allowed)
(2, '2024-01-15', 'Standard'); -- Different user, same date (allowed)
-- (1, '2024-01-15', 'Pro') would fail - duplicate composite key

SELECT * FROM subscription_history;

-- Adding primary key to existing table
CREATE TABLE content_ratings (
    rating_code VARCHAR(10),
    description TEXT
);

-- Add primary key constraint after table creation
ALTER TABLE content_ratings
ADD PRIMARY KEY (rating_code);

INSERT INTO content_ratings VALUES
('G', 'General Audiences'),
('PG', 'Parental Guidance'),
('PG-13', 'Parents Strongly Cautioned'),
('R', 'Restricted');

SELECT * FROM content_ratings;
```

### 4.2 FOREIGN KEY

A FOREIGN KEY creates a link between two tables by referencing the primary key of another table.

**Rules:**
- Must reference a **PRIMARY KEY** or **UNIQUE** column in another table
- Can contain **NULL** values (unless specified NOT NULL)
- Multiple foreign keys can exist in one table
- Enforces **referential integrity** (can't reference non-existent records)

**Why use Foreign Keys?**
- Maintains data consistency
- Prevents orphaned records
- Enforces valid relationships between tables

```sql
-- Parent table (must be created first)
CREATE TABLE subscribers (
    subscriber_id SERIAL PRIMARY KEY,
    email VARCHAR(100) UNIQUE NOT NULL,
    username VARCHAR(50) NOT NULL,
    join_date DATE DEFAULT CURRENT_DATE
);

-- Another parent table
CREATE TABLE subscription_plans (
    plan_id SERIAL PRIMARY KEY,
    plan_name VARCHAR(30) NOT NULL,
    monthly_price DECIMAL(5, 2) NOT NULL,
    max_screens INTEGER DEFAULT 1
);

-- Child table with foreign keys
CREATE TABLE active_subscriptions (
    subscription_id SERIAL PRIMARY KEY,
    subscriber_id INTEGER NOT NULL,
    plan_id INTEGER NOT NULL,
    start_date DATE DEFAULT CURRENT_DATE,
    auto_renew BOOLEAN DEFAULT true,
    
    -- Foreign key constraints
    FOREIGN KEY (subscriber_id) REFERENCES subscribers(subscriber_id),
    FOREIGN KEY (plan_id) REFERENCES subscription_plans(plan_id)
);

-- Insert parent data first
INSERT INTO subscribers (email, username) VALUES
('alice@example.com', 'alice_movies'),
('bob@example.com', 'bob_streams');

INSERT INTO subscription_plans (plan_name, monthly_price, max_screens) VALUES
('Basic', 9.99, 1),
('Standard', 14.99, 2),
('Premium', 19.99, 4);

-- Now insert child data (referencing parent IDs)
INSERT INTO active_subscriptions (subscriber_id, plan_id) VALUES
(1, 3),  -- Alice has Premium plan
(2, 2);  -- Bob has Standard plan

-- This would fail - subscriber_id 999 doesn't exist
-- INSERT INTO active_subscriptions (subscriber_id, plan_id) VALUES (999, 1);

-- View the data
SELECT * FROM subscribers;
SELECT * FROM subscription_plans;
SELECT * FROM active_subscriptions;
```

### 4.3 Foreign Key Actions (ON DELETE and ON UPDATE)

These control what happens to child records when parent records are modified or deleted.

```sql
-- ON DELETE CASCADE: Delete child records when parent is deleted
CREATE TABLE streaming_devices (
    device_id SERIAL PRIMARY KEY,
    subscriber_id INTEGER NOT NULL,
    device_name VARCHAR(50),
    device_type VARCHAR(30),
    registered_date DATE DEFAULT CURRENT_DATE,
    
    FOREIGN KEY (subscriber_id) REFERENCES subscribers(subscriber_id) 
        ON DELETE CASCADE  -- If subscriber deleted, delete their devices too
        ON UPDATE CASCADE  -- If subscriber_id changes, update device records
);

INSERT INTO streaming_devices (subscriber_id, device_name, device_type) VALUES
(1, 'Living Room TV', 'Smart TV'),
(1, 'iPhone 12', 'Mobile'),
(2, 'Laptop', 'Computer');

-- If we delete subscriber 1, their 2 devices are automatically deleted
-- DELETE FROM subscribers WHERE subscriber_id = 1;

-- ON DELETE SET NULL: Keep child records but remove parent reference
CREATE TABLE watchlist (
    watchlist_id SERIAL PRIMARY KEY,
    subscriber_id INTEGER,
    movie_title VARCHAR(200),
    added_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    priority INTEGER DEFAULT 5,
    
    FOREIGN KEY (subscriber_id) REFERENCES subscribers(subscriber_id) 
        ON DELETE SET NULL  -- If subscriber deleted, keep watchlist but set subscriber_id to NULL
);

INSERT INTO watchlist (subscriber_id, movie_title, priority) VALUES
(1, 'Inception', 10),
(2, 'Interstellar', 8);

-- If we delete subscriber 1, their watchlist entry remains but subscriber_id becomes NULL

-- ON DELETE RESTRICT: Prevent deletion if child records exist
CREATE TABLE payment_methods (
    payment_id SERIAL PRIMARY KEY,
    subscriber_id INTEGER NOT NULL,
    card_type VARCHAR(20),
    card_last_four CHAR(4),
    expiry_date DATE,
    
    FOREIGN KEY (subscriber_id) REFERENCES subscribers(subscriber_id) 
        ON DELETE RESTRICT  -- Cannot delete subscriber if they have payment methods
);

INSERT INTO payment_methods (subscriber_id, card_type, card_last_four, expiry_date) VALUES
(1, 'Visa', '1234', '2026-12-31'),
(2, 'Mastercard', '5678', '2027-06-30');

-- This would fail - cannot delete subscriber because payment method exists
-- DELETE FROM subscribers WHERE subscriber_id = 1;
-- Must delete payment method first, then subscriber

-- ON DELETE NO ACTION (default): Similar to RESTRICT
-- ON DELETE SET DEFAULT: Set to default value when parent is deleted

SELECT * FROM streaming_devices;
SELECT * FROM watchlist;
SELECT * FROM payment_methods;
```

**Foreign Key Actions Summary:**

| Action | Effect |
|--------|--------|
| `CASCADE` | Delete/update child records automatically |
| `SET NULL` | Set foreign key to NULL in child records |
| `SET DEFAULT` | Set foreign key to default value in child records |
| `RESTRICT` | Prevent parent deletion if children exist (checked immediately) |
| `NO ACTION` | Prevent parent deletion if children exist (checked at end of statement) |

### 4.4 Complete Relationship Example

Here's a complete streaming platform database demonstrating all three relationship types:

```sql
-- Users (main table)
CREATE TABLE platform_users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- One-to-One: User Profile (each user has ONE profile)
CREATE TABLE user_profiles (
    profile_id SERIAL PRIMARY KEY,
    user_id INTEGER UNIQUE NOT NULL,  -- UNIQUE makes it one-to-one
    full_name VARCHAR(100),
    date_of_birth DATE,
    bio TEXT,
    FOREIGN KEY (user_id) REFERENCES platform_users(user_id) ON DELETE CASCADE
);

-- One-to-Many: User Watch History (each user has MANY watch records)
CREATE TABLE watch_history (
    history_id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,  -- No UNIQUE, allows multiple records per user
    content_title VARCHAR(200),
    watched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completion_percentage INTEGER,
    FOREIGN KEY (user_id) REFERENCES platform_users(user_id) ON DELETE CASCADE
);

-- Many-to-Many Setup: Users and Genres (users like MANY genres, genres liked by MANY users)
CREATE TABLE genres (
    genre_id SERIAL PRIMARY KEY,
    genre_name VARCHAR(50) UNIQUE NOT NULL
);

-- Junction table for many-to-many
CREATE TABLE user_genre_preferences (
    preference_id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    genre_id INTEGER NOT NULL,
    preference_level INTEGER CHECK (preference_level BETWEEN 1 AND 10),
    FOREIGN KEY (user_id) REFERENCES platform_users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (genre_id) REFERENCES genres(genre_id) ON DELETE CASCADE,
    UNIQUE(user_id, genre_id)  -- Each user can rate each genre only once
);

-- Insert sample data
INSERT INTO platform_users (username, email) VALUES
('movie_buff', 'buff@example.com'),
('series_fan', 'fan@example.com');

INSERT INTO user_profiles (user_id, full_name, date_of_birth) VALUES
(1, 'Alex Johnson', '1990-05-15'),
(2, 'Sam Williams', '1985-08-22');

INSERT INTO watch_history (user_id, content_title, completion_percentage) VALUES
(1, 'Stellar Voyage', 100),
(1, 'Epic Quest', 67),
(1, 'Dark Alley', 45),
(2, 'True Crime Story', 100),
(2, 'Laugh Factory', 80);

INSERT INTO genres (genre_name) VALUES
('Sci-Fi'), ('Fantasy'), ('Thriller'), ('Documentary'), ('Comedy');

INSERT INTO user_genre_preferences (user_id, genre_id, preference_level) VALUES
(1, 1, 9),  -- movie_buff loves Sci-Fi (9/10)
(1, 2, 8),  -- movie_buff likes Fantasy (8/10)
(1, 3, 6),  -- movie_buff neutral on Thriller (6/10)
(2, 3, 9),  -- series_fan loves Thriller (9/10)
(2, 4, 7),  -- series_fan likes Documentary (7/10)
(2, 5, 8);  -- series_fan likes Comedy (8/10)

-- View all data
SELECT * FROM platform_users;
SELECT * FROM user_profiles;
SELECT * FROM watch_history;
SELECT * FROM genres;
SELECT * FROM user_genre_preferences;

-- Count watch history per user
SELECT 
    user_id,
    COUNT(*) AS total_watched,
    AVG(completion_percentage) AS avg_completion
FROM watch_history
GROUP BY user_id;

-- Count genre preferences per user
SELECT 
    user_id,
    COUNT(*) AS genres_rated,
    AVG(preference_level) AS avg_preference
FROM user_genre_preferences
GROUP BY user_id;
```

**Complete System Diagram:**

```mermaid
erDiagram
    PLATFORM_USERS ||--|| USER_PROFILES : "has (1:1)"
    PLATFORM_USERS ||--o{ WATCH_HISTORY : "generates (1:M)"
    PLATFORM_USERS ||--o{ USER_GENRE_PREFERENCES : "rates (M:M)"
    GENRES ||--o{ USER_GENRE_PREFERENCES : "rated_by (M:M)"
    
    PLATFORM_USERS {
        int user_id PK
        varchar username
        varchar email
        timestamp created_at
    }
    
    USER_PROFILES {
        int profile_id PK
        int user_id FK "UNIQUE"
        varchar full_name
        date date_of_birth
        text bio
    }
    
    WATCH_HISTORY {
        int history_id PK
        int user_id FK
        varchar content_title
        timestamp watched_at
        int completion_percentage
    }
    
    GENRES {
        int genre_id PK
        varchar genre_name
    }
    
    USER_GENRE_PREFERENCES {
        int preference_id PK
        int user_id FK
        int genre_id FK
        int preference_level
    }
```


# 🧱 CREATE TABLE QUERIES

## 1️⃣ `classes` table

```sql
CREATE TABLE classes (
  class_id INT PRIMARY KEY,
  class_name VARCHAR(50) NOT NULL
);
```

---

## 2️⃣ `students` table

```sql
CREATE TABLE students (
  student_id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  class_id INT
);
```

> `class_id` is kept optional so we can show **LEFT JOIN behavior** easily.

---

# 🧾 INSERT DATA QUERIES

## Insert into `classes`

```sql
INSERT INTO classes (class_id, class_name) VALUES
(101, 'JavaScript'),
(102, 'Python'),
(103, 'Java');
```

---

## Insert into `students`

```sql
INSERT INTO students (student_id, name, class_id) VALUES
(1, 'Rahul', 101),
(2, 'Anjali', 102),
(3, 'Aman', 101),
(4, 'Neha', NULL);
```

---

# 🔍 VERIFY DATA

```sql
SELECT * FROM students;
SELECT * FROM classes;
```



---

# 🔗 SQL JOINs in **PostgreSQL** 

PostgreSQL supports **ALL major join types**.

A JOIN is used to combine data from two or more tables using a common related column.

JOIN helps us see related data together instead of keeping it scattered in different tables.

.

### 🤔 Why do we need JOINs?

In real databases, data is not stored in one big table.

Instead, data is split into multiple tables to:

Avoid duplicate data

Keep data clean

Improve performance

Follow good database design (normalization)
---



## 1️⃣ INNER JOIN

### ✅ Definition

Returns **only rows that match in both tables**.

### 📌 Query

```sql
SELECT s.name, c.class_name
FROM students s
INNER JOIN classes c
ON s.class_id = c.class_id;
```

🧠 **Use when:**
You only want data that exists in **both tables**.

---

## 2️⃣ LEFT JOIN (LEFT OUTER JOIN)

### ✅ Definition

Returns:

* **All rows from the left table**
* Matching rows from the right table
* `NULL` when no match exists

### 📌 Query

```sql
SELECT s.name, c.class_name
FROM students s
LEFT JOIN classes c
ON s.class_id = c.class_id;
```

🧠 **Most used join in real projects**

---

## 3️⃣ RIGHT JOIN (RIGHT OUTER JOIN)

### ✅ Definition

Returns:

* **All rows from the right table**
* Matching rows from the left table
* `NULL` when no match exists

### 📌 Query

```sql
SELECT s.name, c.class_name
FROM students s
RIGHT JOIN classes c
ON s.class_id = c.class_id;
```

🧠 **Tip:**
Most developers avoid RIGHT JOIN and rewrite it as LEFT JOIN.

---

## 4️⃣ FULL OUTER JOIN ✅ (Postgres Special)

### ✅ Definition

Returns:

* All rows from **both tables**
* Matching rows combined
* Non-matching rows filled with `NULL`

### 📌 Query

```sql
SELECT s.name, c.class_name
FROM students s
FULL OUTER JOIN classes c
ON s.class_id = c.class_id;
```

🧠 **Think:**
LEFT JOIN + RIGHT JOIN together

---

## 5️⃣ CROSS JOIN

### ✅ Definition

Returns **every possible combination** of rows from both tables.

### 📌 Query

```sql
SELECT s.name, c.class_name
FROM students s
CROSS JOIN classes c;
```

🧠 **Used rarely**, but good to know.

---

## 6️⃣ SELF JOIN (Very Common in Postgres)

### ✅ Definition

Joining a table **with itself**.

### Example use case:

* Employee → Manager
* User → Referred by another user

### 📌 Example Query

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m
ON e.manager_id = m.employee_id;
```
Perfect 👍
Below is a **complete, runnable example** so you can **create the table, insert data, and simulate the SELF JOIN** easily in **PostgreSQL**.

---

## 🧱 `employees` Table (Manager Example)

### 📌 Create Table

```sql
CREATE TABLE employees (
  employee_id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  manager_id INT
);
```

> `manager_id` refers to **employee_id of the same table**.

---

### 📌 Insert Sample Data

```sql
INSERT INTO employees (employee_id, name, manager_id) VALUES
(1, 'Rahul', NULL),      -- Top-level manager
(2, 'Anjali', 1),        -- Reports to Rahul
(3, 'Aman', 1),          -- Reports to Rahul
(4, 'Neha', 2);          -- Reports to Anjali
```

---

## 🔁 SELF JOIN Query (Employee → Manager)

```sql
SELECT 
  e.name AS employee,
  m.name AS manager
FROM employees e
LEFT JOIN employees m
ON e.manager_id = m.employee_id;
```

---

## ✅ Result

| employee | manager |
| -------- | ------- |
| Rahul    | NULL    |
| Anjali   | Rahul   |
| Aman     | Rahul   |
| Neha     | Anjali  |

---

## 🧠 What’s Happening (Simple)

* `employees e` → employee role
* `employees m` → manager role
* `manager_id` points to another row’s `employee_id`

---

## 🔑 Interview-Ready Line

> **A SELF JOIN allows a table to reference itself, commonly used to model hierarchical data like employee-manager relationships.**

---


# 🚫 Joins to Avoid in Postgres

| Join          | Why                     |
| ------------- | ----------------------- |
| NATURAL JOIN  | Implicit & risky        |
| USING (col)   | Fine, but less explicit |
| IMPLICIT JOIN | Old syntax              |

---

# 📌 PostgreSQL JOIN Summary (Quick Table)

| Join Type  | Supported | Use Case          |
| ---------- | --------- | ----------------- |
| INNER JOIN | ✅         | Matching data     |
| LEFT JOIN  | ✅         | Optional relation |
| RIGHT JOIN | ✅         | Rarely used       |
| FULL JOIN  | ✅         | Audit / reports   |
| CROSS JOIN | ✅         | Combinations      |
| SELF JOIN  | ✅         | Hierarchies       |


# 👀 VIEW QUERY (Optional but useful)

```sql
CREATE VIEW student_classes AS
SELECT s.name, c.class_name
FROM students s
INNER JOIN classes c
ON s.class_id = c.class_id;
```

```sql
SELECT * FROM student_classes;
```

---

# 🔍 HAVING QUERY

```sql
SELECT class_id, COUNT(*) AS total_students
FROM students
GROUP BY class_id
HAVING COUNT(*) > 1;
```

---

Here is the **simplest and clearest explanation** — no theory overload, only what actually matters 👇

---

# 🔍 WHERE vs HAVING (Very Easy Difference)

### 👉 Main idea

* **WHERE** filters **rows**
* **HAVING** filters **groups**

---

## 1️⃣ WHERE Clause

### ✔ What it does

Filters data **before grouping happens**.

### ✔ Used with

* Normal columns
* Conditions like `=`, `>`, `<`, `LIKE`, etc.

### ❌ Cannot use

* Aggregate functions (`COUNT`, `SUM`, `AVG`, etc.)

---

### Example using our `students` table

👉 Get students from class `101`

```sql
SELECT *
FROM students
WHERE class_id = 101;
```

📌 Output:

| student_id | name  | class_id |
| ---------- | ----- | -------- |
| 1          | Rahul | 101      |
| 3          | Aman  | 101      |

---

## 2️⃣ HAVING Clause

### ✔ What it does

Filters data **after GROUP BY**.

### ✔ Used with

* Aggregate functions (`COUNT`, `SUM`, `AVG`)

### ❌ Cannot work

* Without `GROUP BY` (in most real use cases)

---

### Example

👉 Get classes having **more than 1 student**

```sql
SELECT class_id, COUNT(*) AS total_students
FROM students
GROUP BY class_id
HAVING COUNT(*) > 1;
```

📌 Output:

| class_id | total_students |
| -------- | -------------- |
| 101      | 2              |

---

## 🧠 WHERE vs HAVING — Side-by-Side

| Feature            | WHERE              | HAVING          |
| ------------------ | ------------------ | --------------- |
| Filters            | Rows               | Groups          |
| Works on           | Individual records | Aggregated data |
| Used before        | GROUP BY           | After GROUP BY  |
| Supports COUNT/SUM | ❌ No               | ✅ Yes           |
| Performance        | Faster             | Slower          |

---

## 🔥 Combined Example (MOST IMPORTANT)

👉 First filter rows, then filter groups

```sql
SELECT class_id, COUNT(*) AS total_students
FROM students
WHERE class_id IS NOT NULL
GROUP BY class_id
HAVING COUNT(*) > 1;
```

### Execution order (easy to remember)

1. FROM
2. WHERE
3. GROUP BY
4. HAVING
5. SELECT

---

## 🧩 Real-Life Analogy

* **WHERE** = filter people **before making teams**
* **HAVING** = filter **teams after they are formed**

---

# 📌 Stored Procedures & User Defined Functions in PostgreSQL

PostgreSQL allows us to write **server-side logic** using SQL (and PL/pgSQL) so that logic runs **inside the database** instead of the application.

This helps in:

* Reusability
* Performance
* Security
* Cleaner backend code

---

## 🧱 Sample Table (We’ll use this everywhere)

```sql
CREATE TABLE tech_youtubers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    channel VARCHAR(100),
    tech VARCHAR(50),
    subscribers_millions NUMERIC(4,2),
    active BOOLEAN DEFAULT true
);
```

### Sample Data

```sql
INSERT INTO tech_youtubers (name, channel, tech, subscribers_millions)
VALUES
('Hitesh Choudhary', 'Chai aur Code', 'JavaScript', 1.60),
('Anuj Bhaiya', 'Coding Shuttle', 'DSA', 0.85),
('Akshay Saini', 'Namaste JavaScript', 'JavaScript', 1.20),
('CodeWithHarry', 'CodeWithHarry', 'Full Stack', 5.80),
('Kunal Kushwaha', 'Kunal Kushwaha', 'DSA', 1.00);
```

---

# 🔹 User Defined Functions (UDF)

## ✅ What is a Function?

A **function**:

* Returns **a value**
* Can be used inside `SELECT`, `WHERE`, `JOIN`
* Is mostly used for **calculations & data fetching**

### 🔑 Key Points

* Must return something
* Can be used like built-in functions (`COUNT`, `SUM`)

---

## 🧠 Syntax of Function

```sql
CREATE FUNCTION function_name(parameters)
RETURNS return_type
LANGUAGE plpgsql
AS $$
BEGIN
   -- logic
   RETURN value;
END;
$$;
```

---

## 🧪 Example 1: Count Total YouTubers

```sql
CREATE FUNCTION total_youtubers()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN (SELECT COUNT(*) FROM tech_youtubers);
END;
$$;
```

### ▶ Usage

```sql
SELECT total_youtubers();
```

---

## 🧪 Example 2: Get YouTubers by Tech

```sql
CREATE FUNCTION get_youtubers_by_tech(p_tech VARCHAR)
RETURNS TABLE(name VARCHAR, channel VARCHAR)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT name, channel
    FROM tech_youtubers
    WHERE tech = p_tech;
END;
$$;
```

### ▶ Usage

```sql
SELECT * FROM get_youtubers_by_tech('JavaScript');
```

---

## 🧪 Example 3: Check if Channel is Big or Small

```sql
CREATE FUNCTION channel_category(subs NUMERIC)
RETURNS VARCHAR
LANGUAGE plpgsql
AS $$
BEGIN
    IF subs >= 1 THEN
        RETURN 'Big Channel';
    ELSE
        RETURN 'Growing Channel';
    END IF;
END;
$$;
```

### ▶ Usage

```sql
SELECT name, channel_category(subscribers_millions)
FROM tech_youtubers;
```

---

## 🟢 When to Use Functions?

✔ Calculations
✔ Data transformations
✔ Reusable logic
✔ Inside `SELECT` queries

---

# 🔹 Stored Procedures

## ✅ What is a Stored Procedure?

A **stored procedure**:

* Performs **actions**
* May or may not return data
* Supports **transactions (COMMIT / ROLLBACK)**
* Used for **insert, update, delete, workflows**

👉 Introduced properly in **PostgreSQL 11+**

---

## 🧠 Syntax of Procedure

```sql
CREATE PROCEDURE procedure_name(parameters)
LANGUAGE plpgsql
AS $$
BEGIN
   -- logic
END;
$$;
```

### ▶ Call Procedure

```sql
CALL procedure_name();
```

---

## 🧪 Example 1: Add New YouTuber

```sql
CREATE PROCEDURE add_youtuber(
    p_name VARCHAR,
    p_channel VARCHAR,
    p_tech VARCHAR,
    p_subs NUMERIC
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO tech_youtubers (name, channel, tech, subscribers_millions)
    VALUES (p_name, p_channel, p_tech, p_subs);
END;
$$;
```

### ▶ Usage

```sql
CALL add_youtuber('Tanay Pratap', 'Tanay Pratap', 'Web Development', 0.50);
```

---

## 🧪 Example 2: Deactivate a Channel

```sql
CREATE PROCEDURE deactivate_youtuber(p_channel VARCHAR)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE tech_youtubers
    SET active = false
    WHERE channel = p_channel;
END;
$$;
```

### ▶ Usage

```sql
CALL deactivate_youtuber('Coding Shuttle');
```

---

## 🧪 Example 3: Transaction Handling

```sql
CREATE PROCEDURE safe_delete(p_channel VARCHAR)
LANGUAGE plpgsql
AS $$
BEGIN
    DELETE FROM tech_youtubers WHERE channel = p_channel;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Channel not found';
    END IF;
END;
$$;
```

---

## 🟢 When to Use Procedures?

✔ Insert / Update / Delete
✔ Business workflows
✔ Transactions
✔ Backend logic execution

---

# ⚔️ Functions vs Procedures (Very Important)

| Feature        | Function             | Procedure              |
| -------------- | -------------------- | ---------------------- |
| Returns value  | ✅ Yes                | ❌ Optional             |
| Used in SELECT | ✅ Yes                | ❌ No                   |
| Transactions   | ❌ No                 | ✅ Yes                  |
| Call syntax    | `SELECT`             | `CALL`                 |
| Best for       | Logic & calculations | Operations & workflows |

---

# 🧠 Easy Rule to Remember

> 🔹 **Need a value? → Function**
> 🔹 **Need to do an action? → Procedure**

---

# 🔥 Real-World Use Case Mapping

| Use Case              | Use       |
| --------------------- | --------- |
| Calculate leaderboard | Function  |
| Filter data           | Function  |
| Insert user           | Procedure |
| Deactivate account    | Procedure |
| Payment workflow      | Procedure |

---

# 🧪 Practice Exercises

### 1️⃣ Create a function that returns total subscribers of all YouTubers

```sql
CREATE FUNCTION total_subscribers()
RETURNS NUMERIC
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN (
        SELECT SUM(subscribers_millions)
        FROM tech_youtubers
    );
END;
$$;
```

### 2️⃣ Create a function that returns only active channels
```sql
CREATE FUNCTION get_active_channels()
RETURNS TABLE (
    name VARCHAR,
    channel VARCHAR,
    tech VARCHAR
)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT name, channel, tech
    FROM tech_youtubers
    WHERE active = true;
END;
$$;

SELECT * FROM get_active_channels();

```
### 3️⃣ Create a procedure to update subscriber count
```sql
CREATE PROCEDURE update_subscribers(
    p_channel VARCHAR,
    p_new_subs NUMERIC
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE tech_youtubers
    SET subscribers_millions = p_new_subs
    WHERE channel = p_channel;
END;
$$;

CALL update_subscribers('Chai aur Code', 1.75);
```

### 4️⃣ Create a procedure to mark all DSA channels inactive

```sql
CREATE PROCEDURE deactivate_dsa_channels()
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE tech_youtubers
    SET active = false
    WHERE tech = 'DSA';
END;
$$;