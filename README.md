# **SQL & Database Testing Roadmap**

**Senior SDET / Senior QA Automation Engineer – Interview & Real-Time Project Preparation**

This roadmap covers what a senior SDET should know about SQL, relational databases, database testing, API + DB integration, and backend automation.

The target is not just learning SQL queries. You should be able to independently validate backend data, investigate production-like defects, automate database validations, and explain your testing strategy in senior-level interviews.

# **SQL & DB Testing Master Roadmap**

# **12**

Learning levels

# **Senior**

Target proficiency

# **MySQL**

Practice database

# **Java + API**

Automation integration

**Learning approach:** One level at a time → hands-on queries → testing scenarios → interview questions → confirmation before moving to the next level.

## **Overall roadmap**

1. **Level 1 – Database Fundamentals**

   Database concepts, RDBMS, DBMS, tables, rows, columns, schemas, primary keys, foreign keys.
2. **Level 2 – SQL Fundamentals (DDL)**

   CREATE, ALTER, DROP, TRUNCATE, data types, constraints.
3. **Level 3 – SQL Operations (DML & DQL)**

   INSERT, UPDATE, DELETE, SELECT, WHERE, DISTINCT, ORDER BY, LIMIT.
4. **Level 4 – SQL Conditions & Functions**

   AND, OR, IN, BETWEEN, LIKE, NULL, aggregate functions, string/date/numeric functions.
5. **Level 5 – SQL Joins & Relationships**

   INNER, LEFT, RIGHT, CROSS, self joins, one-to-one, one-to-many, many-to-many.
6. **Level 6 – Advanced SQL**

   Subqueries, correlated subqueries, CTEs, UNION, CASE, window functions, ranking.
7. **Level 7 – Database Design & Normalization**

   ER diagrams, normalization, indexes, views, stored procedures, triggers.
8. **Level 8 – Transactions & Database Concepts**

   ACID, COMMIT, ROLLBACK, SAVEPOINT, isolation levels, locking, deadlocks.
9. **Level 9 – Database Testing**

   CRUD validation, data integrity, constraints, referential integrity, negative testing, boundary testing.
10. **Level 10 – API + Database Testing**

    API-to-DB validation, data persistence, transaction validation, backend data consistency.
11. **Level 11 – Database Automation Framework**

    Java JDBC, Statement, PreparedStatement, ResultSet, TestNG, REST Assured, reusable DB utilities.
12. **Level 12 – Senior-Level Database Testing**

    Performance testing, query optimization, concurrency, production defect investigation, test strategy and CI/CD.

# **Detailed syllabus**

## **Level 1 – Database Fundamentals**

**Objective:** Understand how databases work before writing SQL queries.

| Topic         | What you should learn                          |
| ------------- | ---------------------------------------------- |
| DBMS          | What is DBMS?                                  |
| RDBMS         | Relational database concepts                   |
| Database      | Database vs schema                             |
| Tables        | Rows, columns and records                      |
| Keys          | Primary, foreign, candidate, composite, unique |
| Relationships | One-to-one, one-to-many, many-to-many          |
| Data types    | INT, VARCHAR, DATE, DECIMAL, BOOLEAN           |
| NULL          | NULL vs empty string vs zero                   |

**Senior SDET practical questions:**

- How do you identify duplicate records?
- How do you validate relationships between two tables?
- What happens when a parent record is deleted?
- What is referential integrity?

## **Level 2 – DDL (Data Definition Language)**

**Objective:** Create and modify database structures.

| Command  | Purpose                |
| -------- | ---------------------- |
| CREATE   | Create database/table  |
| ALTER    | Modify table structure |
| DROP     | Delete database/table  |
| TRUNCATE | Remove all records     |
| RENAME   | Rename table           |

Topics:

- Create databases and tables.
- Add, modify and drop columns.
- Rename columns.
- Change data types.
- Add and remove constraints.
- Create primary and foreign keys.
- Create composite keys.

