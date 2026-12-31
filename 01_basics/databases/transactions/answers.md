# Transactions — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What belongs inside a transaction boundary?

**Answer**  
Include only the minimal set of database reads and writes that must succeed or fail together to preserve a business invariant—such as creating an order, inserting its line items, and decrementing stock. Keep input validation, formatting, logging, and slow external network calls outside the transaction so locks stay brief.

## 2. What do atomicity, consistency, isolation and durability each protect?

**Answer**  
Atomicity ensures a transaction is all-or-nothing so crashes never leave half-finished updates. Consistency guarantees constraints and invariants hold before and after every committed transaction. Isolation prevents concurrent transactions from corrupting each other's intermediate views, and durability ensures committed data survives crashes via persistent logs.

## 3. How do commit, rollback and savepoints differ?

**Answer**  
`COMMIT` makes all changes in the current transaction permanent and releases its locks. `ROLLBACK` discards *every* uncommitted change since `BEGIN`. A `SAVEPOINT` places a named checkpoint inside an active transaction so `ROLLBACK TO SAVEPOINT` undoes only work after that marker without aborting earlier valid steps.

## 4. How would you explain the difference between dirty reads and nonrepeatable reads?

**Answer**  
A dirty read observes *uncommitted* data written by another transaction that may later roll back—returning values that never officially existed. A nonrepeatable read observes *committed* updates: reading the same row twice inside one transaction yields different values because another transaction committed a modification in between.

## 5. How do phantom reads and nonrepeatable reads differ?

**Answer**  
A nonrepeatable read occurs when an existing row you already read gets *updated or deleted* by a concurrent commit before you re-read it. A phantom read occurs when re-running the *same range query* (`WHERE status = 'open'`) returns newly *inserted* (or removed) rows that change the matching set itself.

## 6. What distinguishes optimistic concurrency from pessimistic locking?

**Answer**  
Pessimistic locking acquires row locks up front (`SELECT ... FOR UPDATE`), blocking competing writers until commit—best when contention is high and retries are costly. Optimistic concurrency skips read locks and checks a version or timestamp column during `UPDATE`, aborting and retrying only on conflict—best when conflicts are rare.

## 7. How does a deadlock differ from an ordinary wait for a row lock?

**Answer**  
In an ordinary lock wait, transaction A waits for transaction B to finish, and once B commits or rolls back, A proceeds automatically. In a deadlock, A waits for a lock held by B while B waits for a lock held by A—forming a cycle neither can break until the database detects it and aborts one victim transaction.

## 8. How could two reviewers overwrite each other's decisions?

**Answer**  
This is a lost-update anomaly: Reviewer A and Reviewer B both read a ticket in state `pending`, make conflicting decisions locally, and run blind `UPDATE tickets SET decision = ... WHERE id = ?`. Whichever update executes last silently wipes out the first reviewer's decision unless guarded by a `version` column or status check.

```sql
-- Optimistic guard: succeeds only if version has not changed since read
UPDATE reviews
SET decision = 'approved', version = version + 1
WHERE id = 42 AND version = 3;
-- Check affected_rows == 1; if 0, reload and surface the conflict
```

## 9. How would you implement a balance transfer that either completes both updates or neither?

**Answer**  
Wrap both balance updates inside a single explicit transaction, lock both account rows in deterministic ID order to avoid deadlocks, verify sufficient funds atomically on the source row, and roll back completely if any step raises an error or affects zero rows.

```sql
BEGIN;

SELECT id, balance
FROM accounts
WHERE id IN (101, 202)
ORDER BY id ASC
FOR UPDATE;

UPDATE accounts
SET balance = balance - 50.00
WHERE id = 101 AND balance >= 50.00;
-- App verifies rowcount == 1; otherwise ROLLBACK

UPDATE accounts
SET balance = balance + 50.00
WHERE id = 202;
-- App verifies rowcount == 1; otherwise ROLLBACK

COMMIT;
```

## 10. How do you ensure two concurrent orders cannot reserve the last item twice?

**Answer**  
Perform a single atomic conditional `UPDATE` checking `stock >= requested_qty` (or lock the inventory row with `SELECT ... FOR UPDATE` inside a transaction) and check `rowcount == 1`. Avoid reading stock in Python first and updating blindly afterward, which races under concurrency.

```sql
BEGIN;

UPDATE inventory
SET stock = stock - 1
WHERE sku = 'WIDGET-9' AND stock >= 1;
-- If affected_rows == 0, ROLLBACK and return "out of stock"

INSERT INTO orders (sku, quantity, status)
VALUES ('WIDGET-9', 1, 'reserved');

COMMIT;
```

## 11. Why avoid calling a slow external API inside a database transaction?

**Answer**  
Holding a transaction open during an HTTP call keeps row locks, MVCC snapshots, and connection-pool slots tied up for seconds instead of milliseconds—quickly exhausting pools and blocking unrelated writers on timeout or retry storms. Commit a pending local state first, call the external API afterward, and finalize via an idempotent follow-up update or outbox worker.

## 12. How could consistent lock ordering reduce deadlocks?

**Answer**  
Deadlocks require a circular wait (A holds X waiting for Y, while B holds Y waiting for X). If every code path locks multiple rows in the same canonical order—for example, always sorting account IDs ascending before `SELECT ... FOR UPDATE`—one transaction simply waits cleanly behind the other, eliminating cycles.

## 13. When is retrying an aborted transaction safe?

**Answer**  
Retrying is safe when the transaction aborted cleanly before commit (such as serialization failure or deadlock victim) and contains no non-idempotent side effects like charging a card or sending an email. Re-run the *entire* transaction from `BEGIN` with bounded attempts and jittered exponential backoff—never retry just one failed statement mid-transaction.

## 14. How should a client handle a lost connection immediately after a commit request?

**Answer**  
Treat the outcome as *unknown*, not failed—the server may have committed just before the socket dropped. Query by a unique client-generated `idempotency_key` (or business reference) after reconnecting to check whether the record exists before deciding whether to retry, preventing duplicate charges or orders.

## 15. How would you test an isolation guarantee with two database connections?

**Answer**  
Open two independent connections (`c1`, `c2`) with autocommit disabled, interleave exact SQL steps deterministically (for example, `c1` reads a row, `c2` updates and commits it, then `c1` re-reads), and assert the expected behavior under the target isolation level—such as unchanged reads for `REPEATABLE READ` or a serialization error under `SERIALIZABLE`.

```python
# Conceptual test with two independent DB connections (autocommit=False)
c1.execute("BEGIN;")
first = c1.execute("SELECT balance FROM accounts WHERE id = 1;").fetchone()

c2.execute("BEGIN;")
c2.execute("UPDATE accounts SET balance = balance + 10 WHERE id = 1;")
c2.commit()

second = c1.execute("SELECT balance FROM accounts WHERE id = 1;").fetchone()
c1.rollback()
# Under REPEATABLE READ (snapshot), assert first == second
```
