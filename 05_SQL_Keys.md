## **MySQL – Types of Keys**

| No. | Key               | Purpose                                                                                                    |
| --- | ----------------- | ---------------------------------------------------------------------------------------------------------- |
| 1   | **Primary Key**   | Uniquely identifies each record; cannot contain NULL or duplicate values.                                  |
| 2   | **Foreign Key**   | Creates a relationship between two tables.                                                                 |
| 3   | **Unique Key**    | Ensures that values in a column or column combination are unique.                                          |
| 4   | **Candidate Key** | A minimal column or column combination that can uniquely identify a record.                                |
| 5   | **Alternate Key** | A candidate key that was not selected as the primary key.                                                  |
| 6   | **Composite Key** | A key made up of two or more columns.                                                                      |
| 7   | **Super Key**     | Any column combination that uniquely identifies a record, including combinations with unnecessary columns. |
| 8   | **Natural Key**   | A key based on meaningful real-world data.                                                                 |
| 9   | **Surrogate Key** | An artificially generated identifier, such as an auto-increment ID.                                        |

### 1. Primary Key (PK)
Definition: A Primary Key is a column (or combination of columns) that uniquely identifies every record in a table.

**Rules of Primary Key**
1. Duplicate values are not allowed.
2. NULL values are not allowed.
3. Only one PRIMARY KEY constraint per table.
4. It can consist of one column or multiple columns.
   
```sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(100),
    Department VARCHAR(50),
    Salary INT
);
```

### 2. Foreign Key (FK)
A Foreign Key is a column in one table that refers to a key (usually a Primary Key) in another table.

```sql
CREATE TABLE Departments (
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50)
);

CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(100),
    DepartmentID INT,

    FOREIGN KEY (DepartmentID)
    REFERENCES Departments(DepartmentID)
);
```

### 3. Unique Key (UNIQUE)
A Unique Key ensures that all values in a column (or combination of columns) are unique.

```sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(100),
    Email VARCHAR(100) UNIQUE
);
```

### 4.Candidate Key
A Candidate Key is a column or combination of columns that can uniquely identify every record in a table.

**In simple words:**
- A Candidate Key is any column that is eligible to become the Primary Key
- A table can have multiple Candidate Keys, but we select only one as the Primary Key.

### 5.Alternate Key
An Alternate Key is a Candidate Key that was not selected as the Primary Key.

**In simple words:**
- When a table has multiple Candidate Keys, we select one as the Primary Key. The remaining Candidate Keys are called Alternate Keys.
```sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(100),
    Email VARCHAR(100) UNIQUE NOT NULL,
    PhoneNumber VARCHAR(15) UNIQUE NOT NULL
);
```

Important: SQL does not have a separate ALTERNATE KEY keyword. We generally enforce alternate keys using UNIQUE and NOT NULL constraints.





