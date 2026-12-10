# **Real-time Stored Procedure Testing Scenarios – MySQL**

As an SDET, you should test stored procedures from three perspectives:

1. **Functional testing** – Does the procedure perform the expected operation?
2. **Negative testing** – Does it handle invalid inputs and errors correctly?
3. **Database validation** – Does it correctly insert, update, delete, and retrieve database records?

Below are the practical scenarios used in real-time database/API testing projects.

Let's use an employee management application as our example.

## **1. Stored procedure testing – Complete scenario checklist**

### **A. Procedure existence and execution**

| # | Test scenario                          | Expected result                 | Priority |
| - | -------------------------------------- | ------------------------------- | -------- |
| 1 | Verify required procedure exists       | Procedure should exist          | P1       |
| 2 | Execute procedure with valid inputs    | Executes successfully           | P1       |
| 3 | Execute procedure with invalid inputs  | Handles invalid input correctly | P1       |
| 4 | Execute procedure with NULL inputs     | Handles NULL correctly          | P1       |
| 5 | Execute procedure with minimum values  | Accepts/rejects as specified    | P1       |
| 6 | Execute procedure with maximum values  | Accepts/rejects as specified    | P1       |
| 7 | Execute procedure with boundary values | Follows business rules          | P1       |
| 8 | Execute procedure multiple times       | Consistent behavior             | P2       |

### **B. IN parameter validation**

| #  | Test scenario                            | Expected result                              | Priority |
| -- | ---------------------------------------- | -------------------------------------------- | -------- |
| 9  | Pass valid employee ID                   | Correct employee processed                   | P1       |
| 10 | Pass non-existing employee ID            | No incorrect record returned                 | P1       |
| 11 | Pass NULL employee ID                    | Appropriate handling                         | P1       |
| 12 | Pass negative employee ID                | Rejected if invalid by business rules        | P1       |
| 13 | Pass zero employee ID                    | Rejected if invalid by business rules        | P1       |
| 14 | Pass incorrect data type                 | Appropriate SQL error or conversion handling | P1       |
| 15 | Pass oversized input                     | Appropriate validation                       | P1       |
| 16 | Pass special characters in string inputs | Safe handling                                | P1       |
| 17 | Pass leading/trailing spaces             | Follows input normalization rules            | P2       |
| 18 | Pass duplicate business data             | Duplicate handled correctly                  | P1       |

### **C. OUT parameter validation**

| #  | Test scenario                                    | Expected result            | Priority |
| -- | ------------------------------------------------ | -------------------------- | -------- |
| 19 | Verify OUT parameter returns expected value      | Correct output             | P1       |
| 20 | Verify OUT parameter for valid input             | Correct result             | P1       |
| 21 | Verify OUT parameter for invalid input           | Correct error/status value | P1       |
| 22 | Verify OUT parameter when no record exists       | Expected no-record result  | P1       |
| 23 | Verify OUT parameter data type                   | Correct data type          | P2       |
| 24 | Verify OUT parameter default/unassigned behavior | Defined behavior           | P2       |

### **D. INOUT parameter validation**

| #  | Test scenario                | Expected result           | Priority |
| -- | ---------------------------- | ------------------------- | -------- |
| 25 | Pass valid initial value     | Correctly processes value | P1       |
| 26 | Verify modified output value | Correct updated value     | P1       |
| 27 | Pass NULL initial value      | Expected NULL handling    | P1       |
| 28 | Pass boundary values         | Correct boundary handling | P1       |

### **E. Exception handling validation**

| #  | Test scenario                    | Expected result                                   | Priority |
| -- | -------------------------------- | ------------------------------------------------- | -------- |
| 29 | Trigger SQL exception            | Correct handler executes                          | P1       |
| 30 | Trigger duplicate key error      | Duplicate handled correctly                       | P1       |
| 31 | Trigger foreign key violation    | Constraint error handled                          | P1       |
| 32 | Trigger NOT NULL violation       | Error handled correctly                           | P1       |
| 33 | Trigger NOT FOUND condition      | No-data condition handled                         | P1       |
| 34 | Verify EXIT handler              | Execution exits the declared block                | P1       |
| 35 | Verify CONTINUE handler          | Execution continues after handled error           | P1       |
| 36 | Verify custom error using SIGNAL | Expected custom SQL error returned                | P1       |
| 37 | Verify RESIGNAL behavior         | Original or modified error propagated as designed | P2       |
| 38 | Verify error message             | Correct message returned                          | P1       |

### **F. INSERT procedure validation**

Suppose your procedure registers a new employee.

| #  | Test scenario                    | Expected result                  | Priority |
| -- | -------------------------------- | -------------------------------- | -------- |
| 39 | Insert employee with valid data  | Employee inserted                | P1       |
| 40 | Insert duplicate employee ID     | Duplicate rejected               | P1       |
| 41 | Insert duplicate email           | Unique constraint enforced       | P1       |
| 42 | Insert NULL into mandatory field | Rejected                         | P1       |
| 43 | Insert invalid department ID     | Foreign key violation handled    | P1       |
| 44 | Insert invalid salary            | Business validation applied      | P1       |
| 45 | Verify generated employee ID     | Correct ID generated             | P1       |
| 46 | Verify inserted record in table  | Data matches input               | P1       |
| 47 | Execute insert procedure twice   | Duplicate handling works         | P1       |
| 48 | Verify audit table entry         | Audit record created if required | P2       |

