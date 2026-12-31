# FastAPI — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does FastAPI infer the source of a function parameter?

**Answer**  
FastAPI inspects each endpoint parameter’s name, type annotation, and explicit markers. Parameters matching a `{name}` placeholder in the path template come from the path; singular primitive types (`int`, `str`, `bool`) not in the path default to query parameters; Pydantic models or `Body()` come from the JSON body; and explicit markers (`Header`, `Cookie`, `Query`, `Depends`, `File`) override defaults.

## 2. How does FastAPI decide whether a required integer parameter belongs in the path or query string?

**Answer**  
FastAPI checks whether the parameter name matches a `{placeholder}` declared in the route decorator. If `@app.get("/items/{item_id}")` declares `item_id: int`, it is extracted from the URL path; if the name does not appear in the path template, FastAPI treats it as a required query parameter (e.g., `?limit=10`) and returns `422` when missing or non-integer.

## 3. How would you explain the difference between a request schema and a response schema?

**Answer**  
A request schema defines and validates untrusted input the client may send—for example, `email` and `password` on signup—while a response schema defines the exact contract returned to the caller—such as `id`, `email`, and `created_at`. Separating them prevents mass-assignment vulnerabilities on input (e.g., clients setting `is_admin=true`) and stops internal fields like `password_hash` from leaking on output.

## 4. How do a synchronous handler and an asynchronous handler differ?

**Answer**  
An `async def` handler runs directly on the ASGI event loop thread and must only perform non-blocking awaits; blocking inside it stalls every concurrent request. A plain `def` handler is automatically dispatched by Starlette/FastAPI into an AnyIO worker threadpool so blocking I/O (like legacy database drivers or `joblib` calls) does not freeze the event loop, though it consumes a thread slot while running.

## 5. What distinguishes middleware from dependencies?

**Answer**  
Middleware wraps every HTTP request/response globally across the app (ideal for CORS, timing headers, or request IDs) and runs before route matching without knowing the matched endpoint’s typed parameters. Dependencies (`Depends`) are declared per route or router, participate in FastAPI’s injection graph and OpenAPI docs, receive parsed parameters, support `yield` teardown, and are trivially overridden in tests.

## 6. When would you choose background tasks over a separate worker queue?

**Answer**  
Use FastAPI `BackgroundTasks` for tiny, fast, best-effort work after sending the response—like emitting an audit log or sending a quick notification—where losing the task on a process crash is acceptable. Choose a durable worker queue (Celery, RQ, Dramatiq, or Cloud Tasks) for retries, scheduling, long/CPU-heavy jobs, or anything that must survive container restarts or scale independently.

## 7. How do Python type hints affect request validation?

**Answer**  
FastAPI feeds endpoint parameter type hints (and Pydantic model field annotations) into Pydantic at startup to build runtime validators, coercers, and OpenAPI schemas from a single source of truth. Annotations like `limit: int = Query(10, ge=1, le=100)` or `Literal["low", "high"]` automatically parse strings, enforce constraints, reject invalid inputs with `422`, and document the contract without duplicated boilerplate.

## 8. What causes a request validation response with status 422?

**Answer**  
FastAPI returns `422 Unprocessable Entity` when the request is syntactically valid HTTP/JSON but violates the endpoint’s type annotations or Pydantic schema—for example, a missing required field, a string where an `int` is expected, an out-of-range constraint (`gt=0`), or an invalid enum value. Malformed JSON syntax itself produces `422` (or `400` in some frameworks) with a `"json_invalid"` error entry.

## 9. What information is included in the generated OpenAPI schema?

**Answer**  
The generated `/openapi.json` document lists API metadata (`title`, `version`), every route path and HTTP method, parameter locations and constraints, request body JSON Schemas, response schemas by status code, security schemes (like OAuth2 or Bearer), tags, and deprecation flags. Tools like Swagger UI (`/docs`), ReDoc (`/redoc`), and typed client SDK generators consume it directly.

## 10. How can `response_model` prevent an internal field from being returned?

**Answer**  
Setting `response_model=PublicUser` (or a return type annotation) tells FastAPI to validate and serialize the returned dict or ORM object strictly through `PublicUser`. Any extra internal attributes—such as `password_hash`, `internal_notes`, or raw feature vectors—are stripped before the JSON response leaves the server, even if the handler returns the full database record.

