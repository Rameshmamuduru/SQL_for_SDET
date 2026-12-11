To perform **API + Database Testing as an SDET**, you need to understand three things:

1. How the API works.
2. How the database stores and processes the data.
3. How to automate the validation between the API and database.

You don't need to become a database administrator or database developer. But you should be able to validate database operations independently and through API workflows.

Here is the complete learning checklist.

# **API + DB Testing – Complete SDET Checklist**

## **1. API testing fundamentals**

You should know these before connecting API testing with database testing.

| Topic            | What you need to know                       |
| ---------------- | ------------------------------------------- |
| HTTP methods     | GET, POST, PUT, PATCH, DELETE               |
| Status codes     | 200, 201, 204, 400, 401, 403, 404, 409, 500 |
| Request          | Headers, parameters, body                   |
| Response         | Status, headers, response body              |
| Authentication   | Basic Auth, Bearer Token, OAuth             |
| JSON             | Objects, arrays, nested JSON                |
| Validations      | Response body, schema, headers              |
| Negative testing | Invalid, missing and duplicate data         |

## **2. SQL fundamentals**

You should be comfortable writing SQL queries without depending on developers.

| Topic               | What you need to know     |
| ------------------- | ------------------------- |
| SELECT              | Retrieve records          |
| WHERE               | Filter records            |
| ORDER BY            | Sort records              |
| GROUP BY            | Group records             |
| HAVING              | Filter grouped records    |
| DISTINCT            | Get unique values         |
| Aggregate functions | COUNT, SUM, AVG, MIN, MAX |
| Joins               | INNER, LEFT, RIGHT        |
| Subqueries          | Nested queries            |
| CTE                 | Common Table Expressions  |
| Window functions    | ROW_NUMBER, RANK, etc.    |

## **3. Database schema testing**

This is what we have already been learning.

| Testing area       | What you should validate    |
| ------------------ | --------------------------- |
| Table validation   | Required tables exist       |
| Column validation  | Column names and data types |
| Length validation  | VARCHAR sizes and precision |
| Primary key        | Uniqueness and NOT NULL     |
| Foreign key        | Parent-child relationships  |
| Unique constraint  | Duplicate values rejected   |
| NOT NULL           | Null values rejected        |
| CHECK constraint   | Invalid values rejected     |
| DEFAULT constraint | Default values populated    |
| Indexes            | Required indexes exist      |
| Relationships      | Correct table relationships |

## **4. Database programming testing**

You should understand how to test database objects.

| Database object    | What to validate                            |
| ------------------ | ------------------------------------------- |
| Stored procedures  | IN, OUT, INOUT parameters and results       |
| Functions          | Return values and business logic            |
| Triggers           | Automatic actions on INSERT, UPDATE, DELETE |
| Views              | Correct records and calculations            |
| Cursors            | Processing multiple records                 |
| Transactions       | COMMIT and ROLLBACK                         |
| Exception handling | Error handling and messages                 |

## **5. JDBC automation using Java**

This is where you connect your API automation framework to the database.

You should know these JDBC classes and methods:

| Class / Method            | Purpose                                      |
| ------------------------- | -------------------------------------------- |
| `DriverManager`           | Establish database connection                |
| `Connection`              | Manage DB connection                         |
| `PreparedStatement`       | Execute parameterized SQL                    |
| `CallableStatement`       | Execute stored procedures                    |
| `ResultSet`               | Read query results                           |
| `ResultSetMetaData`       | Read column information                      |
| `DatabaseMetaData`        | Read database structure information          |
| `executeQuery()`          | Execute SELECT queries                       |
| `executeUpdate()`         | Execute INSERT, UPDATE, DELETE               |
| `execute()`               | Execute general SQL or procedures            |
| `getInt()`, `getString()` | Retrieve column values                       |
| `wasNull()`               | Check whether a retrieved SQL value was NULL |
| `next()`                  | Move to the next result row                  |
| `getGeneratedKeys()`      | Retrieve generated keys where supported      |

Also learn:

- Try-with-resources.
- Connection handling.
- SQL exception handling.
- JDBC transactions.
- Reusable DB utility methods.
- Reading database credentials from configuration.

## **6. API + DB validation scenarios**

This is the most important section for your SDET work.

Assume you have an Employee Management API.

| API operation | API validation               | Database validation                   |
| ------------- | ---------------------------- | ------------------------------------- |
| POST          | Verify 201 and response body | Verify employee inserted              |
| GET           | Verify 200 and response data | Compare API response with DB          |
| PUT           | Verify updated response      | Verify all intended fields updated    |
| PATCH         | Verify partial update        | Verify only specified fields changed  |
| DELETE        | Verify successful deletion   | Verify deletion or soft-delete status |

### **Important additional scenarios**

