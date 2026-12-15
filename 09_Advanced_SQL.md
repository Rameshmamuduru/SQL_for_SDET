## Subqueries:
A subquery is a SQL query written inside another SQL query.
- In simple words:
  - Inner query executes to retrieve a result.
  - Outer query uses that result to retrieve the final data.

 **Requirement**: Find policies whose premium is greater than the average premium of all policies.
 ```sql
SELECT *
FROM policies
WHERE premium_amount > (
    SELECT AVG(premium_amount)
    FROM policies
);
```

**Types of Subqueries**
**1. Single Row Subquery**
A subquery that returns only one row (one value in our examples).
```SQL
SELECT *
FROM policies
WHERE premium_amount > (
    SELECT premium_amount
    FROM policies
    WHERE policy_number = 'POL10001'
);
```
- How it works:
1. Inner query retrieves the premium of POL10001.
2. Suppose it returns ₹12,000.
3. Outer query retrieves policies with a premium greater than ₹12,000.

**2. Multiple-row subquery**
Definition: A subquery that returns multiple rows (multiple values).

- We commonly use these operators:
```
Operator	Purpose
IN	Matches any value in the returned list
NOT IN	Excludes values in the returned list
ANY	Compares with at least one returned value
ALL	Compares with every returned value
EXISTS	Checks whether the subquery returns any rows
NOT EXISTS	Checks whether the subquery returns no rows
```

## correlated subquery
A correlated subquery is a subquery that depends on the outer query.
Unlike a normal subquery, the inner query references a column from the outer query and is evaluated for each outer row.
```sql
SELECT *
FROM policies p1
WHERE premium_amount > (
    SELECT AVG(p2.premium_amount)
    FROM policies p2
    WHERE p2.customer_id = p1.customer_id
);
```

## UNION
Definition: Combines query results and removes duplicate rows.
```sql
SELECT customer_id FROM policies
WHERE policy_status = 'Active'

UNION

SELECT customer_id FROM policies
WHERE policy_status = 'Pending';
```
### UNION ALL
Definition: Combines query results but retains duplicates.
```sql
SELECT customer_id FROM policies
WHERE policy_status = 'Active'

UNION ALL

SELECT customer_id FROM policies
WHERE policy_status = 'Pending';
```
### CASE in SQL?
CASE is used to apply conditional logic in SQL.
```sql
SELECT
    policy_id,
    premium_amount,
    CASE
        WHEN premium_amount > 20000 THEN 'High Premium'
        WHEN premium_amount > 12000 THEN 'Medium Premium'
        ELSE 'Low Premium'
    END AS premium_category
FROM policies;
```
## CTE
CTE stands for Common Table Expression.
A CTE is a temporary named result set that you define using the WITH keyword and use inside a SQL statement.
```sql
WITH rs1 AS (SELECT customer_id FROM policies
WHERE policy_status = 'Active'),
rs2 AS (SELECT customer_id FROM policies
WHERE policy_status = 'Pending')




SELECT * FROM rs1

UNION ALL

SELECT * FROM rs2;
```















