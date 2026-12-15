# MySQL – Level 4: SQL Functions & Conditions

## Objective
Retrieve, calculate, format, classify, and group database records using SQL functions and conditions.

---

# 1. Aggregate Functions

Aggregate functions perform calculations on multiple rows and return a single result.

| Function | Purpose |
|---|---|
| COUNT() | Counts records |
| SUM() | Calculates total |
| AVG() | Calculates average |
| MIN() | Finds minimum value |
| MAX() | Finds maximum value |

### 1.1 COUNT()

Counts records in a table.

```sql
-- Count all employees
SELECT COUNT(*) AS TotalEmployees
FROM Employees;

-- Count employees with a non-NULL salary
SELECT COUNT(Salary) AS EmployeesWithSalary
FROM Employees;
```

**Remember:**
- `COUNT(*)` counts all rows.
- `COUNT(column)` counts only non-NULL values.

### 1.2 SUM()

Calculates the total of a numeric column.

```sql
SELECT SUM(Salary) AS TotalSalary
FROM Employees;
```

### 1.3 AVG()

Calculates the average of a numeric column.

```sql
SELECT AVG(Salary) AS AverageSalary
FROM Employees;
```

### 1.4 MIN()

Finds the smallest value.

```sql
SELECT MIN(Salary) AS MinimumSalary
FROM Employees;
```

### 1.5 MAX()

Finds the largest value.

```sql
SELECT MAX(Salary) AS MaximumSalary
FROM Employees;
```

---

# 2. String Functions

String functions manipulate and retrieve information from text values.
``` Table
Function	Purpose	Database testing usage
CONCAT()	- Combines strings	Validate full names
LENGTH()	- Returns string length in bytes	Validate stored string size
CHAR_LENGTH()	- Returns number of characters	Validate character count
UPPER()	- Converts to uppercase	Validate case conversion
LOWER()	- Converts to lowercase	Validate normalized email
SUBSTRING()	- Extracts part of a string	Validate partial IDs
TRIM()	Removes-  leading/trailing spaces	Validate unwanted spaces
REPLACE()	- Replaces specified text	Validate data correction
LEFT()	Extracts- characters from left	Validate prefixes
RIGHT()	- Extracts characters from right	Validate suffixes
LOCATE()	- Finds substring position	Validate character occurrence
REVERSE()	- Reverses a string	Specialized string checks
```

### 2.1 CONCAT()

Joins two or more strings.

```sql
SELECT CONCAT(EmployeeName, ' - ', Department) AS EmployeeDetails
FROM Employees;
```

### 2.2 LENGTH()

Returns the length of a string in bytes.

```sql
SELECT EmployeeName,
       LENGTH(EmployeeName) AS NameLength
FROM Employees;
```

### 2.3 CHAR_LENGTH()

Returns the number of characters.

```sql
SELECT EmployeeName,
       CHAR_LENGTH(EmployeeName) AS CharacterCount
FROM Employees;
```

### 2.4 UPPER()

Converts text into uppercase.

```sql
SELECT UPPER(EmployeeName) AS UppercaseName
FROM Employees;
```

### 2.5 LOWER()

Converts text into lowercase.

```sql
SELECT LOWER(EmployeeName) AS LowercaseName
FROM Employees;
```

### 2.6 SUBSTRING()

Extracts part of a string.

**Syntax:**

```sql
SUBSTRING(string, start_position, length)
```

Example:

```sql
SELECT EmployeeName,
       SUBSTRING(EmployeeName, 1, 3) AS ShortName
FROM Employees;
```

**Remember:** String positions start from 1.

---

# 3. Numeric Functions

Numeric functions perform calculations on numeric values.

| Function | Purpose |
|---|---|
| ROUND() | Rounds a number |
| ABS() | Returns absolute value |
| MOD() | Returns remainder |

### 3.1 ROUND()

Rounds a number to the specified decimal places.

