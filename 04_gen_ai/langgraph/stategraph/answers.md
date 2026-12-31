# StateGraph — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is the purpose of a `TypedDict` in a LangGraph application?

**Answer**  
A `TypedDict` defines the graph's shared state schema—its expected keys, value types, and optional reducer annotations—so every node and router communicates through one documented contract. It enables static type checking (mypy/pyright) and tells LangGraph which fields exist and how concurrent or sequential updates merge. It does *not* enforce runtime validation by itself.

## 2. How would you define a `SupportState` containing a user message, category and response?

**Answer**  
Subclass `TypedDict` with `total=False` for fields populated later (or wrap them in `Optional[...]`) so the initial `invoke({"message": ...})` call type-checks cleanly.

```python
from typing import Optional, TypedDict

class SupportState(TypedDict, total=False):
    message: str
    category: Optional[str]
    response: Optional[str]
```

## 3. What is the difference between describing the expected keys with TypedDict and validating an input with Pydantic?

**Answer**  
`TypedDict` is a static-typing hint only—at runtime it creates a plain Python `dict` and silently accepts missing keys or wrong types. **Pydantic** (`BaseModel`) actively parses, coerces, and validates values at runtime, raising `ValidationError` on bad inputs. Use Pydantic at untrusted boundaries (user inputs, LLM structured outputs) and `TypedDict` for lightweight internal graph state.

## 4. How would you initialize `StateGraph(SupportState)` from that schema?

**Answer**  
Pass the schema class directly to `StateGraph(...)` to create the graph builder before registering any nodes or edges.

```python
from langgraph.graph import StateGraph

builder = StateGraph(SupportState)
```

## 5. What should a simple Python node accept and return?

**Answer**  
A node accepts the current `state` dictionary (optionally plus a `config`/`runtime` parameter when needed) and returns a plain `dict` containing **only the keys it updates**. Never mutate the input `state` dict in place or return unrelated keys you didn't touch.

```python
def classify_node(state: SupportState) -> dict:
    msg = (state.get("message") or "").lower()
    category = "REFUND" if "refund" in msg else "GENERAL"
    return {"category": category}
```

## 6. Why might a node return a partial update instead of the whole state?

**Answer**  
Returning only changed keys prevents accidentally overwriting fields written by another parallel branch and avoids duplicating values inside reducer-backed fields like append-only history lists. It also keeps node contracts crisp and unit tests minimal—you can assert the exact subset of fields a node owns.

## 7. What happens if a node tries to read a category before it has been set?

**Answer**  
Direct indexing (`state["category"]`) raises a `KeyError` at runtime if the key was omitted from the initial input and no upstream node has set it yet. Either guarantee an earlier node populates it along every path or handle absence explicitly with `state.get("category")` and a fallback route.

## 8. When should a node use `state.get(...)` rather than direct dictionary access?

**Answer**  
Use `state.get("key", default)` whenever a key is legitimately optional—such as `error`, `attempts`, `confidence`, or fields populated only on specific branches—and you have a deliberate fallback behavior. Use direct indexing (`state["message"]`) only for guaranteed required invariants so truly broken wiring fails loudly instead of silently hiding bugs.

## 9. How would you use `.add_node()` to associate a function with a node name?

**Answer**  
Call `builder.add_node(node_name, fn)` with a clear, unique string name and the callable implementing the node.

```python
builder.add_node("classify", classify_node)
builder.add_node("respond", respond_node)
```

## 10. How would you choose the first node with `.set_entry_point()`?

**Answer**  
Pass the registered name of the starting node to `builder.set_entry_point(...)`, which registers an unconditional edge from `START` to that node.

```python
builder.set_entry_point("classify")
```

## 11. How does an edge from `START` compare with explicitly setting an entry point?

**Answer**  
`builder.add_edge(START, "classify")` and `builder.set_entry_point("classify")` are functionally identical for a fixed first node. However, importing `START` is more consistent with `END` and generalizes cleanly when you need `add_conditional_edges(START, router, ...)` to choose among multiple entry nodes dynamically.

## 12. How would you use `.add_edge()` to connect a reply node to `END`?

**Answer**  
Pass the source node name and the `END` sentinel constant to mark that path complete.

```python
from langgraph.graph import END

builder.add_edge("respond", END)
```

## 13. What does `Annotated[list, operator.add]` mean for updates to a history field?

**Answer**  
It attaches `operator.add` as a **reducer** on the `history` key: instead of overwriting the existing list, LangGraph concatenates each node's returned list onto the accumulated history.

```python
from typing import Annotated, TypedDict
import operator

class HistoryState(TypedDict):
    history: Annotated[list[str], operator.add]
```

## 14. If an accumulated history starts as ["received"] and two nodes return ["classified"] and ["replied"], what should the final history contain?

**Answer**  
With `Annotated[list[str], operator.add]`, the reducer concatenates each partial update in execution order, yielding `["received", "classified", "replied"]`. Without the reducer annotation, the default overwrite behavior would discard earlier entries and leave only `["replied"]`.

## 15. Why might returning the full history from each node duplicate earlier entries?

**Answer**  
Because the `operator.add` reducer **appends** whatever list the node returns to the existing list. If a node does `return {"history": state["history"] + ["classified"]}`, the existing `["received"]` gets concatenated with `["received", "classified"]`, producing `["received", "received", "classified"]`. Always return only the *new* items: `return {"history": ["classified"]}`.

## 16. How can an old error flag affect a later successful attempt?

**Answer**  
Because default state fields persist across nodes until explicitly overwritten, a stale `error="invalid_label"` from attempt 1 stays in state during attempt 2 unless the classifier node clears it (`"error": None`). If a downstream router checks `if state.get("error"):` before checking validity, it will misroute the valid retry back into another retry or fallback.

## 17. How would you test that a node changes only its intended fields?

**Answer**  
Call the node function directly in isolation with a realistic fixture dictionary and assert **exact equality** on its returned update dict—not just checking one key—so unexpected side-channel edits fail the test immediately.

```python
def test_classify_node_minimal_update():
    state = {"message": "I want a refund", "attempts": 0, "response": "untouched"}
    update = classify_node(state)
    assert update == {"category": "REFUND"}
```

## 18. How would you verify that invoking the graph on a second independent ticket starts with a fresh state?

**Answer**  
Without a checkpointer/shared `thread_id`, pass two separate initial dicts (with distinct messages and fresh `history: []` lists) to `graph.invoke(...)` and assert no message, category, error, or history entry leaks from ticket 1 into ticket 2. Avoid module-level mutable defaults (like global lists) inside node definitions.

```python
def test_independent_invocations_do_not_leak():
    r1 = graph.invoke({"message": "Refund order 1", "history": []})
    r2 = graph.invoke({"message": "Hours of operation?", "history": []})
    assert "Refund order 1" not in r2["message"]
    assert r2["history"] != r1["history"] or r2["category"] != r1["category"]
```
