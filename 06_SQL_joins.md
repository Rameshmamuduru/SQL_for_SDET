# SQL JOINS

## 1. What is a JOIN?

A JOIN is used to combine records from two or more tables based on a related column.

### Sample Tables

**Employees**

| EmployeeID | EmployeeName | DeptID |
|---:|---|---:|
| 101 | Ramesh | 1 |
| 102 | Ravi | 2 |
| 103 | Suresh | 3 |
| 104 | Kumar | 4 |

**Departments**

| DeptID | Department |
|---:|---|
| 1 | Testing |
| 2 | Development |
| 3 | DevOps |
| 5 | HR |

---

## 2. INNER JOIN

**Definition:** Returns only the matching records from both tables.

### Query

```sql
SELECT *
FROM Employees e
INNER JOIN Departments d
ON e.DeptID = d.DeptID;
```

### Output

| EmployeeID | EmployeeName | Employees.DeptID | Departments.DeptID | Department |
|---:|---|---:|---:|---|
| 101 | Ramesh | 1 | 1 | Testing |
| 102 | Ravi | 2 | 2 | Development |
| 103 | Suresh | 3 | 3 | DevOps |

**Remember:** Only matching records from both tables.

---

## 3. LEFT JOIN (LEFT OUTER JOIN)

**Definition:** Returns all records from the left table and matching records from the right table. If there is no match, right-table columns contain NULL.

### Query

```sql
SELECT *
FROM Employees e
LEFT JOIN Departments d
ON e.DeptID = d.DeptID;
```

### Output

| EmployeeID | EmployeeName | Employees.DeptID | Departments.DeptID | Department |
|---:|---|---:|---:|---|
| 101 | Ramesh | 1 | 1 | Testing |
| 102 | Ravi | 2 | 2 | Development |
| 103 | Suresh | 3 | 3 | DevOps |
| 104 | Kumar | 4 | NULL | NULL |

**Remember:** All records from the left table.

---

## 4. RIGHT JOIN (RIGHT OUTER JOIN)

**Definition:** Returns all records from the right table and matching records from the left table. If there is no match, left-table columns contain NULL.

### Query

```sql
SELECT *
FROM Employees e
RIGHT JOIN Departments d
ON e.DeptID = d.DeptID;
```

### Output

| EmployeeID | EmployeeName | Employees.DeptID | Departments.DeptID | Department |
|---:|---|---:|---:|---|
| 101 | Ramesh | 1 | 1 | Testing |
| 102 | Ravi | 2 | 2 | Development |
| 103 | Suresh | 3 | 3 | DevOps |
| NULL | NULL | NULL | 5 | HR |

**Remember:** All records from the right table.

---

## 5. FULL OUTER JOIN

**Definition:** Returns all records from both tables. Matching records are combined, and unmatched records contain NULL for the other table's columns.

**Note:** MySQL does not directly support FULL OUTER JOIN. We can achieve it using LEFT JOIN, RIGHT JOIN and UNION.

### Query

```sql
SELECT
    e.EmployeeID,
    e.EmployeeName,
    e.DeptID AS Employee_DeptID,
    d.DeptID AS Department_DeptID,
    d.Department
FROM Employees e
LEFT JOIN Departments d
ON e.DeptID = d.DeptID

UNION

SELECT
    e.EmployeeID,
    e.EmployeeName,
    e.DeptID AS Employee_DeptID,
    d.DeptID AS Department_DeptID,
    d.Department
FROM Employees e
RIGHT JOIN Departments d
ON e.DeptID = d.DeptID;
```

### Output

| EmployeeID | EmployeeName | Employee_DeptID | Department_DeptID | Department |
|---:|---|---:|---:|---|
| 101 | Ramesh | 1 | 1 | Testing |
| 102 | Ravi | 2 | 2 | Development |
| 103 | Suresh | 3 | 3 | DevOps |
| 104 | Kumar | 4 | NULL | NULL |
| NULL | NULL | NULL | 5 | HR |

**Remember:** All records from both tables.

---

## 6. CROSS JOIN

**Definition:** Returns every possible combination of records from two or more tables.

No matching condition (`ON`) is required.

### Query

```sql
SELECT *
FROM Employees
CROSS JOIN Departments;
```

### Calculation

If Employees has 4 records and Departments has 4 records:

`4 × 4 = 16 combinations`

**Remember:** Multiply the number of records in all tables to calculate the total combinations.

### CROSS JOIN with 3 tables

```sql
SELECT *
FROM Products p
CROSS JOIN Colours c
CROSS JOIN Storage s;
```

If:
- Products = 2 records
- Colours = 3 records
- Storage = 4 records

Total combinations:

`2 × 3 × 4 = 24`

---

## 7. SELF JOIN

**Definition:** A SELF JOIN is used to join a table with itself.

### Example: Employees and Managers

**Employees**

| EmployeeID | EmployeeName | ManagerID |
|---:|---|---:|
| 101 | Ramesh | NULL |
| 102 | Ravi | 101 |
| 103 | Suresh | 101 |
| 104 | Kumar | 102 |
| 105 | Mahesh | 102 |

### Query

```sql
SELECT
    e.EmployeeName AS Employee,
    m.EmployeeName AS Manager
FROM Employees e
LEFT JOIN Employees m
ON e.ManagerID = m.EmployeeID;
```

### Output

| Employee | Manager |
|---|---|
| Ramesh | NULL |
| Ravi | Ramesh |
| Suresh | Ramesh |
| Kumar | Ravi |
| Mahesh | Ravi |

**Remember:**
- `e` represents the employee.
- `m` represents the manager.
- Both aliases refer to the same Employees table.

---

## 8. SQL JOIN Summary

| JOIN Type | What does it return? |
|---|---|
| INNER JOIN | Only matching records from both tables |
| LEFT JOIN | All records from the left table and matching records from the right |
| RIGHT JOIN | All records from the right table and matching records from the left |
| FULL OUTER JOIN | All records from both tables |
| CROSS JOIN | All possible combinations |
| SELF JOIN | Joins a table with itself |

## 9. Important Points to Remember

1. INNER JOIN returns matching records only.
2. LEFT JOIN preserves all records from the left table.
3. RIGHT JOIN preserves all records from the right table.
4. FULL OUTER JOIN preserves all records from both tables.
5. CROSS JOIN generates all possible combinations.
6. SELF JOIN joins the same table using aliases.
7. MySQL supports INNER, LEFT, RIGHT, CROSS and SELF JOIN.
8. MySQL does not directly support FULL OUTER JOIN; use UNION to achieve it.
