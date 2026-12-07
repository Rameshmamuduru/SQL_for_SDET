## DDL (Data Definition Language):

DDL stands for Data Definition Language. It is used to define and manage database objects such as databases, tables, columns and constraints.

**DDL Commands**
```
Command	        |    Purpose
----------------------------------------
CREATE	        |    Create database/table
ALTER           |    Modify table structure
DROP            |    Delete database/table
TRUNCATE        |	   Remove all records
RENAME          |  	 Rename table
-----------------------------------------
```

### 1. Operations We can do on DataBase:

- Create database        	--- CREATE DATABASE	Create a new database
- Show databases        	--- SHOW DATABASES	Display all databases
- Select database        	--- USE	Select a database to work with
- Alter database	        --- ALTER DATABASE	Modify database properties
- Drop database	          --- DROP DATABASE	Delete a database
- Rename database	        --- No direct RENAME DATABASE in MySQL	Requires migration/recreation approach
- Check current database	--- SELECT DATABASE()	Display selected database

```SQL
-- =====================================================
-- MYSQL DATABASE-LEVEL COMMANDS
-- =====================================================


-- 1. CREATE DATABASE
-- Creates a new database

CREATE DATABASE QA_Practice;


-- 2. SHOW DATABASES
-- Displays all databases in the MySQL server

SHOW DATABASES;


-- 3. SELECT DATABASE
-- Selects a database to work with

USE QA_Practice;


-- 4. ALTER DATABASE
-- Modifies database properties

-- Change character set
ALTER DATABASE QA_Practice
CHARACTER SET = utf8mb4;

-- Change collation
ALTER DATABASE QA_Practice
COLLATE = utf8mb4_0900_ai_ci;

-- Display database properties
SHOW CREATE DATABASE QA_Practice;


-- 5. DROP DATABASE
-- Deletes a database permanently, including its tables and data

-- DROP DATABASE QA_Practice;

-- Safer version: avoids an error if the database doesn't exist
-- DROP DATABASE IF EXISTS QA_Practice;


-- 6. RENAME DATABASE
-- MySQL does not support a direct RENAME DATABASE command.
-- Alternative: create a new database, export the old database,
-- import its data into the new database, verify, and then
-- drop the old database if everything is correct.

-- Example:
-- CREATE DATABASE QA_Automation;


-- 7. CHECK CURRENT DATABASE
-- Displays the currently selected database

SELECT DATABASE();


-- =====================================================
-- END OF DATABASE-LEVEL COMMANDS
```

### 2. Operations We can do on Tables:

1.	Create table	- CREATE TABLE
2.	View tables	  - SHOW TABLES
3.	View table structure - 	DESC, DESCRIBE

```SQL
CREATE table table1(sid INT, sname VARCHAR(100), age INT);

show tables;

desc table1
```



5.	Modify table structure - 	ALTER TABLE

```SQL
-- =====================================================
-- MYSQL ALTER TABLE COMMANDS
-- Database: QA_Practice
-- Table: Employees
-- =====================================================

-- Select database
USE QA_Practice;


-- 1. ADD A SINGLE COLUMN

ALTER TABLE Employees
ADD PhoneNumber VARCHAR(15);


-- 2. ADD MULTIPLE COLUMNS

ALTER TABLE Employees
ADD Address VARCHAR(200),
ADD JoiningDate DATE;


-- 3. MODIFY COLUMN DATATYPE

ALTER TABLE Employees
MODIFY EmployeeName VARCHAR(150);


-- Modify another column datatype

ALTER TABLE Employees
MODIFY Salary DECIMAL(12,2);


-- 4. RENAME COLUMN

ALTER TABLE Employees
RENAME COLUMN EmployeeName TO FullName;


-- 5. RENAME COLUMN AND MODIFY DATATYPE
-- CHANGE COLUMN changes both name and datatype

ALTER TABLE Employees
CHANGE COLUMN FullName EmployeeName VARCHAR(200);


-- 6. DROP A SINGLE COLUMN

ALTER TABLE Employees
DROP COLUMN Gender;


-- 7. DROP MULTIPLE COLUMNS

ALTER TABLE Employees
DROP COLUMN Address,
DROP COLUMN JoiningDate;


-- 8. VIEW TABLE STRUCTURE

DESC Employees;


-- =====================================================
-- END OF ALTER TABLE COMMANDS
-- =====================================================
```

7.	Rename table - 	RENAME TABLE
8.	Delete table - DROP TABLE
9.	Remove all records - 	TRUNCATE TABLE
10.	Constraints - 	PRIMARY KEY, FOREIGN KEY, UNIQUE, etc.

```SQL

-- Rename Table
RENAME TABLE old_table_name TO new_table_name;

-- DROP: Delete complete table
DROP TABLE Employees;

-- TRUNCATE: Remove all records, keep table
TRUNCATE TABLE Employees;

-- DELETE: Remove selected records
DELETE FROM Employees
WHERE EmployeeID = 101;

-- DELETE: Remove all records, keep table
DELETE FROM Employees;
```


