# Node.js — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does Node.js execute JavaScript outside a browser?

**Answer**  
Node.js embeds Google’s V8 JavaScript engine to compile and run JS code, paired with `libuv` (a C library providing the event loop, async networking, and a small thread pool for file/DNS/crypto work) and native C++ bindings exposing OS APIs like `fs`, `http`, and `child_process`. Browser-specific APIs like the DOM or `window` do not exist.

## 2. What work does the event loop coordinate?

**Answer**  
The event loop cycles through ordered phases—timers (`setTimeout`/`setInterval`), pending I/O callbacks, poll (waiting for and dispatching socket/file events), check (`setImmediate`), and close callbacks—draining microtasks (`process.nextTick` and resolved Promises) between transitions. It coordinates non-blocking I/O completion callbacks without creating a dedicated OS thread per client connection.

## 3. How can one JavaScript thread serve concurrent network requests?

**Answer**  
Network sockets are registered with OS non-blocking multiplexing (`epoll`, `kqueue`, or IOCP) through `libuv`. While one request waits for a database reply or HTTP response, the single JS thread immediately runs callbacks for other ready requests. High concurrency holds as long as each callback does small, non-blocking work—CPU-heavy loops block every user.

## 4. What changes if you replace synchronous file operations with asynchronous file operations?

**Answer**  
Synchronous calls like `fs.readFileSync()` pause the entire event loop thread until disk I/O completes, freezing every concurrent request. Asynchronous calls (`fs.promises.readFile()`) offload the I/O to `libuv`’s thread pool and free the JS thread to serve other requests, improving throughput and tail latency—though you must handle Promises, errors, and ordering explicitly.

## 5. How would you explain the difference between streams and buffers?

**Answer**  
A `Buffer` holds an entire fixed chunk of raw binary bytes in memory at once—simple for small payloads but dangerous for multi-gigabyte files. A stream processes data incrementally in small chunks over time (readable, writable, duplex, or transform), keeping memory usage flat and allowing downstream work to start before the full input arrives.

## 6. How do worker threads and child processes differ?

**Answer**  
Worker threads (`worker_threads`) run separate V8 isolates inside the same OS process, making them lighter-weight and able to share memory via `SharedArrayBuffer` or `MessageChannel`. Child processes (`child_process.spawn`/`fork`) run completely isolated OS processes with separate memory spaces—safer for crashing native binaries or running non-JS executables like Python, at higher startup and IPC cost.

## 7. What distinguishes dependencies from devDependencies?

**Answer**  
`dependencies` are packages required at runtime in production (e.g., `express`, `zod`, database drivers). `devDependencies` are only needed during development, building, linting, or testing (e.g., `jest`, `eslint`, `typescript`, `supertest`). Production installs (`npm ci --omit=dev`) skip `devDependencies` to shrink container images and reduce the attack surface.

## 8. When would you choose process.nextTick over setImmediate?

**Answer**  
`process.nextTick()` runs immediately after the current operation finishes, before the event loop advances—even before Promises or I/O—useful when an API must fire an event asynchronously right after returning so callers can attach listeners. `setImmediate()` runs in the `check` phase after I/O polling, making it safer for breaking up recursive work without starving I/O.

## 9. What does a package lock file provide?

**Answer**  
`package-lock.json` pins the exact resolved version, registry URL, and cryptographic integrity hash of every direct and transitive dependency in the tree. Combined with `npm ci`, it guarantees reproducible builds across developer machines and CI/production, prevents unexpected minor/patch breakages, and flags tampered packages.

## 10. How would you prevent a cached Node.js module from sharing request-specific data between users?

**Answer**  
Node caches imported modules as singletons, so never store mutable per-user data (current user, auth token, cart) in module-level variables. Pass request context explicitly as function parameters, instantiate per-request services inside handlers, or use `AsyncLocalStorage` strictly for cross-cutting metadata like trace/request IDs.

## 11. When would you use an EventEmitter?

**Answer**  
Use `EventEmitter` for decoupled, in-process pub/sub notifications where one producer broadcasts lifecycle events (e.g., `data`, `error`, `close`, or custom domain signals) to zero or more listeners synchronously. Always attach an `'error'` listener—an unhandled `'error'` event crashes the Node.js process—and avoid it when you need async backpressure or guaranteed delivery across restarts.

## 12. What is stream backpressure?

**Answer**  
Backpressure happens when a writable stream cannot flush data as fast as a readable stream produces it, causing its internal buffer to fill. Well-behaved producers respect the `false` return value of `writable.write()`, pause reading until the `'drain'` event fires, and thereby prevent unbounded memory growth and OOM crashes.

