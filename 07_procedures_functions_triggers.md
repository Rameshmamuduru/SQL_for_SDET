# MySQL – Stored Procedures, Functions & Triggers

## 1. Stored Procedures

### What is a Stored Procedure?

A Stored Procedure is a group of SQL statements stored inside the database.

We create it once and execute it whenever required.

**Purpose:** Reuse SQL logic without writing the same queries repeatedly.

### Example 1: Get All Employees

```sql
DELIMITER //

CREATE PROCEDURE GetAllEmployees()
BEGIN
    SELECT * FROM Employees;
END //

DELIMITER ;
```

**Execute the procedure:**

```sql
CALL GetAllEmployees();
```

**Explanation:**

| Statement | Meaning |
|---|---|
| CREATE PROCEDURE | Creates a stored procedure |
| GetAllEmployees() | Procedure name |
| BEGIN | Starts the procedure body |
| SELECT * FROM Employees | SQL statement to execute |
| END | Ends the procedure |
| CALL | Executes the procedure |

### Example 2: Stored Procedure with Input Parameter

Suppose we want to retrieve employees from a particular department.

```sql
DELIMITER //

CREATE PROCEDURE GetEmployeesByDept(
    IN dept_id INT
)
BEGIN
    SELECT *
    FROM Employees
    WHERE DepartmentID = dept_id;
END //

DELIMITER ;
```

**Execute:**

```sql
CALL GetEmployeesByDept(10);
```

This retrieves employees belonging to DepartmentID 10.

### Types of Stored Procedure Parameters

| Parameter | Meaning |
|---|---|
| IN | Receives input from the caller |
| OUT | Sends a value back to the caller |
| INOUT | Receives input and sends an updated value back |

### Example: List Stored Procedures

```sql
SHOW PROCEDURE STATUS
WHERE Db = 'SQL_Practice';
```

### View Procedure Definition

```sql
SHOW CREATE PROCEDURE GetAllEmployees;
```

### Delete a Procedure

```sql
DROP PROCEDURE IF EXISTS GetAllEmployees;
```

---

## 2. Functions

### What is a Function?

A Function is a reusable database program that accepts input, performs an operation, and returns a value.

**Purpose:** Perform calculations or operations and return a result.

**Important:** A function must return a value using the `RETURN` statement.

### Example 1: Calculate Annual Salary

Suppose an employee earns ₹45,000 per month.

We want to calculate their annual salary.

Formula:

```text
Annual Salary = Monthly Salary × 12
```

**Create Function:**

```sql
DELIMITER //

CREATE FUNCTION CalculateAnnualSalary(
    monthly_salary DECIMAL(10,2)
)
RETURNS DECIMAL(12,2)
DETERMINISTIC
BEGIN
    RETURN monthly_salary * 12;
END //

DELIMITER ;
```

**Execute:**

```sql
SELECT CalculateAnnualSalary(45000);
```

Expected output:

```text
540000.00
```

### Understanding the Function Syntax

| Statement | Meaning |
|---|---|
| CREATE FUNCTION | Creates a function |
| CalculateAnnualSalary | Function name |
| monthly_salary | Input parameter |
| DECIMAL(10,2) | Input data type |
| RETURNS DECIMAL(12,2) | Output data type |
| DETERMINISTIC | Declares that the same input produces the same output |
| RETURN | Returns the calculated value |

### What is DECIMAL(10,2)?

- 10 = Maximum total number of digits.
- 2 = Number of digits after the decimal point.

Example:

```text
45000.50
```

### What is DETERMINISTIC?

It means the same input always produces the same output.

Example:

```sql
RETURN monthly_salary * 0.05;
```

| Input | Output |
|---:|---:|
| 50000 | 2500 |
| 50000 | 2500 |
| 40000 | 2000 |

This is deterministic because the calculation always produces the same result for the same input.

`DETERMINISTIC` is a declaration, not a calculation. It is not universally mandatory, but MySQL server configuration can require function characteristics.

### Example 2: Calculate Employee Tax

Suppose we want to calculate 5% tax on an employee's monthly salary.

**Create Function:**

```sql
DELIMITER //

CREATE FUNCTION CalculateEmployeeTax(
    monthly_salary DECIMAL(10,2)
)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    DECLARE tax_amount DECIMAL(10,2);

    SET tax_amount = monthly_salary * 0.05;

    RETURN tax_amount;
END //

DELIMITER ;
```

**Execute:**

```sql
SELECT CalculateEmployeeTax(50000);
```

Expected output:

```text
2500.00
```

### Understanding DECLARE, SET and RETURN

| Statement | Meaning |
|---|---|
| DECLARE | Creates a local variable |
| SET | Assigns a value to a variable |
| RETURN | Sends the result back |

### Use Function with Employees Table

```sql
SELECT
    EmployeeName,
    Salary,
    CalculateEmployeeTax(Salary) AS Tax
FROM Employees;
```

The function calculates 5% tax for every employee.

### List All Functions

```sql
SHOW FUNCTION STATUS
WHERE Db = 'SQL_Practice';
```

### View Function Definition

```sql
SHOW CREATE FUNCTION CalculateEmployeeTax;
```

### Delete a Function

```sql
DROP FUNCTION IF EXISTS CalculateEmployeeTax;
```

---

## 3. Triggers

