# Retry Loops — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes a failure retryable?

**Answer**  
A failure is retryable only when a later attempt has a realistic chance of succeeding—either because the fault is **transient** (HTTP 429 rate limits, temporary network timeouts) or because the next call can **incorporate new feedback** (fixing an invalid category or SQL column name). Permanent errors like missing permissions, invalid credentials, or deleted records should fail fast instead of burning budget.

## 2. How do retries differ from total attempts?

**Answer**  
**Total attempts** include the initial call plus every retry, so `max_retries = 2` allows `1 + 2 = 3` total attempts. Confusing these two names is the most common source of off-by-one bugs where a loop silently stops one call too early or makes an extra unexpected LLM request.

## 3. Why might resending an unchanged invalid prompt fail again?

**Answer**  
If a prompt failed because of ambiguous instructions, missing schema details, or low-temperature determinism, resending the exact same prompt usually reproduces the exact same mistake. Effective logical retries must change the input—for example, appending the validation error, listing allowed enum values, or including the missing context—before calling the model again.

## 4. What is the purpose of a retry counter in graph state?

**Answer**  
A retry counter gives the conditional router a durable, inspectable integer to compare against the retry budget on every loop iteration. Storing it inside graph state (rather than a hidden local variable or global counter) keeps concurrent runs isolated, makes retry behavior checkpointable across restarts, and lets tests assert the exact call count.

## 5. How would you define a `RetryableState` containing the current attempt count, category and last response?

**Answer**  
Define a `TypedDict` with explicit types for the counter, parsed category, raw last response, and optional validation error so every node shares a clean contract.

```python
from typing import Optional, TypedDict

class RetryableState(TypedDict, total=False):
    message: str
    attempts: int
    category: Optional[str]
    last_response: str
    error: Optional[str]
    status: str
```

## 6. Where would you initialize and increment the attempt count in a classification graph?

**Answer**  
Initialize `"attempts": 0` in the initial input state (and default defensively with `state.get("attempts", 0)` inside the node). Increment it **once inside the classifier node** on every actual call—including calls that raise or return invalid output—so the router always sees the true number of attempts already consumed.

```python
def classify_node(state: RetryableState) -> dict:
    next_attempt = state.get("attempts", 0) + 1
    raw = call_classifier(state["message"], feedback=state.get("error"))
    cleaned = (raw or "").strip().upper()
    valid = cleaned in {"REFUND", "TECHNICAL", "GENERAL"}
    return {
        "attempts": next_attempt,
        "last_response": raw or "",
        "category": cleaned if valid else None,
        "error": None if valid else f"Invalid category: {raw!r}",
    }
```

## 7. How would you implement a `check_classification` function that returns success, retry or give up?

**Answer**  
Check validity *before* checking the attempt limit—so a valid result on the final allowed attempt still succeeds—then compare `attempts` against `max_attempts` (`1 + max_retries`).

```python
ALLOWED = {"REFUND", "TECHNICAL", "GENERAL"}

def check_classification(state: RetryableState, max_attempts: int = 3) -> str:
    category = (state.get("category") or "").strip().upper()
    if category in ALLOWED:
        return "success"
    if state.get("attempts", 0) < max_attempts:
        return "retry"
    return "give_up"
```

## 8. How many model calls are possible when the first attempt is followed by at most two retries?

**Answer**  
At most **3 model calls** (1 initial attempt + 2 retries), assuming each node attempt performs exactly one model call. If an inner HTTP client also performs its own SDK-level retries (for example, 3 retries per call), the true worst case multiplies to 3 × 4 = 12 calls unless you align budgets explicitly.

## 9. How would you route the retry path back to the classifier using a conditional edge?

**Answer**  
Wire `add_conditional_edges()` from the classifier (or validator) node mapping `"retry"` directly back to `"classify"`, `"success"` to the handler node, and `"give_up"` to the fallback node.

