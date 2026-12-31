# Debugging — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What information belongs in a reproducible bug report?

**Answer**  
Include the exact steps to reproduce, expected versus actual behavior, environment details (OS, browser/Python version, commit SHA), minimal input payload or screenshot, and relevant logs or request/trace IDs. Redact secrets and personal data while keeping exact error messages. A vague report like "login is broken" forces hours of guesswork before investigation can even start.

## 2. How do you reduce a failure to the smallest useful example?

**Answer**  
Strip away unrelated components, inputs, and configuration one piece at a time—like binary search—verifying the failure still triggers after each cut. Replace external calls with fixed stubs and shrink payloads to the minimal failing case. Stopping once removing any remaining line makes the bug vanish gives you both faster iteration and a ready-made regression test.

## 3. What do you check first when reading a Python traceback?

**Answer**  
Start at the **bottom** line for the exception type and message, then walk upward to the deepest frame inside your own code rather than library internals. Check chained causes (`raise ... from ...` or "During handling of the above exception") because the outer exception is often just a symptom of an earlier root failure.

## 4. How would you trace a wrong value from a React component back to its source?

**Answer**  
Work backward through the data flow: inspect the rendered value's props and state in React DevTools, check any derived calculations (`useMemo`, formatters, selectors), then verify the raw API response in the Network tab. If the response is right, the bug is client-side (mutation, stale closure, caching key); if wrong, continue tracing into the backend handler and database query.

## 5. How would you isolate a failure that appears only after deployment?

**Answer**  
Diff every difference between local and deployed execution: commit SHA, dependency lockfile, environment variables, OS/architecture, file permissions, timezone, and reverse-proxy headers. Check startup and runtime logs around the request ID, then reproduce inside the exact production container image locally using sanitized config so you test the real artifact rather than assumptions.

```bash
docker build -t app:debug .
docker run --rm --env-file .env.staging -p 8000:8000 app:debug
```

## 6. What would you inspect if an API is fast locally but slow for users?

**Answer**  
Break down total latency by hop: DNS/TLS handshake and geographic distance, payload size and missing compression, cold starts or single-worker queueing under concurrency, and database round trips (N+1 queries, missing indexes, network RTT to a remote DB). Checking Server-Timing headers or distributed trace spans quickly separates network latency from server compute time.

## 7. How would you separate a memory leak from temporary growth during a batch job?

**Answer**  
Compare RSS memory across repeated identical cycles after forcing garbage collection. Temporary growth peaks during a batch and returns near baseline once objects go out of scope (or plateaus due to allocator caching). A true leak climbs monotonically across runs until OOM. Snapshot diffs with `tracemalloc` pinpoint which allocations keep growing.

```python
import gc
import tracemalloc

tracemalloc.start()
run_batch()
gc.collect()
snap1 = tracemalloc.take_snapshot()

run_batch()
gc.collect()
snap2 = tracemalloc.take_snapshot()

for stat in snap2.compare_to(snap1, "lineno")[:5]:
    print(stat)
```

## 8. How would you reproduce a race condition involving two concurrent requests?

**Answer**  
Fire conflicting requests simultaneously against a local server or database using a barrier or thread pool, repeating over dozens of iterations with realistic jitter so interleavings overlap inside the critical section. Verify the invariant (for example, balance never goes negative or only one record is created) afterward.

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier
import httpx

barrier = Barrier(2)

def hit(_):
    barrier.wait()
    return httpx.post("http://localhost:8000/orders/1/claim").status_code

with ThreadPoolExecutor(max_workers=2) as pool:
    statuses = list(pool.map(hit, range(2)))
print(statuses)  # Expect exactly one 200 and one 409
```

## 9. What would you do if adding logs makes a timing bug disappear?

**Answer**  
I/O logging alters scheduling (a Heisenbug), so replace heavyweight prints with low-overhead, lock-free recording: append timestamps and state tuples to an in-memory ring buffer or use structured async tracing and dump only after the invariant fails. Better yet, replace timing guesses with deterministic reproduction using controlled locks, barriers, or fake clocks in a test harness.

## 10. How would you identify the first pipeline stage producing invalid data?

**Answer**  
Binary-search the pipeline with assertions on schema, null rates, row counts, and value ranges at intermediate checkpoints. Inspect the middle stage first: if valid, search downstream; if invalid, search upstream. Capturing a small failing sample record and comparing its exact transformation across each boundary isolates the culprit in O(log n) steps instead of scanning every stage blindly.

## 11. How would you investigate a model that predicts one class for every request?

**Answer**  
Verify the inference input pipeline first: check whether preprocessing, column order, scaling, or tokenization silently produces zeros, NaNs, or identical vectors at serving time. Then inspect raw predicted probabilities—if they vary slightly below or above the cutoff, the threshold or label mapping is wrong; if they are constant, inspect training class balance, learning rate, frozen layers, or a corrupted artifact load.

## 12. How do you compare request traces without exposing private data?

**Answer**  
Propagate opaque correlation IDs (`trace_id`, `span_id`), route templates, status codes, timings, and hashed or tokenized identifiers instead of raw emails, tokens, or full payloads. Apply allowlist-based structured logging so sensitive fields are dropped by default, and compare structural diffs (missing spans, retry counts, latency deltas) rather than raw body text.

## 13. When would you roll back before finding the root cause?

**Answer**  
Roll back first whenever active user impact is severe or worsening—outages, data corruption, security regressions, or broken payments—and the issue correlates closely with a recent release. Restoring service cuts blast radius immediately so you can debug calmly from captured logs, metrics, and snapshots in staging instead of experimenting on live production traffic.

## 14. How do you verify a fix covers the original failure and related cases?

**Answer**  
Write an automated regression test reproducing the exact original failure, confirm it fails before your patch and passes after, and add parameterized tests for adjacent edge cases (empty/null inputs, boundary values, concurrency). Run the full relevant suite and verify the fix in staging or canary metrics before closing the issue.
