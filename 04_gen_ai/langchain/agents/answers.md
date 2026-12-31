# Agents — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes an agent different from a fixed sequence of model calls?

**Answer**  
An agent dynamically chooses its next action—which tool to call, with what arguments, or whether to answer directly—based on the user request and prior observations. A fixed sequence executes the same predefined steps regardless of intermediate results, so agents handle open-ended requests better at the cost of higher latency, token usage, and less predictable execution.

## 2. What are the roles of an action, an observation and a final answer in a ReAct workflow?

**Answer**  
An action asks the runtime to invoke a named tool with structured inputs, an observation feeds the tool's actual result back into the model's scratchpad, and a final answer synthesizes those verified observations for the user. Separating these roles prevents the model from hallucinating tool outputs while keeping an auditable trace of every step.

## 3. When can an agent answer a question without calling a tool?

**Answer**  
An agent can answer directly when the supplied prompt context already contains sufficient information and no external fact, live record, or exact calculation needs verification. For example, rewriting user-provided text requires no tool, whereas checking an order status or current refund amount must call a tool rather than guessing.

## 4. What does the ReAct prompt tell the model about the available tools?

**Answer**  
The ReAct prompt injects each tool's name, description, and expected argument format, along with the strict text template for emitting thoughts, actions, action inputs, observations, and the final answer. If the prompt wording drifts from the parser's expected tags, the executor fails to parse tool calls even when the model chooses the right tool.

## 5. How would you retrieve the course's agent prompt using `langsmith.Client().pull_prompt(...)`?

**Answer**  
Instantiate `langsmith.Client`, pull the approved prompt identifier explicitly, and fail fast if the identifier is blank or network access fails.

```python
from langsmith import Client

def load_agent_prompt(prompt_id: str):
    if not prompt_id.strip():
        raise ValueError("prompt_id must not be empty")
    client = Client()
    prompt = client.pull_prompt(prompt_id.strip())
    return prompt
```

## 6. What would you inspect in the retrieved prompt before using it with a new tool list?

**Answer**  
Verify its required `input_variables`, confirm placeholders for `{tools}`, `{tool_names}`, and `{agent_scratchpad}` match `create_react_agent`, and check the action/final-answer format instructions. A common pitfall when reusing hub prompts is stale instructions or example tool names that bias the model toward calling tools you did not bind.

## 7. Which inputs does the course example pass to `create_react_agent`?

**Answer**  
The course example passes the chat/language model, the list of tool objects, and the pulled ReAct prompt—keeping the exact same tool list later handed to `AgentExecutor`.

```python
from langchain.agents import AgentExecutor, create_react_agent

agent = create_react_agent(llm=llm, tools=tools, prompt=prompt)
agent_executor = AgentExecutor(
    agent=agent,
    tools=tools,
    max_iterations=5,
    handle_parsing_errors=True,
    return_intermediate_steps=True,
)
```

## 8. What does `AgentExecutor` do after the agent selects a tool?

**Answer**  
`AgentExecutor` looks up the named tool, executes it with the parsed arguments, appends the returned string as an observation to the agent scratchpad, and calls the agent again. This loop repeats until the agent emits a final answer, hits `max_iterations` or `max_execution_time`, or encounters an unhandled error.

## 9. Why should the executor and agent be configured with a consistent set of tools?

**Answer**  
Because the agent chooses tools from the descriptions rendered into its prompt while the executor resolves those names against its own tool registry. If the lists diverge, the model can waste iterations requesting an unregistered tool or ignore a valid tool that exists in the executor but was never advertised in the prompt.

## 10. How would you call `agent_executor.invoke({"input": question})` and extract the final answer?

**Answer**  
Validate the question, invoke `AgentExecutor` with `{"input": question}`, and guard against missing or empty `"output"` values (for example when hitting `max_iterations`).

```python
def run_agent(agent_executor, question: str) -> str:
    if not question.strip():
        raise ValueError("Question cannot be empty")
    result = agent_executor.invoke({"input": question.strip()})
    output = (result.get("output") or "").strip()
    if not output:
        return "I could not complete this request within the allowed steps."
    return output
```