### **G. UPDATE procedure validation**

Suppose your procedure updates employee details.

| #  | Test scenario                     | Expected result                     | Priority |
| -- | --------------------------------- | ----------------------------------- | -------- |
| 49 | Update existing employee          | Record updated                      | P1       |
| 50 | Update non-existing employee      | No unintended record updated        | P1       |
| 51 | Update employee with NULL values  | Follows NULL handling rules         | P1       |
| 52 | Update with invalid department ID | Foreign key validation works        | P1       |
| 53 | Update with duplicate email       | Unique constraint enforced          | P1       |
| 54 | Update primary key                | Allowed/rejected as per requirement | P2       |
| 55 | Update with same existing values  | No unintended changes               | P2       |
| 56 | Verify updated record in database | Correct values stored               | P1       |
| 57 | Verify updated timestamp          | Timestamp updated if required       | P2       |
| 58 | Verify audit history              | Old/new values captured if required | P2       |

### **H. DELETE procedure validation**

| #  | Test scenario                             | Expected result                     | Priority |
| -- | ----------------------------------------- | ----------------------------------- | -------- |
| 59 | Delete existing employee                  | Record deleted                      | P1       |
| 60 | Delete non-existing employee              | Appropriate response                | P1       |
| 61 | Delete employee referenced by child table | Referential integrity maintained    | P1       |
| 62 | Delete employee with dependent records    | Business rules enforced             | P1       |
| 63 | Delete using NULL ID                      | Rejected or handled correctly       | P1       |
| 64 | Delete same employee twice                | Second execution handled correctly  | P1       |
| 65 | Verify record no longer exists            | Record absent or marked inactive    | P1       |
| 66 | Verify cascade delete behavior            | Configured cascade behavior works   | P1       |
| 67 | Verify soft delete                        | Record remains with inactive status | P1       |

### **I. SELECT procedure validation**

| #  | Test scenario                      | Expected result                       | Priority |
| -- | ---------------------------------- | ------------------------------------- | -------- |
| 68 | Retrieve existing employee         | Correct record returned               | P1       |
| 69 | Retrieve non-existing employee     | Empty result or defined response      | P1       |
| 70 | Retrieve all employees             | All eligible records returned         | P1       |
| 71 | Retrieve using department ID       | Correct department employees returned | P1       |
| 72 | Verify returned column names       | Expected columns returned             | P2       |
| 73 | Verify returned data types         | Correct data types                    | P2       |
| 74 | Verify NULL values in result       | Correct NULL handling                 | P1       |
| 75 | Verify duplicate records in result | No unintended duplicates              | P1       |
| 76 | Verify sorting                     | Correct order returned                | P2       |
| 77 | Verify pagination                  | Correct page and record count         | P1       |
| 78 | Verify filtering                   | Correct records returned              | P1       |

### **J. Transaction and rollback validation**

This is especially important in banking, insurance, payment, and financial applications.

| #  | Test scenario                             | Expected result                          | Priority |
| -- | ----------------------------------------- | ---------------------------------------- | -------- |
| 79 | Successful transaction                    | All intended changes committed           | P1       |
| 80 | Failure during transaction                | Changes rolled back as required          | P1       |
| 81 | Failure after first INSERT                | No partial data if atomicity is required | P1       |
| 82 | Failure during multiple UPDATE operations | Transaction consistency maintained       | P1       |
| 83 | Verify COMMIT                             | Changes permanently saved                | P1       |
| 84 | Verify ROLLBACK                           | Uncommitted changes reverted             | P1       |
| 85 | Verify transaction after exception        | Correct rollback/commit behavior         | P1       |
| 86 | Verify concurrent execution               | Data consistency maintained              | P1       |
| 87 | Verify deadlock handling                  | Appropriate retry/error behavior         | P2       |

### **K. Cursor validation**

Relevant when stored procedures process multiple records using cursors.

| #  | Test scenario                | Expected result                                 | Priority |
| -- | ---------------------------- | ----------------------------------------------- | -------- |
| 88 | Cursor with matching records | All expected records processed                  | P1       |
| 89 | Cursor with no records       | NOT FOUND handled                               | P1       |
| 90 | Cursor with one record       | One record processed                            | P1       |
| 91 | Cursor with multiple records | All records processed once                      | P1       |
| 92 | Verify cursor closing        | Cursor closed correctly                         | P2       |
| 93 | Verify processing error      | Error handled without incorrect partial results | P1       |

### **L. Performance and security validation**

| #   | Test scenario                       | Expected result                        | Priority |
| --- | ----------------------------------- | -------------------------------------- | -------- |
| 94  | Execute with large datasets         | Completes within SLA                   | P1       |
| 95  | Execute with concurrent requests    | Acceptable performance and consistency | P1       |
| 96  | Execute repeatedly                  | No unexpected resource issues          | P2       |
| 97  | Execute without required permission | Access denied                          | P1       |
| 98  | Execute with authorized user        | Procedure executes successfully        | P1       |
| 99  | Pass SQL injection-like input       | Input handled safely                   | P1       |
| 100 | Verify sensitive data in output     | No unauthorized data exposure          | P1       |

