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















