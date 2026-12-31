# Indexing — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What problem does a database index solve?

**Answer**  
A database index creates an auxiliary sorted or hashed lookup structure so queries can locate matching rows in roughly O(log n) steps instead of scanning every page in a table. Without an index, latency grows linearly with table size; with too many indexes, disk usage and write overhead rise noticeably.

## 2. How does a B-tree support range queries?

**Answer**  
A B-tree stores keys in sorted order inside balanced internal and leaf nodes, with sibling pointers linking adjacent leaves sequentially. A range query like `BETWEEN '2026-01-01' AND '2026-01-31'` descends once to the start boundary and then walks leaf pointers in order until passing the upper bound, avoiding random jumps.

## 3. When would you choose single-column indexes over composite indexes?

**Answer**  
Choose single-column indexes when queries filter independently on different columns in varying combinations, where maintaining every permutation as a composite index would be wasteful. Choose a composite index when queries routinely filter or sort by the same column tuple together, because combining two single-column indexes via bitmap intersection is usually slower than one targeted B-tree scan.

## 4. What changes if you replace unique indexes with nonunique indexes?

**Answer**  
Replacing a unique index with a nonunique index removes the database-enforced guarantee against duplicate keys, allowing concurrent inserts to create duplicates silently. Query planners can also no longer stop scanning after finding the first matching row on an equality lookup, though index maintenance stays otherwise very similar.

## 5. How would you explain the difference between covering indexes and ordinary lookup indexes?

**Answer**  
An ordinary index stores the key columns plus a pointer to the table row, so the engine must perform an extra random heap/table lookup for every requested column not in the index. A covering index includes all columns needed by the query (often via `INCLUDE`), enabling an index-only scan that skips table fetches entirely at the cost of a wider index.

## 6. How do index scans and full table scans differ?

**Answer**  
An index scan navigates the index structure to visit only pages referenced by matching keys, making it much faster when retrieving a small fraction of rows. A full table scan reads every data page sequentially from start to finish, which avoids random I/O and beats an index scan when queries return a large percentage of the table.

## 7. What makes a predicate selective?

**Answer**  
A predicate is selective when it filters out most rows and matches only a tiny fraction of the table—for example, `email = 'a@b.com'` returns 1 row (high selectivity), while `is_active = true` might match 90% of rows (low selectivity). Skewed columns make selectivity value-dependent, so a rare status value benefits from an index while a dominant status does not.

## 8. Why can an index slow down inserts and updates?

**Answer**  
Every `INSERT` must append an entry into each index on the table, potentially triggering B-tree node splits and extra write-ahead log (WAL) records. Every `UPDATE` that modifies an indexed column must remove the old entry and insert the new one, so over-indexing write-heavy tables causes noticeable throughput degradation and cache churn.

## 9. How does column order affect a composite index on (tenant_id, created_at)?

**Answer**  
A B-tree sorts by the leftmost column first and uses subsequent columns only to break ties, so `(tenant_id, created_at)` efficiently serves filters on `tenant_id` alone or `tenant_id` plus a `created_at` range. It cannot efficiently satisfy queries filtering solely by `created_at` without `tenant_id`, because timestamps are scattered across every tenant's leaf range.

## 10. Which index would you consider for tickets filtered by organization and status and sorted by newest first?

**Answer**  
Put equality filter columns (`org_id`, `status`) first, followed by the sort column (`created_at DESC`)—and append `id DESC` if ties need deterministic pagination. This equality-then-sort order lets the engine seek directly into one slice and stream rows already sorted without an extra filesort step.

```sql
CREATE INDEX idx_tickets_org_status_created
ON tickets (org_id, status, created_at DESC, id DESC);
```

## 11. Why might a function applied to an indexed timestamp prevent an efficient lookup?

**Answer**  
Wrapping a column in a function like `DATE(created_at) = '2026-04-01'` hides the raw stored key order from the B-tree, making the predicate non-sargable and forcing a full scan unless a matching expression index exists. Rewrite it as a half-open range so the index remains directly searchable.

```sql
-- Non-sargable: defeats index on created_at
SELECT id FROM events WHERE DATE(created_at) = '2026-04-01';

-- Sargable: uses index range scan on created_at
SELECT id FROM events
WHERE created_at >= '2026-04-01 00:00:00'
  AND created_at <  '2026-04-02 00:00:00';
```

## 12. When could a table scan outperform an index lookup?

**Answer**  
A full table scan beats an index lookup on very small tables (where everything fits in a few pages), on low-selectivity predicates matching a large share of rows (typically above 10–20%), or when random table lookups from an unclustered index cost more I/O than sequential reads across the whole heap.

## 13. What evidence in a query plan suggests a bad row estimate?

**Answer**  
Running `EXPLAIN ANALYZE` exposes a large gap between planned `rows` and `actual rows`—for example, the planner estimates 5 rows and picks a nested-loop index scan, yet execution returns 50,000 rows. Stale table statistics, skewed values, or correlated filter columns (`country = 'US' AND currency = 'USD'`) commonly cause this mismatch.

## 14. How would you identify a redundant index?

**Answer**  
Look for an index whose leading columns form an exact prefix of another index with the same sort direction and uniqueness semantics—for example, `(org_id)` is usually redundant alongside `(org_id, created_at)`. Also inspect usage stats to flag indexes with zero scans and high write counts, while remembering to keep unique constraints and foreign-key support indexes intact.

```sql
-- PostgreSQL: find unused non-unique indexes
SELECT schemaname, relname AS table_name, indexrelname AS index_name, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

## 15. How would you evaluate index benefits under a mixture of reads and writes?

**Answer**  
Benchmark realistic read and write ratios on production-like data volumes, measuring p95/p99 query latency alongside insert/update throughput, WAL generation, buffer cache hit rate, and index size on disk. Validate that the candidate index speeds up hot read paths enough to justify the measured write amplification—don't judge solely by a single `SELECT`'s `EXPLAIN` plan.

## 16. What can explain a query slowing down despite an unchanged schema?

**Answer**  
Common causes include data growth crossing memory or buffer-cache thresholds, stale statistics causing a plan flip from index scan to sequential scan or nested loop, parameter sniffing with skewed data distributions, table/index bloat from heavy updates, lock contention, or background I/O spikes from backups and compactions.
