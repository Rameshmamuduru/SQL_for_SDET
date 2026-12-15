## Index:

An index is a database object that helps MySQL find records faster without scanning the entire table in many queries.

Think of a book's index: instead of reading every page to find a topic, you use the index to locate it.

**Types of Indexes**
```
Primary Key Index	Uniquely identifies each row	policy_id
Unique Index	Prevents duplicate values	policy_number
Normal Index	Improves search performance	customer_id
Composite Index	Indexes multiple columns together	customer_id, policy_status
Full-Text Index	Supports text searching	Product descriptions
```
## View
A View is a virtual table created using a SQL query.

It does not normally store a separate copy of the underlying table data. It stores the query definition and retrieves data from the underlying tables when you query the view.

```sql
CREATE VIEW vw_policy_details AS
SELECT
    c.customer_id,
    c.first_name,
    p.policy_id,
    pr.product_name,
    p.policy_status,
    p.premium_amount
FROM customers c
INNER JOIN policies p
    ON c.customer_id = p.customer_id
INNER JOIN products pr
    ON p.product_id = pr.product_id;
```