**Practical exercise:** Create an Employee Management database with Employees, Departments and Projects tables.

## **Level 3 – DML & DQL**

**Objective:** Insert, update, delete and retrieve data.

| Command | Purpose                 |
| ------- | ----------------------- |
| INSERT  | Insert records          |
| UPDATE  | Modify records          |
| DELETE  | Delete selected records |
| SELECT  | Retrieve records        |

Important SELECT concepts:

- WHERE
- DISTINCT
- ORDER BY
- LIMIT
- OFFSET
- Aliases
- AND / OR
- IN / NOT IN
- BETWEEN
- LIKE
- IS NULL / IS NOT NULL

**Automation testing scenarios:**

- Verify whether a newly registered customer is inserted.
- Verify whether updated customer information is persisted.
- Verify whether deleted records are removed.
- Verify whether search results match database records.

## **Level 4 – SQL Functions & Conditions**

**Objective:** Retrieve and validate complex data.

| Category      | Functions / Operators                   |
| ------------- | --------------------------------------- |
| Aggregate     | COUNT, SUM, AVG, MIN, MAX               |
| String        | CONCAT, LENGTH, UPPER, LOWER, SUBSTRING |
| Numeric       | ROUND, ABS, MOD                         |
| Date          | NOW, CURDATE, DATE_FORMAT, DATEDIFF     |
| Conditional   | CASE, IF                                |
| NULL handling | COALESCE, IFNULL                        |
| Grouping      | GROUP BY, HAVING                        |

**Must-practise queries:**

- Find total employees in each department.
- Find departments having more than five employees.
- Find the highest salary.
- Find employees who joined during a specific period.
- Find records with missing values.

## **Level 5 – SQL Joins & Relationships**

Very important for senior SDET

**Objective:** Validate data across multiple related tables.

