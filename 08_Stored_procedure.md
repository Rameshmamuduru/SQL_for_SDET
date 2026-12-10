Let's understand how to create **MySQL Stored Procedures using&#x20;**`IN`**,&#x20;**`OUT`**, and&#x20;**`INOUT`**&#x20;parameters** with simple examples.

## **1. IN parameter**

**Definition:** An `IN` parameter is used to pass input values into a stored procedure.

Example: Get employee details using an employee ID.

```
DELIMITER //

CREATE PROCEDURE GetEmployee(IN emp_id INT)
BEGIN
    SELECT *
    FROM employees
    WHERE employeeid = emp_id;
END //

DELIMITER ;
```

**How to execute:**

```
CALL GetEmployee(101);
```

How it works:

1. Pass `101` as input.
2. It is received by `emp_id`.
3. The procedure searches for the employee with that ID.
4. It returns the matching employee record.

## **2. OUT parameter**

**Definition:** An `OUT` parameter is used to return a value from a stored procedure to the caller.

Example: Get the total number of employees.

```
DELIMITER //

CREATE PROCEDURE GetEmployeeCount(OUT total INT)
BEGIN
    SELECT COUNT(*)
    INTO total
    FROM employees;
END //

DELIMITER ;
```

**How to execute:**

```
CALL GetEmployeeCount(@emp_total);

SELECT @emp_total;
```

How it works:

1. `@emp_total` is a MySQL session variable.
2. The procedure calculates the employee count.
3. The result is stored in `total`.
4. The value is returned to `@emp_total`.

## **3. INOUT parameter**

**Definition:** An `INOUT` parameter is used to receive an input value, modify it, and return the updated value.

Example: Add 100 to the given salary.

```
DELIMITER //

CREATE PROCEDURE IncreaseSalary(INOUT salary_amount DECIMAL(10,2))
BEGIN
    SET salary_amount = salary_amount + 100;
END //

DELIMITER ;
```

**How to execute:**

```
SET @salary = 5000;

CALL IncreaseSalary(@salary);

SELECT @salary;
```

Expected output

```
5100.00
```

How it works:

1. Pass `5000` as input.
2. Procedure receives it in `salary_amount`.
3. Adds `100`.
4. Returns the updated value (`5100`).

## **4. Difference between IN, OUT and INOUT**

| Parameter | Input | Output | Purpose                          |
| --------- | ----- | ------ | -------------------------------- |
| `IN`      | Yes   | No     | Pass data into procedure         |
| `OUT`     | No    | Yes    | Return data from procedure       |
| `INOUT`   | Yes   | Yes    | Receive and return modified data |

**Easy way to remember:**

- `IN` = Give data.
- `OUT` = Get data.
- `INOUT` = Give data and get updated data.

## **5. Real-time database testing examples**

| Scenario                          | Parameter |
| --------------------------------- | --------- |
| Search employee using employee ID | `IN`      |
| Get total employee count          | `OUT`     |
| Calculate updated salary          | `INOUT`   |
| Get order details using order ID  | `IN`      |
| Return total order amount         | `OUT`     |

## **Practice question**

Which parameter would you use if you want to pass an `employee_id` into a stored procedure and retrieve the matching employee details?

IN

OUT

INOUT

Submit answer


In MySQL stored procedures, we handle exceptions using **DECLARE HANDLER**.

A handler tells MySQL what action to perform when an error or specific condition occurs during procedure execution.

## **1. Types of exception handlers**

MySQL supports three main handler actions:

| Handler  | Meaning                                                            |
| -------- | ------------------------------------------------------------------ |
| CONTINUE | Handles the error and continues execution with the next statement. |
| EXIT     | Handles the error and exits the current BEGIN...END block.         |
| UNDO     | Not supported in MySQL.                                            |

## **2. Types of conditions**

| Condition    | Meaning                                    |
| ------------ | ------------------------------------------ |
| SQLEXCEPTION | Handles SQL errors.                        |
| SQLWARNING   | Handles SQL warnings.                      |
| NOT FOUND    | Handles situations where no data is found. |

## **3. Example – EXIT handler**

Suppose we have an `employees` table.

```
DELIMITER //

CREATE PROCEDURE GetEmployee(IN emp_id INT)
BEGIN

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        SELECT 'An error occurred' AS ErrorMessage;
    END;

    SELECT *
    FROM employees
    WHERE employeeid = emp_id;

END //

DELIMITER ;
```

Execute:

```
CALL GetEmployee(101);
```

If a SQL exception occurs, the handler executes and the procedure exits.

## **4. Example – CONTINUE handler**

```
DELIMITER //

CREATE PROCEDURE TestHandler()
BEGIN

    DECLARE CONTINUE HANDLER FOR SQLEXCEPTION
    BEGIN
        SELECT 'Error occurred' AS Message;
    END;

    INSERT INTO employees(employeeid)
    VALUES (101);

    SELECT 'Procedure execution continued' AS Message;

END //

DELIMITER ;
```

If the INSERT fails, the handler executes, and MySQL continues with the next statement.

## **5. Example – NOT FOUND handler**

This is commonly used with cursors and SELECT INTO statements.

```
DECLARE CONTINUE HANDLER FOR NOT FOUND
SET finished = TRUE;
```

It handles situations where the query does not find a matching row.

## **6. What should an SDET test?**

These are important stored procedure exception-handling test scenarios.

| Test scenario         | Expected result                 |
| --------------------- | ------------------------------- |
| Valid input           | Procedure executes successfully |
| Invalid input         | Appropriate error handling      |
| NULL input            | NULL handled correctly          |
| Duplicate record      | Duplicate error handled         |
| Foreign key violation | Constraint error handled        |
| NOT FOUND             | No-data condition handled       |
| SQL exception         | Correct handler executes        |
| EXIT handler          | Procedure exits as expected     |
| CONTINUE handler      | Execution continues as expected |

## **7. Important: How to test exceptions**

As an SDET, don't just verify that the procedure executes.

Verify:

1. Whether the correct exception is captured.
2. Whether the correct error message is returned.
3. Whether execution continues or exits as expected.
4. Whether incorrect data was inserted or updated.
5. Whether transaction rollback happens when required.

**Remember:**

- `DECLARE HANDLER` → Handles exceptions.
- `EXIT` → Exits the block.
- `CONTINUE` → Continues execution.
- `SQLEXCEPTION` → Handles SQL errors.
- `NOT FOUND` → Handles missing data.

**Next important topic:** `SIGNAL` and `RESIGNAL` – how stored procedures generate and rethrow custom errors.
