# Output Parsers — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Why might a chain need an output parser?

**Answer**  
An output parser converts an unstructured `AIMessage` into a predictable Python type—such as a `str`, `dict`, or Pydantic model—so downstream code can safely read fields without fragile regex or string slicing. It also surfaces schema violations immediately as explicit parsing errors instead of silently propagating malformed text into databases or APIs.

## 2. What does `StrOutputParser()` return when it follows a chat model?

**Answer**  
`StrOutputParser()` extracts the textual content from an `AIMessage` and returns a plain Python `str` for ordinary text responses. If the provider emits structured content blocks (for example, tool calls or multimodal parts), it flattens text blocks rather than returning raw message metadata like token counts or finish reasons.

## 3. How would you use a string parser for a one-sentence summary?

**Answer**  
Instruct the model to return a single sentence, append `StrOutputParser()` at the end of the chain, and guard against empty inputs or extra line breaks in the output.

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_template("Summarize in exactly one sentence:\n{text}")
summary_chain = prompt | llm | StrOutputParser()

def one_sentence(text: str) -> str:
    if not text.strip():
        raise ValueError("Input text cannot be empty")
    return " ".join(summary_chain.invoke({"text": text.strip()}).split())
```

## 4. Why does a string parser alone fail to enforce a ticket schema?

**Answer**  
`StrOutputParser()` returns whatever text the model generates without checking JSON syntax, required keys, field types, or allowed enum values. If the model drops a `priority` field, invents a category, or adds conversational preamble, a string parser succeeds silently and leaves downstream code to crash later.

## 5. How would you construct `PydanticOutputParser(pydantic_object=SupportTicket)`?

**Answer**  
Define the `SupportTicket` Pydantic model with strict field types and descriptions, then pass the class—not an instance—to `PydanticOutputParser`.

```python
from typing import Literal
from langchain_core.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field

class SupportTicket(BaseModel):
    category: Literal["billing", "shipping", "technical"]
    summary: str = Field(..., min_length=5)
    urgent: bool

parser = PydanticOutputParser(pydantic_object=SupportTicket)
```

## 6. What does `get_format_instructions()` provide to the prompt?

**Answer**  
`get_format_instructions()` generates a prompt snippet derived directly from your Pydantic model's JSON schema—listing expected keys, types, descriptions, and required fields—along with formatting guidance for the LLM. Binding it dynamically keeps instructions synchronized whenever you rename or add fields, avoiding manual prompt drift.

## 7. How would you connect a chat prompt, an LLM and a Pydantic parser using LCEL?

**Answer**  
Include `{format_instructions}` in the system prompt, bind it once with `.partial(...)`, and pipe `prompt | llm | parser` while handling `OutputParserException` at the call site.

```python
from langchain_core.exceptions import OutputParserException
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "Extract a support ticket.\n{format_instructions}"),
    ("human", "{message}"),
]).partial(format_instructions=parser.get_format_instructions())

ticket_chain = prompt | llm | parser

def parse_ticket(message: str):
    if not message.strip():
        raise ValueError("Ticket message cannot be empty")
    try:
        return ticket_chain.invoke({"message": message.strip()})
    except OutputParserException as exc:
        raise ValueError("Model output did not match SupportTicket schema") from exc
```

## 8. How would you check the type and fields of the parsed result?

**Answer**  
Assert `isinstance(result, SupportTicket)` (or inspect `type(result)`), verify key attribute values, and call `result.model_dump()` to inspect the normalized dictionary representation.

```python
result = ticket_chain.invoke({"message": "Charged twice on invoice #901."})
assert isinstance(result, SupportTicket)
assert result.category in {"billing", "shipping", "technical"}
print(type(result).__name__, result.model_dump())
```

## 9. What happens if a parsed review is missing a required rating?

**Answer**  
Pydantic rejects the incomplete payload with a `ValidationError`, and `PydanticOutputParser` wraps that into an `OutputParserException` detailing the missing field. This fail-fast behavior prevents downstream averages or dashboards from silently treating missing ratings as `0` or `None`.

## 10. What would you do if a model wraps JSON in a Markdown fence?

**Answer**  
First tighten the prompt to ask for bare JSON only, and use a parser that tolerates fenced JSON (such as `PydanticOutputParser` or a small fence-stripping helper) before running strict schema validation—or prefer provider-native `.with_structured_output(...)` when available.

```python
import re

def strip_json_fence(text: str) -> str:
    cleaned = text.strip()
    fence = chr(96) * 3
    match = re.fullmatch(rf"{fence}(?:json)?\s*(.*?)\s*{fence}", cleaned, flags=re.DOTALL)
    return match.group(1).strip() if match else cleaned
```

## 11. How should a parser handle a required number returned as free text?

**Answer**  
Reject non-numeric strings rather than silently coercing arbitrary prose, unless you have an explicit, unambiguous normalization rule (like parsing `"4"` to `4` while rejecting `"four or five"`). In Pydantic v2, strict field types (`StrictInt` or `Field(ge=1, le=5)`) prevent accidental loose conversions.

## 12. How would you distinguish a model refusal from invalid output?

**Answer**  
Inspect provider metadata (`finish_reason`, `additional_kwargs["refusal"]`, or explicit policy-refusal patterns) *before* invoking the parser. Retrying a safety refusal as a JSON formatting error wastes tokens and hides why the request could not be answered; route refusals to a separate user-facing fallback instead.

## 13. When should a parsing error trigger a retry?

**Answer**  
Retry only when the error is plausibly recoverable by clarifying format—such as truncated or slightly malformed JSON—using a strict cap (typically 1–2 retries) and feeding back the validation message. Do not retry on refusals, empty inputs, authentication errors, or deterministic schema mismatches caused by a broken prompt.

## 14. How would you compare the model's raw output with the parsed result to locate an error?

**Answer**  
Capture the raw `AIMessage` from the model without the parser, log its `content` safely (avoiding sensitive PII in production logs), and invoke `parser.invoke(raw)` directly to see whether failure occurred at JSON extraction, key naming, or type validation.

```python
from langchain_core.exceptions import OutputParserException

raw = (prompt | llm).invoke({"message": "Delayed delivery for 5 days."})
try:
    parsed = parser.invoke(raw)
    print("OK:", parsed.model_dump())
except OutputParserException as exc:
    print("Raw content:", repr(raw.content))
    print("Parse error:", exc)
```

## 15. How would you build a list of valid `ReviewInsight` records while keeping track of failed input rows?

**Answer**  
Process each row individually, append validated `ReviewInsight` models to `valid`, and record failed row IDs with sanitized error types in `failed` so partial progress is preserved without leaking raw customer text.

```python
from langchain_core.exceptions import OutputParserException

def parse_reviews(rows: list[dict], chain) -> tuple[list, list[dict]]:
    valid, failed = [], []
    for row in rows:
        row_id = row.get("id")
        text = (row.get("review") or "").strip()
        if not text:
            failed.append({"id": row_id, "error": "empty_review"})
            continue
        try:
            valid.append(chain.invoke({"review": text}))
        except (OutputParserException, ValueError) as exc:
            failed.append({"id": row_id, "error": type(exc).__name__})
    return valid, failed
```
