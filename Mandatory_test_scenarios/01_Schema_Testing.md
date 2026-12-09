Before moving to stored procedure functional testing, you should cover **Database Schema Testing** first.

As an SDET, schema testing verifies whether the database structure matches the requirements and technical design.

You don't need to validate every metadata column in every project. Focus on the following mandatory scenarios.

# **1. Mandatory Database Schema Testing Scenarios**

| #  | Testing area                 | Mandatory test scenarios                                          | Priority |
| -- | ---------------------------- | ----------------------------------------------------------------- | -------- |
| 1  | Table validation             | Verify required tables exist                                      | High     |
| 2  | Table validation             | Verify unexpected or duplicate table definitions are not present  | Medium   |
| 3  | Column validation            | Verify all required columns exist                                 | High     |
| 4  | Column validation            | Verify column names are correct                                   | High     |
| 5  | Data type validation         | Verify column data types (`INT`, `VARCHAR`, `DECIMAL`, etc.)      | High     |
| 6  | Column size validation       | Verify `VARCHAR` length and `DECIMAL` precision/scale             | High     |
| 7  | NULL validation              | Verify required columns have `NOT NULL`                           | High     |
| 8  | Default value validation     | Verify default values are correctly configured                    | High     |
| 9  | Primary key validation       | Verify primary key exists on the correct column                   | High     |
| 10 | Foreign key validation       | Verify foreign keys reference the correct parent table and column | High     |
| 11 | Unique constraint validation | Verify unique constraints exist on required columns               | High     |
| 12 | Check constraint validation  | Verify required CHECK constraints exist and are enforced          | High     |
| 13 | Index validation             | Verify required indexes exist on the correct columns              | High     |
| 14 | Auto-increment validation    | Verify auto-increment is configured on the correct column         | High     |
| 15 | Column order validation      | Verify column positions when the design requires a specific order | Medium   |
| 16 | Referential rule validation  | Verify `ON DELETE` and `ON UPDATE` rules                          | High     |
| 17 | Table engine validation      | Verify the expected storage engine, such as InnoDB                | Medium   |
| 18 | View validation              | Verify required views exist and their definitions are correct     | Medium   |

# **2. Which INFORMATION_SCHEMA tables help us?**

These are the important metadata tables to learn for schema testing.

| INFORMATION_SCHEMA table  | What we validate                                              |
| ------------------------- | ------------------------------------------------------------- |
| `TABLES`                  | Table existence, engine, table type                           |
| `COLUMNS`                 | Column names, data types, length, NULL, defaults              |
| `TABLE_CONSTRAINTS`       | Primary key, foreign key, unique, check constraints           |
| `KEY_COLUMN_USAGE`        | Columns participating in key constraints and FK relationships |
| `STATISTICS`              | Index names, indexed columns, uniqueness                      |
| `REFERENTIAL_CONSTRAINTS` | Foreign key update/delete rules                               |
| `VIEWS`                   | View definitions                                              |

# **3. Mandatory test scenarios with SQL queries**

Here are the most important practical validations.

### **1. Table existence validation**

```
SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: One record should be returned.

### **2. Column existence validation**

```
SELECT COLUMN_NAME
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: All required columns should exist.

### **3. Data type validation**

```
SELECT COLUMN_NAME, DATA_TYPE, COLUMN_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: Column data types should match the database design.

### **4. NULL constraint validation**

```
SELECT COLUMN_NAME, IS_NULLABLE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = DATABASE()
AND TABLE_NAME = 'employees';
```

Expected: Mandatory columns should have `IS_NULLABLE = 'NO'`.

### **5. Primary and foreign key validation**

```
SELECT
    CONSTRAINT_NAME,
    CONSTRAINT_TYPE,
    TABLE_NAME
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE TABLE_SCHEMA = DATABASE();
```

Expected: Required constraints should exist with the correct types.

### **6. Index validation**

```
SELECT
    TABLE_NAME,
    INDEX_NAME,
    COLUMN_NAME,
    NON_UNIQUE
FROM INFORMATION_SCHEMA.STATISTICS
WHERE TABLE_SCHEMA = DATABASE();
```

Expected: Required indexes should exist on the correct columns.

### **7. Foreign key rule validation**

```
SELECT
    CONSTRAINT_NAME,
    TABLE_NAME,
    REFERENCED_TABLE_NAME,
    UPDATE_RULE,
    DELETE_RULE
FROM INFORMATION_SCHEMA.REFERENTIAL_CONSTRAINTS
WHERE CONSTRAINT_SCHEMA = DATABASE();
```

Expected: `ON UPDATE` and `ON DELETE` rules should match the design.

# **4. What should you prioritize as an SDET?**

**Recommended learning and practice order**

1. **Table validation**

   `INFORMATION_SCHEMA.TABLES`
2. **Column validation**

   `INFORMATION_SCHEMA.COLUMNS`
3. **Primary and foreign key validation**

   `TABLE_CONSTRAINTS` + `KEY_COLUMN_USAGE`
4. **Unique and CHECK constraint validation**

   `TABLE_CONSTRAINTS`
5. **Index validation**

   `INFORMATION_SCHEMA.STATISTICS`
6. **Foreign key rule validation**

   `REFERENTIAL_CONSTRAINTS`
7. **Default, auto-increment and column properties**

   `INFORMATION_SCHEMA.COLUMNS` + `TABLES`

# **5. How schema testing is maintained in real-time projects**

Usually, the SDET gets the expected database structure from the database design document or technical specification.

Then the SDET compares:

| Expected (Database design)   | Actual (Database)            |
| ---------------------------- | ---------------------------- |
| `employee_id INT`            | `employee_id INT`            |
| Primary key on `employee_id` | Primary key on `employee_id` |
| `employee_name VARCHAR(100)` | `employee_name VARCHAR(50)`  |
| `salary DECIMAL(10,2)`       | `salary DECIMAL(10,2)`       |
| `department_id` FK           | FK exists                    |

In this example, `employee_name` has a schema defect because the actual length is 50 instead of the required 100.

**Important:** Schema testing checks the database structure. Functional database testing checks whether the database operations and business logic work correctly.

My recommendation is to complete these schema validation scenarios before moving to stored procedure functional testing. We can practice each scenario against your existing `sql_practice` database, one at a time.
