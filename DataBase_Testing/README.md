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

