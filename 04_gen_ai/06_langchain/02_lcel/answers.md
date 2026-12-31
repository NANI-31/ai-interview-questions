# LCEL — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does LangChain Expression Language let you express with the pipe operator?

**Answer**  
The pipe operator (`|`) composes `Runnable` steps in order, passing each stage's output directly as the next stage's input. Because every composed pipeline is itself a `Runnable`, it automatically supports `.invoke()`, `.batch()`, `.stream()`, and async variants without writing glue code between compatible components.

## 2. What happens at each stage of `prompt | llm | parser`?

**Answer**  
The `prompt` formats the input dictionary into a `PromptValue` (text or role-labeled messages), the `llm` sends that payload to the model and returns an `AIMessage`, and the `parser` converts that message into a target Python type such as `str` or a Pydantic model. If types do not line up between adjacent stages, the chain fails at runtime.

## 3. What is the difference between creating a chain and calling `chain.invoke(...)`?

**Answer**  
Creating a chain (`prompt | llm | parser`) only constructs a lazy `RunnableSequence` blueprint—no templates are rendered and no API requests are sent. Calling `chain.invoke(inputs)` executes those stages sequentially on concrete data, so you can build the chain once at startup and reuse it across many requests.

## 4. How do input dictionary keys relate to variables in a template?

**Answer**  
Every unbound placeholder in the template (e.g., `{topic}`, `{audience}`) requires a matching key in the input dictionary with a suitable value. Extra unused keys are typically ignored, whereas missing a required key raises a `KeyError` during formatting before any model call occurs.

## 5. How would you invoke a template with both a topic and an audience variable?

**Answer**  
Pass a dictionary containing both keys, checking upfront that neither value is empty so formatting does not waste a model call on blank placeholders.

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_template("Explain {topic} for {audience} in two sentences.")
chain = prompt | llm | StrOutputParser()

def explain(topic: str, audience: str) -> str:
    if not topic.strip() or not audience.strip():
        raise ValueError("Both topic and audience are required")
    return chain.invoke({"topic": topic.strip(), "audience": audience.strip()})
```

## 6. If a second chain expects a string under the key `summary`, how would you pass it the output of `prompt | llm | StrOutputParser()`?

**Answer**  
Map the first chain's string output into `{"summary": ...}` using an LCEL mapping dictionary (or a `RunnableLambda`), ensuring the intermediate string is valid before triggering the second chain.

```python
from langchain_core.runnables import RunnableLambda

def wrap_summary(text: str) -> dict:
    cleaned = text.strip()
    if not cleaned:
        raise ValueError("Summary step produced empty output")
    return {"summary": cleaned}

full_chain = first_chain | RunnableLambda(wrap_summary) | second_chain
```

## 7. How would you build a chain that returns only the category of a support request?

**Answer**  
Constrain the prompt to an explicit allowlist of labels, parse with `StrOutputParser`, normalize whitespace and casing, and validate membership so unexpected labels never leak downstream.

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

ALLOWED = {"billing", "shipping", "technical", "other"}
prompt = ChatPromptTemplate.from_template(
    "Return ONLY one label from {labels} for this request:\n{message}"
).partial(labels=", ".join(sorted(ALLOWED)))

category_chain = prompt | llm | StrOutputParser()

def classify(message: str) -> str:
    if not message.strip():
        raise ValueError("Support message is empty")
    label = category_chain.invoke({"message": message.strip()}).strip().lower()
    if label not in ALLOWED:
        raise ValueError(f"Unexpected category: {label!r}")
    return label
```

## 8. How would you inspect a formatted prompt before asking the model to process it?

**Answer**  
Call `prompt.format(**inputs)` for string templates or `prompt.format_messages(**inputs)` for chat templates, inspect every role and rendered text locally, and assert no placeholders remain unreplaced.

```python
inputs = {"topic": "RAG", "audience": "backend engineers"}
messages = prompt.format_messages(**inputs)
for msg in messages:
    print(f"[{msg.type}] {msg.content}")
```

## 9. How would you use one chain to generate a story premise and another to write its opening line?

**Answer**  
Invoke the premise chain on the theme, verify the premise is non-empty, and pass that string into the opening-line chain under the expected `premise` key.

```python
def write_opening(theme: str, premise_chain, opening_chain) -> dict:
    if not theme.strip():
        raise ValueError("Theme cannot be empty")
    premise = premise_chain.invoke({"theme": theme.strip()}).strip()
    if not premise:
        raise ValueError("Premise generation returned empty text")
    opening = opening_chain.invoke({"premise": premise}).strip()
    return {"premise": premise, "opening": opening}
```

