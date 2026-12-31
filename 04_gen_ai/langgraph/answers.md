# LangGraph — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes a workflow a graph?

**Answer**  
A workflow becomes a graph when tasks are modeled as **nodes** connected by directed **edges** that determine which tasks may run next. Unlike a rigid script, edges can branch conditionally or loop back to an earlier node based on shared state. For example, a support graph can route a low-confidence classification to a review node instead of forcing an automatic reply.

## 2. How do state, nodes and edges interact during execution?

**Answer**  
Execution follows a read-update-route cycle: each node reads the current shared state and returns a partial dictionary of updates, which LangGraph merges according to each field's reducer rule. Edges then inspect that newly merged state to select the next node. A common pitfall is mutating state in place instead of returning explicit updates, which breaks predictable merging and tracing.

## 3. Why use LangGraph for a workflow with verification loops?

**Answer**  
LangGraph makes the generator, verifier, retry condition, and terminal fallback explicit nodes and edges rather than hiding them inside ad-hoc `while` loops. This structure lets you inspect every state transition, enforce an explicit retry budget, and unit-test each branch independently. For example, you can verify that a draft failing policy checks loops back once and then escalates to human review.

## 4. How does a graph differ from a fixed LCEL sequence?

**Answer**  
A fixed LCEL sequence executes a linear pipeline where every step runs in the same order for every input, making it fast and simple for straight-through transformations. A graph supports shared typed state, conditional branches, and bounded cycles. Use LCEL for prompt → model → parser chains; switch to a graph as soon as you need retries, fallback routes, or tool-driven loops.

## 5. How would you sketch the flow of a support request from classification to a final reply?

**Answer**  
Keep the flow explicit with a single classification entry, a conditional branch by category or confidence, a draft-and-verify loop with a retry cap, and a safe human-review exit so no uncertain reply goes out unreviewed.

```rust
START -> classify -> {confident_category} -> draft -> verify
                         |                              |
                  {uncertain/error}               {pass} -> END
                         |                        {fail & retries < max} -> draft
                         v                        {fail & exhausted} -> review -> END
                      review -> END
```

## 6. What is the difference between a graph builder and the graph returned by `.compile()`?

**Answer**  
`StateGraph(...)` returns a mutable **builder** used to register the state schema, nodes, and edges during configuration. Calling `.compile()` validates structural integrity (such as reachable entry points and registered destinations) and returns an immutable, executable graph object supporting `.invoke()` and `.stream()`. You can also attach a checkpointer at compile time for persistence and interrupts.

## 7. What do `START` and `END` represent in a workflow?

**Answer**  
`START` is a virtual entry node representing the boundary where initial input state enters the graph, and `END` is a virtual terminal node indicating that execution on that path is finished. Neither runs user code, and every valid execution path must lead to `END` so runs terminate cleanly. Leaving a node without an outgoing edge ends silently, which can mask forgotten transitions.

## 8. How would you connect a classifier node to a response node with a fixed edge?

**Answer**  
Register both nodes on the builder, connect them with `add_edge()`, and wire `START` and `END` explicitly so the sequence is unambiguous.

```python
from langgraph.graph import StateGraph, START, END

builder = StateGraph(SupportState)
builder.add_node("classify", classify_node)
builder.add_node("respond", respond_node)
builder.add_edge(START, "classify")
builder.add_edge("classify", "respond")
builder.add_edge("respond", END)
graph = builder.compile()
```

## 9. When does a workflow need a conditional edge?

**Answer**  
Add a conditional edge whenever the next task depends on runtime state rather than following a fixed sequence. Typical triggers include routing by ticket category, escalating uncertain or invalid classifications for review, and stopping a retry loop once a verification check passes or hits its attempt limit. Without conditional edges, every input would be forced through the exact same nodes.

## 10. How do node updates reach subsequent steps?

**Answer**  
After a node returns a partial update dictionary, LangGraph merges each key into the shared state before invoking downstream edges or nodes. By default, new values overwrite existing ones, whereas keys annotated with a reducer (such as `Annotated[list[str], operator.add]`) combine updates—for example, appending new audit entries without discarding earlier steps.

## 11. How would you add a branch that sends uncertain cases for review?

