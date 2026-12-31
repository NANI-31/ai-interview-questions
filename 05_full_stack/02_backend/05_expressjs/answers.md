# Express.js — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does Express match an incoming request to a route?

**Answer**  
Express evaluates middleware and route handlers sequentially in the exact order they were registered, comparing the HTTP method (or `app.use`/`router.all`) and URL path pattern (ignoring the query string). The first matching handler executes, and Express only advances to later matches if that handler calls `next()`. A common pitfall is registering `/users/:id` before `/users/me`, which captures `"me"` as an `id`.

## 2. What roles do `req`, `res` and `next` play?

**Answer**  
`req` represents the incoming HTTP request (headers, params, query, parsed body, method, and custom properties attached by middleware). `res` builds and sends the HTTP response (status code, headers, JSON/stream body). `next` hands control to the next matching middleware—or, when called with an argument `next(err)`, jumps straight to error-handling middleware.

## 3. How do path parameters, query parameters and JSON bodies differ?

**Answer**  
Path parameters (`req.params`) identify a specific resource in the URL structure, such as `/tickets/42`. Query parameters (`req.query`) are optional key-value filters, sorts, or pagination options after `?`, like `?status=open&limit=20`. JSON bodies (`req.body`, populated by `express.json()`) carry structured payloads for write operations like `POST`/`PATCH` and are kept out of URLs and access logs.

## 4. Why does middleware order matter?

**Answer**  
Express runs middleware as a top-to-bottom pipeline, so each layer only sees state prepared by earlier layers. Body parsers (`express.json()`), request IDs, and CORS headers must precede routes that need them; auth middleware must precede protected routes; and 404 catch-alls plus 4-argument error handlers must be mounted last so they catch everything earlier routes missed or threw.

## 5. How does a router differ from an application instance?

**Answer**  
An `express.Router()` is a lightweight, mountable mini-app holding only routing and middleware rules—it cannot listen on a port or own app-level settings like `app.set('trust proxy', 1)`. Mounting routers (`app.use('/api/tickets', ticketsRouter)`) modularizes endpoints, scopes middleware to a URL prefix, and keeps route files easy to test and reuse.

## 6. How would you apply authentication to a group of endpoints?

**Answer**  
Mount an auth middleware on a dedicated `express.Router()` before registering its protected routes, verifying the bearer token and attaching the decoded principal to `req.user`. Public endpoints stay outside that router or above the `router.use(requireAuth)` line.

```js
import express from "express";

function requireAuth(req, res, next) {
  const header = req.headers.authorization || "";
  if (!header.startsWith("Bearer ")) {
    return res.status(401).json({ error: "Missing bearer token" });
  }
  try {
    const token = header.slice(7);
    req.user = verifyJwt(token); // throws on invalid/expired token
    return next();
  } catch {
    return res.status(401).json({ error: "Invalid or expired token" });
  }
}

const protectedRouter = express.Router();
protectedRouter.use(requireAuth);
protectedRouter.get("/tickets", (req, res) => res.json({ user: req.user.sub }));

app.use("/api", protectedRouter);
```

## 7. How do you validate an incoming ticket before calling a service?

**Answer**  
Parse `req.body` against a strict schema (e.g., Zod) in middleware or at the top of the handler, rejecting invalid payloads with `400`/`422` and returning the sanitized result so unknown fields never reach the service layer.

```js
import { z } from "zod";

const TicketSchema = z.object({
  title: z.string().trim().min(3).max(120),
  priority: z.enum(["low", "medium", "high"]),
  customerId: z.string().uuid(),
});

function validateTicket(req, res, next) {
  const parsed = TicketSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(422).json({
      error: "Validation failed",
      details: parsed.error.flatten().fieldErrors,
    });
  }
  req.validatedBody = parsed.data;
  return next();
}
```

## 8. What distinguishes error middleware from ordinary middleware?