## 11. How does `Depends` support reusable authentication logic?

**Answer**  
Define a single dependency function (for example, `get_current_user`) that extracts and verifies the bearer token via `HTTPBearer`/`OAuth2PasswordBearer`, raises `HTTPException(401)` on failure, and returns the typed user object. Routes declare `user: User = Depends(get_current_user)` (or routers attach it via `dependencies=[...]`) so authentication stays consistent, documented in OpenAPI, and decoupled from business logic.

## 12. How would you override a dependency in a test?

**Answer**  
Replace the dependency callable in `app.dependency_overrides` with a fake implementation, run requests through `TestClient`, and always clear the override dictionary afterward in a `try`/`finally` block or pytest fixture so overrides never leak across tests.

```python
from fastapi.testclient import TestClient

def fake_get_user():
    return {"id": "u_test", "role": "admin"}

app.dependency_overrides[get_current_user] = fake_get_user
try:
    with TestClient(app) as client:
        resp = client.get("/api/admin/metrics")
        assert resp.status_code == 200
finally:
    app.dependency_overrides.clear()
```

## 13. When should a handler raise `HTTPException`?

**Answer**  
Raise `HTTPException` for expected client-facing HTTP errors inside request handling—such as `404` when a resource does not exist, `403` for insufficient permissions, or `409` for a state conflict—with a clear, safe `detail` message. Do not use it to mask unexpected bugs or leak stack traces; let unhandled exceptions fall through to a `500` handler that logs internally and returns a generic error.

## 14. How would you load a Joblib pipeline during application startup?

**Answer**  
Use FastAPI’s `lifespan` async context manager to load the serialized pipeline once into `app.state` before serving traffic, and clean up any resources on shutdown. This avoids per-request disk I/O and keeps tests isolated.

```python
from contextlib import asynccontextmanager
import joblib
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = joblib.load("models/pipeline.joblib")
    try:
        yield
    finally:
        app.state.model = None

app = FastAPI(lifespan=lifespan)

def get_model(request: Request):
    return request.app.state.model
```

## 15. What happens when a blocking model call runs inside an async handler?

**Answer**  
CPU-bound inference (scikit-learn, XGBoost, PyTorch) inside an `async def` handler freezes the event loop until prediction finishes, starving health probes, timeouts, and other requests. Either define the endpoint with plain `def` (so FastAPI runs it in the threadpool), offload it via `await asyncio.to_thread(model.predict, x)`, or push heavy inference to a dedicated worker pool or model server.

## 16. How can several worker processes affect model memory consumption?

**Answer**  
Each worker process (e.g., `uvicorn --workers 4`) typically runs its own Python interpreter and loads a separate copy of the model into RAM, so total memory scales roughly linearly with worker count (N × model footprint plus runtime overhead). On memory-constrained containers this causes OOM kills; mitigate by sizing workers to available RAM, quantizing models, or serving a single shared inference backend.

## 17. How would you accept a document upload with a size limit?

**Answer**  
Stream the `UploadFile` in chunks rather than calling `await file.read()` unboundedly, track the cumulative byte count, and abort immediately with `413 Payload Too Large` once the limit is exceeded (and validate allowed content types).

```python
from fastapi import FastAPI, HTTPException, UploadFile

MAX_BYTES = 5 * 1024 * 1024  # 5 MiB
CHUNK_SIZE = 64 * 1024

@app.post("/documents")
async def upload_document(file: UploadFile):
    if file.content_type not in {"application/pdf", "text/plain"}:
        raise HTTPException(status_code=415, detail="Unsupported file type")
    total = 0
    chunks: list[bytes] = []
    try:
        while chunk := await file.read(CHUNK_SIZE):
            total += len(chunk)
            if total > MAX_BYTES:
                raise HTTPException(status_code=413, detail="File exceeds 5 MiB limit")
            chunks.append(chunk)
    finally:
        await file.close()
    return {"filename": file.filename, "size_bytes": total}
```

## 18. How would you expose a scoring endpoint accepting multiple borrowers?

**Answer**  
Accept a Pydantic batch wrapper with a bounded `min_length`/`max_length` list so clients cannot send unbounded payloads, run vectorized inference once for the whole batch in a thread (`def` or `to_thread`), and return predictions aligned to each borrower’s ID.