## Mind Map

``` SQL
-- ============================================================
-- MYSQL DDL (DATA DEFINITION LANGUAGE) - COMPLETE PRACTICE
-- Database: QA_Practice
-- Table: Employees
-- ============================================================


-- ============================================================
-- SECTION 1: DATABASE-LEVEL OPERATIONS
-- ============================================================

-- 1. CREATE DATABASE
CREATE DATABASE IF NOT EXISTS QA_Practice;


-- 2. SHOW ALL DATABASES
SHOW DATABASES;


-- 3. SELECT DATABASE
USE QA_Practice;


-- 4. ALTER DATABASE - CHANGE CHARACTER SET
ALTER DATABASE QA_Practice
CHARACTER SET = utf8mb4;


-- 5. ALTER DATABASE - CHANGE COLLATION
ALTER DATABASE QA_Practice
COLLATE = utf8mb4_0900_ai_ci;


-- 6. DISPLAY DATABASE PROPERTIES
SHOW CREATE DATABASE QA_Practice;


-- 7. CHECK CURRENT DATABASE
SELECT DATABASE();


-- 8. DROP DATABASE (DESTRUCTIVE - COMMENTED OUT)
-- DROP DATABASE IF EXISTS QA_Practice;


-- ============================================================
-- SECTION 2: TABLE CREATION AND INSPECTION
-- ============================================================

-- 1. CREATE TABLE
CREATE TABLE Employees (
    EmployeeID INT,
    EmployeeName VARCHAR(100),
    Age INT,
    Gender VARCHAR(10),
    Salary DECIMAL(10,2),
    Department VARCHAR(50)
);


-- 2. SHOW ALL TABLES
SHOW TABLES;


-- 3. DISPLAY TABLE STRUCTURE
DESC Employees;

-- Alternative
DESCRIBE Employees;


-- ============================================================
-- SECTION 3: ALTER TABLE OPERATIONS
-- ============================================================

-- 1. ADD A SINGLE COLUMN
ALTER TABLE Employees
ADD PhoneNumber VARCHAR(15);


-- 2. ADD MULTIPLE COLUMNS
ALTER TABLE Employees
ADD Address VARCHAR(200),
ADD JoiningDate DATE;


-- 3. MODIFY COLUMN DATATYPE
ALTER TABLE Employees
MODIFY Salary DECIMAL(12,2);


-- 4. RENAME COLUMN
ALTER TABLE Employees
RENAME COLUMN EmployeeName TO FullName;


-- 5. RENAME COLUMN AND MODIFY DATATYPE
ALTER TABLE Employees
CHANGE COLUMN FullName EmployeeName VARCHAR(200);


-- 6. DROP A SINGLE COLUMN
ALTER TABLE Employees
DROP COLUMN Gender;


-- 7. DROP MULTIPLE COLUMNS
ALTER TABLE Employees
DROP COLUMN Address,
DROP COLUMN JoiningDate;


-- 8. VERIFY TABLE STRUCTURE
DESC Employees;


-- ============================================================
-- SECTION 4: RENAME TABLE
-- ============================================================

-- 1. RENAME TABLE
RENAME TABLE Employees TO EmployeeDetails;


-- 2. VERIFY TABLE NAME
SHOW TABLES;


-- 3. RENAME BACK TO ORIGINAL NAME
RENAME TABLE EmployeeDetails TO Employees;


-- ============================================================
-- SECTION 5: TRUNCATE TABLE
-- ============================================================

-- REMOVE ALL RECORDS BUT KEEP TABLE STRUCTURE
TRUNCATE TABLE Employees;


-- ============================================================
-- SECTION 6: DELETE COMMAND (DML - FOR COMPARISON)
-- ============================================================

-- DELETE SELECTED RECORDS
-- DELETE FROM Employees WHERE EmployeeID = 101;


-- DELETE ALL RECORDS BUT KEEP TABLE STRUCTURE
-- DELETE FROM Employees;


-- ============================================================
-- SECTION 7: DROP TABLE
-- ============================================================

-- 1. DROP TABLE
-- DROP TABLE Employees;


-- 2. DROP TABLE ONLY IF IT EXISTS
-- DROP TABLE IF EXISTS Employees;


-- ============================================================
-- SECTION 8: FINAL VERIFICATION
-- ============================================================

-- SHOW DATABASES
SHOW DATABASES;


-- CHECK CURRENT DATABASE
SELECT DATABASE();


-- SHOW TABLES
SHOW TABLES;


-- DISPLAY EMPLOYEES TABLE STRUCTURE
DESC Employees;


-- ============================================================
-- END OF MYSQL DDL PRACTICE FILE
-- ============================================================
```



