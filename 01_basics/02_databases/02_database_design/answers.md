# Database Design — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What determines the grain of a table?

**Answer**  
The grain is defined by what a single row represents, uniquely identified by its primary key or natural composite key. Deciding it up front prevents accidental duplicates and confused joins—for example, mixing order-level shipping fees with line-item rows inflates totals when summing across items.

## 2. How do primary keys and unique constraints differ?

**Answer**  
A primary key uniquely identifies each row, disallows `NULL` values, and allows only one per table; a unique constraint also prevents duplicate non-null values, but you can declare several per table and (in most SQL dialects) it permits `NULL`s. Use a surrogate or natural primary key for identity and unique constraints for business rules like email addresses.

## 3. What distinguishes natural keys from surrogate keys?

**Answer**  
A natural key comes from real-world domain attributes like an ISO country code or ISBN, whereas a surrogate key is an artificial identifier such as an auto-incrementing integer or UUID with no business meaning. Natural keys avoid extra joins and self-document data, but surrogate keys stay immutable when real-world attributes change (for example, a user updating their email).

## 4. When would you choose foreign keys over application checks?

**Answer**  
Use foreign keys whenever referential integrity must hold regardless of which service, migration, or ad-hoc SQL script writes to the database. Application checks suffer from race conditions under concurrent deletes and get bypassed during bulk imports, whereas database foreign keys enforce parent existence atomically—only skip them when sharding or extreme write throughput requires eventual cleanup.

## 5. What changes if you replace one-to-many relationships with many-to-many relationships?

**Answer**  
Instead of placing a single foreign key column on the child table, you introduce a junction (bridge) table holding foreign keys to both parent tables. That enables flexible associations (for example, tagging orders with multiple labels) at the cost of extra joins, a composite uniqueness rule on the pair, and careful aggregation to avoid row multiplication.

## 6. How would you explain the difference between normalization and denormalization?

**Answer**  
Normalization splits entities into related tables to eliminate redundant data and update anomalies, keeping writes consistent and compact. Denormalization intentionally duplicates selected attributes (like storing `customer_name` on an order summary) to skip expensive joins and accelerate reads, trading slower or more complex updates and temporary staleness for query performance.

## 7. How do views and materialized views differ?

**Answer**  
A standard view is a saved query executed dynamically on each read, so it always reflects current data but recomputes joins and aggregations every time. A materialized view persists the query result on disk for fast reads and supports indexes, but requires explicit or scheduled refreshes and risks serving stale data between updates.

## 8. What problem does first normal form address?

**Answer**  
First normal form (1NF) requires each cell to hold a single atomic value with no repeating groups or comma-separated lists, and each row to be uniquely identifiable. Violating 1NF breaks indexing, filtering, and foreign keys—for example, finding all orders containing product `42` becomes a slow substring scan instead of a keyed lookup.

## 9. How does a partial dependency affect second normal form?

**Answer**  
Second normal form (2NF) applies to tables with composite primary keys and forbids non-key attributes from depending on only part of that key. For example, storing `product_name` in `order_items(order_id, product_id, product_name, qty)` creates a partial dependency on `product_id`, causing redundant text and update anomalies if a product is renamed.

## 10. How can a transitive dependency violate third normal form?

**Answer**  
A transitive dependency occurs when a non-key attribute depends on another non-key attribute rather than directly on the primary key (A → B → C). For example, storing `city` and `state` alongside `zip_code` in `customers` forces repeated updates across many rows when a postal boundary changes; splitting postal metadata into its own table restores 3NF.

## 11. How would you model orders containing several products at historical prices?

**Answer**  
Split order headers from line items using an `order_items` junction table that snapshots `unit_price` at purchase time, preventing future catalog price changes from rewriting past invoices. Enforce non-negative quantities, positive or zero prices, and a composite primary key on `(order_id, product_id)`.

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    created_at TIMESTAMP NOT NULL
);

CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    current_price DECIMAL(10, 2) NOT NULL CHECK (current_price >= 0)
);

