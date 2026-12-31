# REST APIs — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes an API resource-oriented?

**Answer**  
A resource-oriented API models its surface around domain nouns (such as `/tickets`, `/tickets/{id}/comments`, `/customers`) rather than RPC verbs (like `/createTicket` or `/getUserData`). Standard HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) express actions on those resources, while status codes, headers, and links communicate outcomes consistently.

## 2. How does statelessness affect client requests?

**Answer**  
Statelessness requires every HTTP request to carry all information needed for the server to understand and process it—auth tokens, API version, filters, and pagination cursors—without relying on server-side session memory from earlier requests. That lets any horizontally scaled instance handle any request, simplifies retries and caching, though it slightly increases per-request header size.

## 3. How do POST and PUT differ?

**Answer**  
`POST` submits a payload to a collection or action endpoint so the server generates the new resource’s URI (e.g., `POST /tickets`), and it is **not** idempotent—repeating it can create duplicates. `PUT` replaces the entire resource at a client-known URI (e.g., `PUT /tickets/42`), creating or overwriting it, and **is** idempotent so repeating the same `PUT` leaves the same final state.

## 4. What distinguishes PUT from PATCH?

**Answer**  
`PUT` performs a full replacement of the target resource: omitted fields are reset or cleared according to the resource schema. `PATCH` applies a partial update containing only the fields to change (e.g., updating `status` without resending `title` or `description`). `PUT` is always idempotent; `PATCH` is only idempotent when operations are absolute assignments rather than increments.

## 5. Can an HTTP method be idempotent without being safe, and what example illustrates the distinction?

**Answer**  
Yes. A *safe* method (`GET`, `HEAD`, `OPTIONS`) promises not to modify server state. An *idempotent* method may mutate state, but repeating the identical request leaves the resource in the same final state as running it once. `DELETE /tickets/42` is the classic example: it modifies state (not safe), yet deleting an already deleted ticket yields the same absent resource (idempotent, even if the status changes from `204` to `404`).

## 6. What changes if you replace offset pagination with cursor pagination?

**Answer**  
Offset pagination (`?limit=20&offset=1000`) scans and discards prior rows (slow at high offsets) and skips or duplicates items when rows are inserted or deleted between pages. Cursor pagination (`?limit=20&cursor=<opaque_token>`) seeks directly via an indexed sort key plus tie-breaker (stable O(log n) seeks and zero drift), at the tradeoff of disallowing arbitrary “jump to page 50.”

## 7. How would you explain the difference between resource identifiers and query filters?

**Answer**  
Resource identifiers live in the URL path to uniquely address a specific entity or hierarchy (e.g., `/customers/c_91/tickets/t_42`), and changing one changes *which* resource you are accessing. Query filters follow `?` to narrow, sort, or paginate a collection view (e.g., `/tickets?status=open&assignee=me&limit=20`) without changing the underlying resource identity.

## 8. How do API versioning and backward-compatible extension differ?

**Answer**  
Backward-compatible extension evolves an existing API without breaking active clients—adding optional request fields, returning new response properties, or introducing new endpoints. Versioning (via URL prefix `/v2/` or header negotiation) is reserved for *breaking* changes like removing fields, renaming keys, changing types, or altering semantics, giving consumers a parallel contract to migrate on their own timeline.

## 9. Which response would you return for a newly created document?

**Answer**  
Return `201 Created` with a `Location` header pointing to the new resource’s canonical URL and a JSON body containing the created document (including server-assigned fields like `id` and `created_at`).

```http
HTTP/1.1 201 Created
Location: /api/v1/documents/doc_8f3a
Content-Type: application/json

{
  "id": "doc_8f3a",
  "title": "Q4 Policy",
  "status": "active",
  "created_at": "2026-01-15T10:20:30Z"
}
```

## 10. How should an API represent a long-running ingestion job?

**Answer**  
Accept the request asynchronously and return `202 Accepted` immediately with a job resource ID, a `Location` header pointing to the status endpoint (e.g., `/jobs/job_123`), and optional `Retry-After` guidance. Clients poll `GET /jobs/job_123` (or subscribe to webhooks/SSE) as status transitions through `queued → running → succeeded/failed`.

## 11. What is the difference between an empty collection and a missing resource?

