Now that you have covered **Database Schema Testing**, let's move to the next area:

# **Stored Procedure Testing (SDET)**

## **1. What is Stored Procedure Testing?**

Stored Procedure Testing verifies whether a stored procedure executes correctly, processes input parameters, applies business logic, modifies database records when required, and returns the expected output.

As an SDET, your responsibility is to verify that the stored procedure behaves according to the business requirements.

## **2. Mandatory Stored Procedure Testing Scenarios**

These are the important scenarios you should cover in real-time projects.

| #  | Testing area                  | Mandatory test scenarios                                            | Priority |
| -- | ----------------------------- | ------------------------------------------------------------------- | -------- |
| 1  | Procedure existence           | Verify required stored procedures exist                             | High     |
| 2  | Procedure execution           | Verify procedure executes successfully                              | High     |
| 3  | IN parameter validation       | Pass valid input values                                             | High     |
| 4  | IN parameter validation       | Pass invalid input values                                           | High     |
| 5  | IN parameter validation       | Pass NULL values                                                    | High     |
| 6  | IN parameter validation       | Pass boundary values (minimum/maximum)                              | High     |
| 7  | OUT parameter validation      | Verify returned output values                                       | High     |
| 8  | INOUT parameter validation    | Verify input is modified correctly                                  | High     |
| 9  | Business logic validation     | Verify calculations and business rules                              | High     |
| 10 | Data retrieval validation     | Verify correct records are returned                                 | High     |
| 11 | Data modification validation  | Verify INSERT, UPDATE and DELETE operations                         | High     |
| 12 | Data integrity validation     | Verify primary key, foreign key and unique constraints remain valid | High     |
| 13 | Transaction validation        | Verify COMMIT and ROLLBACK behavior                                 | High     |
| 14 | Error handling                | Verify expected error messages and exception handling               | High     |
| 15 | Duplicate data validation     | Verify duplicate records are handled correctly                      | High     |
| 16 | Multiple execution validation | Verify repeated execution produces correct results                  | Medium   |
| 17 | Permission validation         | Verify authorized and unauthorized execution                        | Medium   |
| 18 | Performance validation        | Verify execution time with expected data volumes                    | Medium   |

## **3. Which database objects and commands help us?**

| Object / Command                | Purpose                                           |
| ------------------------------- | ------------------------------------------------- |
| `INFORMATION_SCHEMA.ROUTINES`   | Verify procedure existence and metadata           |
| `INFORMATION_SCHEMA.PARAMETERS` | Inspect procedure parameters                      |
| `SHOW CREATE PROCEDURE`         | View stored procedure definition                  |
| `CALL`                          | Execute a stored procedure                        |
| `SELECT`                        | Validate returned or stored data                  |
| `START TRANSACTION`             | Start a transaction                               |
| `COMMIT`                        | Save transaction changes                          |
| `ROLLBACK`                      | Undo transaction changes                          |
| `GET DIAGNOSTICS`               | Retrieve error information inside stored programs |

## **4. Mandatory test scenarios with SQL examples**

Let's understand how these scenarios are tested.

### **1. Procedure existence validation**

Verify whether the required stored procedure exists.

```
SELECT
    ROUTINE_NAME,
    ROUTINE_TYPE,
    DATA_TYPE
FROM INFORMATION_SCHEMA.ROUTINES
WHERE ROUTINE_SCHEMA = DATABASE()
AND ROUTINE_NAME = 'GetEmployeeDetails';
```

Expected result: One record with `ROUTINE_TYPE = 'PROCEDURE'`.

### **2. Procedure execution validation**

```
CALL GetEmployeeDetails(101);
```

Expected result: Procedure should execute successfully and return the expected employee details.

### **3. IN parameter validation**

Test different input values.

| Test data                | Expected result                  |
| ------------------------ | -------------------------------- |
| Existing employee ID     | Return employee details          |
| Non-existing employee ID | Return no records                |
| NULL                     | Follow specified NULL handling   |
| Zero                     | Follow specified business rule   |
| Negative ID              | Follow specified validation rule |

### **4. OUT parameter validation**

Suppose a procedure returns the total employee count.

```
CALL GetEmployeeCount(@total);

SELECT @total;
```

Expected result: Returned count should match the actual employee count.

```
SELECT COUNT(*) FROM employees;
```

### **5. INOUT parameter validation**

Suppose a procedure increases a salary by 100.

```
SET @salary = 5000;

CALL IncreaseSalary(@salary);

SELECT @salary;
```

Expected result:

```
5100
```

### **6. Business logic validation**

Suppose a procedure calculates an employee's annual salary.

Expected formula:

`Annual Salary = Monthly Salary * 12`

Validate the returned value against an independent calculation.

### **7. Data modification validation**

Suppose a stored procedure updates employee salary.

After execution:

```
SELECT employeeid, salary
FROM employees
WHERE employeeid = 101;
```

Expected result: Salary should match the expected updated value.

### **8. Transaction validation**

Verify whether the procedure correctly handles transaction success and failure.

Important scenarios:

- Successful execution should save changes when the design requires it.
- Failed execution should roll back changes when the design requires it.
- Partial updates should not remain when an atomic transaction is required.

### **9. Error handling validation**

Verify how the procedure behaves when:

- Invalid input is provided.
- Required data is missing.
- Duplicate data is inserted.
- A referenced parent record does not exist.
- An unexpected database error occurs.

Expected errors and handling should match the technical specification.

## **5. Real-time SDET execution workflow**

1. Collect stored procedure requirements.
2. Understand IN, OUT and INOUT parameters.
3. Review the stored procedure implementation.
4. Identify business rules and expected results.
5. Prepare positive, negative and boundary test cases.
6. Prepare test data.
7. Execute stored procedures.
8. Validate output and database changes.
9. Record execution results and report defects.

## **6. What should you prioritize?**

| Priority        | Topics                                                                          |
| --------------- | ------------------------------------------------------------------------------- |
| Must know       | Procedure existence, execution, IN/OUT/INOUT, business logic, output validation |
| Must know       | INSERT/UPDATE/DELETE validation, error handling, data integrity                 |
| Good to know    | Transactions, duplicate handling, permissions                                   |
| Basic awareness | Performance testing, concurrent execution, advanced exception handling          |

## **7. Let's practice in your MySQL database**

We will follow the same approach as schema testing: one scenario at a time, with practical SQL queries.

**Stored Procedure Testing – Practice sequence**

Level 1 – Procedure existence validation

Level 2 – Procedure execution validation

Level 3 – IN, OUT and INOUT parameter testing

Level 4 – Business logic and data validation

Level 5 – Error handling and transaction testing

Start practice

**My recommendation:** Start with Level 1. First learn how to identify and inspect existing stored procedures before testing their functionality.
