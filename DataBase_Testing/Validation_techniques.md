
## **1. JDBC validation techniques**

| Technique            | What to validate                              | Example                        |
| -------------------- | --------------------------------------------- | ------------------------------ |
| `ResultSet`          | Actual column values                          | `rs.getString("employeename")` |
| `ResultSetMetaData`  | Column names, count, data types               | `rsmd.getColumnCount()`        |
| `DatabaseMetaData`   | Table and database information                | `dbmd.getTables()`             |
| `ParameterMetaData`  | Query parameter information                   | `pmd.getParameterCount()`      |
| `rs.wasNull()`       | Whether the last retrieved value was SQL NULL | `rs.wasNull()`                 |
| `rs.getRow()`        | Current row position                          | `rs.getRow()`                  |
| `rs.isBeforeFirst()` | Whether cursor is before the first row        | `rs.isBeforeFirst()`           |
| `rs.isAfterLast()`   | Whether cursor is after the last row          | `rs.isAfterLast()`             |

## **3. Complete database validation checklist for an SDET**

| #  | Validation area             | What to validate            |
| -- | --------------------------- | --------------------------- |
| 1  | Record existence            | Record exists or not        |
| 2  | Record count                | Expected number of records  |
| 3  | Column validation           | Column count and names      |
| 4  | Data type validation        | INT, VARCHAR, DECIMAL, DATE |
| 5  | NULL validation             | NULL and NOT NULL           |
| 6  | Duplicate validation        | Duplicate records           |
| 7  | Data comparison             | Expected vs actual values   |
| 8  | Range validation            | Minimum and maximum values  |
| 9  | Sorting validation          | ASC and DESC order          |
| 10 | Aggregate validation        | COUNT, SUM, AVG, MIN, MAX   |
| 11 | Relationship validation     | Parent-child records        |
| 12 | Stored function validation  | Function return values      |
| 13 | Stored procedure validation | IN, OUT and INOUT results   |

**Important distinction:** `ResultSetMetaData` and `rs.wasNull()` are JDBC features. Record-count, duplicate, range and data-comparison validations are testing techniques that you implement using JDBC and TestNG.

For your database automation framework, I recommend mastering these validation techniques before moving to advanced JDBC features.