| Scenario                   | What you need to validate                               |
| -------------------------- | ------------------------------------------------------- |
| Duplicate data             | Duplicate request should not create an unwanted record  |
| Missing mandatory field    | No invalid record should be inserted                    |
| Invalid foreign key        | Database relationship should be protected               |
| Invalid data type          | Incorrect data should be rejected                       |
| NULL values                | Correct NULL handling                                   |
| Default values             | Database defaults should be applied                     |
| Calculated fields          | Database calculations should be correct                 |
| Trigger execution          | Trigger-generated changes should be correct             |
| Stored procedure execution | Procedure output and database changes should be correct |
| Rollback                   | Failed transactions should not leave partial data       |
| Concurrent requests        | No unintended duplicate or inconsistent records         |

## **7. Advanced API + DB testing**

These topics help you move beyond basic CRUD validation.

| Area                   | What you should understand                                    |
| ---------------------- | ------------------------------------------------------------- |
| Data integrity         | Data should remain correct across related tables              |
| Referential integrity  | Parent-child relationships should be maintained               |
| Transaction management | Commit and rollback behaviour                                 |
| ACID properties        | Atomicity, Consistency, Isolation, Durability                 |
| Concurrency            | Multiple requests updating the same record                    |
| Idempotency            | Repeated requests should behave according to the API contract |
| Eventual consistency   | Data may appear in DB after a delay                           |
| Audit columns          | Created date, updated date, created by                        |
| Soft delete            | Record remains but its status changes                         |
| Data migration         | Source and target data match                                  |
| Security               | SQL injection, unauthorized access, sensitive data exposure   |

One important distinction: not every API writes directly to the database. Some APIs use queues, background jobs or other services. In those cases, you must validate eventual consistency according to the expected processing time.

## **8. Building your API + DB automation framework**

You should be able to integrate your existing Rest Assured, TestNG and JDBC framework.

**Suggested framework structure**

Example structure for your existing Java framework

```

API_DB_Framework/
│
├── base/
│   └── BaseTest.java
│
├── utilities/
│   ├── APIUtils.java
│   ├── DBUtils.java
│   └── ConfigReader.java
│
├── api/
│   └── EmployeeAPI.java
│
├── database/
│   └── EmployeeDB.java
│
├── testcases/
│   ├── EmployeePOST_DB_Test.java
│   ├── EmployeeGET_DB_Test.java
│   ├── EmployeePUT_DB_Test.java
│   ├── EmployeePATCH_DB_Test.java
│   └── EmployeeDELETE_DB_Test.java
│
└── resources/
    └── config.properties
  
```

Your test execution flow should be:

**1. Prepare test data**

Create request payload

**2. Execute API**

Rest Assured request

**3. Validate API response**

Status code and response body

**4. Execute DB query**

JDBC PreparedStatement

**5. Validate database**

ResultSet and TestNG assertions

**6. Compare API and DB**

Verify data consistency

## **9. What should you learn first? – Recommended order**

Don't try to learn everything simultaneously. Follow this order:

| Level | Learning topic                  | Priority           |
| ----- | ------------------------------- | ------------------ |
| 1     | SQL fundamentals                | Must learn         |
| 2     | Schema testing                  | Must learn         |
| 3     | Constraints and relationships   | Must learn         |
| 4     | Stored procedure testing        | Must learn         |
| 5     | Function and trigger testing    | Must learn         |
| 6     | JDBC automation                 | Must learn         |
| 7     | API + DB CRUD automation        | Must learn         |
| 8     | Negative API + DB scenarios     | Must learn         |
| 9     | Transactions and data integrity | Must learn         |
| 10    | Advanced DB testing             | After fundamentals |
| 11    | Performance and concurrency     | Advanced           |

## **10. Your practical completion checklist**

**Learning progress**

# **0%**

0 of 18 completed

Write SQL queries independently

Validate table and column structures

Validate primary keys and foreign keys

Test unique, NOT NULL, CHECK and DEFAULT constraints

Validate table relationships

Automate stored procedures with CallableStatement

Automate functions and triggers

Validate views and transactions

Build reusable JDBC DBUtils

Integrate Rest Assured and JDBC

Automate POST + DB validation

Automate GET + DB validation

Automate PUT/PATCH + DB validation

Automate DELETE + DB validation

Automate negative scenarios

Validate data integrity and audit columns

Handle test data cleanup and rollback

Generate execution reports

**My recommendation:** Since you already have experience with Java, Rest Assured, TestNG and have started learning JDBC, don't restart from the basics. Continue by building a single integrated API + DB automation project.

The best next practical exercise is **POST API + DB validation**, followed by GET, PUT, PATCH and DELETE. We can implement each step in your existing framework, one at a time.&#x20;
