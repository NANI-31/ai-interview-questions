# LangChain — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What problem does LangChain solve in an LLM application?

**Answer**  
LangChain provides reusable, composable interfaces for models, prompt templates, output parsers, retrievers, and tools so application logic stays decoupled from vendor SDKs. It reduces boilerplate when chaining steps or switching providers, though it adds an abstraction layer that can obscure raw requests—making tracing and direct inspection essential when debugging unexpected responses.

## 2. What distinguishes a chat model from a text completion interface?

**Answer**  
A chat model accepts a sequence of role-labeled messages (system, human, AI, tool) and returns an `AIMessage`, whereas a text completion interface takes a single flat prompt string and returns a string. Role separation lets models distinguish privileged instructions from untrusted user input and preserve tool-call metadata, so modern LLM APIs strongly prefer chat models.

## 3. When would you choose a chain over an agent?

**Answer**  
Choose a chain when the workflow has a predictable sequence with known steps and outputs, such as classify → retrieve → summarize. Chains are cheaper, faster, easier to test, and deterministic in control flow, while agents add latency, token cost, and failure modes from autonomous looping—so reserve agents for requests where the next step genuinely depends on intermediate observations.

## 4. How would you configure `ChatOpenAI` with a model, API key, base URL and temperature for an OpenRouter request?

**Answer**  
Configure `ChatOpenAI` with OpenRouter's OpenAI-compatible `base_url`, deterministic `temperature=0`, and explicit `timeout` and `max_retries` so transient network or rate-limit errors fail safely.

```python
import os
from langchain_openai import ChatOpenAI

api_key = os.environ["OPENROUTER_API_KEY"]
if not api_key.strip():
    raise ValueError("OPENROUTER_API_KEY is empty")

llm = ChatOpenAI(
    model="openai/gpt-4o-mini",
    api_key=api_key,
    base_url="https://openrouter.ai/api/v1",
    temperature=0,
    timeout=30,
    max_retries=2,
)
```

## 5. How would you set up `ChatGroq` for a short FAQ task?

**Answer**  
Set `temperature=0` with a tight `max_tokens` cap, timeout, and bounded retries, then pass the FAQ rules and supporting evidence separately from the user question so the model stays grounded.

```python
import os
from langchain_core.messages import HumanMessage, SystemMessage
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="llama-3.1-8b-instant",
    api_key=os.environ["GROQ_API_KEY"],
    temperature=0,
    max_tokens=200,
    timeout=15,
    max_retries=2,
)

def answer_faq(question: str, evidence: str) -> str:
    if not question.strip():
        raise ValueError("Question cannot be empty")
    messages = [
        SystemMessage(content="Answer briefly using only the provided evidence."),
        HumanMessage(content=f"Evidence:\n{evidence}\n\nQuestion: {question}"),
    ]
    return str(llm.invoke(messages).content).strip()
```

## 6. How does calling `llm.invoke` differ from building a raw HTTP request?

**Answer**  
`llm.invoke` delegates payload serialization, authentication headers, retry logic, and response conversion into a standardized `AIMessage` to the model wrapper, keeping your application code portable across providers. A raw HTTP request gives maximum control over vendor-specific parameters and exact wire payloads, at the cost of manual schema parsing and provider lock-in.

## 7. What does the `.content` attribute of a chat response contain?

**Answer**  
The `.content` attribute holds the model's generated message payload—most commonly a plain string, but sometimes a list of structured content blocks such as text segments, tool-use metadata, or multimodal items depending on the provider. A common pitfall is calling `.strip()` directly without checking whether `.content` is a `str` or a list of blocks.

## 8. How do you pass a simple question to a chat model and print just the response text?

**Answer**  
Pass the question string to `llm.invoke(...)` and read `.content`, handling both plain-string responses and structured content-block lists before printing.

```python
response = llm.invoke("What is an invoice?")
if isinstance(response.content, str):
    text = response.content.strip()
else:
    text = "".join(
        block.get("text", "") for block in response.content if isinstance(block, dict)
    ).strip()

print(text or "[Empty response]")
```

## 9. Why should the provider configuration stay separate from the wording of a prompt?

**Answer**  
Separating provider configuration from prompt text lets you swap models, tune timeouts, or adjust temperatures without risking regressions in business instructions, and it keeps API keys and base URLs out of versioned templates. In practice, this also lets teams run identical prompt evaluations across providers like OpenRouter and Groq cleanly.

## 10. How would you choose between a simple string template and a chat prompt with roles?

**Answer**  
Use a simple string template for single-turn, low-risk formatting such as quick prototyping or non-chat utilities, and use a chat prompt with roles whenever privileged instructions must be separated from user input, few-shot turns, or tool messages. Putting untrusted text inside a flat prompt increases prompt-injection exposure and weakens instruction adherence.

## 11. How would you connect a prompt, model and parser for a one-line product summary?

**Answer**  
Compose the template, model, and `StrOutputParser` with LCEL, guard against empty input, and normalize whitespace so the returned summary stays strictly one line.

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "Write a single-line product summary under 20 words."),
    ("human", "Product: {product}"),
])
chain = prompt | llm | StrOutputParser()

def summarize_product(product: str) -> str:
    if not product.strip():
        raise ValueError("Product name is required")
    return " ".join(chain.invoke({"product": product.strip()}).split())
