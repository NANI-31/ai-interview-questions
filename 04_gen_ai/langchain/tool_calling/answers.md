# Tool Calling — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does a tool call differ from a natural-language answer?

**Answer**  
A tool call emits a structured request naming a specific function and typed JSON arguments instead of prose meant for the user. It signals that the model needs external data or an exact side effect—such as looking up order `#4821` or running arithmetic—rather than answering directly from weights or context.

## 2. Who executes the requested operation?

**Answer**  
The host application or agent executor validates the arguments, checks permissions, and executes the tool—never the LLM itself. Treating tool calls as untrusted proposals lets you enforce allowlists, rate limits, timeouts, and read-only checks before touching databases, APIs, or calculators.

## 3. How do a tool name, description and argument schema affect selection?

**Answer**  
The LLM decides whether and how to invoke a tool solely from its name, description, and JSON argument schema. Clear action-oriented names (e.g., `check_order_status`), concise trigger guidance, and typed constrained parameters reduce hallucinated arguments and misrouted calls far more reliably than patching prompts after selection fails.

## 4. How would you distinguish two tools with similar descriptions?

**Answer**  
Give them distinct, specific names and rewrite each docstring to state both *when to use it* and *when not to use it*, including concrete example queries. For instance, clarify that `check_order_status` handles a specific `order_id` while `search_shipping_faq` answers general delivery-time rules without an order ID.

## 5. How does the `@tool` decorator turn a Python function into a tool an agent can select?

**Answer**  
`@tool` wraps a plain Python function into a LangChain `StructuredTool` (a `Runnable`), deriving its name from the function name, its description from the docstring, and its input schema from type annotations. It exposes standardized `.invoke()`, `.args_schema`, and metadata that chat models and executors consume directly.

## 6. Why does the function's docstring matter for tool selection?

**Answer**  
LangChain exports the docstring directly as the tool description shown to the LLM (and raises an error if a docstring is missing). A vague docstring like `"Searches data"` forces the model to guess intent, whereas stating accepted inputs, return format, and scope boundaries markedly improves routing accuracy.

## 7. How do argument names and type annotations help describe a tool's input?

**Answer**  
Parameter names (e.g., `order_id` vs. `x`) and Python type hints (`str`, `int`, `Literal["add", "sub"]`) compile into the tool's Pydantic/JSON schema. They tell the model which arguments are required, what format to emit, and what enum values are allowed—catching invalid types before the function body executes.

## 8. How would you wrap a dictionary lookup as a `check_order_status` tool?

**Answer**  
Decorate a documented function accepting `order_id`, normalize whitespace/casing, and return an explicit message when the ID is blank or missing rather than raising a `KeyError`.

```python
from langchain_core.tools import tool

ORDERS = {"ORD-101": "Shipped", "ORD-102": "Processing"}

@tool
def check_order_status(order_id: str) -> str:
    """Return the current fulfillment status for a specific order ID (e.g., ORD-101)."""
    normalized = order_id.strip().upper()
    if not normalized:
        return "Error: order_id cannot be empty."
    return ORDERS.get(normalized, f"Order {normalized!r} not found. Please verify the order ID.")
```

## 9. How should the order tool respond when the requested ID is absent?

**Answer**  
Return a clear, non-crashing string stating that the order ID was not found and asking the user to double-check it (or offering a human handoff). Avoid raising unhandled exceptions or inventing a plausible-sounding status like `"Processing"`, which causes the LLM to mislead the customer.

## 10. How would you test `search_faq.invoke(...)` before connecting it to an agent?

**Answer**  
Call `search_faq.invoke(...)` directly as a unit test across exact matches, mixed-case variants, blank queries, ambiguous queries, and unmatched questions—verifying outputs deterministically before paying for LLM calls.