```sql
SELECT ROUND(4567.89, 0) AS Result;
-- Result: 4568

SELECT ROUND(4567.89, 1) AS Result;
-- Result: 4567.9

SELECT ROUND(4567.89, 2) AS Result;
-- Result: 4567.89
```

Example using Employees:

```sql
SELECT EmployeeName,
       ROUND(Salary, 0) AS RoundedSalary
FROM Employees;
```

### 3.2 ABS()

Returns the absolute value of a number.

```sql
SELECT ABS(-100) AS Result;
-- Result: 100
```

### 3.3 MOD()

Returns the remainder after division.

```sql
SELECT MOD(10, 2) AS Result;
-- Result: 0

SELECT MOD(10, 3) AS Result;
-- Result: 1
```

Example: Find employees with even EmployeeIDs.

```sql
SELECT *
FROM Employees
WHERE MOD(EmployeeID, 2) = 0;
```

Find employees with odd EmployeeIDs.

```sql
SELECT *
FROM Employees
WHERE MOD(EmployeeID, 2) = 1;
```

---

# 4. Date Functions

Date functions work with date and time values.

| Function | Purpose |
|---|---|
| NOW() | Returns current date and time |
| CURDATE() | Returns current date |
| DATE_FORMAT() | Formats a date |
| DATEDIFF() | Calculates difference between two dates |

### 4.1 NOW()

Returns the current date and time.

```sql
SELECT NOW() AS CurrentDateTime;
```

### 4.2 CURDATE()

Returns the current date.

```sql
SELECT CURDATE() AS CurrentDate;
```

### 4.3 DATE_FORMAT()

Formats a date into the required format.

**Syntax:**

```sql
DATE_FORMAT(date, format)
```

Example:

```sql
SELECT DATE_FORMAT(CURDATE(), '%d-%m-%Y') AS FormattedDate;
```

Common format specifiers:

| Format | Meaning | Example |
|---|---|---|
| %d | Day (two digits) | 07 |
| %m | Month (two digits) | 12 |
| %Y | Year (four digits) | 2026 |
| %y | Year (two digits) | 26 |
| %M | Full month name | December |
| %b | Short month name | Dec |
| %W | Full weekday name | Monday |

Example using an employee joining date:

```sql
SELECT EmployeeName,
       DATE_FORMAT(JoiningDate, '%d-%m-%Y') AS FormattedJoiningDate
FROM Employees;
```

**Note:** `JoiningDate` must exist in your Employees table.

### 4.4 DATEDIFF()

Calculates the difference between two dates in days.

**Syntax:**

```sql
DATEDIFF(date1, date2)
```

Calculation:

`date1 - date2`

Example:

```sql
SELECT DATEDIFF('2026-12-07', '2026-12-01') AS DaysDifference;
-- Result: 6
```

Find the number of days since employees joined:

```sql
SELECT EmployeeName,
       DATEDIFF(CURDATE(), JoiningDate) AS DaysWorked
FROM Employees;
```

**Remember:**
- `DATEDIFF()` returns the difference in days.
- It ignores the time portion.
- The first date is subtracted by the second date.

---

# 5. Conditional Functions

Conditional functions return different values based on conditions.

| Function | Purpose |
|---|---|
| IF() | Checks a condition and returns one of two values |
| CASE | Checks multiple conditions and returns matching results |

## 5.1 IF()

Returns one value if the condition is TRUE and another if it is FALSE.

**Syntax:**

```sql
IF(condition, value_if_true, value_if_false)
```

Example 1: Salary classification.

```sql
SELECT EmployeeName,
       Salary,
       IF(Salary >= 40000, 'High Salary', 'Low Salary') AS SalaryStatus
FROM Employees;
```

Example 2: Age eligibility.

```sql
SELECT EmployeeName,
       Age,
       IF(Age >= 18, 'Eligible', 'Not Eligible') AS Eligibility
FROM Employees;
```

Example 3: Department classification.

```sql
SELECT EmployeeName,
       Department,
       IF(Department = 'Testing', 'QA Team', 'Other Team') AS TeamName
FROM Employees;
```

## 5.2 CASE