## 11. How would you decide whether an order-status question belongs to an FAQ tool or an order lookup tool?

**Answer**  
Route questions about a specific order's live state (e.g., "Where is order #4821?") to the order lookup tool, and route general policy questions (e.g., "How long does shipping usually take?") to the FAQ tool. Make those boundaries explicit in each tool's docstring so the model does not send order IDs to static FAQ search.

## 12. How would you handle a helpdesk request that needs both a policy lookup and a calculation?

**Answer**  
Retrieve the applicable policy rule first (for example, refund eligibility or restocking fee percentage), then pass the verified numbers to a deterministic calculator tool rather than doing mental arithmetic in the LLM. Verify that the calculated value respects the policy bounds before composing the final answer.

## 13. How would you turn a ChromaDB retrieval function into a tool for agentic RAG?

**Answer**  
Wrap the Chroma query in a `@tool`-decorated function with a clear docstring, clamp `k`, handle empty queries or zero hits, and return source IDs alongside the matched passages.

```python
from langchain_core.tools import tool

def make_chroma_tool(collection, default_k: int = 3):
    @tool
    def search_policies(query: str) -> str:
        """Search company policy documents and return matching passages with IDs."""
        q = query.strip()
        if not q:
            return "Empty query provided."
        res = collection.query(query_texts=[q], n_results=max(1, min(default_k, 10)))
        docs = (res.get("documents") or [[]])[0]
        ids = (res.get("ids") or [[]])[0]
        if not docs:
            return "No matching policy passages found."
        return "\n\n".join(f"[{doc_id}] {text}" for doc_id, text in zip(ids, docs))

    return search_policies
```

## 14. How does agentic RAG differ from a chain that always retrieves documents first?

**Answer**  
Agentic RAG lets the model decide whether, when, and how many times to retrieve—allowing query rewriting or multi-hop lookups—whereas a fixed RAG chain always runs retrieval once before generation. Fixed chains are faster and predictable for FAQ-style traffic, while agentic RAG handles mixed intents and follow-up lookups better when bounded by step limits.

## 15. How would you test whether the agent actually used the retrieval tool before stating a refund policy?

**Answer**  
Inspect `intermediate_steps` (or wrap the retriever with a call spy) and assert both that the retrieval tool executed and that its returned observation contained the policy facts cited in the final answer.

```python
calls = []

def assert_used_retriever(agent_executor, question: str, required_phrase: str):
    result = agent_executor.invoke({"input": question})
    steps = result.get("intermediate_steps", [])
    used = [action.tool for action, _ in steps]
    observations = " ".join(str(obs) for _, obs in steps)
    assert "search_policies" in used, f"Retriever not called; used={used}"
    assert required_phrase.lower() in observations.lower(), "Evidence missing from tool output"
    return result["output"]
```

## 16. What would you inspect if a tool returns the right value but the agent's final answer is wrong?

**Answer**  
Check `intermediate_steps` to confirm the observation was preserved untruncated, verify the prompt did not mix up units or fields from multiple tool calls, and inspect whether the model ignored or misread the observation during synthesis. This isolates a reasoning or formatting failure from a tool bug.

## 17. What should happen if an agent repeatedly chooses the same unsuccessful action?

**Answer**  
Enforce a strict `max_iterations` and `max_execution_time` budget and detect repeated identical `(tool, input)` calls to stop the loop early, returning a clear unresolved status or escalating to a human. Never let an agent retry an identical failing query indefinitely—it burns tokens and delays failure reporting without new evidence.

## 18. How would you compare an agent and a fixed RAG pipeline on the same ten requests?

**Answer**  
Run both systems on the exact same ten inputs with a shared rubric—covering simple lookups, multi-step queries, and unanswerable questions—and record accuracy, tool/retrieval calls, token cost, and latency.

```python
import time

def benchmark(runner, requests: list[str]) -> list[dict]:
    rows = []
    for req in requests:
        t0 = time.perf_counter()
        out = runner(req)
        rows.append({
            "request": req,
            "latency_ms": round((time.perf_counter() - t0) * 1000, 1),
            "answer": out["answer"],
            "calls": out.get("tool_calls", 0),
        })
    return rows
```
