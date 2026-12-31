# Testing — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes a test deterministic?

**Answer**  
A deterministic test produces the exact same pass/fail result on every run regardless of machine, ordering, network state, or clock time. Achieve it by controlling every source of nondeterminism: freezing time, seeding RNGs, isolating databases and temp files, stubbing external APIs, and avoiding arbitrary `sleep()` calls. Flaky tests erode trust until teams ignore real failures.

## 2. What distinguishes unit tests from integration tests?

**Answer**  
Unit tests verify a single function, class, or rule in isolation with dependencies replaced by fast test doubles, running in milliseconds and pinpointing bugs precisely. Integration tests verify multiple real components working together—such as FastAPI routes, serialization, and a real Postgres database—catching contract mismatches, SQL bugs, and config issues that pure unit tests miss.

## 3. When would you choose integration tests over end-to-end tests?

**Answer**  
Prefer integration tests for verifying API contracts, database queries, permissions, and service interactions because they run orders of magnitude faster, fail with clearer diagnostics, and flake far less than browser-driven end-to-end tests. Reserve end-to-end tests for a small suite covering critical user journeys (login, upload, checkout) where full frontend-to-backend wiring must be proven.

## 4. What changes if you replace stubs with mocks?

**Answer**  
A **stub** supplies canned return values so the test can assert **state or outputs** without coupling to how the collaborator was called. A **mock** also verifies **interactions** (call count, arguments, order). Swapping stubs for mocks catches missing side effects (like forgetting to send an email), but over-mocking makes tests brittle during harmless refactors.

## 5. How would you explain the difference between fixtures and factories?

**Answer**  
A **fixture** sets up reusable, static preconditions (a database session, test client, or baseline user) shared across tests. A **factory** is a callable builder that creates customized test objects on demand with sensible defaults and explicit overrides—keeping each test readable because only the fields relevant to that assertion are specified instead of relying on hidden fixture state.

## 6. How do regression tests and smoke tests differ?

**Answer**  
A **regression test** locks down a specific historical bug so it can never silently reappear—usually targeted, thorough, and run on every commit in CI. A **smoke test** is a tiny, fast sanity check run right after a deploy to verify critical paths (app boots, DB connects, login/predict responds) without testing every edge case.

## 7. What distinguishes statement coverage from branch coverage?

**Answer**  
Statement coverage checks whether each executable line ran at least once. Branch coverage checks whether both the `true` and `false` outcomes of every conditional (`if`, `and`/`or`, ternary) executed. A line like `if is_vip: apply_discount()` hits 100% statement coverage when tested only with `is_vip=True`, yet leaves the non-VIP branch completely untested.

## 8. How would you choose boundary cases for a refund rule above ₹5,000?

**Answer**  
Test the exact threshold and immediate neighbors—`4999.99`, `5000.00` (must **not** trigger "above"), and `5000.01`—plus invalid or extreme values (`0`, negative amounts, `None`, non-numeric strings, and currency precision rounding like `5000.004`). Off-by-one bugs (`>=` vs. `>`) live right on the boundary.

```python
import pytest

@pytest.mark.parametrize("amount,expected", [
    (0.00, False),
    (4999.99, False),
    (5000.00, False),  # Strictly above ₹5,000
    (5000.01, True),
    (12500.00, True),
])
def test_refund_approval_threshold(amount, expected):
    assert requires_manual_refund(amount) is expected
```

## 9. How do you test input validation for a FastAPI endpoint?

**Answer**  
Use FastAPI's `TestClient` (or async `httpx.AsyncClient`) to send valid payloads alongside missing fields, wrong types, out-of-range numbers, and empty strings, asserting both the `422` status code and the offending field location in the error body.

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_predict_rejects_negative_age():
    resp = client.post("/predict", json={"age": -5, "income": 50000})
    assert resp.status_code == 422
    assert resp.json()["detail"][0]["loc"] == ["body", "age"]
```

## 10. How would you test a React loading state without relying on real network timing?

**Answer**  
Intercept the request with MSW (Mock Service Worker) or a mocked `fetch` backed by a manually resolved Promise. Render the component, assert the spinner/disabled button appears while pending, then resolve or reject the Promise and assert the final UI replaces the loader—zero `setTimeout` flakiness.

```javascript
let resolveFetch;
global.fetch = vi.fn(() => new Promise((res) => { resolveFetch = res; }));

