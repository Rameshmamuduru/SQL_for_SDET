## Database Testing
Database Testing is the process of testing and validating the database to ensure that data is stored, retrieved, updated, and deleted correctly according to 
business requirements.

## Types of DB Testing

### 1. WhiteBox Testing:

this is a structural bases testing and the internal database implementation, including SQL logic, stored procedures, functions, triggers and database code.

**Schema Testing**
- Stored procedures
- Functions
- Triggers
- SQL query logic
- Views
- Transaction logic
- Exception handling
- Database execution paths

### 2. BlackBox Testing
Testing DB functionality, and non-functional such as performance, security etc
- Data insertion
- Data retrieval
- Data updation
- Data deletion
- Data accuracy
- Data completeness
- Data integrity
- Constraint validation
- Application-to-database data validation
- And Performence and Security testing.

### Creation of Test cases:
```table
Test Case ID    - 	DB_TC_001
Scenario	      - Verify employee record insertion
Precondition    - 	Employee registration completed successfully
Test Steps	    - Execute SELECT query
Expected Result -	Employee details should be stored correctly
Actual Result	  - Employee details stored correctly
Status	        - PASS
```

## **1. Important types of database testing**

| No. | Database testing type       | What do we validate?                                       | Priority |
| --- | --------------------------- | ---------------------------------------------------------- | -------- |
| 1   | Schema Testing              | Tables, columns, data types, constraints, indexes          | High     |
| 2   | Functional Testing          | Database business logic and operations                     | High     |
| 3   | Stored Procedure Testing    | Procedure parameters, execution and results                | High     |
| 4   | Function Testing            | User-defined database functions and return values          | High     |
| 5   | Trigger Testing             | Automatic database actions after INSERT, UPDATE, DELETE    | High     |
| 6   | Data Integrity Testing      | Data consistency and relationships between tables          | High     |
| 7   | CRUD Testing                | INSERT, SELECT, UPDATE, DELETE operations                  | High     |
| 8   | Transaction Testing         | COMMIT, ROLLBACK and transaction consistency               | High     |
| 9   | Migration Testing           | Data correctness after moving from one database to another | Medium   |
| 10  | Performance Testing         | Query execution time and database performance              | High     |
| 11  | Security Testing            | Database permissions, roles and unauthorized access        | High     |
| 12  | Concurrency Testing         | Multiple users accessing/updating data simultaneously      | Medium   |
| 13  | Backup and Recovery Testing | Database backup and restoration                            | Medium   |
| 14  | View Testing                | View definitions and returned records                      | Medium   |

## **2. Understand with practical examples**

| Testing type     | Practical test scenario                                                 |
| ---------------- | ----------------------------------------------------------------------- |
| Schema           | Verify `employees` table has the required columns.                      |
| Stored Procedure | Execute `GetEmployee(101)` and validate the output.                     |
| Function         | Verify salary calculation returns the correct amount.                   |
| Trigger          | Update employee salary and verify `salaryaudit` gets a new record.      |
| Data Integrity   | Verify an employee cannot reference a non-existing department.          |
| CRUD             | Insert an employee and verify the record.                               |
| Transaction      | Roll back an employee insertion and verify the record is absent.        |
| Performance      | Check how long an employee search query takes.                          |
| Security         | Verify a user without DELETE permission cannot delete employee records. |
| Concurrency      | Verify simultaneous salary updates do not cause inconsistent data.      |


====================================================================
====================================================================

## **1. Important INFORMATION_SCHEMA metadata tables**

| Metadata table            | Purpose                         | Database testing usage           |
| ------------------------- | ------------------------------- | -------------------------------- |
| `TABLES`                  | Table and view information      | Table validation                 |
| `COLUMNS`                 | Column information              | Column and data type validation  |
| `KEY_COLUMN_USAGE`        | Primary and foreign key details | Key validation                   |
| `TABLE_CONSTRAINTS`       | Constraint information          | PK, FK, UNIQUE, CHECK validation |
| `STATISTICS`              | Index information               | Index validation                 |
| `REFERENTIAL_CONSTRAINTS` | Foreign key rules               | ON DELETE / ON UPDATE validation |
| `VIEWS`                   | View information                | View validation                  |
| `ROUTINES`                | Stored procedures and functions | Procedure/function validation    |
| `TRIGGERS`                | Trigger information             | Trigger validation               |
| `PARAMETERS`              | Procedure/function parameters   | Parameter validation             |
| `SCHEMATA`                | Database information            | Database validation              |

## **2. Additional metadata tables**

| Metadata table                          | Purpose                                                    |
| --------------------------------------- | ---------------------------------------------------------- |
| `PARTITIONS`                            | Partition information                                      |
| `ENGINES`                               | Supported storage engines                                  |
| `EVENTS`                                | Scheduled database events                                  |
| `FILES`                                 | Tablespace and file information                            |
| `PLUGINS`                               | Installed MySQL plugins                                    |
| `COLLATIONS`                            | Supported collations                                       |
| `CHARACTER_SETS`                        | Supported character sets                                   |
| `COLLATION_CHARACTER_SET_APPLICABILITY` | Maps collations to character sets                          |
| `PROCESSLIST`                           | Current server threads and queries (subject to privileges) |

## **3. Which ones should you prioritize for DB testing?**

I recommend learning these first:

High priority

1. `TABLES`
2. `COLUMNS`
3. `KEY_COLUMN_USAGE`
4. `TABLE_CONSTRAINTS`
5. `STATISTICS`
6. `REFERENTIAL_CONSTRAINTS`
7. `VIEWS`
8. `ROUTINES`
9. `TRIGGERS`
10. `PARAMETERS`
11. `SCHEMATA`

## **4. Query to see all available metadata tables**

You can execute:

```
SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'information_schema'
ORDER BY TABLE_NAME;
```