```

## 12. How would you switch providers while keeping the same output contract?

**Answer**  
Keep the prompt template, Pydantic schema, and parser fixed, swap only the chat model wrapper inside the factory or chain builder, and re-run the same contract test suite against the new provider. This ensures differences in JSON formatting, refusals, or token limits surface before rollout.

```python
from langchain_core.prompts import ChatPromptTemplate
from pydantic import BaseModel

class Summary(BaseModel):
    headline: str

def build_chain(model, prompt: ChatPromptTemplate):
    return prompt | model.with_structured_output(Summary)

# Contract test stays identical after swapping model (e.g., ChatOpenAI → ChatGroq)
# result = build_chain(new_llm, prompt).invoke({"text": sample})
# assert isinstance(result, Summary) and result.headline.strip()
```

## 13. How would you reuse the same model for two different prompts in a notebook?

**Answer**  
Instantiate the model wrapper once with shared configuration, then compose separate LCEL chains that reference that single `llm` instance with distinct prompt templates and parsers.

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

summary_prompt = ChatPromptTemplate.from_template("Summarize in one sentence:\n{text}")
tone_prompt = ChatPromptTemplate.from_template("Classify tone (positive/neutral/negative):\n{text}")

summary_chain = summary_prompt | llm | StrOutputParser()
tone_chain = tone_prompt | llm | StrOutputParser()

sample = "Fast shipping, though the packaging arrived slightly dented."
if sample.strip():
    summary = summary_chain.invoke({"text": sample})
    tone = tone_chain.invoke({"text": sample})
```

## 14. How would you test whether an empty result came from the template, model or parser?

**Answer**  
Isolate each stage sequentially: render the prompt first to verify placeholders and inputs, invoke the model alone to inspect the raw `AIMessage` (including `content`, `response_metadata`, and finish reason), and then pass that raw message to the parser.

```python
inputs = {"review": "Great battery life."}
messages = prompt.format_messages(**inputs)
assert all(str(m.content).strip() for m in messages), "Template rendered empty content"

raw = llm.invoke(messages)
print("Raw content:", repr(raw.content), "Finish:", raw.response_metadata.get("finish_reason"))

parsed = parser.invoke(raw)
print("Parsed:", repr(parsed))
```

## 15. How would you run a review analysis chain on five rows of a Pandas DataFrame?

**Answer**  
Take the first five rows, handle missing or blank reviews before calling the API, and capture per-row errors so one failed model call does not abort the entire slice.

```python
def analyze_first_five(df, chain):
    results = []
    for idx, review in df["review"].head(5).items():
        text = "" if review is None else str(review).strip()
        if not text:
            results.append({"row": idx, "output": None, "error": "empty_review"})
            continue
        try:
            results.append({"row": idx, "output": chain.invoke({"review": text}), "error": None})
        except Exception as exc:
            results.append({"row": idx, "output": None, "error": type(exc).__name__})
    return results
```

## 16. How would you pass the output of a first chain into a second using a Python function?

**Answer**  
Call the first chain inside a small wrapper function, validate that its output is non-empty, and map it explicitly into the dictionary key expected by the second chain.

```python
def run_two_step(inputs: dict, first_chain, second_chain) -> dict:
    first_out = first_chain.invoke(inputs)
    if not isinstance(first_out, str) or not first_out.strip():
        raise ValueError("First chain returned empty or non-string output")
    second_out = second_chain.invoke({"summary": first_out.strip()})
    return {"first": first_out.strip(), "second": second_out}
```

## 17. How does a Document hold content and metadata?

**Answer**  
A LangChain `Document` stores searchable text in `page_content` (a string) and structured descriptive fields such as `source`, `page`, `section`, or `policy_version` in `metadata` (a dictionary). Keeping provenance in `metadata` rather than burying it inside the text improves retrieval quality while letting downstream steps cite or filter exact sources.

## 18. What should a retriever return to a downstream formatting step?

**Answer**  
A retriever should return an ordered `list[Document]` containing both the matched text (`page_content`) and source descriptors (`metadata`). Returning `Document` objects instead of plain strings lets the formatting step attach citations, deduplicate overlapping passages, and drop low-quality or empty entries before building the prompt.

## 19. How would you keep page references when formatting context?

**Answer**  
Format each retrieved `Document` with an explicit source and page label prefix—falling back safely when metadata keys are absent—and return a lookup map so answers can be verified against the original chunks.

```python
def format_context_with_refs(docs):
    blocks, citations = [], {}
    for idx, doc in enumerate(docs, start=1):
        text = (doc.page_content or "").strip()
        if not text:
            continue
        source = doc.metadata.get("source", "unknown")
        page = doc.metadata.get("page", "n/a")
        label = f"[S{idx}: {source} p.{page}]"
        blocks.append(f"{label}\n{text}")
        citations[label] = {"source": source, "page": page, "text": text}
    return "\n\n".join(blocks) or "No context retrieved.", citations
```

## 20. When would you replace a linear chain with a graph?

**Answer**  
Replace a linear chain with a state graph when intermediate results determine which branch executes next, when you need bounded retry or self-correction loops, or when multiple steps read and update shared state. A common example is corrective RAG, where weak retrieval triggers a query rewrite loop instead of passing irrelevant context straight to generation.
