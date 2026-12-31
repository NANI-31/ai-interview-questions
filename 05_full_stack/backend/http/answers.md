# HTTP — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What parts make up an HTTP request and response?

**Answer**  
An HTTP request consists of a start line (method, target path, HTTP version), header fields, a blank line, and an optional body. An HTTP response mirrors that structure: a status line (HTTP version, numeric status code, reason phrase), header fields, a blank line, and an optional body. In HTTP/2 and HTTP/3 these parts are encoded as binary frames rather than plain text.

## 2. How do headers and body differ?

**Answer**  
Headers carry metadata about the message—content type, length, caching rules, authentication, and trace IDs—so proxies, browsers, and servers can route or validate a request without reading its payload. The body carries the actual representation being transferred, such as JSON, HTML, form data, or binary bytes. Some methods (`HEAD`, `204`) deliberately omit the body while keeping headers.

## 3. What distinguishes Content-Type from Accept?

**Answer**  
`Content-Type` describes the media type of the body actually being sent in that message (e.g., `application/json` on a `POST` request or a server’s response). `Accept` is sent by the client to declare which response formats it can understand (e.g., `text/event-stream` or `application/json`), enabling content negotiation between client and server.

## 4. What protections does HTTPS add to an HTTP connection?

**Answer**  
HTTPS wraps HTTP in TLS, providing three core guarantees: confidentiality (encryption prevents eavesdroppers from reading tokens, cookies, or payloads), integrity (MACs/AEAD prevent tampering in transit), and authenticity (server X.509 certificates verify you are talking to the intended domain). It does not protect against application-level flaws like authorization bugs or XSS, nor does it encrypt the domain name in standard DNS/SNI.

## 5. What changes if you replace cookies with authorization headers?

**Answer**  
Cookies are stored and sent automatically by browsers on matching origins—so they support `HttpOnly`/`Secure` XSS protection but require CSRF defenses. `Authorization: Bearer` headers are attached explicitly by JavaScript, removing automatic ambient CSRF risk and simplifying cross-domain APIs, but forcing your frontend to store tokens safely (typically in memory or via BFF) where XSS could otherwise steal them.

## 6. How would you explain the difference between 401 and 403?

**Answer**  
`401 Unauthorized` actually means *unauthenticated*: the client failed to prove who it is (missing, malformed, or expired credentials), and should send valid auth (indicated by `WWW-Authenticate`). `403 Forbidden` means the server knows who the client is, but that identity lacks permission for the requested resource or action—retrying with the same credentials will not succeed.

## 7. Which request errors would you report as HTTP 400 and which as HTTP 422?

**Answer**  
Use `400 Bad Request` for malformed syntax or protocol-level issues the server cannot even parse—like broken JSON, invalid URL encoding, or missing required headers. Use `422 Unprocessable Entity` when the request is syntactically valid but fails semantic or schema validation, such as a negative age, an invalid enum value, or a start date after an end date.

## 8. What distinguishes 502 from 504?

**Answer**  
Both indicate a proxy or gateway failed while talking to an upstream service. `502 Bad Gateway` means the upstream returned an invalid, malformed, or dropped response (or refused the connection). `504 Gateway Timeout` means the upstream simply took too long and did not reply before the gateway’s read timeout elapsed.

## 9. How do `Cache-Control` and `ETag` work together when a browser reuses a cached resource?

**Answer**  
`Cache-Control` defines freshness policy (e.g., `max-age=60` lets the browser reuse the copy without contacting the server; `no-cache` forces revalidation every time). Once stale, the browser sends the saved `ETag` back in `If-None-Match`; if the resource is unchanged, the server replies `304 Not Modified` with no body, saving bandwidth while confirming freshness.

## 10. What changes if you replace GET with HEAD?

**Answer**  
`HEAD` asks the server to run the same request processing and return identical status and headers (such as `Content-Length`, `ETag`, and `Last-Modified`) as `GET`, but with an empty response body. Clients use it to check whether a resource exists, verify its size, or probe cache freshness without downloading a large payload.

## 11. What does a 204 response imply about the body?

**Answer**  
`204 No Content` indicates the request succeeded and there is intentionally no representation to return—so the response must not contain a message body. Clients commonly see it after `DELETE`, `PUT` updates that do not echo the entity, or CORS preflights. Sending JSON inside a `204` violates the spec and breaks parsers.

## 12. How does a browser perform a conditional request?

**Answer**  
The browser attaches a validator header from its cached entry—either `If-None-Match: "<etag>"` or `If-Modified-Since: <http-date>`—to a normal `GET` request. If the server’s resource still matches, it returns `304 Not Modified` and the browser serves the cached body; otherwise it returns `200 OK` with the new body and updated validator.

```http
GET /api/config HTTP/1.1
Host: api.example.com
If-None-Match: "v3-9f1c2a"
```

## 13. Why might a browser send an OPTIONS request before a POST?

**Answer**  
For cross-origin requests that are not “simple” (for example, `POST` with `Content-Type: application/json` or an `Authorization` header), the browser sends a CORS preflight `OPTIONS` request first. It asks the server whether the origin, method, and headers are allowed via `Access-Control-Allow-*` headers before transmitting the actual `POST` body.

## 14. Why can a request work in a command-line client but fail in a browser?

**Answer**  
CLI tools like `curl` ignore browser security policies—specifically CORS same-origin checks, `SameSite` cookie restrictions, and mixed-content blocks (HTTP requests from an HTTPS page)—and do not send an `Origin` header automatically. Browsers enforce those checks client-side, so an endpoint that returns `200` to `curl` can still be blocked in the browser if CORS headers are missing.

## 15. What does a 429 response tell a client?

**Answer**  
`429 Too Many Requests` tells the client it exceeded the server’s rate limit and should stop hammering the endpoint. Well-behaved servers include a `Retry-After` header (seconds or HTTP-date) plus remaining-quota headers so clients can back off cleanly with jitter instead of retrying immediately and amplifying the outage.

## 16. When does a redirect preserve the original request method?

**Answer**  
`307 Temporary Redirect` and `308 Permanent Redirect` strictly preserve the original HTTP method and request body (e.g., a `POST` stays a `POST`). By contrast, legacy `301` and `302` redirects historically cause browsers to rewrite `POST` into `GET`, and `303 See Other` explicitly instructs clients to follow up with `GET` (ideal for Post/Redirect/Get after form submission).

## 17. What is the role of a persistent connection?

**Answer**  
Persistent connections (HTTP/1.1 `keep-alive` and multiplexed HTTP/2/3 connections) reuse an existing TCP/TLS session across multiple requests and responses. Reusing the socket eliminates repeated TCP 3-way handshakes, TLS negotiations, and TCP slow-start ramps, substantially lowering latency and server CPU overhead for chatty web pages and API clients.

## 18. How would you investigate a stale response returned by an intermediate cache?

**Answer**  
Inspect response headers for `Age`, `Cache-Control`, `Expires`, `ETag`, `Vary`, `Via`, and CDN-specific hit headers (`CF-Cache-Status`, `X-Cache`). Compare a request with a cache-busting query string or `Cache-Control: no-cache` against the normal request, and verify that responses sensitive to headers (like `Accept` or `Authorization`) include the proper `Vary` header or `Cache-Control: private, no-store`.

## 19. What happens when the server fails after sending the response headers?

**Answer**  
Because the HTTP status line and headers (e.g., `200 OK`) have already been transmitted, the server can no longer change the status code to `500`. It can only abort the connection (leaving a truncated body or broken chunked frame) or, in streaming formats like SSE, emit a structured in-band `event: error` frame so the client knows the response is incomplete.