Used when we need to check multiple conditions.

**Syntax:**

```sql
SELECT column_name,
       CASE
           WHEN condition1 THEN result1
           WHEN condition2 THEN result2
           WHEN condition3 THEN result3
           ELSE default_result
       END AS AliasName
FROM Employees;
```

Example 1: Salary classification.

```sql
SELECT EmployeeName,
       Salary,
       CASE
           WHEN Salary >= 60000 THEN 'High Salary'
           WHEN Salary >= 40000 THEN 'Medium Salary'
           WHEN Salary < 40000 THEN 'Low Salary'
           ELSE 'Unknown'
       END AS SalaryCategory
FROM Employees;
```

Example 2: Age classification.

```sql
SELECT EmployeeName,
       Age,
       CASE
           WHEN Age < 25 THEN 'Junior'
           WHEN Age BETWEEN 25 AND 35 THEN 'Mid-Level'
           WHEN Age > 35 THEN 'Senior'
           ELSE 'Unknown'
       END AS EmployeeLevel
FROM Employees;
```

Example 3: Department classification.

```sql
SELECT EmployeeName,
       Department,
       CASE
           WHEN Department = 'Testing' THEN 'QA Team'
           WHEN Department = 'Development' THEN 'Development Team'
           WHEN Department = 'HR' THEN 'Human Resources'
           ELSE 'Other Team'
       END AS TeamName
FROM Employees;
```

### IF() vs CASE

| IF() | CASE |
|---|---|
| Best for simple two-way conditions | Best for multiple conditions |
| Checks one condition | Can check multiple conditions |
| Uses IF(condition, true, false) | Uses WHEN, THEN, ELSE, END |

**Remember:** Use `IF()` for simple TRUE/FALSE decisions and `CASE` for multiple conditions.

---

# 6. NULL Handling Functions

NULL handling functions help us manage missing or NULL values.

| Function | Purpose |
|---|---|
| IFNULL() | Replaces NULL with an alternative value |
| COALESCE() | Returns the first non-NULL value |

## 6.1 IFNULL()

Returns an alternative value when the given value is NULL.

**Syntax:**

```sql
IFNULL(value, alternative_value)
```

Example 1: Display salary.

```sql
SELECT EmployeeName,
       IFNULL(Salary, 0) AS Salary
FROM Employees;
```

If salary is NULL, it displays 0.

Example 2: Display department.

```sql
SELECT EmployeeName,
       IFNULL(Department, 'Not Assigned') AS Department
FROM Employees;
```

If department is NULL, it displays `Not Assigned`.

## 6.2 COALESCE()

Returns the first non-NULL value from a list of values.

**Syntax:**

```sql
COALESCE(value1, value2, value3, ...)
```

Example 1:

```sql
SELECT COALESCE(NULL, NULL, 'Testing', 'Development') AS Department;
```

Result:

```text
Testing
```

Example 2:

```sql
SELECT EmployeeName,
       COALESCE(Department, 'Not Assigned') AS Department
FROM Employees;
```

### IFNULL() vs COALESCE()

| IFNULL() | COALESCE() |
|---|---|
| Accepts exactly two arguments | Accepts two or more arguments |
| Checks one value for NULL | Checks multiple values |
| Returns alternative if first value is NULL | Returns the first non-NULL value |

**Remember:** `IFNULL()` handles one value with a fallback. `COALESCE()` checks multiple values and returns the first non-NULL value.

---

# 7. Grouping – GROUP BY and HAVING

Grouping is used to organize records into groups and perform calculations on each group.

| Clause | Purpose |
|---|---|
| GROUP BY | Groups records with the same values |
| HAVING | Filters grouped results |

## 7.1 GROUP BY

Groups rows that have the same values in a specified column.

**Syntax:**

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM Employees
GROUP BY column_name;
```

Example 1: Count employees in each department.

```sql
SELECT Department,
       COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY Department;
```

Example 2: Calculate average salary by department.

```sql
SELECT Department,
       AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY Department;