CREATE TABLE order_items (
    order_id BIGINT NOT NULL REFERENCES orders(id),
    product_id BIGINT NOT NULL REFERENCES products(id),
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price_at_purchase DECIMAL(10, 2) NOT NULL CHECK (unit_price_at_purchase >= 0),
    PRIMARY KEY (order_id, product_id)
);
```

## 12. What uniqueness constraint would prevent duplicate user-role assignments within one organization?

**Answer**  
Add a composite `UNIQUE` constraint on `(org_id, user_id, role_id)`—or make those three columns the composite primary key if no surrogate ID is needed. Ensure none of the columns are nullable, because SQL treats multiple `NULL`s as distinct in standard unique constraints.

```sql
CREATE TABLE org_user_roles (
    org_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    granted_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (org_id, user_id, role_id)
);
```

## 13. How would you store document versions and their page-level citations?

**Answer**  
Keep a stable `documents` table for identity, an immutable `document_versions` table numbered per document, and a `citations` table referencing a specific `version_id` plus `page_number`. Pinning citations to `version_id` guarantees that uploading a revised PDF never shifts page references or breaks audit trails.

```sql
CREATE TABLE documents (
    id BIGINT PRIMARY KEY,
    title VARCHAR(300) NOT NULL
);

CREATE TABLE document_versions (
    id BIGINT PRIMARY KEY,
    document_id BIGINT NOT NULL REFERENCES documents(id),
    version_no INT NOT NULL CHECK (version_no > 0),
    storage_uri VARCHAR(500) NOT NULL,
    UNIQUE (document_id, version_no)
);

CREATE TABLE citations (
    id BIGINT PRIMARY KEY,
    version_id BIGINT NOT NULL REFERENCES document_versions(id),
    page_number INT NOT NULL CHECK (page_number > 0),
    quote TEXT NOT NULL
);
```

## 14. When should deleting a parent be restricted instead of cascading?

**Answer**  
Use `ON DELETE RESTRICT` when child records carry independent legal, financial, or audit value—such as invoices, payments, or published citations linked to a customer or author. Cascading deletes are convenient for tightly owned ephemeral data (like draft comments), but one accidental parent delete on core records can wipe irrecoverable history.

## 15. How would you enforce one active membership per user and organization?

**Answer**  
Use a partial (filtered) unique index covering `(org_id, user_id)` restricted to `status = 'active'`, allowing unlimited historical inactive rows while rejecting concurrent duplicate active inserts atomically. On databases without partial indexes (such as MySQL), add a generated column returning `1` when active and `NULL` otherwise, and place a unique index on `(org_id, user_id, active_flag)`.

```sql
-- PostgreSQL / SQLite partial unique index
CREATE UNIQUE INDEX uq_one_active_membership
ON memberships (org_id, user_id)
WHERE status = 'active';
```

## 16. What are the risks of storing related IDs as comma-separated text?

**Answer**  
Comma-separated ID lists break foreign key enforcement, prevent uniqueness checks and atomic updates to a single member, and defeat normal B-tree indexing so joins degrade into full table scans or fragile `LIKE` predicates. They also invite delimiter bugs and race conditions when two writers append concurrently.

## 17. How would you add a required column to a table with existing records?

**Answer**  
Roll it out in safe phases to avoid long table locks and failed deployments: add the column as nullable first, backfill existing rows in batches, deploy application code that writes the new column, then apply `NOT NULL` once zero nulls remain.

```sql
-- Phase 1: add nullable column
ALTER TABLE users ADD COLUMN country_code CHAR(2);

-- Phase 2: backfill existing rows (batch in production)
UPDATE users SET country_code = 'US' WHERE country_code IS NULL;

-- Phase 3: enforce NOT NULL after app writes populate every row
ALTER TABLE users ALTER COLUMN country_code SET NOT NULL;
```

## 18. When would a separate history table be preferable to overwriting a status field?

**Answer**  
Use an append-only history (event) table whenever you need auditability, dispute resolution, transition durations, or point-in-time reporting—such as order fulfillment states or loan approvals. Overwriting a single status column saves space and simplifies current-state reads, but permanently destroys who changed what and when.
