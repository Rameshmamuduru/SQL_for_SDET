## Data Manipilation language:

Insert, update, and delete records stored inside database tables.

# MySQL DML – Complete Practice Notes

## 1. What is DML?

**DML (Data Manipulation Language)** is used to insert, modify, and delete records inside database tables.

### DML Commands

| Command | Purpose |
|---|---|
| `INSERT` | Add new records |
| `UPDATE` | Modify existing records |
| `DELETE` | Remove records |

**Practice Database:** `QA_Practice`

**Practice Table:** `Employees`

---

# 2. INSERT Statement

## What is INSERT?

`INSERT` is used to add new records into an existing table.

### 2.1 Insert a Single Record

**Syntax:**

```sql
INSERT INTO table_name
VALUES (value1, value2, value3, ...);
```

**Example:**

```sql
INSERT INTO Employees
VALUES (101, 'Ramesh', 25, 'Male', 35000.00, 'Testing');
```

### 2.2 Insert Multiple Records

We can insert multiple records using a single INSERT statement.

```sql
INSERT INTO Employees
VALUES
(102, 'Rahul', 26, 'Male', 40000.00, 'Development'),
(103, 'Priya', 24, 'Female', 38000.00, 'Testing'),
(104, 'Sneha', 27, 'Female', 45000.00, 'HR');
```

### 2.3 Insert Records into Specific Columns

We can insert values into selected columns by specifying their names.

```sql
INSERT INTO Employees
(EmployeeID, EmployeeName, Salary, Department)
VALUES
(105, 'Arun', 42000.00, 'Support');
```

**Remember:**
- The number of columns must match the number of values.
- Values must follow the specified column order.
- String values should be enclosed in single quotes.
- Columns not included in the statement need an appropriate default or must allow `NULL`.

---

# 3. UPDATE Statement

## What is UPDATE?

`UPDATE` is used to modify existing records in a table.

### 3.1 Update a Single Column

```sql
UPDATE Employees
SET Salary = 45000
WHERE EmployeeID = 101;
```

### 3.2 Update Multiple Columns

```sql
UPDATE Employees
SET Salary = 50000,
    Department = 'Automation'
WHERE EmployeeID = 101;
```

### 3.3 Update Records Based on a Condition

Update the department of all employees working in Testing.

```sql
UPDATE Employees
SET Department = 'Automation'
WHERE Department = 'Testing';
```

### 3.4 Update All Records

If we do not specify a WHERE condition, all records will be updated.

```sql
UPDATE Employees
SET Salary = 40000;
```

**Warning:** This updates every employee's salary.

### 3.5 Update Using Arithmetic Operations

Increase every employee's salary by 10%.

```sql
UPDATE Employees
SET Salary = Salary + (Salary * 0.10);
```

### 3.6 Update Using Multiple Conditions (AND)

Update employees who work in Testing and are older than 25.

```sql
UPDATE Employees
SET Salary = 55000
WHERE Department = 'Testing'
AND Age > 25;
```

**Remember:**
- `SET` specifies the new value.
- `WHERE` identifies which records to update.
- Without `WHERE`, all records are updated.
- Use `AND` when all specified conditions must be true.

---

# 4. DELETE Statement

## What is DELETE?

`DELETE` is used to remove existing records from a table.

### 4.1 Delete a Single Record

```sql
DELETE FROM Employees
WHERE EmployeeID = 102;
```

### 4.2 Delete Records Based on a Condition

Delete all employees working in Testing.

```sql
DELETE FROM Employees
WHERE Department = 'Testing';
```

### 4.3 Delete Using Multiple Conditions (AND)

Delete employees working in Testing whose age is greater than 25.

```sql
DELETE FROM Employees
WHERE Department = 'Testing'
AND Age > 25;
```

### 4.4 Delete Using OR

Delete employees working in HR or Support.

```sql
DELETE FROM Employees
WHERE Department = 'HR'
OR Department = 'Support';
```

### 4.5 Delete Using IN

Delete employees working in Testing, HR, or Support.

```sql
DELETE FROM Employees
WHERE Department IN ('Testing', 'HR', 'Support');
```

### 4.6 Delete Using BETWEEN

Delete employees whose salary is between 30000 and 50000.

```sql
DELETE FROM Employees
WHERE Salary BETWEEN 30000 AND 50000;
```

**Note:** `BETWEEN` includes both boundary values (30000 and 50000).

### 4.7 Delete Using Multiple IDs

```sql
DELETE FROM Employees
WHERE EmployeeID IN (101, 103, 105);
```

### 4.8 Delete All Records

```sql
DELETE FROM Employees;
```

**Warning:** This deletes every record in the table but keeps the table structure.

---

# 5. DELETE vs TRUNCATE vs DROP

These three commands are different.

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Category | DML | DDL | DDL |
| Removes records | Yes | Yes | Yes |
| Removes table structure | No | No | Yes |
| Supports WHERE | Yes | No | No |
| Can remove selected records | Yes | No | No |
| Resets AUTO_INCREMENT | No, generally | Yes | Table is removed |
| Table remains available | Yes | Yes | No |

### DELETE

```sql
DELETE FROM Employees
WHERE EmployeeID = 101;
```

Removes selected records.

### TRUNCATE

```sql
TRUNCATE TABLE Employees;
```

Removes all records but keeps the table structure.

### DROP

```sql
DROP TABLE Employees;
```

Removes the complete table, including its structure and records.

---

