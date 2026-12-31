# Response Streaming — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does streaming change for a user waiting on a long response?

**Answer**  
Streaming dramatically reduces perceived latency (time to first token/content) because the server flushes output incrementally as it is generated instead of buffering the entire answer. Users can start reading immediately and cancel early if the response is off-track, though total generation time stays similar and the client must handle partial states, disconnects, and mid-stream errors.

## 2. How do server-sent events differ from WebSockets?

**Answer**  
Server-Sent Events (SSE) provide unidirectional server-to-client streaming over standard HTTP (`text/event-stream`), making them simple to deploy behind HTTP proxies/CDNs with built-in `Last-Event-ID` reconnection. WebSockets upgrade to a persistent full-duplex TCP connection for low-latency bidirectional messaging (e.g., voice, multiplayer games, collaborative cursors) but require extra proxy, scaling, and reconnection management.

## 3. How do network chunks differ from logical messages?

**Answer**  
Network chunks are arbitrary byte slices shaped by TCP packets, TLS records, and proxy buffers—a single JSON event can arrive split across three chunks, or two events can arrive coalesced in one chunk. Logical messages are complete application frames delimited by your protocol (like SSE’s `\n\n` or NDJSON’s `\n`), so parsers must buffer bytes until a full delimiter arrives.

## 4. How would you frame text, citations and completion events?

**Answer**  
Use named SSE event types with valid JSON payloads separated by blank lines (`\n\n`) so the client parses each event unambiguously without fragile string splitting.

```http
event: delta
data: {"text":"Refunds take 5-7 business days."}

event: citation
data: {"source_id":"doc_14","page":3,"snippet":"Processing window is 5-7 days"}

event: done
data: {"finish_reason":"stop"}
```

## 5. How would you handle a multibyte character split across chunks?

**Answer**  
Use a streaming decoder that buffers incomplete trailing UTF-8 bytes until the next chunk arrives—`new TextDecoder("utf-8")` called with `{ stream: true }` in JavaScript, or `codecs.getincrementaldecoder("utf-8")()` in Python. Calling naive per-chunk UTF-8 decoding (like `Buffer.toString("utf8")` on each chunk) corrupts split emojis or accented characters into replacement characters (`U+FFFD`).

```js
const decoder = new TextDecoder("utf-8");
let buffer = "";

for await (const chunk of response.body) {
  buffer += decoder.decode(chunk, { stream: true });
  // split on complete event delimiters (\n\n) and keep remainder in buffer
}
buffer += decoder.decode(); // flush final bytes
```

## 6. How does a browser distinguish a clean finish from an interrupted stream?

**Answer**  
A raw HTTP stream ending (`reader.read()` returning `{ done: true }`) looks identical whether the model finished or a proxy quietly closed the connection mid-sentence. Always send an explicit terminal protocol event (e.g., `event: done` with `finish_reason`) on clean completion; if the stream closes before receiving it, treat the response as truncated/interrupted and offer retry or resume.

## 7. How would you stop generation after a user presses cancel?

**Answer**  
Pass an `AbortController` signal to the browser’s `fetch()` call and call `controller.abort()` on cancel. On the server, watch for client disconnect / cancellation (e.g., `req.on("close")` in Node or `request.is_disconnected()`/task cancellation in FastAPI) and propagate that abort signal to the upstream LLM request so token generation and billing stop immediately.

```js
const controller = new AbortController();
cancelBtn.addEventListener("click", () => controller.abort());

const res = await fetch("/api/stream", {
  method: "POST",
  body: JSON.stringify({ prompt }),
  signal: controller.signal,
});
```

## 8. What happens when the client consumes data slower than the server emits it?

**Answer**  
Without backpressure, unread chunks pile up in proxy, kernel, and server memory buffers until latency skyrockets or the process runs OOM. Use backpressure-aware writes (awaiting `'drain'` in Node or bounded async queues in Python), drop or coalesce non-critical progress updates if appropriate, and abort stalled connections after a slow-consumer timeout.

## 9. How would you display an error after part of an answer has arrived?

**Answer**  
Because HTTP `200 OK` headers are already sent, emit an in-band `event: error` frame with a safe error code and message. On the client, keep the partial text visible (marked clearly as incomplete rather than silently deleting it), display an inline error banner explaining generation stopped, and show a retry action.

## 10. Why might a deployed stream arrive all at once?

**Answer**  
An intermediate layer is buffering the response until completion—common culprits are Nginx proxy buffering (fix with `X-Accel-Buffering: no`), gzip/brotli compression middleware waiting to fill a compression block, CDN caching/optimization, or server handlers collecting chunks before returning. Also ensure `Cache-Control: no-cache, no-transform` is set and each event is flushed promptly.

## 11. How would you support reconnecting without repeating text?

**Answer**  
Assign every emitted event a monotonically increasing `id:` sequence number and store recent events in a short-lived server buffer (e.g., Redis stream or in-memory ring). When the browser reconnects, it sends the `Last-Event-ID` header (or query cursor), letting the server replay only events strictly after that ID before continuing live output.

## 12. How should partial answers be persisted when generation fails?

**Answer**  
Persist the accumulated text with an explicit status such as `"incomplete"` or `"failed"`, the error code, and the last received sequence/chunk metadata rather than saving it as a finished answer or silently discarding it. That preserves auditability, prevents downstream caches or RAG history from treating truncated text as authoritative, and supports clear UI states or regeneration.

## 13. How would you measure time to first content separately from total response time?

**Answer**  
Record `t0 = performance.now()` (or `time.perf_counter()`) when the request begins, record `t_first` the moment the first non-empty content event/byte is emitted (or rendered), and record `t_end` when the terminal `done` event finishes. Report TTFT (`t_first − t0`) and total duration (`t_end − t0`) as separate P50/P95/P99 histograms—never averaging them or counting empty keep-alive heartbeats as first content.