```python
def test_search_faq(search_faq):
    assert "30 days" in search_faq.invoke({"query": "refund policy"})
    assert "30 days" in search_faq.invoke({"query": "REFUND POLICY"})
    assert "no match" in search_faq.invoke({"query": "teleportation"}).lower()
    assert "empty" in search_faq.invoke({"query": "   "}).lower()
```

## 11. How would you make a simple FAQ lookup insensitive to capitalization?

**Answer**  
Normalize both the incoming query and stored keys with `.strip().casefold()` (which handles Unicode case folding more reliably than `.lower()`).

```python
from langchain_core.tools import tool

RAW_FAQS = {"Refund Policy": "Returns are accepted within 30 days.", "Shipping": "Ships in 2 business days."}
FAQS = {k.strip().casefold(): v for k, v in RAW_FAQS.items()}

@tool
def search_faq(query: str) -> str:
    """Look up a general store FAQ entry by topic name (case-insensitive)."""
    key = query.strip().casefold()
    if not key:
        return "Empty query provided."
    return FAQS.get(key, "No matching FAQ entry found.")
```

## 12. What should the FAQ tool return if several topics match equally well?

**Answer**  
Return the list of matching topic names (or short snippets) and prompt for clarification instead of silently picking the first dictionary hit. Choosing arbitrarily risks answering a billing question with a shipping rule, whereas returning candidate topics lets the agent or user disambiguate cleanly.

## 13. How would you implement a calculator tool limited to two numeric inputs and a fixed set of operations?

**Answer**  
Use a `Literal` operation type backed by an explicit operator dispatch table (never `eval()`), and handle invalid operations or division by zero with clear error strings.

```python
import operator
from typing import Literal
from langchain_core.tools import tool

OPS = {
    "add": operator.add,
    "subtract": operator.sub,
    "multiply": operator.mul,
    "divide": operator.truediv,
}

@tool
def calculate(a: float, b: float, op: Literal["add", "subtract", "multiply", "divide"]) -> str:
    """Perform add, subtract, multiply, or divide on two numbers."""
    fn = OPS.get(op)
    if fn is None:
        return f"Unsupported operation: {op!r}."
    if op == "divide" and b == 0:
        return "Error: division by zero is not allowed."
    return str(fn(a, b))
```

## 14. How would you handle division by zero in a calculator tool?

**Answer**  
Check `b == 0` explicitly before dividing and return a clear validation error string rather than letting Python raise `ZeroDivisionError` and crash the agent loop. Returning a descriptive error lets the model report the issue accurately or ask the user to fix the divisor.

## 15. What information should a retrieval tool return along with a matching passage?

**Answer**  
Return the matched passage text together with structured provenance—document/chunk ID, source title or path, and page number or policy version when available. Including provenance prevents conflicting versions from blending together and lets the final answer cite verifiable evidence rather than unattributed text.

## 16. How do you pass a tool result back to a model?

**Answer**  
In a ReAct executor, the tool's string return value is appended automatically as an observation in the scratchpad; with native tool-calling models, wrap the result in a `ToolMessage` whose `tool_call_id` matches the model's request and append it to the message history before calling `llm.invoke(...)` again.

```python
from langchain_core.messages import ToolMessage

tool_msg = ToolMessage(content=str(tool_output), tool_call_id=tool_call["id"])
followup = llm_with_tools.invoke(messages + [ai_msg, tool_msg])
```

## 17. What should happen when a requested tool is unavailable?

**Answer**  
The executor should return a clear error observation stating the tool is unavailable—without executing arbitrary fallback code—so the model can report the limitation, use an explicitly approved alternative tool, or escalate to a human operator.

## 18. How would you measure tool selection errors separately from execution failures?

**Answer**  
Log each turn's expected tool name, actually selected tool name, argument validity, and runtime outcome separately. Measure selection accuracy (did the model pick the right tool and arguments?) independently from execution success (did the tool run without timeout, exception, or missing data?) so you know whether to improve docstrings or fix backend code.