**Answer**  
A valid collection endpoint or filter query that simply matches zero items (e.g., `GET /tickets?status=archived`) must return `200 OK` with an empty array (`{"items": [], "next_cursor": null}`)—it succeeded, there are just no matches. A missing specific entity (e.g., `GET /tickets/nonexistent_id`) or unknown route must return `404 Not Found`.

## 12. How would you design endpoints for tickets, comments and reviewer decisions?

**Answer**  
Nest child collections under the parent ticket when they only exist in its context, use plural nouns, and model state transitions or immutable decision records explicitly rather than burying them in vague updates.

```http
GET    /api/v1/tickets?status=open&limit=25
POST   /api/v1/tickets
GET    /api/v1/tickets/{ticket_id}
PATCH  /api/v1/tickets/{ticket_id}
GET    /api/v1/tickets/{ticket_id}/comments
POST   /api/v1/tickets/{ticket_id}/comments
POST   /api/v1/tickets/{ticket_id}/decisions
```

## 13. How would you prevent a repeated submission from creating two refunds?

**Answer**  
Require clients to send an `Idempotency-Key` header (UUID) on non-idempotent writes like `POST /refunds`. Store the key with a unique database constraint, request payload hash, and saved response; retries with the same key return the original outcome without executing a second charge, while reusing the key with a different payload returns `409 Conflict` or `422`.

```js
app.post("/api/v1/refunds", requireAuth, async (req, res) => {
  const key = req.headers["idempotency-key"];
  if (!key) return res.status(400).json({ error: "Idempotency-Key header required" });

  const existing = await idempotencyStore.find(req.user.id, key);
  if (existing) {
    if (existing.payloadHash !== hash(req.body)) {
      return res.status(409).json({ error: "Idempotency-Key reused with different body" });
    }
    return res.status(existing.status).json(existing.body);
  }
  // Execute refund and record key atomically via unique constraint
  const refund = await createRefundAtomic(req.user.id, key, req.body);
  return res.status(201).json(refund);
});
```

## 14. How would you handle concurrent edits to a record?

**Answer**  
Use optimistic concurrency control: include an `ETag` header (or integer `version` field) on reads, and require clients to send `If-Match: "<etag>"` (or `version`) on updates. Execute a conditional database update matching both ID and version; if zero rows update, return `412 Precondition Failed` (or `409 Conflict`) so the client refreshes instead of silently overwriting someone else’s change.

## 15. How would you define a consistent validation error format?

**Answer**  
Adopt a single structured envelope across all endpoints (such as RFC 9457 Problem Details) with a machine-readable `code`/`type`, human-readable summary, HTTP `status`, `request_id`, and a field-level error array so clients can highlight invalid inputs deterministically.

```json
{
  "type": "https://api.example.com/errors/validation_failed",
  "title": "Request validation failed",
  "status": 422,
  "request_id": "req_01HZX7K2",
  "errors": [
    { "field": "amount", "code": "must_be_positive", "message": "Must be > 0" },
    { "field": "currency", "code": "unsupported", "message": "Expected ISO 4217 code" }
  ]
}
```

## 16. Where should sorting and pagination occur for a large dataset?

**Answer**  
Sorting and pagination must always run inside the database query using indexed columns—never after fetching all rows into application memory or shipping the full table to React. Server-side enforcement caps `limit` (e.g., max 100), keeps memory/network usage bounded, and guarantees consistent ordering via a unique tie-breaker column.

## 17. How would you evolve a field name without breaking active clients?

**Answer**  
Follow an expand-and-contract migration: first add the new field alongside the old one (accepting either on writes, emitting both on reads) and mark the old field deprecated in OpenAPI plus response headers (`Deprecation`/`Sunset`). Monitor usage telemetry until traffic on the old field hits zero (or the announced sunset date passes), then remove it in a new major version.

## 18. What should a public API contract document about rate limits?

**Answer**  
Document the limit dimensions (per API key, user, IP, or endpoint), quota window and burst allowance, response headers (`RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`), the exact `429 Too Many Requests` body format, and `Retry-After` semantics. Recommend exponential backoff with jitter so integrators recover gracefully without hammering your service.

## 19. How would you test that an API cannot return another customer’s records?

**Answer**  
Write automated authorization (IDOR/tenant-isolation) integration tests that seed two distinct tenants (A and B), authenticate as tenant A, and try every `GET`, `PATCH`, `DELETE`, list filter, and bulk endpoint using tenant B’s resource IDs. Assert every cross-tenant access is denied (`403` or `404` to avoid leaking existence) and verify database rows remain untouched.
