## **1. Functional QA team – API + DB testing**

Functional testers validate whether the application is storing and retrieving the correct data.

| Testing area       | What they validate                                               |
| ------------------ | ---------------------------------------------------------------- |
| POST API           | API data is correctly inserted into DB                           |
| GET API            | API response matches DB data                                     |
| PUT/PATCH API      | Updated values are correctly stored                              |
| DELETE API         | Record is deleted or soft-deleted                                |
| Negative scenarios | Invalid requests do not create incorrect records                 |
| Business rules     | Salary, account balance, policy status, etc. follow requirements |

**Example:** When a customer opens a bank account through an API, QA checks whether the account details are correctly saved in the database.

## **2. Database QA / Database Testers**

These testers focus on the database itself, not just the API functionality.

| Testing area      | What they validate                             |
| ----------------- | ---------------------------------------------- |
| Schema testing    | Tables, columns, data types, sizes             |
| Primary key       | Uniqueness and NOT NULL                        |
| Foreign key       | Parent-child relationships                     |
| Constraints       | UNIQUE, NOT NULL, CHECK, DEFAULT               |
| Indexes           | Index creation and correctness                 |
| Stored procedures | IN, OUT, INOUT parameters and execution        |
| Functions         | Return values and business logic               |
| Triggers          | Automatic actions after INSERT, UPDATE, DELETE |
| Views             | Correct data returned by views                 |
| Transactions      | COMMIT, ROLLBACK, consistency                  |
| Data migration    | Source and target data consistency             |
| Permissions       | User roles and database access                 |

**Example:** A database tester checks whether a stored procedure correctly calculates interest and returns the expected result.

## **3. Developers / Database Developers / DBAs**

They also have database responsibilities.

| Role                           | Responsibility                                                           |
| ------------------------------ | ------------------------------------------------------------------------ |
| Backend developer              | Implements SQL queries and database interactions                         |
| Database developer             | Creates tables, procedures, functions, triggers and views                |
| DBA                            | Manages database performance, backups, security, access and availability |
| Data engineer / migration team | Handles data pipelines and migrations                                    |

## **4. Who tests what in a real-time project?**

**Functional QA / SDET**

Application-level DB validation

- API + DB validation
- CRUD operations
- Business-rule validation
- Data integrity through application workflows

**Database QA**

Database-level validation

- Schema testing
- Constraints and relationships
- Stored procedures and functions
- Triggers, views and transactions
- Migration validation

**Developers / DBA**

Implementation and database operations

- Database design and implementation
- Query optimization
- Security, backup and performance

## **5. What should you learn as an SDET?**

You should learn both functional database validation and database-level testing.

| Area                          | Priority for SDET |
| ----------------------------- | ----------------- |
| API + DB testing              | Must learn        |
| CRUD validation using JDBC    | Must learn        |
| Schema testing                | Must learn        |
| Constraints and relationships | Must learn        |
| Stored procedure testing      | Must learn        |
| Function testing              | Must learn        |
| Trigger testing               | Must learn        |
| Transaction testing           | Must learn        |
| Migration testing             | Good to know      |
| Database performance testing  | Advanced          |

**Important:** In many organizations, there is no separate Database QA team. SDETs or functional QA engineers may be responsible for both API + DB testing and database-level validation.

So, the database topics we've been learning — schema, columns, constraints, relationships, procedures, functions, triggers and transactions — are all relevant to your SDET skill set.
