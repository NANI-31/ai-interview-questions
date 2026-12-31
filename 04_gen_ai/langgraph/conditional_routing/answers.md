# Conditional Routing — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does a conditional edge select the next node?

**Answer**  
A conditional edge runs a Python routing function against the latest merged state and uses its return value to pick the next node. You can return a registered node name directly or return a symbolic label that LangGraph resolves through a destination mapping dictionary. Keep routers pure and side-effect-free so they remain easy to test and replay.

## 2. Which decisions should be expressed as rules rather than model judgments?

**Answer**  
Express hard, auditable policies in deterministic code: authorization and permission checks, numeric thresholds (such as refund limits or confidence cutoffs), retry caps, allowed category sets, and mandatory escalation flags. Reserve the language model for unstructured interpretation like classifying intent or drafting prose. Treating model output as a policy authority creates security and compliance bugs.

## 3. What should a routing function return for categories REFUND, TECHNICAL and GENERAL?

**Answer**  
Return the exact agreed route keys—such as `"refund"`, `"technical"`, and `"general"`—that match the keys in your `add_conditional_edges()` destination mapping, plus a dedicated `"fallback"` key for anything else. Using shared constants or a `Literal` return type prevents silent typos where a label drifts out of sync with the mapping dictionary.

## 4. How would you write an `if/elif` function to select a response node from the current category?

**Answer**  
Read the category safely with `state.get()`, normalize whitespace and casing, handle known values explicitly with `if/elif`, and always finish with a safe fallback route.

```python
def route_category(state: dict) -> str:
    category = (state.get("category") or "").strip().upper()
    if category == "REFUND":
        return "refund"
    elif category == "TECHNICAL":
        return "technical"
    elif category == "GENERAL":
        return "general"
    return "fallback"
```

## 5. How would you connect a classification node to multiple possible destinations using `.add_conditional_edges()`?

**Answer**  
Pass the source node name, the router function, and a dictionary mapping every possible return label to its registered destination node name.

```python
destinations = {
    "refund": "refund_node",
    "technical": "tech_node",
    "general": "general_node",
    "fallback": "review_node",
}
builder.add_conditional_edges("classify", route_category, destinations)
```

## 6. How does the mapping in `add_conditional_edges` relate a returned route label to a node name?

**Answer**  
Each key in the mapping is a possible return value from the routing function, and its value is the registered node name (or `END`) that LangGraph invokes next. This indirection decouples routing semantics (for example `"fallback"`) from internal node names (`"manual_review_v2"`), letting you swap or rename nodes without rewriting branching logic.

## 7. How would you normalize a model reply such as `" refund "` before testing the category?

**Answer**  
Guard against non-string or `None` values, strip surrounding whitespace, and fold case consistently before comparing against canonical uppercase labels.

```python
def normalize_category(raw: object) -> str:
    if not isinstance(raw, str):
        return ""
    return raw.strip().upper()

# normalize_category(" refund ") -> "REFUND"
```

## 8. What should happen if a route returns an unknown label?

**Answer**  
In production execution, route unknown or unexpected category labels to an explicit fallback or human-review node rather than guessing a default business path like `GENERAL`. Conversely, if the routing *function itself* returns a label missing from the `path_map`, fail loudly with a configuration error during testing so broken wiring is caught before deployment.

## 9. How would you route an empty classification to a fallback without raising a missing-key error?

**Answer**  
Use `state.get("category")` instead of `state["category"]`, coalesce `None` to an empty string before calling `.strip()`, and send empty results straight to the fallback route.

```python
def route_safe(state: dict) -> str:
    category = (state.get("category") or "").strip().upper()
    if not category:
        return "fallback"
    return {"REFUND": "refund", "TECHNICAL": "technical", "GENERAL": "general"}.get(
        category, "fallback"
    )
```

## 10. How would you prioritize a fraud flag over a high confidence score?

