# Async Programming — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does concurrency differ from parallelism?

**Answer**  
Concurrency is about structuring a program to manage multiple tasks whose execution overlaps in time, even on a single CPU core, by interleaving progress while tasks wait. Parallelism means executing multiple tasks simultaneously across separate CPU cores. An async web server handles thousands of I/O-bound requests concurrently on one thread, whereas parallel workers speed up CPU-bound image processing.

## 2. What happens to the caller when an awaited operation suspends?

**Answer**  
When a coroutine hits `await` on an uncompleted operation, it pauses its own execution frame, preserves its local variables, and yields control back to the event loop. The caller does not block the thread; instead, the loop runs other ready tasks until the awaited operation completes, then resumes the suspended coroutine right after the `await`.

## 3. How does an event loop choose work while a request waits for I/O?

**Answer**  
The event loop maintains a ready queue and registers pending sockets, timers, or handles with the OS I/O selector (such as `epoll`, `kqueue`, or IOCP). While one request waits for a database socket, the loop polls ready tasks, fires due callbacks, and resumes whichever coroutine’s I/O event becomes ready next—avoiding busy-waiting.

## 4. Why can a blocking library stall an async service?

**Answer**  
Because cooperative multitasking relies on tasks yielding at `await` points, a synchronous blocking call (like `time.sleep()`, synchronous `requests.get()`, or heavy CPU work) monopolizes the event loop thread. No other coroutine can be scheduled, timed out, or answered until that call returns, causing tail latency spikes and failed health checks across the entire service.

## 5. When should two requests run sequentially?

**Answer**  
Run requests sequentially when the second depends on the output or side effect of the first, when ordering guarantees matter (such as creating a record before charging or auditing it), or when upstream rate limits strictly allow one in-flight call. For independent reads—like fetching a user profile and feature flags—running them concurrently cuts total latency to the slowest call rather than the sum.

## 6. How would you run several independent requests and preserve their input order?

**Answer**  
Launch all coroutines concurrently with `asyncio.gather()` (or `Promise.all()` in JavaScript), which resolves results in the exact order of the input iterable regardless of completion order. Add per-call timeouts and handle partial failures explicitly if one bad item shouldn’t abort the batch.

```python
import asyncio
import httpx

async def fetch_all(urls: list[str], timeout: float = 5.0) -> list[dict]:
    async with httpx.AsyncClient(timeout=timeout) as client:
        tasks = [client.get(url) for url in urls]
        responses = await asyncio.gather(*tasks, return_exceptions=False)
        for resp in responses:
            resp.raise_for_status()
        return [resp.json() for resp in responses]
```

## 7. How do you limit concurrent calls to an upstream service?

**Answer**  
Guard the upstream call with an `asyncio.Semaphore` sized to the service’s safe concurrency budget, and reuse a single connection pool with a timeout. This prevents thundering herds, socket exhaustion, and upstream 429/503 storms while keeping throughput steady.

```python
import asyncio
import httpx

async def fetch_bounded(
    urls: list[str], limit: int = 10, timeout: float = 5.0
) -> list[str]:
    semaphore = asyncio.Semaphore(limit)
    async with httpx.AsyncClient(timeout=timeout) as client:
        async def fetch_one(url: str) -> str:
            async with semaphore:
                resp = await client.get(url)
                resp.raise_for_status()
                return resp.text

        return await asyncio.gather(*(fetch_one(u) for u in urls))
```

## 8. What should happen to unfinished tasks when one task fails?

**Answer**  
By default, decide between fail-fast cancellation and partial-result collection based on whether the operation is atomic. For an all-or-nothing request, use structured concurrency (`asyncio.TaskGroup`) so the first exception cancels all sibling tasks and awaits their cleanup; for best-effort fan-out, use `return_exceptions=True` and handle each error individually without leaving orphaned background tasks.

## 9. How do you ensure a cancelled task releases its resources?

**Answer**  
Wrap acquired resources in `async with` context managers or `try`/`finally` blocks so cleanup runs when `CancelledError` propagates out of the suspended `await`. If cleanup itself is async and must finish uninterrupted, shield only the small teardown step and never swallow `CancelledError` without re-raising it.

```python
import asyncio

async def run_with_cleanup(client, url: str) -> str:
    conn = await client.acquire()
    try:
        return await conn.fetch(url)
    except asyncio.CancelledError:
        await asyncio.shield(conn.abort_inflight())
        raise
    finally:
        await conn.release()
```

## 10. How can a race occur even with a single event loop?

**Answer**  
A single event loop eliminates preemptive thread switching between synchronous lines, but every `await` is a yield point where another task can interleave. If task A reads a balance, awaits a network check, and then writes back an outdated value, task B can modify that balance in between—producing a classic check-then-act lost update despite single-threaded execution.

## 11. When is a lock useful around shared state?

**Answer**  
Use an `asyncio.Lock` when a read-modify-write sequence spans one or more `await` points (for example, populating a shared in-memory cache on a miss or updating an account balance across async calls) and must run atomically. If the entire update executes synchronously with zero `await`s inside it, the event loop already guarantees atomicity without a lock.

## 12. How would you enforce one overall deadline across several awaits?

**Answer**  
Wrap the entire sequence in a single timeout scope—such as `asyncio.timeout()` (Python 3.11+)—rather than relying only on per-call timeouts, which can add up past the caller’s SLA. When the deadline expires, the scope cancels the active `await` and raises `TimeoutError`.

```python
import asyncio

async def build_dashboard(client, user_id: str, deadline_s: float = 2.0) -> dict:
    try:
        async with asyncio.timeout(deadline_s):
            profile = await client.get_profile(user_id)
            orders = await client.get_orders(user_id)
            recs = await client.get_recommendations(user_id)
            return {"profile": profile, "orders": orders, "recs": recs}
    except TimeoutError:
        raise TimeoutError(f"Dashboard fetch exceeded {deadline_s}s budget")
```

## 13. How would you spot a task that was created but never awaited?

**Answer**  
Enable Python’s `asyncio` debug mode (`PYTHONASYNCIODEBUG=1` or `loop.set_debug(True)`) and treat `RuntimeWarning: coroutine '...' was never awaited` as an error during tests (`warnings.simplefilter("error")`). For `asyncio.create_task()`, keep a strong reference in a set with a done callback that retrieves exceptions so fire-and-forget tasks are neither garbage-collected early nor silently failing.

## 14. Why might unbounded concurrency reduce throughput?

**Answer**  
Spawning thousands of simultaneous tasks creates contention on connection pools, memory, file descriptors, CPU caches, and downstream locks. Once an upstream service saturates, extra in-flight requests lengthen queues, trigger retries and timeouts, and increase wasted work—so goodput collapses even while active tasks climb. Bounding concurrency (often matching pool or upstream capacity) keeps latency predictable and throughput near peak.
