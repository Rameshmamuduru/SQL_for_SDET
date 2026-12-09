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