**Answer**  
Use `add_conditional_edges()` with a routing function that safely reads `confidence` (handling missing or `None` values) and routes uncertain tickets to a review node that records the reason without sending the draft.

```python
def route_after_classify(state: SupportState) -> str:
    score = state.get("confidence")
    if score is None or score < 0.75:
        return "review"
    return "respond"

builder.add_conditional_edges(
    "classify",
    route_after_classify,
    {"review": "review", "respond": "respond"},
)
```

## 12. How would you start a workflow with `graph.invoke` and a dictionary containing the user's message?

**Answer**  
Pass a fresh initial state dictionary matching your schema's required input keys; initialize any counters or history lists explicitly so the run starts cleanly.

```python
result = graph.invoke({
    "message": "My payment failed twice",
    "attempts": 0,
    "history": ["received"],
})
```

## 13. Which keys should you inspect in the final state to verify that the right response was produced?

**Answer**  
Inspect the predicted `category`, the execution `history` (route taken), the generated `response`, the `needs_review` flag, and any `error` or `validation_failure` field. Checking only `response` can hide bugs—for example, a polite fallback reply might look acceptable in isolation even though it arrived via an unintended error branch or skipped verification.

## 14. How would you test a refund request, a technical issue and a general inquiry in the same graph?

**Answer**  
Use parametrized inputs with a deterministic fake classifier so each case deterministically triggers its target branch, then assert both the visited node in `history` and the resulting response.

```python
import pytest

@pytest.mark.parametrize("msg,expected_cat,expected_node", [
    ("Refund my order", "REFUND", "refund_node"),
    ("App crashes on login", "TECHNICAL", "tech_node"),
    ("What are your hours?", "GENERAL", "general_node"),
])
def test_category_routing(msg, expected_cat, expected_node):
    graph = build_graph(classifier=lambda s: {"category": expected_cat, "confidence": 0.95})
    result = graph.invoke({"message": msg, "history": []})
    assert result["category"] == expected_cat
    assert expected_node in result["history"]
    assert result.get("response")
```

## 15. How would you inspect which nodes ran before a failure?

**Answer**  
Record visited node names and sanitized status changes in an append-only `history` field (or stream execution via `graph.stream(..., stream_mode="updates")`). Keeping only step labels, outcomes, and error codes—never raw customer PII or secrets—gives you an ordered execution trace right up to the failing node while remaining safe to log.

## 16. How do you prevent an unbounded execution cycle?

**Answer**  
Maintain an explicit `attempts` counter in state, increment it on every execution of the looping node, check `attempts >= max_attempts` on every conditional exit edge, and route exhaustion to a terminal fallback node connected to `END`. As a defense-in-depth safety net, you can also pass a `recursion_limit` in the graph's run config.

```python
def route_retry(state: RetryState) -> str:
    if state.get("valid"):
        return "done"
    if state.get("attempts", 0) >= 3:
        return "fallback"
    return "retry"

result = graph.invoke(initial_state, config={"recursion_limit": 10})
```

## 17. How would you test a graph without a live model?

**Answer**  
Inject model-calling nodes as dependencies (or monkeypatch the model client) and substitute deterministic Python stubs returning scripted outputs—including edge cases like invalid labels, empty strings, and transient errors. This makes tests fast, free, and reproducible, letting you verify branching, retries, and state updates without flakiness from live LLM responses.

```python
responses = iter(["INVALID", "REFUND"])

def fake_classifier(state: SupportState) -> dict:
    return {
        "category": next(responses),
        "attempts": state.get("attempts", 0) + 1,
    }

graph = build_graph(classifier=fake_classifier)
result = graph.invoke({"message": "Charge error", "attempts": 0})
assert result["attempts"] == 2
assert result["category"] == "REFUND"
```

## 18. How do you choose between an ordinary Python function, an LCEL chain and a LangGraph workflow for a ticket classifier?

**Answer**  
Pick the simplest abstraction that covers your control-flow needs: use an **ordinary Python function** for deterministic rules or single direct calls, an **LCEL chain** for a linear prompt → model → parser sequence, and **LangGraph** when you need shared state, conditional branches, verification retries, or human review loops. Over-engineering a linear task as a graph adds unnecessary boilerplate and debugging overhead.