```

Example 3: Find highest salary in each department.

```sql
SELECT Department,
       MAX(Salary) AS HighestSalary
FROM Employees
GROUP BY Department;
```

Example 4: Find total salary paid by each department.

```sql
SELECT Department,
       SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY Department;
```

Example 5: Group by multiple columns.

```sql
SELECT Department,
       Gender,
       COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY Department, Gender;
```

**Remember:** GROUP BY is commonly used with aggregate functions such as COUNT(), SUM(), AVG(), MIN(), and MAX().

## 7.2 HAVING

Filters grouped results after GROUP BY.

**Syntax:**

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM Employees
GROUP BY column_name
HAVING condition;
```

Example 1: Find departments having more than 3 employees.

```sql
SELECT Department,
       COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY Department
HAVING COUNT(*) > 3;
```

Example 2: Find departments where average salary is greater than 40000.

```sql
SELECT Department,
       AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY Department
HAVING AVG(Salary) > 40000;
```

Example 3: Find departments where total salary is greater than 100000.

```sql
SELECT Department,
       SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY Department
HAVING SUM(Salary) > 100000;
```

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual records | Filters grouped results |
| Applied before GROUP BY | Applied after GROUP BY |
| Commonly used with normal column conditions | Commonly used with aggregate conditions |

Example using WHERE and HAVING together:

```sql
SELECT Department,
       COUNT(*) AS TotalEmployees,
       AVG(Salary) AS AverageSalary
FROM Employees
WHERE Salary > 20000
GROUP BY Department
HAVING COUNT(*) >= 2;
```

Explanation:

1. WHERE filters employees whose salary is greater than 20000.
2. GROUP BY groups the remaining employees by department.
3. COUNT() counts employees in each department.
4. HAVING keeps departments with at least two employees.

**Remember:** WHERE filters rows; HAVING filters groups.

---

# 8. Quick Revision Table

| Category | Functions / Clauses |
|---|---|
| Aggregate | COUNT(), SUM(), AVG(), MIN(), MAX() |
| String | CONCAT(), LENGTH(), CHAR_LENGTH(), UPPER(), LOWER(), SUBSTRING() |
| Numeric | ROUND(), ABS(), MOD() |
| Date | NOW(), CURDATE(), DATE_FORMAT(), DATEDIFF() |
| Conditional | IF(), CASE |
| NULL Handling | COALESCE(), IFNULL() |
| Grouping | GROUP BY, HAVING |

---

# 9. Important SQL Execution Order

A simplified logical processing order for a SELECT query:

1. FROM
2. WHERE
3. GROUP BY
4. HAVING
5. SELECT
6. ORDER BY
7. LIMIT

Example:

```sql
SELECT Department,
       COUNT(*) AS TotalEmployees
FROM Employees
WHERE Salary > 20000
GROUP BY Department
HAVING COUNT(*) >= 2
ORDER BY TotalEmployees DESC
LIMIT 5;
```

---

# 10. Important Interview Questions

1. What are aggregate functions in MySQL?
2. What is the difference between COUNT(*) and COUNT(column)?
3. What is the difference between LENGTH() and CHAR_LENGTH()?
4. What is the purpose of CONCAT()?
5. What is the difference between NOW() and CURDATE()?
6. What does DATEDIFF() return?
7. What is the difference between IF() and CASE?
8. What is the difference between IFNULL() and COALESCE()?
9. What is GROUP BY used for?
10. What is the difference between WHERE and HAVING?
11. Can we use aggregate functions with GROUP BY?
12. Can we use WHERE and HAVING in the same query?

---

# Important Notes

- `Employees` is the practice table used in these examples.
- Known columns: `EmployeeID`, `EmployeeName`, `Age`, `Gender`, `Salary`, `Department`.
- `JoiningDate` examples require that column to exist in your table. Add it before executing those examples if it is not already present.
- SQL keywords are case-insensitive in MySQL, but consistent uppercase formatting improves readability.
- Always test queries using SELECT before performing UPDATE or DELETE operations.