**Answer**  
Express identifies error-handling middleware strictly by its function arity of four parameters: `(err, req, res, next)`. It is skipped during normal request flow and invoked only when an earlier handler calls `next(err)` or throws synchronously (or returns a rejected promise in Express 5). Dropping the unused `next` parameter turns it back into ordinary 3-argument middleware that never catches errors.

## 9. What happens when middleware neither sends a response nor calls next?

**Answer**  
The HTTP request hangs indefinitely until the client, reverse proxy, or server socket timeout closes the connection. Meanwhile, the open socket consumes memory and connection slots. A common cause is an early `return;` on a branch, an unawaited async check, or a caught exception that logs without calling `next(err)` or sending an error response.

## 10. Why might an application report that headers have already been sent?

**Answer**  
Express emits `ERR_HTTP_HEADERS_SENT` when code tries to set headers, status, or a second body after a response was already flushed. This typically happens when an `if` branch calls `res.status(400).json(...)` without `return` and falls through to `res.json(...)`, or when both a timeout callback and a late async completion write to `res`. Always `return` when responding early and check `res.headersSent`.

## 11. How would you return a consistent JSON error for an unknown route?

**Answer**  
Register a 404 catch-all middleware after all routes and routers, followed by a 4-argument JSON error handler so both unmatched URLs and thrown errors share the same response envelope.

```js
app.use((req, res) => {
  res.status(404).json({
    error: "not_found",
    message: `No route for ${req.method} ${req.originalUrl}`,
  });
});

app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  const status = err.statusCode || 500;
  res.status(status).json({
    error: err.code || "internal_error",
    message: status < 500 ? err.message : "Unexpected server error",
  });
});
```

## 12. How would you handle an upstream FastAPI timeout?

**Answer**  
Use an `AbortController` (or `AbortSignal.timeout()`) on `fetch` so the Express handler stops waiting at its budget, then map `AbortError`/`TimeoutError` to HTTP `504 Gateway Timeout` and other upstream connection failures to `502 Bad Gateway`.

```js
app.post("/api/score", async (req, res, next) => {
  try {
    const upstream = await fetch("http://ml-service:8000/predict", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(req.body),
      signal: AbortSignal.timeout(3000),
    });
    if (!upstream.ok) {
      return res.status(502).json({ error: "upstream_error", status: upstream.status });
    }
    return res.json(await upstream.json());
  } catch (err) {
    if (err.name === "TimeoutError" || err.name === "AbortError") {
      return res.status(504).json({ error: "upstream_timeout" });
    }
    return next(err);
  }
});
```

## 13. What should a request logging middleware exclude?

**Answer**  
Never log secrets, credentials, or sensitive personal data: strip `Authorization`, `Cookie`, `Set-Cookie`, API keys, passwords, payment details, SSNs, and raw multipart/large response bodies. Also avoid logging full query strings when tokens or emails might appear there. Log safe operational metadata instead—request ID, method, route pattern, status code, latency, and truncated user ID.

## 14. How would you integration-test a protected route with several user roles?

**Answer**  
Use `supertest` against the exported Express `app` (without binding a fixed port) and run parameterized tests with real or test-signed tokens for unauthenticated, unauthorized-role, and allowed-role callers, asserting both HTTP status and response payload.

```js
import request from "supertest";
import { app } from "./app.js";

test.each([
  { role: null, expected: 401 },
  { role: "viewer", expected: 403 },
  { role: "reviewer", expected: 200 },
])("DELETE /api/tickets/1 as $role -> $expected", async ({ role, expected }) => {
  const req = request(app).delete("/api/tickets/1");
  if (role) req.set("Authorization", `Bearer ${signTestToken({ role })}`);
  const res = await req;
  expect(res.status).toBe(expected);
});
```

## 15. How do you avoid registering the same route twice in a modular application?

**Answer**  
Export pure `express.Router()` instances from feature modules and mount every router once inside a single central `app.js` / route registry without calling `app.use()` as a side effect of importing a module. In tests or startup checks, inspect `app._router.stack` (or enforce unique `method + path` prefixes via linting/OpenAPI generation) so accidental duplicate registrations fail CI immediately.