render(<UserCard id="1" />);
expect(screen.getByRole("status")).toHaveTextContent(/loading/i);

resolveFetch({ ok: true, json: async () => ({ name: "Asha" }) });
expect(await screen.findByText("Asha")).toBeInTheDocument();
```

## 11. How would you isolate database changes between tests?

**Answer**  
Wrap each test inside a database transaction (or savepoint) that rolls back automatically in teardown, leaving tables clean in milliseconds without re-running migrations. For endpoints that spawn separate connections or test commits, truncate tables between tests against a dedicated ephemeral test database.

```python
import pytest

@pytest.fixture
def db_session(engine):
    conn = engine.connect()
    tx = conn.begin()
    session = Session(bind=conn)
    try:
        yield session
    finally:
        session.close()
        tx.rollback()
        conn.close()
```

## 12. How would you simulate a provider timeout followed by a successful retry?

**Answer**  
Configure a stubbed HTTP client (via `unittest.mock`, `respx`, or `httpx.MockTransport`) to raise a timeout exception on the first call and return `200 OK` on the second, asserting both the final result and that exactly two attempts occurred.

```python
import httpx
from unittest.mock import Mock

client = Mock()
client.post.side_effect = [
    httpx.ReadTimeout("timed out"),
    httpx.Response(200, json={"ok": True}),
]

result = call_with_retry(client, url="https://provider.test/run", retries=2)
assert result == {"ok": True}
assert client.post.call_count == 2
```

## 13. How do you evaluate a generated answer without exact string matching?

**Answer**  
Combine layered checks: deterministic assertions on structure (valid JSON, required keys, length bounds, citations exist, forbidden phrases absent), semantic similarity or rubric-based LLM-as-a-judge scoring for faithfulness and relevance against a golden reference set, and strict ground-truth checks for any extracted numbers, dates, or tool calls. Track pass rates over an evaluation dataset to catch regressions systematically.

## 14. How would you test a threshold when a probability equals the cutoff?

**Answer**  
Explicitly stub the model's `predict_proba` output to return the exact cutoff (for example, `0.5000`), just below (`0.4999`), and just above (`0.5001`), verifying the documented tie-breaking convention (`>=` vs. `>`) matches product requirements and stays consistent across batch and single-item inference.

```python
import pytest

@pytest.mark.parametrize("prob,expected", [(0.4999, 0), (0.5000, 1), (0.5001, 1)])
def test_classification_cutoff(prob, expected):
    assert classify(prob, threshold=0.5) == expected
```

## 15. What should a contract test verify between Express and FastAPI?

**Answer**  
Verify the exact boundary agreement both services rely on: request/response field names and casing (`snake_case` vs. `camelCase`), types and nullability, required auth headers, HTTP status codes and error payload shapes, enum values, and pagination cursors. Catching schema drift in contract tests prevents silent `undefined` bugs when Express and FastAPI deploy independently.

## 16. How would you reproduce a failure that occurs only when tests run together?

**Answer**  
Suspect leaked shared state (globals, env vars, DB rows, cached singletons, cwd, or unmocked modules). Run pytest with randomized order plugins, narrow down with bisection (`--lf` and subsetting files), or inspect fixture scopes (`session`/`module` vs. `function`) to find which earlier test leaves behind dirty state.

```bash
pytest --random-order --random-order-seed=42
pytest tests/test_suspect_a.py tests/test_failing_b.py -v
```

## 17. How do you decide which bugs deserve new regression tests?

**Answer**  
Add a regression test for any bug with meaningful user impact, subtle logic/edge cases, security or data-integrity risk, or repeat occurrences—especially if it slipped through review. Skip trivial, one-off copy typos or ephemeral third-party outages where testing adds noise without lowering future defect risk.

## 18. What could high code coverage miss?

**Answer**  
High coverage only proves lines executed—not that behavior is correct. It misses missing assertions (calling functions without checking outputs), unhandled edge cases and invalid inputs, concurrency races, wrong business formulas, performance bottlenecks, security flaws, and unimplemented requirements that were never written as lines in the first place.
