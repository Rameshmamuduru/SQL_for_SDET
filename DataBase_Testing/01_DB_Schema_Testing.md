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

## 1.Table Validation Meta Data columns:

### Must know

| Column            | Why should an SDET know it?           |
| ----------------- | ------------------------------------- |
| `TABLE_NAME`      | Verify required tables exist          |
| `TABLE_SCHEMA`    | Verify the correct database           |
| `TABLE_TYPE`      | Identify BASE TABLE vs VIEW           |
| `ENGINE`          | Validate storage engine               |
| `AUTO_INCREMENT`  | Validate auto-increment configuration |
| `TABLE_COLLATION` | Validate character collation          |

### Good to know

| Column          | Why should an SDET know it?       |
| --------------- | --------------------------------- |
| `TABLE_ROWS`    | Understand approximate row counts |
| `DATA_LENGTH`   | Understand table data size        |
| `INDEX_LENGTH`  | Understand index storage size     |
| `ROW_FORMAT`    | Understand how rows are stored    |
| `TABLE_COMMENT` | Understand table descriptions     |

### Basic awareness

| Column           | Purpose                                           |
| ---------------- | ------------------------------------------------- |
| `VERSION`        | Table format version                              |
| `AVG_ROW_LENGTH` | Average row size                                  |
| `CREATE_TIME`    | Table creation timestamp                          |
| `UPDATE_TIME`    | Last update timestamp; may be NULL or unavailable |
| `CREATE_OPTIONS` | Additional table creation options                 |