**Answer**  
Evaluate mandatory risk and policy overrides *before* inspecting confidence or category—short-circuiting immediately to the fraud-review route even when confidence is 0.99.

```python
def route_with_fraud_priority(state: dict) -> str:
    if state.get("fraud_flag") is True:
        return "fraud_review"
    score = state.get("confidence")
    if not isinstance(score, (int, float)) or score < 0.8:
        return "manual_review"
    return "auto_reply"
```

## 11. How do you specify behavior exactly at a confidence threshold?

**Answer**  
Document and use an explicit inclusive or exclusive inequality (for example, `score >= 0.8` routes automatically, while `score < 0.8` escalates to review) so there is zero ambiguity at the boundary. Always test three values: just below (`0.79`), exactly equal (`0.80`), and just above (`0.81`) to catch accidental `>` vs `≥` off-by-one bugs.

## 12. How would you route a missing score differently from a low score?

**Answer**  
Distinguish `None` or non-numeric values from a valid numeric score below the cutoff: missing scores indicate an incomplete extraction or parser failure needing validation/retry, whereas a low numeric score reflects a genuine model uncertainty suited for human review.

```python
def route_by_score(state: dict) -> str:
    if "confidence" not in state or state["confidence"] is None:
        return "incomplete_validation"
    score = state["confidence"]
    if not isinstance(score, (int, float)) or isinstance(score, bool):
        return "incomplete_validation"
    return "auto_reply" if score >= 0.8 else "manual_review"
```

## 13. What can go wrong if the same classifier has an unconditional edge and a conditional edge to separate reply nodes?

**Answer**  
LangGraph can fan out along both outgoing edges, executing two separate reply nodes for the same ticket. This produces duplicate customer responses, wasted model calls, and conflicting state updates—or an invalid-update error when both branches write the same non-reducer key in the same step. Attach either a conditional edge or an unconditional edge, unless parallel fan-out is intentional.

## 14. What state needs to change before a retry follows a different route?

**Answer**  
At minimum, increment the `attempts` counter and overwrite the stale `category` or `error` field with the fresh attempt's output (or record concrete verifier feedback for the next prompt). If you leave the previous error flag or fail to update the state key the router inspects, the conditional edge will evaluate the exact same condition and loop until it hits the limit.

## 15. How would you test every branch of a triage decision table?

**Answer**  
Encode the decision table as a parametrized unit test covering every rule, boundary (`<`, `=`, `>`), missing/empty field, and overlapping trigger (such as `fraud_flag=True` combined with high confidence).

```python
import pytest

@pytest.mark.parametrize("state,expected", [
    ({"fraud_flag": True, "confidence": 0.99}, "fraud_review"),
    ({"fraud_flag": False, "confidence": None}, "incomplete_validation"),
    ({"fraud_flag": False, "confidence": 0.79}, "manual_review"),
    ({"fraud_flag": False, "confidence": 0.80}, "auto_reply"),
])
def test_triage_table(state, expected):
    assert route_triage(state) == expected
```

## 16. How would you identify an unreachable node after adding a new condition?

**Answer**  
Run a simple graph traversal (BFS/DFS) starting from `START` over all fixed and mapped conditional edges, then subtract the visited set from the set of registered nodes. Any leftover node has no valid incoming path—commonly caused by a renamed label in the router or a shadowed `if` condition that matches first.

```python
def find_unreachable(registered_nodes: set[str], adj: dict[str, set[str]], start: str) -> set[str]:
    visited, stack = set(), [start]
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        stack.extend(adj.get(node, ()))
    return registered_nodes - visited
```

## 17. How would you prove that every supported category can reach `END`?

**Answer**  
Enumerate every supported category plus the fallback label, follow each category's mapped edges to verify a path exists to `END`, and confirm every cycle encountered along those paths has a strictly decreasing budget (for example, `attempts < max_attempts` leading to a terminal fallback). Combined with automated tests for each category at both success and retry-exhaustion states, this guarantees termination.
