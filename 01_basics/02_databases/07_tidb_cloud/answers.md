# TiDB Cloud — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Why would a project choose managed TiDB over a local database?

**Answer**  
Managed TiDB Cloud provides MySQL-compatible distributed SQL with horizontal scaling, high availability across zones, automated backups, and zero server administration—including serverless tiers that scale down when idle. Choose it when an application outgrows single-node storage or write limits or needs cloud durability, rather than local prototyping where SQLite is simpler.

## 2. How does a distributed SQL system separate query processing from storage?

**Answer**  
Stateless SQL compute nodes (TiDB) parse queries, optimize plans, and handle client connections independently from distributed storage nodes (TiKV) that shard tables into Raft-replicated ranges on disk. Because the layers scale separately, you can add stateless SQL nodes for high query concurrency or add storage nodes for larger datasets without downtime.

## 3. What does MySQL compatibility mean for an existing client?

**Answer**  
Clients communicate using the standard MySQL wire protocol, drivers (like PyMySQL, mysql2, JDBC), ORMs, and most MySQL 8.0 SQL syntax without rewriting queries. However, wire compatibility does not guarantee identical internals—distributed locking, latency profiles, and unsupported features (such as stored procedures or triggers) still need testing.

## 4. Which assumptions should be tested before moving a MySQL schema to TiDB?

**Answer**  
Check for unsupported features (stored procedures, triggers, events, certain full-text indexes), confirm how `AUTO_INCREMENT` gaps or hot monotonic primary keys behave across TiKV regions (consider `AUTO_RANDOM` for write-heavy tables), verify collation/transaction isolation defaults (`READ COMMITTED` vs `SNAPSHOT ISOLATION`), and benchmark multi-statement transactions under network latency.

## 5. How would you configure an encrypted database connection for a hosted API?

**Answer**  
Load host, port, user, password, and CA certificate path from environment variables or a secrets manager (never hardcoded), enforce TLS (`ssl_verify_cert` / `ssl_verify_identity`), and pass them into your MySQL driver or connection pool.

```python
import os
import pymysql

conn = pymysql.connect(
    host=os.environ["TIDB_HOST"],
    port=int(os.environ.get("TIDB_PORT", "4000")),
    user=os.environ["TIDB_USER"],
    password=os.environ["TIDB_PASSWORD"],
    database=os.environ["TIDB_DB"],
    ssl={"ca": os.environ["TIDB_CA_PATH"]},
    ssl_verify_cert=True,
    ssl_verify_identity=True,
)
```

## 6. Why can region choice affect scoring latency?

**Answer**  
Every sequential SQL round-trip pays the physical network latency between the API host and the TiDB cluster—plus extra milliseconds if TiKV Raft consensus spans distant availability zones. Placing the API service and TiDB Cloud cluster in the same cloud provider and region typically drops per-query overhead from tens of milliseconds down to low single digits.

## 7. How would you limit open connections across multiple API workers?

**Answer**  
Configure a bounded connection pool inside each worker process so that `workers × (pool_size + max_overflow)` stays safely below the cluster's connection ceiling, recycle idle connections before server timeouts, and route bursts through an external proxy or serverless pooling layer if worker counts scale dynamically.

```python
from sqlalchemy import create_engine

# e.g., 4 workers * (5 + 2) = 28 max connections
engine = create_engine(
    os.environ["DATABASE_URL"],
    pool_size=5,
    max_overflow=2,
    pool_recycle=300,
    pool_pre_ping=True,
)
```

## 8. What could explain a slow first connection after a period of inactivity?

**Answer**  
Serverless tiers can scale compute resources down or suspend when idle, triggering a cold start on the next request. Additionally, fresh TCP + TLS handshakes, DNS resolution, stale pooled sockets timing out behind NAT/load balancers, and cold buffer caches in TiKV all lengthen that first query before warm pooling stabilizes latency.

## 9. How would you load historical predictions without duplicating rows on retry?

**Answer**  
Define a natural unique constraint (for example, `(model_version, entity_id, predicted_at)` or an `idempotency_key`), then load in bounded batches using `INSERT ... ON DUPLICATE KEY UPDATE` (or `INSERT IGNORE` for immutable logs) so retrying a partially failed batch never creates duplicates.

```sql
INSERT INTO predictions (idempotency_key, entity_id, model_version, score, predicted_at)
VALUES (%s, %s, %s, %s, %s)
ON DUPLICATE KEY UPDATE
    score = VALUES(score),
    predicted_at = VALUES(predicted_at);
```

## 10. How would you investigate transaction conflicts on a frequently updated record?

**Answer**  
Inspect TiDB's slow-query logs, `INFORMATION_SCHEMA.CLUSTER_SLOW_QUERY`, and write-conflict/lock metrics to identify hot keys and overlapping transactions. Check whether optimistic retries or pessimistic lock waits are spiking on a single counter or status row, then shorten transaction scope, shard hot counters, or switch to atomic conditional updates.

## 11. Which database operations belong outside a latency-sensitive scoring request?

**Answer**  
Keep schema migrations, bulk backfill loads, historical analytics aggregations, long audit log exports, model metadata recalculations, and slow cleanup deletes completely out of the synchronous inference path. Inside the scoring request, execute only narrow indexed reads and lightweight asynchronous or batched prediction writes.

## 12. How would you estimate usage and cost for a demonstration deployment?

**Answer**  
Multiply expected requests per second by average SQL queries per request, estimated Request Units (RUs) or read/write bytes per query, and storage growth (rows × avg row size × retention days × replication factor). Check whether serverless free/pay-as-you-go RU quotas cover demo bursts and set hard spending alerts so runaway scripts cannot surprise billing.
