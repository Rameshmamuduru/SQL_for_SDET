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


## **1. Table validation**

**Requirement:** The database must contain an `employees` table.

```
SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: One record should be returned.

## **2. Column validation**

**Requirement:** Employees table must contain EmpID, Name, Email and Salary.

```
SELECT COLUMN_NAME
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: All four columns should exist.

## **3. Data type validation**

**Requirement:** EmpID should be INT and Salary should be DECIMAL.

```
SELECT COLUMN_NAME, DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected:

| Column | Expected data type |
| ------ | ------------------ |
| EmpID  | int                |
| Name   | varchar            |
| Email  | varchar            |
| Salary | decimal            |

## **4. Column size validation**

**Requirement:** Name should support 100 characters.

```
SELECT COLUMN_NAME, COLUMN_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: `varchar(100)`.

## **5. NULL validation**

**Requirement:** EmpID and Name must not accept NULL.

```
SELECT COLUMN_NAME, IS_NULLABLE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected:

| Column | Expected |
| ------ | -------- |
| EmpID  | NO       |
| Name   | NO       |
| Email  | YES      |

## **6. Primary key validation**

**Requirement:** EmpID must be the primary key.

```
SELECT COLUMN_NAME, COLUMN_KEY
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: EmpID should have `PRI` in COLUMN_KEY.

## **7. Foreign key validation**

**Requirement:** Employees table should reference the Departments table.

```
SELECT
    COLUMN_NAME,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees'
AND REFERENCED_TABLE_NAME IS NOT NULL;
```

Expected: The foreign key should reference the correct table and column.

## **8. Unique constraint validation**

**Requirement:** Email must be unique.

```
SELECT COLUMN_NAME, COLUMN_KEY
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: Email should have `UNI` if it has a single-column unique index.

For a complete check, also inspect `INFORMATION_SCHEMA.STATISTICS`, especially for composite unique indexes.

## **9. Default value validation**

**Requirement:** Status should have a default value of `Active`.

```
SELECT COLUMN_NAME, COLUMN_DEFAULT
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: Status should have `Active` as its default.

## **10. Auto-increment validation**

**Requirement:** EmpID should be automatically generated.

```
SELECT COLUMN_NAME, EXTRA
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

