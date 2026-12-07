## Data Quary Launguage:

### 1. Using WHERE Condition
```SQL
SELECT column_name
FROM table_name
WHERE condition;

SELECT *
FROM Employees
WHERE Age = 25;

SELECT *
FROM Employees
WHERE Department = 'Testing';
```

```
Operator  | 	Meaning
=	        |   Equal to
!= or <>  | 	Not equal to
>	        |  Greater than
<	        |  Less than
>=	      |  Greater than or equal to
<=	      |  Less than or equal to
```

### 2. Using Distinct KeyWords
```SQL
SELECT DISTINCT Department, Gender
FROM Employees;

SELECT DISTINCT Department, Gender
FROM Employees
WHERE Age > 25;

SELECT DISTINCT Department
FROM Employees;
```

### 3. Using OrderBy
ORDER BY is used to sort records in ascending or descending order based on one or more columns.

**Syntax**
```SQL
SELECT column_name
FROM table_name
ORDER BY column_name ASC;
```

- ASC	Ascending order (default)
- DESC	Descending order

```SQL
SELECT *
FROM Employees
ORDER BY Age ASC;

SELECT *
FROM Employees
ORDER BY Salary DESC;

SELECT *
FROM Employees
ORDER BY Salary;

// Multiple columns
SELECT *
FROM Employees
ORDER BY Department ASC, Salary DESC;

SELECT *
FROM Employees
WHERE Department = 'Testing'
ORDER BY Salary DESC;
```

### 4. Using LIMIT

```SQL
SELECT *
FROM Employees
LIMIT 5;

SELECT *
FROM Employees
ORDER BY Salary DESC
LIMIT 3;

SELECT *
FROM Employees
WHERE Department = 'Testing'
ORDER BY Salary DESC
LIMIT 2;
```

### 5. Using OFFSET
OFFSET is used to skip a specified number of records before returning the remaining records.
- It is commonly used with LIMIT for pagination.

```SQL
SELECT *
FROM Employees
LIMIT 5 OFFSET 2;
```
- OFFSET 2 skips the first 2 records.
- LIMIT 5 retrieves the next 5 records.


```SQL
SELECT *
FROM Employees
LIMIT 2, 5;
```
- First value 2 = OFFSET (records to skip).
- Second value 5 = LIMIT (records to retrieve).
  
### 6. Aliases (AS)
An Alias is a temporary name given to a column or table in a SQL query.

**There are two types:**

1. Column Alias
```SQL
SELECT column_name AS alias_name
FROM table_name;

SELECT EmployeeName Name,
       Salary MonthlySalary
FROM Employees;

```
3. Table Alias
```sql
SELECT E.EmployeeName,
       E.Salary
FROM Employees AS E;

SELECT E.EmployeeName,
       E.Salary
FROM Employees E;
```

### 7. AND / OR
AND and OR are logical operators used to combine multiple conditions in a SQL query.
- AND: All conditions must be true.
```sql
SELECT *
FROM Employees
WHERE Age > 25
AND Salary > 40000;

SELECT *
FROM Employees
WHERE Department = 'Testing'
AND Age > 25
AND Salary > 40000;

```
- OR: At least one condition must be true.
```sql
SELECT *
FROM Employees
WHERE Department = 'HR'
OR Department = 'Testing';

SELECT *
FROM Employees
WHERE Department = 'HR'
OR Department = 'Testing'
OR Department = 'Support';

```

```sql
SELECT *
FROM Employees
WHERE (Department = 'Testing' AND Salary > 40000)
OR Department = 'HR';
```

### 8. IN / NOT IN
IN and NOT IN are used to check whether a column value matches or does not match any value in a specified list.
- IN: Retrieves records matching any value in the list.
```sql
SELECT *
FROM Employees
WHERE Department IN ('HR', 'Testing', 'Support');

this is equivalent to

SELECT *
FROM Employees
WHERE Department = 'HR'
OR Department = 'Testing'
OR Department = 'Support';
```

- NOT IN: Retrieves records that do not match any value in the list.
```sql
SELECT *
FROM Employees
WHERE Department NOT IN ('HR', 'Testing', 'Support');

SELECT *
FROM Employees
WHERE Department != 'HR'
AND Department != 'Testing'
AND Department != 'Support';
```

### 9.BETWEEN
BETWEEN is used to retrieve records within a specified range of values.

It is commonly used with:
- Numbers (Salary, Age, EmployeeID)
- Dates (JoiningDate, DateOfBirth)

```sql
SELECT *
FROM Employees
WHERE Salary BETWEEN 30000 AND 50000;

SELECT *
FROM Employees
WHERE Salary NOT BETWEEN 30000 AND 50000;

SELECT *
FROM Employees
WHERE Salary BETWEEN 30000 AND 50000
AND Department = 'Testing';

SELECT *
FROM Employees
WHERE Salary BETWEEN 30000 AND 60000
ORDER BY Salary DESC;
```
### 10.LIKE and Not Like
LIKE is used to search for records based on a specific pattern in a column.
It is commonly used to search employee names, departments, cities, email addresses, etc.

SQL provides two important wildcard characters:

- **%**	Matches zero or more characters
- **_**	Matches exactly one character

```sql
SELECT *
FROM Employees
WHERE EmployeeName LIKE 'R%';

SELECT *
FROM Employees
WHERE EmployeeName LIKE '%a';

SELECT *
FROM Employees
WHERE EmployeeName LIKE '%am%';

SELECT *
FROM Employees
WHERE EmployeeName LIKE '_a%';
```

```sql
SELECT *
FROM Employees
WHERE EmployeeName LIKE '_____';

SELECT *
FROM Employees
WHERE EmployeeName NOT LIKE 'R%';

SELECT *
FROM Employees
WHERE EmployeeName LIKE 'R%'
AND Department = 'Testing';
```
### 11. IS NULL / IS NOT NULL
NULL represents a missing or unknown value in a database column.
```sql
SELECT *
FROM table_name
WHERE column_name IS NULL;

SELECT *
FROM Employees
WHERE Department IS NOT NULL;

SELECT *
FROM Employees
WHERE Department IS NULL
AND Salary > 30000;

SELECT *
FROM Employees
WHERE Department IS NULL
OR Gender IS NULL;
```