```python
from fastapi import Depends, FastAPI
from pydantic import BaseModel, Field

class Borrower(BaseModel):
    borrower_id: str
    income: float = Field(gt=0)
    debt_ratio: float = Field(ge=0, le=5)

class BatchScoreRequest(BaseModel):
    borrowers: list[Borrower] = Field(min_length=1, max_length=500)

class BatchScoreItem(BaseModel):
    borrower_id: str
    default_probability: float

@app.post("/score/batch", response_model=list[BatchScoreItem])
def score_batch(payload: BatchScoreRequest, model=Depends(get_model)):
    rows = [[b.income, b.debt_ratio] for b in payload.borrowers]
    probs = model.predict_proba(rows)[:, 1]
    return [
        BatchScoreItem(borrower_id=b.borrower_id, default_probability=float(p))
        for b, p in zip(payload.borrowers, probs)
    ]
```

## 19. How would you validate that probabilities are JSON serializable?

**Answer**  
Convert NumPy scalars (`np.float32`/`np.float64`) to native Python `float` and reject `NaN`, `Infinity`, or values outside `[0, 1]` using a Pydantic validator, because strict JSON does not support non-finite floats.

```python
import math
from pydantic import BaseModel, Field, field_validator

class Prediction(BaseModel):
    probability: float = Field(ge=0.0, le=1.0)

    @field_validator("probability", mode="before")
    @classmethod
    def ensure_finite_float(cls, value):
        val = float(value)
        if not math.isfinite(val):
            raise ValueError("Probability must be a finite number")
        return val
```

## 20. How would you return a stream of generated text?

**Answer**  
Return a `StreamingResponse` wrapping an async generator with `media_type="text/event-stream"` (SSE), flushing formatted `data:` frames plus a terminal event and setting proxy-friendly headers like `X-Accel-Buffering: no`.

```python
import json
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

@app.post("/generate")
async def generate_stream(prompt: str):
    async def event_stream():
        try:
            async for token in llm_stream(prompt):
                yield f"data: {json.dumps({'token': token})}\n\n"
            yield "event: done\ndata: {}\n\n"
        except Exception as exc:
            yield f"event: error\ndata: {json.dumps({'message': str(exc)})}\n\n"

    return StreamingResponse(
        event_stream(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )
```

## 21. How would you configure an API to accept requests from a separately hosted frontend?

**Answer**  
Add `CORSMiddleware` with an explicit allow-list of frontend origins from configuration. Avoid combining `allow_origins=["*"]` with `allow_credentials=True`, which browsers reject and weakens security.

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

## 22. What should a readiness endpoint check before accepting predictions?

**Answer**  
Unlike a lightweight liveness probe, `/ready` should verify that the model artifact is actually loaded in memory (optionally passing a tiny cached warmup check), critical config is present, and required dependencies (such as a feature store or DB) respond within a short timeout. Return `200` when ready and `503 Service Unavailable` otherwise so load balancers hold back traffic during startup or degradation.

## 23. How would you test a malformed prediction request without loading a real model?

**Answer**  
Override the model dependency (or skip real disk loading with a dummy fixture) and send invalid payloads via `TestClient`, asserting status `422` and verifying the fake model’s `predict` method was never called.

```python
from unittest.mock import Mock
from fastapi.testclient import TestClient

def test_malformed_request_skips_model():
    fake_model = Mock()
    app.dependency_overrides[get_model] = lambda: fake_model
    try:
        client = TestClient(app, raise_server_exceptions=True)
        resp = client.post("/score/batch", json={"borrowers": [{"income": -10}]})
        assert resp.status_code == 422
        fake_model.predict_proba.assert_not_called()
    finally:
        app.dependency_overrides.clear()
```

## 24. How would you isolate time spent in validation, inference and serialization?

**Answer**  
Measure each stage with `time.perf_counter()` inside the handler or custom route class and record separate histogram metrics (e.g., `validation_ms`, `inference_ms`, `serialization_ms`) plus a `Server-Timing` response header. In FastAPI, middleware measures total request time, a custom `APIRoute` or raw JSON body timing isolates Pydantic validation, and explicit timers around `model.predict` and `json.dumps`/ORJSON isolate compute vs. encoding overhead.
