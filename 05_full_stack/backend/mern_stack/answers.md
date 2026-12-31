# MERN Stack — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is each layer of a MERN application responsible for?

**Answer**  
MongoDB persists schema-flexible JSON-like documents and serves indexed queries. Express provides HTTP routing, middleware, authentication, and API orchestration. React renders interactive UI components and manages client-side view state in the browser. Node.js supplies the server-side JavaScript runtime executing Express, database drivers, and integration calls to external services.

## 2. How does a React form submission become a MongoDB document?

**Answer**  
React’s `onSubmit` handler prevents the default page reload, validates basic UX rules, and calls `fetch`/`axios` with a JSON body to an Express endpoint. Express parses the body (`express.json()`), authenticates the user, validates against a server schema, and calls a Mongoose/driver insert (`collection.insertOne`). MongoDB writes the document, assigns an `_id`, and Express returns `201 Created` so React updates UI state.

## 3. Where should incoming data be validated?

**Answer**  
Validate at every trust boundary, with the backend as the source of truth. React provides fast client-side feedback for UX, Express enforces strict schema, auth, and business-rule validation (since anyone can bypass the browser with `curl`), and MongoDB enforces structural invariants via schema validation, required fields, and unique indexes to protect data integrity even across multiple writers.

## 4. How do you represent MongoDB IDs in frontend state?

**Answer**  
Serialize MongoDB `ObjectId` values as opaque strings (`"65f1a2..."`) in JSON API responses and React state—for example, using them as React `key` props and URL params. Never parse or mutate `ObjectId`s on the client, and avoid assuming they are numeric or sequentially ordered. A common pitfall is exposing raw `_id` objects or comparing a string ID to an `ObjectId` on the server.

## 5. What logic belongs in Express rather than a React component?

**Answer**  
Keep security-sensitive and authoritative logic in Express: authentication/authorization checks, secret API keys, pricing or status transitions, database queries, rate limiting, and calls to internal services like ML models. React should only handle presentation, form interaction, optimistic UI indicators, and displaying server-returned state—never trusting client-side role checks or calculations as enforcement.

## 6. How would you keep a ticket inbox synchronized after a status update?

**Answer**  
Send the mutation to Express, wait for the server’s canonical updated ticket, and update the local query cache (e.g., TanStack Query `setQueryData` or invalidating the list query) so list items, counts, and detail panes stay consistent. Optionally use SSE/WebSockets for multi-user updates and rollback optimistic changes if the request fails.

```js
// Express updates atomically and returns the authoritative ticket
app.patch("/api/tickets/:id/status", requireAuth, async (req, res) => {
  const { status, version } = req.body;
  const updated = await Ticket.findOneAndUpdate(
    { _id: req.params.id, version },
    { $set: { status }, $inc: { version: 1 } },
    { new: true }
  );
  if (!updated) {
    return res.status(409).json({ error: "Ticket missing or modified concurrently" });
  }
  return res.json(updated);
});
```

## 7. How would you connect an Express API to a Python inference service?

**Answer**  
Call the Python (FastAPI) service over an internal network URL via HTTP (`fetch`/`undici`) with a strict timeout, shared service-to-service auth token, and request ID forwarding. Keep the FastAPI service private—never expose it directly to browsers—and map timeouts or 5xx errors to clean Express error responses.

```js
async function scoreTicket(ticket, requestId) {
  const resp = await fetch(`${process.env.ML_SERVICE_URL}/predict`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-Internal-Token": process.env.ML_INTERNAL_TOKEN,
      "X-Request-Id": requestId,
    },
    body: JSON.stringify({ text: ticket.body, category: ticket.category }),
    signal: AbortSignal.timeout(2500),
  });
  if (!resp.ok) {
    throw new Error(`Inference service failed with ${resp.status}`);
  }
  return resp.json();
}
```

## 8. Which service should own a support ticket's final status?

**Answer**  
The Express/MongoDB core backend should own the ticket’s final authoritative status as a single source of truth. An ML inference service may suggest a label, priority, or confidence score, and React may display a reviewer’s action, but only the ticket service validates state-transition rules, records the audit trail, and persists the final status.

## 9. How would you handle a successful database write followed by a failed model request?

**Answer**  
Treat the write and model scoring as decoupled states rather than pretending they are one ACID transaction. Save the ticket immediately with `scoringStatus: "pending"` (and ideally an outbox job), attempt the model call, and on failure leave the ticket safely persisted with `scoringStatus: "failed"` for background retry—never losing user input or leaving silent partial state.

## 10. How would you distinguish a frontend state bug from a stale database read?

**Answer**  
Inspect the exact JSON returned by Express in the browser Network tab alongside a direct MongoDB query. If the API response contains fresh data but the UI shows old values, it is a React state, memoization, or cache-invalidation bug. If the API response itself is old while the DB primary is updated, check read replicas, server caching, or un-awaited writes.

## 11. Which environment settings can be included in a frontend build?

**Answer**  
Only public, non-secret configuration may go into a React bundle (e.g., `VITE_API_BASE_URL`, public analytics IDs, Sentry DSN, feature flags, or OAuth public client IDs). Everything baked into frontend env vars is readable by every user in DevTools—never include database URIs, JWT signing secrets, cloud credentials, or internal ML API keys.

## 12. How would you test the entire login-to-review flow?

**Answer**  
Combine an end-to-end browser test (Playwright or Cypress) running against a seeded test database and mocked/stubbed external services: log in via the UI, submit or open a ticket, verify the reviewer action persists across a full page reload, and assert both the rendered UI state and final API/database state.

## 13. When would you separate a MERN application into independently deployed services?

**Answer**  
Keep a modular monolith until clear operational pain justifies splitting—such as genuinely different runtime needs (e.g., Python GPU inference vs. Node.js API), independent scaling profiles, strict security isolation, or separate teams blocking each other’s releases. Splitting prematurely adds network latency, distributed failure modes, duplicate schemas, and deployment overhead without real benefit.