[Different Types of Joins in SQL : With Practical Examples](https://images.openai.com/static-rsc-4/S31eWrO-lUuxokFL7rNkRDZJoa0Hp2HSt2BCBiBNm_bp1IIkXTOKq_NnMoYsR98wPD0S0r1P8YwQY_6MH3afS63JqLiPD4b9-a6nSHgrj3SLRtowExHJvc5-rRvckmo3slX8vNMyZaNEDcukrpfAOQvV7uXpSu7LuVnzk25ntAQ?purpose=inline)

[educba.com](https://www.educba.com/types-of-joins-in-sql/?utm_source=chatgpt.com)

| Join       | Purpose                                     |
| ---------- | ------------------------------------------- |
| INNER JOIN | Matching records from both tables           |
| LEFT JOIN  | All left records and matching right records |
| RIGHT JOIN | All right records and matching left records |
| CROSS JOIN | Cartesian product                           |
| SELF JOIN  | Join a table with itself                    |

Also learn:

- Primary key and foreign key relationships.
- One-to-many relationships.
- Joining three or more tables.
- Finding unmatched records.
- Finding orphan records.
- Joining tables using composite keys.

**Real-world testing scenarios:**

1. Customer registration → verify customer and address records.
2. Order placement → verify customer, order and order-item records.
3. Payment → verify order and payment relationship.
4. Employee management → verify employee and department mapping.

## **Level 6 – Advanced SQL**

**Objective:** Handle complex backend validation.

| Topic                 | What to learn                          |
| --------------------- | -------------------------------------- |
| Subqueries            | Single-row and multiple-row subqueries |
| Correlated subqueries | Inner query depends on outer query     |
| UNION                 | Combine query results                  |
| UNION ALL             | Combine results including duplicates   |
| CTE                   | Common Table Expressions               |
| Recursive CTE         | Hierarchical data retrieval            |
| Window functions      | Calculations across related rows       |
| ROW_NUMBER            | Sequential row numbering               |
| RANK                  | Ranking with gaps                      |
| DENSE_RANK            | Ranking without gaps                   |
| PARTITION BY          | Divide records into groups             |
| CASE                  | Conditional query logic                |

**Senior-level practice questions:**

- Find the second-highest salary.
- Find duplicate customer records.
- Find the latest order for every customer.
- Find customers who have never placed an order.
- Find the top three salaries in every department.
- Find customers with multiple failed payments.

## **Level 7 – Database Design & Architecture**

**Objective:** Understand how application data is structured.

| Topic             | What to learn                      |
| ----------------- | ---------------------------------- |
| ER Diagram        | Entity Relationship diagrams       |
| Normalization     | 1NF, 2NF, 3NF, BCNF                |
| Denormalization   | Why and when it is used            |
| Indexes           | Primary, unique, composite indexes |
| Views             | Virtual tables                     |
| Stored Procedures | Reusable SQL logic                 |
| Functions         | Database functions                 |
| Triggers          | Automatic database operations      |
| Constraints       | NOT NULL, UNIQUE, CHECK, DEFAULT   |

**Senior SDET focus:**

- Understand the impact of schema changes.
- Validate constraints.
- Identify duplicate or inconsistent data.
- Understand how indexes affect query performance.
- Validate stored procedures and triggers.

## **Level 8 – Transactions & Database Concepts**

**Objective:** Understand data consistency and concurrent operations.

| Topic            | What to learn                                                   |
| ---------------- | --------------------------------------------------------------- |
| Transaction      | Group of database operations                                    |
| COMMIT           | Permanently save changes                                        |
| ROLLBACK         | Undo uncommitted changes                                        |
| SAVEPOINT        | Create rollback points                                          |
| ACID             | Atomicity, Consistency, Isolation, Durability                   |
| Isolation levels | Read Uncommitted, Read Committed, Repeatable Read, Serializable |
| Locking          | Shared and exclusive locks                                      |
| Deadlocks        | Transaction dependency conflicts                                |
| Concurrency      | Multiple operations at the same time                            |

**Real-time scenarios:**

- Payment succeeds but order creation fails.
- Two users update the same account.
- Duplicate order creation due to repeated requests.
- Transaction rollback after a failed operation.

## **Level 9 – Database Testing**

Core SDET skill

This is where you move from SQL knowledge to actual database testing.

| Testing type           | What you validate                |
| ---------------------- | -------------------------------- |
| CRUD testing           | Create, Read, Update, Delete     |
| Data integrity         | Correctness of stored data       |
| Referential integrity  | Parent-child relationships       |
| Constraint testing     | Primary key, foreign key, unique |
| Data validation        | Data types, length, formats      |
| Negative testing       | Invalid and missing data         |
| Boundary testing       | Minimum and maximum values       |
| Migration testing      | Data after schema changes        |
| Regression testing     | Existing data functionality      |
| Transaction testing    | Commit and rollback              |
| Reconciliation testing | Data consistency between systems |

**Real-world scenarios to practise:**

1. Register a new customer and verify the DB record.
2. Update the customer address and verify the changes.
3. Submit an order and verify order details.
4. Make a payment and validate payment status.
5. Send invalid API data and verify no unwanted DB records.
6. Delete a customer and verify related records follow the expected business rules.

## **Level 10 – API + Database Testing**

**Objective:** Connect API responses with database records.

This is particularly important for backend SDET roles.

**Example: Customer registration flow**

**1. Send POST API request**

`POST /api/customers`

**2. Validate API response**

Status code: 201

Customer ID returned

**3. Query MySQL database**

`SELECT * FROM Customers WHERE customer_id = ?`

**4. Compare API and DB values**

Pass

Validate customer name, email, status and ID.

Topics to master:

- API response vs database validation.
- API-to-DB data mapping.
- Data persistence.
- API chaining with database validation.
- Authentication and authorization data.
- Negative API request and DB validation.
- Duplicate API requests.
- Eventual consistency.
- Asynchronous processing.
- Data cleanup after test execution.

## **Level 11 – Java JDBC & Database Automation Framework**

**Objective:** Automate SQL validations using Java.

Since you are already practising Java, TestNG and REST Assured, this is an important integration level.&#x20;

| Topic              | What to learn               |
| ------------------ | --------------------------- |
| JDBC               | Java Database Connectivity  |
| DriverManager      | Establish DB connection     |
| Connection         | Manage DB connection        |
| Statement          | Execute static SQL          |
| PreparedStatement  | Execute parameterized SQL   |
| CallableStatement  | Execute stored procedures   |
| ResultSet          | Read query results          |
| SQLException       | Handle DB errors            |
| Batch execution    | Execute multiple operations |
| Connection pooling | Reuse database connections  |

**Practical framework architecture:**

```

Database_Automation_Framework
│
├── src/main/java
│   ├── config
│   │   └── DBConfig.java
│   ├── database
│   │   ├── DBConnection.java
│   │   ├── DBUtils.java
│   │   └── DBQueries.java
│   ├── api
│   │   └── CustomerAPI.java
│   └── utils
│       └── TestDataUtils.java
│
├── src/test/java
│   ├── tests
│   │   ├── CustomerAPITest.java
│   │   └── CustomerDBTest.java
│   └── listeners
│
├── src/test/resources
│   └── config.properties
│
├── testng.xml
└── pom.xml

```

Framework capabilities:

- Reusable DB connection utility.
- Configurable DB credentials.
- Reusable SQL execution methods.
- API response and DB comparison.
- TestNG assertions.
- Data-driven database testing.
- Logging and reporting.
- Test data cleanup.
- Environment-specific configurations.
- CI/CD execution through Jenkins.

## **Level 12 – Senior-Level Database Testing & Performance**

**Objective:** Handle complex backend testing and production-like defects.

| Area               | Topics                          |
| ------------------ | ------------------------------- |
| Query optimization | EXPLAIN, execution plans        |
| Index performance  | Index usage and selectivity     |
| Performance        | Slow queries, response time     |
| Concurrency        | Parallel updates and inserts    |
| Locking            | Lock waits and deadlocks        |
| Scalability        | Large datasets                  |
| Data migration     | Source vs target validation     |
| Replication        | Primary and replica consistency |
| Backup & recovery  | Backup and restore validation   |
| Monitoring         | Database health and performance |
| CI/CD              | Automated DB regression suites  |

**Senior interview scenarios:**

- An API returns 200, but the database record is missing. How do you investigate?
- An API creates duplicate records under parallel execution. How do you identify the cause?
- A query takes 15 seconds in production. How do you investigate?
- A payment transaction fails halfway through. How do you validate data consistency?
- A database migration completes successfully, but some records are missing. How do you validate it?

# **Practical projects you should complete**

Don't learn all these topics only through individual SQL queries. Build projects that resemble real applications.

[Data model and implement the pay calculation](https://images.openai.com/static-rsc-4/rQu6x4U4xc29VclNhf1SONx409zbVoyPgB210I-TvjBkdz5u1hFV0aEZWfkI04x72X3jLFtRAKVq4bCO7YPAKq-EOODimzNIt0BIBpTdhadbftbVlp3QqIFgVnpkfc-ausfE76FZqB-Om6EsvSA5BNTiZn4A87QXOhaib0polG4?purpose=inline)

**Project 1 – Employee Management Database**

Practise DDL, DML, joins, constraints, subqueries, grouping and database design.

Beginner → Intermediate

[Ecommerce Entity Relationship Diagram](https://images.openai.com/static-rsc-4/MDlVu1pe299WakkzdOl_9Q2dXyr3tKLTMAidItw3jKtX6NzptEQzaTEzX67_YnwKS2u_B19FF_zwr9SSoDlZrgl_GBYKI_gvXy1gWJFMlrKNM9aaSBptvsg2Gvf0YxBDSw--4P55piJiqSdZniG39r0kxfrwz6eOaiQ2N9_-Y1Y?purpose=inline)

**Project 2 – E-commerce Database Testing**

Customers, products, carts, orders, payments, refunds and inventory.

Intermediate → Advanced

[GitHub - matejavulic/E-BANK-Web-App: This is a web application (front end + back end) for online banking with all essential features. It allows registered users to manage their bank accounts, transfer funds, get a list of transactions as well as to pay their utility bills.](https://images.openai.com/static-rsc-4/pmUoDa333GFXV_u5o2Pxk_tvqKSq-Te0d5Y2aVr0b4yFF4Mue7kSba09xKeSuxX1OhZdJLLpyidIiAg-3JpLi3ALq8IZych5igGK_GlIP47W7aCPtWICeHcDcM889niUPDf-pTOdVbV6FG-DisDtjpg9GlZ6eXeQZsHasdUHqdA?purpose=inline)

**Project 3 – Banking Database Testing**

Customers, accounts, transactions, beneficiaries, transfers, balances and audit records.

Advanced

[Describe your test automation framework—how do you integrate UI, API, and database tests together? | Japneet Sachdeva](https://images.openai.com/static-rsc-4/g2zluT-9giQDNleCWKXZBgbC9bwT3SpyhLOlQVOSTbfP78HzlbCCFnJaScCOKkcQRy_7H_QXLoPvyeQB5S09zEjfxjb3AoFqAGEq09qXmguUZ-XELxlzYfygohkSzF5TFsFnC9oR1Edk-hiw0IBHj9g7B1JkWyK23D3ZFay0THk?purpose=inline)

**Project 4 – API + Database Automation Framework**

REST Assured + Java + JDBC + TestNG + MySQL + Extent Reports.

Senior SDET

# **Tools you should know**

| Tool                   | Purpose                            | Priority   |
| ---------------------- | ---------------------------------- | ---------- |
| MySQL Community Server | Database server                    | Must learn |
| DBeaver Community      | SQL editor and DB management       | Must learn |
| MySQL Workbench        | MySQL administration and modelling | Useful     |
| Java JDBC              | Database automation                | Must learn |
| REST Assured           | API automation                     | Must learn |
| TestNG                 | Test execution                     | Must learn |
| Jenkins                | CI/CD execution                    | Advanced   |
| JMeter                 | Performance testing                | Advanced   |

# **Recommended learning resources**

1. [MySQL Official Documentation](https://dev.mysql.com/doc/?utm_source=chatgpt.com)
2. [SQLBolt – Interactive SQL lessons](https://www.sqlbolt.com/?utm_source=chatgpt.com)
3. [W3Schools SQL Tutorial](https://www.w3schools.com/sql/?utm_source=chatgpt.com)
4. [DBeaver Community](https://dbeaver.io/?utm_source=chatgpt.com)
5. [JDBC Tutorial](https://docs.oracle.com/javase/tutorial/jdbc/?utm_source=chatgpt.com)

# **How we will learn**

I recommend this progression:

| Stage | Focus                                  |
| ----- | -------------------------------------- |
| 1     | SQL fundamentals and query writing     |
| 2     | Intermediate and advanced SQL          |
| 3     | Database design and architecture       |
| 4     | Manual database testing                |
| 5     | API + DB testing                       |
| 6     | Java JDBC automation                   |
| 7     | Senior-level scenarios and performance |

**For every topic, we will follow this sequence:**

1. Simple definition.
2. Syntax.
3. Practical example.
4. Execute queries in MySQL.
5. Real-time testing scenarios.
6. Interview questions.
7. Hands-on assignment.
8. Confirm completion before the next topic.

# **Let's start with your current progress**

Since you have installed MySQL Community Server and configured the `MySQL84` service, we can use that environment.

**Choose your starting point**

Recommended starting point is Level 1, even if you already know some SQL.

Level 1 – Database Fundamentals

Level 2 – DDL (I already know database basics)

Level 3 – DML & DQL (I know DDL)

**Learning style**

One topic at a time, confirm before next

Complete one entire level at a time

Start learning

My goal is to take you from writing basic SQL queries to independently designing and executing database validation strategies expected of a senior SDET.