```python
builder.add_conditional_edges(
    "classify",
    check_classification,
    {
        "success": "respond",
        "retry": "classify",
        "give_up": "give_up",
    },
)
```

## 10. How would you prevent an earlier error flag from forcing a retry after a valid response?

**Answer**  
Always clear `"error": None` in the node update whenever an attempt succeeds, and ensure the router checks the **current** validation result first before inspecting any failure flag. Stale error keys left over from attempt 1 are a classic LangGraph bug that forces an otherwise valid attempt 2 into another unnecessary retry or fallback.

## 11. What should a `give_up_node` return when the retry limit is reached?

**Answer**  
Return a terminal, non-throwing state update with an unresolved status, a safe customer-facing message (no internal stack trace), a concise review reason, and the final attempt count for observability.

```python
def give_up_node(state: RetryableState) -> dict:
    return {
        "status": "needs_review",
        "category": None,
        "response": "We could not automatically categorize your request; a specialist will review it shortly.",
        "review_reason": f"max_attempts_reached ({state.get('attempts', 0)})",
    }
```

## 12. How would you end the graph after both the success and fallback paths?

**Answer**  
Add explicit terminal edges from both the success node and the fallback (`give_up`) node to `END` so every possible outcome terminates cleanly.

```python
builder.add_edge("respond", END)
builder.add_edge("give_up", END)
```

## 13. How would you use a list of predetermined responses to test an invalid label followed by a valid one?

**Answer**  
Wrap the scripted sequence in `iter(...)` inside a deterministic fake classifier, invoke the graph, and assert the exact attempt count, final category, and absence of a stale error.

```python
def test_retry_recovers_on_second_attempt():
    responses = iter(["UNKNOWN", "REFUND"])
    graph = build_graph(call_classifier=lambda msg, feedback=None: next(responses))
    result = graph.invoke({"message": "Double charged", "attempts": 0})
    assert result["attempts"] == 2
    assert result["category"] == "REFUND"
    assert result.get("error") is None
```

## 14. What would you check if a workflow reaches its limit one call too early?

**Answer**  
Check three things in order: (1) whether `attempts` starts at `1` instead of `0`, (2) whether `attempts` is incremented *before* checking `<` vs `<=` in the router, and (3) whether `max_attempts` was accidentally set to `max_retries` (e.g., `2` instead of `1 + 2 = 3`). Also verify no duplicate edge increments the counter twice per step.

## 15. How does retrying an invalid classification differ from retrying an HTTP 429 response?

**Answer**  
An **invalid classification** is a semantic/format error: retrying needs *changed prompt feedback* (allowed labels, error message) immediately with no long sleep. An **HTTP 429** is a transport/rate-limit error: retrying should keep the prompt identical and apply **exponential backoff with jitter** (respecting any `Retry-After` header).

## 16. What information should a verifier pass back to a generator?

**Answer**  
Pass a crisp, actionable diagnosis: the exact constraint or schema rule violated, the offending fragment or column name, and the relevant authoritative evidence (allowed labels, schema, or policy passage). Avoid passing vague complaints like *"try again, that was bad"* or silently leaking the fabricated answer into feedback.

## 17. How does a retry delay affect end-to-end latency?

**Answer**  
End-to-end latency grows additively with every retry: `total_latency ≈ Σ(call_i) + Σ(delay_i)`. For example, three 1.5 s LLM calls with 1 s and 2 s backoff delays take ≈ 7.5 s—which can breach interactive user timeouts unless you cap total elapsed time and keep interactive retry counts small.

## 18. How would you track whether retries improve success enough to justify their cost?

**Answer**  
Log attempt index (`1`, `2`, `3`) on every run and compare against a no-retry baseline: measure **recovery rate** (`recovered_after_retry ÷ failed_attempt_1`), **extra token/dollar cost per recovered ticket**, and **p95 latency delta**. If attempt 3 recovers less than a few percent of failures while adding heavy latency and spend, lower the cap to one retry.
