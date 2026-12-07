## Data Quary Launguage:

**1. Using WHERE Condition**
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

**2. Using Distinct KeyWords**
```SQL
SELECT DISTINCT Department, Gender
FROM Employees;

SELECT DISTINCT Department, Gender
FROM Employees
WHERE Age > 25;

SELECT DISTINCT Department
FROM Employees;
```

**3. Using OrderBy**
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



















