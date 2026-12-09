## Schema Testing:
this means testing the complete structure of the tables, stored procedures and on any other DB compenents

**INFORMATION_SCHEMA.COLUMNS** -- this is the main keyword/system be used to inspect/validate the structure of Database.

```SQL
SELECT COLUMN_NAME
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';

        //(or)//

SELECT COLUMN_NAME
FROM INFORMATION_SCHEMA.COLUMNS
AND TABLE_NAME = 'employees';
```

## **Most important DB schema testing scenarios**

| #  | Test Scenario                | SQL Query / Metadata Table                            | What to Validate                               | Priority |
| -- | ---------------------------- | ----------------------------------------------------- | ---------------------------------------------- | -------- |
| 1  | Table validation             | `INFORMATION_SCHEMA.TABLES`                           | Required tables exist                          | High     |
| 2  | Column validation            | `INFORMATION_SCHEMA.COLUMNS`                          | Required columns exist                         | High     |
| 3  | Data type validation         | `INFORMATION_SCHEMA.COLUMNS`                          | INT, VARCHAR, DECIMAL, DATE, etc.              | High     |
| 4  | Column size validation       | `INFORMATION_SCHEMA.COLUMNS`                          | VARCHAR(100), DECIMAL(10,2), etc.              | High     |
| 5  | NULL validation              | `INFORMATION_SCHEMA.COLUMNS`                          | Mandatory columns should be NOT NULL           | High     |
| 6  | Primary key validation       | `INFORMATION_SCHEMA.KEY_COLUMN_USAGE`                 | Correct primary key is defined                 | High     |
| 7  | Foreign key validation       | `INFORMATION_SCHEMA.KEY_COLUMN_USAGE`                 | Correct relationships between tables           | High     |
| 8  | Unique constraint validation | `INFORMATION_SCHEMA.TABLE_CONSTRAINTS` / `STATISTICS` | Duplicate values are restricted where required | High     |
| 9  | Default value validation     | `INFORMATION_SCHEMA.COLUMNS`                          | Correct default values are configured          | Medium   |
| 10 | Auto-increment validation    | `INFORMATION_SCHEMA.COLUMNS`                          | ID is generated automatically where required   | Medium   |


For the 10 DB schema testing scenarios, MySQL provides built-in metadata tables and SQL functions that help us validate the database structure.

Here is the reference table.

## **DB Schema Testing – Built-in methods and functions**

| #  | Test Scenario                | Built-in metadata table                              | Important columns / functions                                                   |
| -- | ---------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1  | Table validation             | `INFORMATION_SCHEMA.TABLES`                          | `TABLE_NAME`, `TABLE_SCHEMA`, `TABLE_TYPE`, `DATABASE()`                        |
| 2  | Column validation            | `INFORMATION_SCHEMA.COLUMNS`                         | `COLUMN_NAME`, `TABLE_NAME`, `ORDINAL_POSITION`                                 |
| 3  | Data type validation         | `INFORMATION_SCHEMA.COLUMNS`                         | `DATA_TYPE`, `COLUMN_TYPE`                                                      |
| 4  | Column size validation       | `INFORMATION_SCHEMA.COLUMNS`                         | `COLUMN_TYPE`, `CHARACTER_MAXIMUM_LENGTH`, `NUMERIC_PRECISION`, `NUMERIC_SCALE` |
| 5  | NULL validation              | `INFORMATION_SCHEMA.COLUMNS`                         | `IS_NULLABLE`                                                                   |
| 6  | Primary key validation       | `INFORMATION_SCHEMA.KEY_COLUMN_USAGE`                | `CONSTRAINT_NAME`, `COLUMN_NAME`                                                |
| 7  | Foreign key validation       | `INFORMATION_SCHEMA.KEY_COLUMN_USAGE`                | `REFERENCED_TABLE_NAME`, `REFERENCED_COLUMN_NAME`                               |
| 8  | Unique constraint validation | `INFORMATION_SCHEMA.TABLE_CONSTRAINTS`, `STATISTICS` | `CONSTRAINT_TYPE`, `INDEX_NAME`, `NON_UNIQUE`                                   |
| 9  | Default value validation     | `INFORMATION_SCHEMA.COLUMNS`                         | `COLUMN_DEFAULT`                                                                |
| 10 | Auto-increment validation    | `INFORMATION_SCHEMA.COLUMNS`                         | `EXTRA`                                                                         |

## **1. Other useful MySQL built-in functions**

These functions can help with schema validation and result checking.

| Function     | Purpose                         | Example                                       |
| ------------ | ------------------------------- | --------------------------------------------- |
| `DATABASE()` | Get currently selected database | `SELECT DATABASE();`                          |
| `COUNT()`    | Count rows or columns           | `SELECT COUNT(*) FROM employees;`             |
| `UPPER()`    | Convert text to uppercase       | `SELECT UPPER('employees');`                  |
| `LOWER()`    | Convert text to lowercase       | `SELECT LOWER('EMPLOYEES');`                  |
| `CONCAT()`   | Combine text values             | `SELECT CONCAT('company','_db');`             |
| `IFNULL()`   | Replace NULL with another value | `SELECT IFNULL(COLUMN_DEFAULT,'No Default');` |
| `COALESCE()` | Return first non-NULL value     | `SELECT COALESCE(NULL,'Active');`             |

## **2. Built-in MySQL commands for schema inspection**

| Command                               | Purpose                                   |
| ------------------------------------- | ----------------------------------------- |
| `SHOW DATABASES;`                     | Display databases                         |
| `SHOW TABLES;`                        | Display tables in selected database       |
| `SHOW FULL TABLES;`                   | Display tables and views                  |
| `DESCRIBE employees;`                 | Display table column structure            |
| `SHOW COLUMNS FROM employees;`        | Display column details                    |
| `SHOW CREATE TABLE employees;`        | Display complete table creation statement |
| `SHOW INDEX FROM employees;`          | Display index information                 |
| `SHOW CREATE VIEW employee_view;`     | Display view definition                   |
| `SHOW CREATE PROCEDURE get_employee;` | Display procedure definition              |
| `SHOW CREATE FUNCTION get_salary;`    | Display function definition               |
| `SHOW TRIGGERS;`                      | Display triggers in selected database     |

## **3. What should you prioritize?**

| Priority        | What to learn                                              |
| --------------- | ---------------------------------------------------------- |
| Must learn      | `INFORMATION_SCHEMA.TABLES`, `COLUMNS`                     |
| Must learn      | `KEY_COLUMN_USAGE`, `STATISTICS`                           |
| Must learn      | `TABLE_CONSTRAINTS`                                        |
| Must learn      | `DATABASE()`, `COUNT()`                                    |
| Useful commands | `DESCRIBE`, `SHOW CREATE TABLE`, `SHOW INDEX`              |
| Additional      | `REFERENTIAL_CONSTRAINTS`, `VIEWS`, `ROUTINES`, `TRIGGERS` |

**Important distinction:**

- `INFORMATION_SCHEMA.TABLES` → Metadata table.
- `COLUMN_NAME` → Metadata column.
- `DATABASE()` → Built-in MySQL function.
- `COUNT()` → Aggregate function.
- `DESCRIBE` → MySQL command.

For your database testing, focus on metadata tables first. They are especially useful when you later automate schema validation using Java, JDBC and TestNG.