### What is a Trigger?

A Trigger is a database object that automatically executes when a specified event occurs on a table.

**Purpose:** Perform automatic database operations when INSERT, UPDATE, or DELETE happens.

Unlike a procedure or function, we do not execute a trigger using `CALL` or `SELECT`. MySQL executes it automatically when its triggering event occurs.

### Real-Time Example

Suppose an employee's salary changes.

Before the change:

| EmployeeID | EmployeeName | Salary |
|---:|---|---:|
| 101 | Ramesh | 45000 |

After the change:

| EmployeeID | EmployeeName | Salary |
|---:|---|---:|
| 101 | Ramesh | 47000 |

We want to automatically save the old salary and new salary in the `SalaryAudit` table.

A trigger can do this.

### Types of Triggers

| Trigger | When it executes |
|---|---|
| BEFORE INSERT | Before inserting a record |
| AFTER INSERT | After inserting a record |
| BEFORE UPDATE | Before updating a record |
| AFTER UPDATE | After updating a record |
| BEFORE DELETE | Before deleting a record |
| AFTER DELETE | After deleting a record |

### Understanding OLD and NEW

Triggers can access the old and new row values.

| Keyword | Meaning |
|---|---|
| OLD | Existing row values |
| NEW | New row values |

For example:

```sql
OLD.Salary
```

Returns the employee's previous salary.

```sql
NEW.Salary
```

Returns the employee's updated salary.

**Important:**

- INSERT: Only `NEW` is available.
- UPDATE: Both `OLD` and `NEW` are available.
- DELETE: Only `OLD` is available.

### Example: Create Salary Audit Trigger

We already have these tables:

- Employees
- SalaryAudit

Now create an AFTER UPDATE trigger.

```sql
DELIMITER //

CREATE TRIGGER trg_salary_after_update
AFTER UPDATE ON Employees
FOR EACH ROW
BEGIN

    IF OLD.Salary <> NEW.Salary THEN

        INSERT INTO SalaryAudit
        (
            EmployeeID,
            OldSalary,
            NewSalary,
            ChangedAt
        )
        VALUES
        (
            OLD.EmployeeID,
            OLD.Salary,
            NEW.Salary,
            NOW()
        );

    END IF;

END //

DELIMITER ;
```

### Explanation

| Statement | Meaning |
|---|---|
| CREATE TRIGGER | Creates a trigger |
| trg_salary_after_update | Trigger name |
| AFTER UPDATE | Executes after an update |
| ON Employees | Trigger is attached to Employees table |
| FOR EACH ROW | Executes for each affected row |
| OLD.Salary | Previous salary |
| NEW.Salary | Updated salary |
| INSERT INTO SalaryAudit | Saves salary change history |
| NOW() | Gets current date and time |

### Test the Trigger

Update an employee's salary:

```sql
UPDATE Employees
SET Salary = 47000
WHERE EmployeeID = 101;
```

Now check the audit table:

```sql
SELECT * FROM SalaryAudit;
```

Expected result:

| AuditID | EmployeeID | OldSalary | NewSalary |
|---:|---:|---:|---:|
| 1 | 101 | 45000 | 47000 |

**What happened?**

1. We updated Ramesh's salary.
2. MySQL detected the UPDATE operation.
3. The trigger executed automatically.
4. It captured the old and new salary.
5. It inserted the details into SalaryAudit.

We did not manually insert anything into SalaryAudit.

### List All Triggers

```sql
SHOW TRIGGERS FROM SQL_Practice;
```

### View Trigger Definition

```sql
SHOW CREATE TRIGGER trg_salary_after_update;
```

### Delete a Trigger

```sql
DROP TRIGGER IF EXISTS trg_salary_after_update;
```

---

# 4. Difference Between Stored Procedures, Functions and Triggers

| Feature | Stored Procedure | Function | Trigger |
|---|---|---|---|
| Purpose | Reusable SQL logic | Calculate and return a value | Automatic database operations |
| Creation | CREATE PROCEDURE | CREATE FUNCTION | CREATE TRIGGER |
| Execution | CALL | SELECT or inside SQL expressions | Automatically |
| Input | IN, OUT, INOUT | IN parameters | Uses OLD and NEW row values |
| Return value | Can return result sets and OUT values | Must return one value | No direct return value |
| Trigger event required | No | No | Yes |
| Example | GetAllEmployees() | CalculateAnnualSalary() | Salary audit |

## 5. Real-Time Usage in Applications

| Requirement | MySQL Object |
|---|---|
| Retrieve employee records using reusable SQL logic | Stored Procedure |
| Calculate employee annual salary | Function |
| Calculate tax or bonus | Function |
| Automatically maintain salary history | Trigger |
| Automatically record changes in audit tables | Trigger |
| Execute multiple SQL operations together | Stored Procedure |

## 6. Important Commands – Quick Revision

| Operation | SQL Command |
|---|---|
| Create Procedure | `CREATE PROCEDURE` |
| Execute Procedure | `CALL procedure_name()` |
| List Procedures | `SHOW PROCEDURE STATUS` |
| Delete Procedure | `DROP PROCEDURE` |
| Create Function | `CREATE FUNCTION` |
| Execute Function | `SELECT function_name()` |
| List Functions | `SHOW FUNCTION STATUS` |
