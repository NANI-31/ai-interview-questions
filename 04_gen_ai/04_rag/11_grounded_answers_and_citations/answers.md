# Grounded Answers and Citations — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes a generated statement grounded in evidence?

**Answer**  
A statement is grounded when every factual claim, number, date, and condition it asserts is entailed by—not merely loosely related to—the retrieved context supplied to the model. True grounding excludes unsupported extrapolation from parametric memory; if a passage says "enterprise plans include SSO," claiming "Pro plans include SSO" is ungrounded even though both mention SSO.

## 2. What is the difference between citation presence and citation correctness?

**Answer**  
Citation presence only verifies that the answer contains a formatted marker like `[1]` pointing to a valid source ID. Citation correctness checks entailment: whether the cited passage actually supports the exact claim, numbers, and scope in that sentence. A model can attach a real, existing chunk ID `[2]` to a hallucinated or contradicted fact, creating a dangerously authoritative-looking error.

## 3. How would you number retrieved passages before inserting them into a prompt?

**Answer**  
Assign sequential 1-based bracketed numbers using `enumerate(..., start=1)` while recording a lookup dictionary mapping each displayed label back to its real chunk ID and metadata. Filter out empty passages first so you never emit blank numbered slots.

```python
def format_numbered_context(docs: list[dict]) -> tuple[str, dict[int, dict]]:
    lines, citation_map = [], {}
    for num, doc in enumerate((d for d in docs if d.get("text", "").strip()), start=1):
        lines.append(f"[{num}] {doc['text'].strip()}")
        citation_map[num] = {
            "chunk_id": doc["id"],
            "source": doc.get("source"),
            "page": doc.get("page"),
        }
    return ("\n\n".join(lines) if lines else "No context provided."), citation_map
```

## 4. How would you ask a model to use only the supplied context and identify its sources?

**Answer**  
Write an explicit system instruction restricting claims solely to the provided passages, mandating inline bracketed citations immediately after each factual sentence, treating context as untrusted data, and specifying a fixed abstention phrase when evidence is absent. Pair the instruction with a low temperature (e.g., `0`) to reduce creative extrapolation.

## 5. How would you connect a cited page number to a retrieved chunk ID?

**Answer**  
Never ask the LLM to generate raw file paths or page numbers freely. Instead, prompt it to cite short prompt-local labels like `[1]`, then parse those markers in application code and resolve each integer through a server-maintained dictionary (`citation_map[1] → {chunk_id, doc_id, version, page}`). That guarantees every displayed page link corresponds to an actually retrieved chunk.

## 6. How would you verify a claim that spans two pages?

**Answer**  
Evaluate the union of both cited chunks together as combined evidence, checking that one page's condition or subject truly links to the other page's conclusion without altering scope. Require the answer to cite both passages explicitly—for example, attributing the rule to `[1]` (p. 4) and its exception to `[2]` (p. 5)—and flag the claim if either half is missing.

## 7. How should an answer distinguish direct quotations from paraphrases?

**Answer**  
Wrap verbatim copied wording inside quotation marks and verify exact substring fidelity against the cited chunk. Present summarized or synthesized points without quotation marks as clear paraphrases—preserving negations, thresholds, and qualifiers—and attach source citations to both forms so readers know what is exact policy language versus interpretation.

## 8. What would you do when two sources state different effective dates?

**Answer**  
Compare each source's `effective_date`, `version`, `status`, and applicability scope (such as region or customer tier) before choosing one. If one policy clearly supersedes the other, answer using the active version and note the transition date; if authority or scope is ambiguous, report both dates and citations explicitly rather than guessing or merging conflicting rules.

## 9. How would you detect a citation that exists but does not support the sentence?

**Answer**  
Extract each `(claim, cited_chunk_ids)` pair and run entailment verification—either via human review or an LLM/NLI verifier—strictly comparing the claim against the cited chunk alone (not the whole context). Specifically check numbers, dates, units, entities, negations, and scope qualifiers, because subtle mismatches like "30 days" vs. "30 business days" frequently slip past casual checks.

## 10. How would you handle a partly answerable multi-part question?

**Answer**  
Decompose the response cleanly into supported versus unresolved parts: answer and cite every sub-question established by the retrieved passages, then explicitly state which remaining sub-questions lack sufficient evidence. Never silently drop an unanswerable sub-question or fabricate an answer to make the reply sound complete.

## 11. What makes an abstention useful to the reader?

**Answer**  
A useful abstention avoids vague "I can't help" dead ends by clearly stating what specific fact is missing from the retrieved sources, briefly noting any closely related evidence that was found (if relevant), and telling the reader what document, detail, or clarification would unlock a reliable answer. Good abstentions preserve trust without guessing.

## 12. How would you compare a generated quotation with the text returned by the retriever?

**Answer**  
Normalize only benign formatting differences (repeated whitespace, line wraps, and curly vs. straight quotes) while keeping punctuation, numbers, and casing checks meaningful, then verify the quoted string appears verbatim inside the cited chunk.

```python
import re

def verify_quote(quote: str, chunk_text: str) -> bool:
    norm = lambda s: re.sub(r"\s+", " ", s.replace("“", '"').replace("”", '"').replace("’", "'")).strip()
    q = norm(quote).strip('"')
    return bool(q) and q in norm(chunk_text)
```

## 13. How would you check that an answer changes when an outdated policy is replaced in the context?

**Answer**  
Run a counterfactual swap test: fix the question, model, and prompt, then execute once with the old policy chunk and once with the replacement chunk. Confirm that the generated value, qualifier, and citation update accurately to match the new policy—if the answer stays stuck on the old rule, the model is ignoring context and relying on parametric memory or prompt bias.

## 14. How would you evaluate unsupported claims across a sample of generated answers?

**Answer**  
Decompose each answer into atomic checkable statements, label each statement as supported, contradicted, or unsupported against the retrieved context alone, and compute the unsupported-claim rate: `unsupported_claims ÷ total_claims` (the complement of faithfulness, `1 − faithfulness`). Report counts by category and inspect failures manually, since a single hallucinated number can matter more than several harmless phrasing tweaks.
