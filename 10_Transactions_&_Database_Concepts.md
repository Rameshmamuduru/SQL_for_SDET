## What is a Transaction?
A transaction is a group of database operations executed as one logical unit of work.
```sql
START TRANSACTION;

INSERT INTO policies
(policy_id, customer_id, product_id, agent_id,
 policy_status, start_date, premium_amount)
VALUES
(1007, 106, 201, 301, 'Active', '2026-12-15', 12000);

INSERT INTO payments
(payment_id, policy_id, payment_date,
 payment_amount, payment_status)
VALUES
(5007, 1007, '2026-12-15', 12000, 'Success');

COMMIT;
```

## COMMIT
COMMIT is a SQL command used to permanently save the changes made during a transaction.
```sql
START TRANSACTION;

UPDATE policies
SET premium_amount = 15000
WHERE policy_id = 1001;

COMMIT;
```

##SAVEPOINT
A SAVEPOINT creates an intermediate rollback point inside a transaction.

```sql
START TRANSACTION;

-- Operation 1
UPDATE policies
SET premium_amount = 15000
WHERE policy_id = 1001;

-- Create first savepoint
SAVEPOINT sp1;

-- Operation 2
UPDATE policies
SET policy_status = 'Pending'
WHERE policy_id = 1001;

-- Create second savepoint
SAVEPOINT sp2;

-- Operation 3
INSERT INTO payments
(payment_id, policy_id, payment_date,
 payment_amount, payment_status)
VALUES
(5010, 1001, '2026-12-15', 15000, 'Success');
```

Now suppose we want to undo only operation 3.

```sql
ROLLBACK TO SAVEPOINT sp2;
```

## ACID
ACID represents four important properties that ensure database transactions are reliable and maintain data consistency.

**ACID stands for:**

- A – Atomicity ===== Either all operations in a transaction succeed, or none of them are applied.
- C – Consistency ==== A transaction must keep the database in a valid state by respecting constraints and business rules.
- I – Isolation ==== Multiple transactions executing simultaneously should not interfere with each other in an unintended way.
- D – Durability ==== Once a transaction is committed, its changes should survive failures such as a database restart, subject to the database's durability configuration and storage guarantees.

## Isolation Levels
Isolation levels define how one database transaction can see changes made by another transaction when multiple transactions execute simultaneously.
They control how transactions interact with each other.
**1. Read Uncommitted**
One transaction can read changes made by another transaction even before they are committed.
```sql
// transaction-1
START TRANSACTION;
UPDATE policies
SET premium_amount = 20000
WHERE policy_id = 1001;

// transaction-2
SELECT premium_amount
FROM policies
WHERE policy_id = 1001;
```
now we done ROLLBACK;
- Transaction B has read a value that was never committed. **This is called a Dirty Read.**

2. Read Committed
A transaction can read only committed changes made by other transactions. this prevents dirty reads

3. Repeatable Read
If a transaction reads a row, repeated reads of that row return the same values within that transaction's consistent snapshot.

**Example:**
- Transaction A reads premium = ₹12,000.
- Transaction B updates it to ₹20,000 and commits.
- Transaction A reads the same row again.
- Transaction A still sees ₹12,000 in its consistent snapshot.

4. Serializable
Serializable is the strictest transaction isolation level. It makes concurrent transactions behave as though they were executed one after another.


| No. | Isolation Level  | SQL Command                                                 |
| --- | ---------------- | ----------------------------------------------------------- |
| 1   | Read Uncommitted | `SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;` |
| 2   | Read Committed   | `SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;`   |
| 3   | Repeatable Read  | `SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;`  |
| 4   | Serializable     | `SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;`     |

## Locking
Locking is a mechanism MySQL uses to control access to data when multiple transactions work on the same records.

**A. Shared Lock (S Lock)**
Meaning: Allows multiple transactions to read the same row, but prevents conflicting updates while the shared lock is held.
```sql
START TRANSACTION;

SELECT *
FROM policies
WHERE policy_id = 1001
FOR SHARE;

COMMIT;
```
**B. Exclusive Lock (X Lock)**
Meaning: Allows a transaction to modify a row while preventing other transactions from acquiring conflicting locks on that row.
```sql
START TRANSACTION;

SELECT *
FROM policies
WHERE policy_id = 1001
FOR UPDATE;

UPDATE policies
SET premium_amount = 15000
WHERE policy_id = 1001;

COMMIT;
```

























