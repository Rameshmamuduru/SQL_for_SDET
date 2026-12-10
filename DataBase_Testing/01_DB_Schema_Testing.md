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


## 2. Column validation metadata columns:
### **Must know**

| **Column**         | **Why should an SDET know it?**                                             |
| ------------------ | --------------------------------------------------------------------------- |
| `COLUMN_NAME`      | Verify required columns exist                                               |
| `TABLE_NAME`       | Verify which table the column belongs to                                    |
| `TABLE_SCHEMA`     | Verify the correct database                                                 |
| `DATA_TYPE`        | Validate data types such as INT, VARCHAR, DECIMAL                           |
| `COLUMN_TYPE`      | Validate complete data type definitions, such as VARCHAR(100), INT UNSIGNED |
| `IS_NULLABLE`      | Verify whether a column allows NULL values                                  |
| `COLUMN_KEY`       | Identify PRI, UNI, and MUL key indicators                                   |
| `COLUMN_DEFAULT`   | Validate default values                                                     |
| `EXTRA`            | Validate AUTO_INCREMENT and other extra column properties                   |
| `ORDINAL_POSITION` | Validate column order                                                       |

### **Good to know**

| **Column**                 | **Why should an SDET know it?**                                         |
| -------------------------- | ----------------------------------------------------------------------- |
| `CHARACTER_MAXIMUM_LENGTH` | Validate maximum character length of string columns                     |
| `CHARACTER_OCTET_LENGTH`   | Understand maximum storage length in bytes for string columns           |
| `NUMERIC_PRECISION`        | Validate total numeric precision                                        |
| `NUMERIC_SCALE`            | Validate digits after the decimal point                                 |
| `CHARACTER_SET_NAME`       | Validate character set of a string column                               |
| `COLLATION_NAME`           | Validate column-level collation                                         |
| `DATETIME_PRECISION`       | Validate fractional seconds precision for TIME, DATETIME, and TIMESTAMP |
| `GENERATION_EXPRESSION`    | Inspect generated column expressions                                    |

### **Basic awareness**

| **Column**       | **Purpose**                                                        |
| ---------------- | ------------------------------------------------------------------ |
| `PRIVILEGES`     | Shows privileges applicable to the column                          |
| `SRS_ID`         | Spatial reference system identifier for applicable spatial columns |
| `COLUMN_COMMENT` | Stores descriptions or comments about a column                     |
| `IS_GENERATED`   | Indicates whether a column is generated                            |
| `SRS_ID`         | Identifies the spatial reference system, where applicable          |


## 3. For Key column usage:
### **Must know**

| **Column**                      | **Why should an SDET know it?**                                                           |
| ------------------------------- | ----------------------------------------------------------------------------------------- |
| `CONSTRAINT_NAME`               | Identify the constraint name (PRIMARY, foreign key name, etc.)                            |
| `TABLE_NAME`                    | Identify the table containing the key                                                     |
| `COLUMN_NAME`                   | Identify which column participates in the key                                             |
| `TABLE_SCHEMA`                  | Verify the database containing the table                                                  |
| `CONSTRAINT_SCHEMA`             | Verify the database where the constraint is defined                                       |
| `ORDINAL_POSITION`              | Validate the position of a column within a composite key                                  |
| `POSITION_IN_UNIQUE_CONSTRAINT` | Identify the corresponding column position in the referenced unique key for a foreign key |

### **Good to know**

| **Column**                | **Why should an SDET know it?**                       |
| ------------------------- | ----------------------------------------------------- |
| `REFERENCED_TABLE_SCHEMA` | Identify the database containing the referenced table |
| `REFERENCED_TABLE_NAME`   | Identify the parent/referenced table                  |
| `REFERENCED_COLUMN_NAME`  | Identify the referenced column                        |
| `TABLE_CATALOG`           | Identify the catalog associated with the table        |
| `CONSTRAINT_CATALOG`      | Identify the catalog associated with the constraint   |

### **Basic awareness**

| **Column**                      | **Purpose**                                                               |
| ------------------------------- | ------------------------------------------------------------------------- |
| `REFERENCED_TABLE_SCHEMA`       | Referenced database name; useful when examining cross-schema foreign keys |
| `POSITION_IN_UNIQUE_CONSTRAINT` | Maps foreign key columns to referenced unique-key column positions        |

### 4. Table constraints:
### **Must know**

| **Column**          | **Why should an SDET know it?**                                           |
| ------------------- | ------------------------------------------------------------------------- |
| `CONSTRAINT_NAME`   | Identify the constraint name (PRIMARY, foreign key name, etc.)            |
| `CONSTRAINT_TYPE`   | Identify the type of constraint (PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK) |
| `TABLE_NAME`        | Identify the table on which the constraint is defined                     |
| `TABLE_SCHEMA`      | Verify the database containing the table                                  |
| `CONSTRAINT_SCHEMA` | Verify the database where the constraint is defined                       |

### **Good to know**

| **Column**           | **Why should an SDET know it?**                                                        |
| -------------------- | -------------------------------------------------------------------------------------- |
| `ENFORCED`           | Check whether a CHECK constraint is enforced by the database (YES/NO, where supported) |
| `TABLE_CATALOG`      | Identify the catalog associated with the table                                         |
| `CONSTRAINT_CATALOG` | Identify the catalog associated with the constraint                                    |

### **Basic awareness**

| **Column** | **Purpose**                                                                               |
| ---------- | ----------------------------------------------------------------------------------------- |
| `NULL`     | Not applicable; `TABLE_CONSTRAINTS` does not have a general-purpose NULL metadata column. |


=========================================================
========================================================

# Complete Database Schema Testing Checklist

Yes. Based on the database schema validation areas we've covered, you have a comprehensive set of core schema-testing activities for an SDET.

There isn't necessarily another mandatory topic after these. However, I want you to understand what you must test in a real-time project and what is conditional.

## Complete Database Schema Testing Checklist

| # | Testing area | What you need to validate | Priority |
|---|---|---|---|
| 1 | Table validation | Required tables, names, types, existence | P1 |
| 2 | Column validation | Required columns, names, order | P1 |
| 3 | Data type validation | INT, VARCHAR, DATE, DECIMAL, etc. | P1 |
| 4 | Column properties | Length, precision, scale, NULL, DEFAULT, AUTO_INCREMENT | P1 |
| 5 | Primary key validation | PK existence, correct columns, uniqueness | P1 |
| 6 | Foreign key validation | Parent-child relationships, FK columns | P1 |
| 7 | UNIQUE and CHECK constraints | Duplicate prevention and valid-value conditions | P1 |
| 8 | Index validation | Index existence, columns, order, type | P1 |
| 9 | Referential action validation | ON DELETE and ON UPDATE behavior | P1 |
| 10 | Schema migration validation | Compare old and new database structures | P1 when migration is involved |

## What Else Should You Validate?

There are some additional areas worth knowing.

| Additional area | What to validate | Priority |
|---|---|---|
| Views | View existence, columns and query definition | P2 |
| Stored procedures | Procedure existence and parameters | P2 |
| Functions | Function existence and return type | P2 |
| Triggers | Trigger existence, event and timing | P2 |
| Database permissions | User privileges and access restrictions | P1 for security-sensitive systems |
| Partitioning | Partition configuration and boundaries | Conditional |

These are database object and security validations. They are related to database testing, but they are not all strictly part of basic table-schema validation.

