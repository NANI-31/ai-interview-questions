# Prompt Templates — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is a prompt template responsible for?

**Answer**  
A prompt template separates fixed instructions from variable runtime inputs so repeated requests share the same structure, tone, and constraints. It validates required placeholders before a model call is sent, preventing fragile f-string interpolation bugs and making prompts easier to version, review, and test independently of application logic.

## 2. How would you create a `PromptTemplate.from_template` containing placeholders for product and language?

**Answer**  
Use `PromptTemplate.from_template` with named `{product}` and `{language}` placeholders, which automatically populates `input_variables` so formatting catches missing keys before calling the LLM.

```python
from langchain_core.prompts import PromptTemplate

template = PromptTemplate.from_template(
    "Describe {product} in {language} using one concise sentence."
)
rendered = template.format(product="noise-canceling headphones", language="English")
```

## 3. What does `template.format(...)` produce before a model is called?

**Answer**  
`template.format(...)` returns a plain formatted string with all placeholders substituted by your supplied values—no network call or LLM inference has occurred yet. Rendering locally lets you inspect exact wording, estimate token length, and run fast unit tests on edge-case inputs without incurring API cost.

## 4. How does `ChatPromptTemplate.from_messages` differ from a plain text template?

**Answer**  
`ChatPromptTemplate.from_messages` constructs an ordered list of role-labeled messages (`system`, `human`, `ai`, etc.) rather than one flat string. Role separation helps chat models distinguish privileged instructions from untrusted user text and supports multi-turn conversations and few-shot examples cleanly.

## 5. How would you define separate system instructions and user input with a chat template?

**Answer**  
Pass a list of `(role, template)` tuples to `ChatPromptTemplate.from_messages` so system instructions remain isolated from untrusted `{text}` input.

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "Summarize the user text accurately in two bullet points."),
    ("human", "{text}"),
])
```

## 6. How would you inspect the role and content of each entry returned by `format_messages`?

**Answer**  
Call `template.format_messages(**inputs)` and iterate through the returned message objects to verify each message's `.type` (role) and `.content` before passing them to the model.

```python
messages = prompt.format_messages(text="Orders ship within 2 business days.")
for msg in messages:
    print(f"role={msg.type!r} | content={msg.content!r}")
```

## 7. How would you identify the variables needed to render a template?

**Answer**  
Inspect `template.input_variables` for all currently unbound required placeholders, and check `template.partial_variables` to see which variables have already been pre-bound via `.partial(...)`. This is especially useful when debugging missing-key errors or wiring one chain's output into the next template.

## 8. What happens if a required input is missing?

**Answer**  
Formatting raises a `KeyError` before any model request is sent, failing fast and saving API cost. Note that passing an *empty string* (`""`) satisfies the key check without raising an error, so validate non-empty business inputs explicitly when blank values should be rejected.

## 9. How would you include literal JSON braces in a format-style template?

**Answer**  
Double every literal brace as `{{` and `}}` so LangChain's Python-format parser treats them as literal characters instead of template placeholders. Leaving single `{` or `}` around example JSON is a common bug that raises a `KeyError` expecting a variable named after the JSON key.

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_template(
    'Return JSON matching {{"sentiment": "positive|negative", "score": 1}} for:\n{review}'
)
```

## 10. How would you use `.partial(...)` to fix a language while leaving the review text open?

**Answer**  
Call `.partial(language="English")` to return a new template with `language` pre-bound while keeping `review` as the only remaining required input.

```python
from langchain_core.prompts import ChatPromptTemplate

base = ChatPromptTemplate.from_template("Translate this review into {language}:\n{review}")
english_only = base.partial(language="English")

messages = english_only.format_messages(review="Très bon produit!")
```

## 11. How would you insert `parser.get_format_instructions()` once instead of passing it on every invocation?

**Answer**  
Bind `{format_instructions}` once via `.partial(...)` when building the prompt so callers only pass runtime data like `{message}`, and schema updates flow automatically from the parser.

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "Extract the ticket fields.\n{format_instructions}"),
    ("human", "{message}"),
]).partial(format_instructions=parser.get_format_instructions())
```

## 12. What values must still be supplied after binding a template variable with `partial`?

**Answer**  
Only the remaining unbound required variables listed in `template.input_variables` must be supplied at invocation time. Pre-bound variables move to `partial_variables`, though if you explicitly pass one again at runtime, the newly supplied value overrides the partial default.

## 13. How would you design a prompt that accepts a question and several retrieved passages?

**Answer**  
Use separate `{context}` and `{question}` placeholders, join retrieved passages with explicit source labels, and instruct the model to answer strictly from that context (and abstain if evidence is missing).

```python
from langchain_core.prompts import ChatPromptTemplate

rag_prompt = ChatPromptTemplate.from_messages([
    ("system", "Answer using ONLY the provided context. Cite source labels like [S1]."),
    ("human", "Context:\n{context}\n\nQuestion: {question}"),
])

def format_passages(docs) -> str:
    return "\n\n".join(
        f"[S{i}] {d.page_content.strip()}" for i, d in enumerate(docs, 1) if d.page_content.strip()
    )
```

## 14. How would you represent optional context when retrieval returns no passages?

**Answer**  
Pass an explicit marker such as `"No relevant documents retrieved."` instead of an empty string, and instruct the model to return an insufficient-evidence response rather than guessing from pretraining memory. Empty context sections often cause models to hallucinate confidently because they treat the question as ungrounded general chat.

## 15. How would you keep examples consistent with a changing output schema?

**Answer**  
Generate format instructions programmatically from the current Pydantic model via `get_format_instructions()`, and validate every few-shot example string against that same Pydantic schema in automated tests. Whenever a field is renamed or tightened, stale examples fail CI immediately rather than contradicting the schema at runtime.

## 16. How would you test a template with multiline input and special characters?

**Answer**  
Format test strings containing newlines, quotes, Unicode symbols, and literal braces (`{` / `}`), and assert that the rendered message content preserves those characters verbatim without throwing a formatting error.

```python
tricky = 'Line 1\nLine 2 with "quotes", €50, and literal {user_id}.'
msgs = prompt.format_messages(text=tricky)
assert msgs[-1].content == tricky
assert len(msgs) == 2
```

## 17. How would you reuse a template across a list of FAQ questions without changing its instructions?

**Answer**  
Define the prompt template once outside the loop and call `.format_messages(...)` or invoke the composed chain with a different `question` value per iteration, keeping empty strings filtered out.

```python
questions = ["What is the return window?", "Do you ship internationally?"]
rendered_batch = [
    prompt.format_messages(question=q.strip())
    for q in questions
    if q.strip()
]
```