## 13. How do you handle an error in a chain of streams?

**Answer**  
Use `stream.pipeline()` (or `stream/promises`) instead of manual `.pipe()` chains. `.pipe()` does not forward errors or destroy sibling streams on failure, leaking file descriptors and sockets; `pipeline()` propagates errors to a single handler and tears down every stream in the chain cleanly.

```js
import { createReadStream, createWriteStream } from "node:fs";
import { createGzip } from "node:zlib";
import { pipeline } from "node:stream/promises";

await pipeline(
  createReadStream("input.log"),
  createGzip(),
  createWriteStream("input.log.gz")
);
```

## 14. How would you process a large CSV without reading it into memory?

**Answer**  
Stream the file line-by-line with `fs.createReadStream()` piped through a streaming CSV parser (or `for await` async iteration), processing one record at a time so heap usage stays bounded regardless of file size.

```js
import { createReadStream } from "node:fs";
import readline from "node:readline";

async function countMatchingRows(filePath, targetStatus) {
  const rl = readline.createInterface({
    input: createReadStream(filePath, { encoding: "utf8" }),
    crlfDelay: Infinity,
  });
  let isHeader = true;
  let matches = 0;
  for await (const line of rl) {
    if (isHeader) { isHeader = false; continue; }
    const [, status] = line.split(",");
    if (status === targetStatus) matches += 1;
  }
  return matches;
}
```

## 15. How would you schedule CPU-intensive document parsing without blocking requests?

**Answer**  
Offload the parsing to a bounded `worker_threads` pool (so the HTTP event loop stays responsive) or push the job onto a separate background worker queue when parsing is slow or memory-heavy. Always enforce a pool queue limit and timeout so bursts fail gracefully instead of exhausting RAM.

```js
import { Worker } from "node:worker_threads";

function parseInWorker(payload, timeoutMs = 5000) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(new URL("./parse-worker.js", import.meta.url), {
      workerData: payload,
    });
    const timer = setTimeout(() => {
      worker.terminate();
      reject(new Error("Document parsing timed out"));
    }, timeoutMs);
    worker.once("message", (res) => { clearTimeout(timer); resolve(res); });
    worker.once("error", (err) => { clearTimeout(timer); reject(err); });
    worker.once("exit", (code) => {
      clearTimeout(timer);
      if (code !== 0) reject(new Error(`Worker exited with code ${code}`));
    });
  });
}
```

## 16. Why should environment variables be validated at startup?

**Answer**  
Validating required environment variables (presence, type, URL format, enum values) at boot using a schema (e.g., Zod or Joi) catches misconfiguration immediately before the server accepts traffic. Fail-fast startup prevents subtle runtime outages where a missing API key or malformed DB URI only blows up hours later on a rare code path.

## 17. What could cause a steadily increasing event listener count?

**Answer**  
Attaching listeners (e.g., `emitter.on(...)` or `process.on('SIGINT', ...)`) inside a per-request handler or loop without removing them via `off()`/`removeListener()`, or failing to use `once()` for single-shot events. Each retained listener closes over request objects, preventing garbage collection and leaking memory—Node eventually warns with `MaxListenersExceededWarning`.

## 18. How would you diagnose event loop delays under load?

**Answer**  
Sample loop lag continuously with `perf_hooks.monitorEventLoopDelay()` (tracking P95/P99 lag and max) to confirm blocking exists, then capture CPU profiles or flamegraphs (`node --cpu-prof`, Clinic.js Doctor/Flame, or `0x`) while reproducing load. Look for long synchronous stacks such as `JSON.parse` on huge payloads, catastrophic regex backtracking, synchronous `fs`/`crypto`, or heavy loops.

## 19. How do you stop accepting requests and finish in-flight work during shutdown?

**Answer**  
Listen for `SIGTERM`/`SIGINT` once, mark readiness unhealthy, call `server.close()` to stop new connections while letting active requests finish, close idle keep-alive sockets and DB pools in the callback, and force-exit after a bounded grace timer if something hangs.

```js
function setupGracefulShutdown(server, db, graceMs = 10_000) {
  let shuttingDown = false;
  const shutdown = (signal) => {
    if (shuttingDown) return;
    shuttingDown = true;
    const forceTimer = setTimeout(() => process.exit(1), graceMs).unref();
    server.close(async (err) => {
      try {
        await db.close();
      } finally {
        clearTimeout(forceTimer);
        process.exit(err ? 1 : 0);
      }
    });
    server.closeIdleConnections?.();
  };
  process.once("SIGTERM", shutdown);
  process.once("SIGINT", shutdown);
}
```