## 10. How would a plain Python wrapper pass the first chain's string into the second chain's input dictionary?

**Answer**  
A plain wrapper calls `first.invoke(x)`, guards against blank output, and passes the result explicitly under the second chain's required dictionary key—making intermediate debugging and logging straightforward.

```python
def pipeline(x: dict, first, second) -> str:
    intermediate = first.invoke(x)
    if not isinstance(intermediate, str) or not intermediate.strip():
        raise ValueError("Expected non-empty string from first chain")
    return second.invoke({"text": intermediate.strip()})
```

## 11. How would you keep the original customer message available while summarizing extracted ticket fields?

**Answer**  
Use `RunnablePassthrough.assign(...)` (or retain the original message in a Python variable) so adding extracted fields does not overwrite the source text needed by the final summary step.

```python
from langchain_core.runnables import RunnablePassthrough

pipeline = (
    RunnablePassthrough.assign(fields=extract_chain)
    | summary_prompt  # expects both {message} and {fields}
    | llm
    | StrOutputParser()
)
# result = pipeline.invoke({"message": raw_customer_message})
```

## 12. How would you use a loop to run a chain on several reviews and collect the outputs in a list?

**Answer**  
Iterate over the reviews while skipping or flagging blanks and catching per-item exceptions so one transient API failure does not discard already-processed results.

```python
def score_reviews(reviews: list[str], chain) -> list[dict]:
    results = []
    for idx, review in enumerate(reviews):
        text = (review or "").strip()
        if not text:
            results.append({"index": idx, "output": None, "error": "empty"})
            continue
        try:
            results.append({"index": idx, "output": chain.invoke({"review": text}), "error": None})
        except Exception as exc:
            results.append({"index": idx, "output": None, "error": type(exc).__name__})
    return results
```

## 13. How would you handle an invalid result from the first step before invoking the next chain?

**Answer**  
Validate the first chain's output against your contract before calling the second step, retry within a small bound when formatting can recover, and otherwise return a controlled error without paying for a downstream call.

```python
def run_with_validation(inputs: dict, first, second, validator, max_attempts: int = 2) -> dict:
    last_error = None
    for _ in range(max_attempts):
        candidate = first.invoke(inputs)
        if validator(candidate):
            return {"ok": True, "result": second.invoke({"data": candidate})}
        last_error = "validation_failed"
    return {"ok": False, "error": last_error}
```

## 14. How would you pass an original question and retrieved context to the same prompt?

**Answer**  
Supply both placeholders in the input dictionary—or wire `RunnableParallel` so the original question passes through untouched while the retriever populates `context`.

```python
from langchain_core.runnables import RunnableLambda, RunnablePassthrough

def join_docs(docs) -> str:
    return "\n\n".join(d.page_content for d in docs if d.page_content.strip()) or "No context."

rag_chain = (
    {"question": RunnablePassthrough(), "context": retriever | RunnableLambda(join_docs)}
    | rag_prompt
    | llm
    | StrOutputParser()
)
# answer = rag_chain.invoke("What is the refund window?")
```

## 15. How would you inspect the intermediate value that caused a missing-key error?

**Answer**  
Print or log the exact dictionary entering the failing template alongside `template.input_variables`, then compute the set difference to spot missing or misspelled keys immediately.

```python
def check_keys(prompt, payload: dict) -> dict:
    required = set(prompt.input_variables)
    if not isinstance(payload, dict):
        raise TypeError(f"Expected dict for prompt keys {sorted(required)}, got {type(payload).__name__}")
    missing = required - payload.keys()
    if missing:
        raise KeyError(f"Missing keys {sorted(missing)}; received {sorted(payload.keys())}")
    return payload
```

## 16. How would you return both the structured ticket and its one-sentence summary from a two-step function?

**Answer**  
Invoke the extraction chain first, verify it produced a valid ticket, invoke the summary chain with the serialized ticket, and return both values in one explicit dictionary.

```python
def process_ticket(message: str, extract_chain, summary_chain) -> dict:
    if not message.strip():
        raise ValueError("Customer message cannot be empty")
    ticket = extract_chain.invoke({"message": message.strip()})
    summary = summary_chain.invoke({"ticket": ticket.model_dump_json()}).strip()
    return {"ticket": ticket, "summary": summary}
```
