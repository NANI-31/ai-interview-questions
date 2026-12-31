# Multi-Agent Systems — Interview answers

[Practice the questions](./interview_questions.md)

## 1. When does a workflow benefit from multiple agents?

**Answer**  
Split a workflow into multiple agents when subtasks need genuinely **different tools, permission boundaries, or specialized context**, or when an independent verifier must check a generator's output before release. Otherwise, multiple agents add extra latency, token cost, and coordination bugs without improving quality over one well-prompted model in a clean graph.

## 2. When is a pair of Python functions sufficient for a workflow that has two distinct steps?

**Answer**  
Use two ordinary Python functions whenever both steps and their execution order are known ahead of time and no step needs autonomous tool selection. For example, classifying a ticket via a single structured call and rendering a policy template requires zero agent loop—plain functions are faster, cheaper, deterministic, and easier to debug.

## 3. How does an agent that chooses a tool differ from a node following an explicit route?

**Answer**  
An **agent** inspects context and lets the model decide which tool to invoke (and with what arguments) inside a dynamic loop. A **node with an explicit route** executes one predetermined step and hands off to deterministic conditional edge logic. Explicit routing is safer and more predictable; reserve dynamic tool choice for open-ended lookup or reasoning tasks.

## 4. How would you represent a draft and a review result as separate fields in shared state?

**Answer**  
Keep generated content and verification status strictly separated in `TypedDict` state—storing `draft`, `verified`, and `review_reason` independently so routers never parse prose like `"looks good"` to decide whether to send.

```python
from typing import Annotated, Optional, TypedDict
import operator

class MultiAgentState(TypedDict, total=False):
    message: str
    category: str
    draft: str
    verified: bool
    review_reason: Optional[str]
    writer_retries: int
    history: Annotated[list[str], operator.add]
```

## 5. Which information would you pass from a classification step to a response-writing step?

**Answer**  
Pass a minimal, structured handoff: the validated `category`, the relevant user request text, hard constraints (such as refund limits or tone rules), and supporting retrieved evidence/citations. Avoid dumping raw internal chain-of-thought or unrelated tool payloads into the writer's context—tighter handoffs reduce hallucinations, token spend, and instruction leakage.

## 6. How would you route an unverified answer back to the writer once before stopping?

**Answer**  
Check `verified` first, then allow a single retry back to the writer when `writer_retries < 1` (incrementing the counter inside the writer or a retry prep node). Once exhausted, route to human review instead of looping indefinitely.

```python
def route_after_verify(state: MultiAgentState) -> str:
    if state.get("verified") is True:
        return "done"
    if state.get("writer_retries", 0) < 1:
        return "revise"
    return "human_review"

builder.add_conditional_edges(
    "verify",
    route_after_verify,
    {"done": END, "revise": "writer", "human_review": "human_review"},
)
```

## 7. When should an agent have read-only tools?

**Answer**  
Grant read-only tools by default whenever an agent only needs to inspect records, query docs, or explain state—such as a triage, research, or SQL-analytics agent. Separating read access from write tools (refunds, account updates, emails) follows least privilege and prevents a hallucinated or prompt-injected tool call from causing irreversible side effects.

## 8. How would you resolve disagreement between a generator and a verifier?

**Answer**  
Ground resolution in **authoritative evidence**—database records, policy clauses, or deterministic validators—rather than letting the two agents argue in a loop or simply taking the last message. If deterministic checks cannot break the tie (for example, conflicting policy passages or repeated rejections), escalate to a human reviewer with both positions and cited sources attached.

## 9. Why could two agents repeat the same mistake?

**Answer**  
Two agents sharing the same base model, prompt framing, and retrieved context often suffer **correlated errors**: if a policy passage is missing or misleading, both the generator and verifier tend to rationalize the same wrong conclusion. Breaking correlation requires different inputs (e.g., fresh deterministic checks), stricter rubric prompts, or a separate tool-grounded validator.

## 10. How would you detect two agents delegating indefinitely to one another?

**Answer**  
Track a hop counter (`handoffs`) alongside recent `(sender, receiver)` pairs in state. Cap total handoffs and detect immediate ping-pong cycles (`A → B → A → B`), terminating immediately to a human-review fallback node when either threshold trips.

```python
def route_handoff(state: dict, max_handoffs: int = 4) -> str:
    history = state.get("history", [])
    if len(history) >= max_handoffs:
        return "human_review"
    if len(history) >= 4 and history[-1] == history[-3] and history[-2] == history[-4]:
        return "human_review"
    return state.get("next_agent", "human_review")
```

## 11. How could you record the sequence of steps for a support request using a list in the state?

**Answer**  
Declare an append-only history list with `Annotated[list[str], operator.add]` and have each node return only its own new step label (never the full existing list) so execution order is preserved without duplicating earlier entries.

```python
from typing import Annotated, TypedDict
import operator

class TicketState(TypedDict):
    message: str
    history: Annotated[list[str], operator.add]

def classify_node(state: TicketState) -> dict:
    return {"history": ["classify"]}

def respond_node(state: TicketState) -> dict:
    return {"history": ["respond"]}
```

## 12. How would you trace an incorrect final answer to the responsible step?

**Answer**  
Inspect each step's recorded input and output in execution order and compare against expected intermediate artifacts—for example: did retrieval fetch the right policy, did classification pick the right category, did the writer ignore retrieved facts, or did the verifier miss a violation? The first node whose output diverges from its contract is the root cause to fix.

## 13. How would you compare a multi-agent design with a single model on the same workload?

**Answer**  
Benchmark both designs on the exact same held-out evaluation suite and compare **task correctness, tool/policy error rate, end-to-end latency (p50/p95), total token cost, and failure-recovery rate**. Keep the multi-agent architecture only if the measurable gain in accuracy or safety justifies its added latency, cost, and operational complexity.
