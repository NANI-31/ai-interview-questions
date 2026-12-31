# Multi-Tenancy — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is a tenant in a document application?

**Answer**  
A tenant is an isolated logical customer boundary—typically an organization, workspace, or team—that owns its own users, documents, search indexes, settings, and billing state. Even when multiple tenants share compute and database clusters for cost efficiency, strict tenant isolation guarantees no user, query, cache, or background job from Tenant A can ever observe or alter Tenant B's data.

## 2. How do shared collections compare with separate databases per tenant?

**Answer**  
Shared tables/collections with a mandatory `tenant_id` column maximize operational efficiency, pooling, and cheap migrations, but a single missing `WHERE` clause risks catastrophic cross-tenant leakage (mitigated via database Row-Level Security). Separate databases per tenant give stronger blast-radius isolation, per-tenant backup/restore, and data residency—at the cost of higher connection overhead, schema-migration complexity, and baseline hosting cost.

## 3. Where should the current organization identity come from?

**Answer**  
Derive `tenant_id` exclusively from server-verified authentication state—such as a validated JWT claim or server-side session membership—never from untrusted request bodies, query strings, or arbitrary `X-Tenant-Id` headers. If clients pass a workspace slug or header to select among multiple orgs, treat it strictly as a *selector* validated against the user's authoritative membership table.

## 4. How do you validate an organization switch for a user with several memberships?

**Answer**  
Look up `(user_id, target_tenant_id)` in the authoritative memberships table inside a single check, verifying the membership is `active` and neither the user nor the target organization is suspended. Issue a fresh short-lived access token or updated session scoped solely to `target_tenant_id`, clear client-side caches from the prior org, and emit an audit event recording the switch.

## 5. How would you scope unique document names to one tenant?

**Answer**  
Replace global `UNIQUE (filename)` constraints with composite tenant-scoped constraints such as `UNIQUE (tenant_id, folder_id, normalized_name)`. This allows Tenant A and Tenant B to upload identical filenames like `handbook.pdf` independently without collisions—and prevents unique-constraint errors from leaking whether another tenant already owns a particular document name.

```sql
CREATE TABLE documents (
    doc_id TEXT PRIMARY KEY,
    tenant_id TEXT NOT NULL,
    folder_id TEXT NOT NULL,
    name TEXT NOT NULL,
    sha256 CHAR(64) NOT NULL,
    UNIQUE (tenant_id, folder_id, name)
);
```

## 6. What should a repository require before performing a tenant-specific query?

**Answer**  
Require a non-empty `TenantContext` object (constructed only after auth validation) as a mandatory parameter on every repository method—never optional, never defaulting to `None`. Combine application-layer mandatory `WHERE tenant_id = ?` filters with database-level Row-Level Security (RLS) so even a developer bug cannot silently omit the tenant predicate.

```python
from dataclasses import dataclass
import sqlite3

@dataclass(frozen=True)
class TenantContext:
    tenant_id: str
    def __post_init__(self) -> None:
        if not self.tenant_id or not self.tenant_id.strip():
            raise ValueError("tenant_id is required")

def get_document(conn: sqlite3.Connection, ctx: TenantContext, doc_id: str):
    return conn.execute(
        "SELECT doc_id, name, sha256 FROM documents WHERE tenant_id = ? AND doc_id = ?",
        (ctx.tenant_id, doc_id),
    ).fetchone()
```

## 7. How do you maintain tenant context across background jobs?

**Answer**  
Persist `tenant_id` and initiating `actor_id` explicitly as required schema fields inside every queued job payload—never rely on implicit thread-locals or ambient process state. When a worker dequeues the message, reconstruct a validated `TenantContext`, bind it to database/storage clients and structured logs, and clear it in a `finally` block so pooled workers cannot bleed context between jobs.

## 8. How would you isolate files stored under a shared object storage account?

**Answer**  
Prefix every object key with the validated tenant identifier (`tenants/{tenant_id}/docs/{doc_id}/{version}`), rejecting any user-controlled path segments containing `..`, leading slashes, or encoded separators. Enforce least-privilege IAM/prefix-scoped temporary URLs and server-side encryption (ideally tenant-scoped KMS keys for regulated tiers) so compromised credentials or buggy download handlers cannot traverse into sibling prefixes.

## 9. Which fields belong in a tenant-aware cache key?

**Answer**  
Include `tenant_id`, resource type/ID, permission or visibility scope hash (when cached results vary by role), query/filter canonical hash, and schema/model version. Omitting `tenant_id` from cache keys is a classic cross-tenant leak where Tenant A warms a dashboard or RAG answer and Tenant B receives it verbatim from Redis.

```python
import hashlib
import json

def build_cache_key(tenant_id: str, namespace: str, resource_version: str, params: dict) -> str:
    canonical = json.dumps(params, sort_keys=True, separators=(",", ":"))
    digest = hashlib.sha256(canonical.encode("utf-8")).hexdigest()[:16]
    return f"v1:t:{tenant_id}:ns:{namespace}:rv:{resource_version}:q:{digest}"
```

## 10. Why should search results and citation links both enforce access?

**Answer**  
Search/vector indexes often lag behind ACL updates or lack per-document filtering, risking exposing forbidden snippets in retrieval answers. Even if search returns only IDs or citations, the citation target endpoint must independently enforce tenant and document permissions on fetch—preventing attackers from guessing or replaying citation URLs to bypass search filters or read revoked documents.

## 11. How would you test that two organizations can use identical filenames safely?

**Answer**  
Seed two tenants (`org_a`, `org_b`) and upload distinct contents under the exact same filename (e.g., `budget.pdf`) for both. Assert both uploads succeed, return distinct `doc_id`s and object keys, reading as `org_a` yields only `org_a`'s bytes, reading `org_b`'s `doc_id` as `org_a` returns `403`/`404`, and deleting `org_a`'s file leaves `org_b`'s completely intact.

## 12. How would you account for a user losing membership while a job runs?

**Answer**  
Re-verify active `(actor_id, tenant_id)` membership and required permissions at job execution time—and right before final delivery or external side effects (emails, exports, webhooks)—not merely when the job was enqueued. If membership was revoked mid-flight, abort cleanly, discard staged outputs, and emit a `job.aborted_revoked_membership` audit event rather than leaking data to a former employee.

## 13. How do you limit the effect of one tenant submitting a large ingestion batch?

**Answer**  
Enforce per-tenant quotas and fairness controls: API rate limits, concurrent-job caps, byte/page quotas, and separate weighted or round-robin queues instead of a single FIFO backlog. Pair limits with circuit breakers and backpressure metrics so a single noisy neighbor uploading 50,000 PDFs degrades only its own latency without starving smaller tenants' interactive requests.

## 14. What data must be considered when removing an organization?

**Answer**  
Tenant deletion must cover every derived copy, not just primary database rows: raw object-store blobs, thumbnails, OCR text, vector embeddings, keyword-search indexes, caches, queued background jobs, webhook configs, and active tokens/sessions. Handle immutable audit logs and backups explicitly under retention policy—typically crypto-shredding tenant-specific encryption keys or documenting scheduled backup expiration windows.
