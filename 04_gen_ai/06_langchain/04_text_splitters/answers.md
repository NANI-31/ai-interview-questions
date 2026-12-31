# Text Splitters — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Why split documents before embedding them?

**Answer**  
Splitting breaks long documents into pieces that fit embedding model and LLM context limits while keeping each vector topically focused. Embedding an entire 50-page manual averages unrelated topics into one blurry representation, degrading retrieval precision and wasting prompt tokens on irrelevant passages.

## 2. What distinguishes chunk length from chunk overlap?

**Answer**  
Chunk length (`chunk_size`) caps the target maximum size of each chunk, whereas chunk overlap (`chunk_overlap`) specifies how many characters or tokens from the end of one chunk repeat at the start of the next. Overlap helps preserve context split across boundaries, at the tradeoff of more chunks, larger indexes, and extra retrieval redundancy.

## 3. How would you configure `RecursiveCharacterTextSplitter(chunk_size=300, chunk_overlap=50)` for a policy document?

**Answer**  
Instantiate `RecursiveCharacterTextSplitter` with explicit separators ordered from policy sections down to words, validating that `0 ≤ chunk_overlap < chunk_size` and guarding against blank documents.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=300,
    chunk_overlap=50,
    separators=["\n\n", "\n", ". ", " ", ""],
)

def split_policy(text: str) -> list[str]:
    if not text or not text.strip():
        return []
    return splitter.split_text(text)
```

## 4. What does `split_text()` return when given a long string?

**Answer**  
`split_text()` returns an ordered `list[str]` containing the resulting text chunks in document order. Unlike `split_documents()`, it operates on raw strings and does not preserve `Document.metadata` automatically—so use `create_documents()` or `split_documents()` whenever you need source, page, or section labels attached to each chunk.

## 5. How does a recursive splitter decide where to split?

**Answer**  
It iterates through an ordered separator list (by default `["\n\n", "\n", " ", ""]`), trying the highest-priority separator first to split text into pieces, then merging adjacent small pieces up to `chunk_size`. Any single piece that still exceeds `chunk_size` is recursively split using the next finer separator in the list.

## 6. What happens when no preferred separator occurs in a long paragraph?

**Answer**  
When a paragraph lacks blank lines or newlines, the recursive splitter steps down to finer separators—spaces, and finally individual characters (`""`) if it encounters a single unbroken token such as a URL or base64 string. This guarantees termination under `chunk_size`, though character-level cuts can split words mid-token.

## 7. Why can two chunks have different lengths even when the same chunk size is configured?

**Answer**  
`chunk_size` is an upper bound rather than a fixed width: natural paragraph or sentence boundaries, greedy merging rules, overlap prefixes, and the remaining tail of the document all yield shorter chunks. For example, a document ending with a 120-character section leaves a 120-character final chunk instead of padding it artificially.

## 8. How would you use `enumerate` and `len` to inspect the first three chunks?

**Answer**  
Slice the first three chunks, enumerate starting at `1`, and print each chunk's index, character length, and preview text—guarding safely if the input produced fewer than three chunks.

```python
for idx, chunk in enumerate(chunks[:3], start=1):
    preview = chunk.replace("\n", " ")[:80]
    print(f"Chunk {idx} (len={len(chunk)}): {preview!r}")
```

## 9. What would happen if you chose an overlap larger than the chunk size?

**Answer**  
LangChain raises a `ValueError` during splitter initialization because `chunk_overlap` must be smaller than `chunk_size` to guarantee forward progress. Always choose a non-negative overlap smaller than the window—typically 10%–20% of `chunk_size` (e.g., 50 overlap for a 300-character chunk).

## 10. How would you compare the output of two splitters with overlap set to zero and fifty characters?

**Answer**  
Split the identical text with both configurations and compare chunk count, min/max lengths, and whether key boundary sentences remain intact across chunks.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

def compare_overlap(text: str, size: int = 300) -> dict:
    report = {}
    for overlap in (0, 50):
        s = RecursiveCharacterTextSplitter(chunk_size=size, chunk_overlap=overlap)
        out = s.split_text(text) if text.strip() else []
        report[overlap] = {
            "count": len(out),
            "lengths": [len(c) for c in out],
            "total_chars": sum(len(c) for c in out),
        }
    return report
```

## 11. How would you choose separators for headings, lists and sentences?

**Answer**  
Order separators from coarsest semantic boundary to finest fallback: Markdown/section headings first, then paragraph breaks (`"\n\n"`), list items or single newlines (`"\n"`, `"\n- "`), sentence endings (`". "`), spaces (`" "`), and finally `""`. That keeps headings and list entries grouped whenever they fit inside `chunk_size`.

## 12. Why can a token budget differ from a character budget across languages?

**Answer**  
Subword tokenizers segment text differently by script and vocabulary coverage, so equal character lengths map to very different token counts across languages. English averages roughly 4 characters per token, whereas CJK text, code, or heavily accented scripts often require far more tokens per character—making token-aware splitting safer when targeting strict model limits.

## 13. For 1,000 characters, a window of 300 and overlap of 50, how many chunks cover the text without redundant final chunks?

**Answer**  
Four chunks cover all 1,000 characters. Because the stride is 300 − 50 = 250 characters, the windows span [0, 300), [250, 550), [500, 800), and [750, 1000)—restarting at 1000 would be empty or redundant.

## 14. How would you preserve the section name with every clause?

**Answer**  
Extract each section heading before splitting that section's body, then store the heading in every chunk's `metadata` (and optionally prepend it to the chunk text if retrieval needs the heading keyword inside the embedding).

```python
from langchain_core.documents import Document

def split_sections(sections: list[tuple[str, str]], splitter) -> list[Document]:
    docs = []
    for heading, body in sections:
        if not body.strip():
            continue
        for chunk in splitter.split_text(body):
            docs.append(Document(page_content=chunk, metadata={"section": heading}))
    return docs
```

## 15. When can overlap increase redundancy in a top-three search?

**Answer**  
When a high-relevance sentence sits inside an overlap zone shared by two adjacent chunks, both chunks achieve nearly identical similarity scores and occupy two of your three retrieval slots (`k=3`). That crowds out genuinely distinct evidence from elsewhere in the corpus unless you lower overlap or apply MMR/deduplication.

## 16. How would you test whether boundaries separate questions from their answers?

**Answer**  
Curate test questions whose answers appear near natural section transitions or mid-document boundaries, run the splitter and retriever, and assert that a single returned chunk contains both the key cue phrase and the complete answer span. If answers split across neighbors, tune separators, increase `chunk_size`, or adjust overlap.

## 17. How would you compare chunk sizes under the same total context budget?

**Answer**  
Fix the evaluation question set, prompt template, and total context token budget (e.g., 1,200 tokens), then vary chunk size inversely with `k` (such as 4 × 300 vs. 2 × 600 tokens). Compare evidence recall, citation accuracy, and answer quality rather than comparing raw chunk sizes with a fixed `k`.

## 18. How would you keep a question and its short FAQ answer together during splitting?

**Answer**  
Treat each short Q&A pair as its own atomic `Document` before indexing, and pass only oversized FAQ entries through a splitter while keeping the question text in `metadata` or prefixed to every sub-chunk.

```python
from langchain_core.documents import Document

def index_faqs(pairs: list[tuple[str, str]], splitter, max_chars: int = 300) -> list[Document]:
    docs = []
    for q, a in pairs:
        text = f"Q: {q.strip()}\nA: {a.strip()}"
        if len(text) <= max_chars:
            docs.append(Document(page_content=text, metadata={"question": q.strip()}))
        else:
            for part in splitter.split_text(a.strip()):
                docs.append(Document(page_content=f"Q: {q.strip()}\nA: {part}", metadata={"question": q.strip()}))
    return docs
```
