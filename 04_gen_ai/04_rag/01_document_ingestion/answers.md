# Document Ingestion — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What stages turn an uploaded file into searchable passages?

**Answer**  
Ingestion validates the file (type, size, encoding), extracts raw text and structure, normalizes/cleans noise, splits text into coherent chunks, attaches provenance metadata, computes embeddings, and upserts chunks into the index. Skipping validation or metadata attachment early makes downstream debugging, access control, and citation tracing nearly impossible. Track counts at every stage so silent drops are caught immediately.

## 2. How would you use `with open(...)` to read the source text for a retrieval exercise?

**Answer**  
Use a `with` context manager so the file handle always closes cleanly, specify `encoding="utf-8"` explicitly (avoiding OS-dependent defaults on Windows), and validate that the read content is non-empty.

```python
def read_source_text(path: str) -> str:
    with open(path, mode="r", encoding="utf-8") as f:
        text = f.read()
    if not text.strip():
        raise ValueError(f"Source file is empty: {path}")
    return text
```

## 3. How would you inspect the columns of a CSV before converting rows into documents?

**Answer**  
Inspect column names, sample rows, data types, null counts, and blank-string counts before writing any loader logic. This catches encoding artifacts (like BOM headers), whitespace-padded column names, and missing text fields before bad rows enter the index.

```python
import pandas as pd

df = pd.read_csv("faqs.csv", encoding="utf-8-sig")
print("Shape:", df.shape)
print("Columns:", list(df.columns))
print("Nulls:\n", df.isna().sum())
print("Empty strings:\n", df.apply(lambda c: c.astype(str).str.strip().eq("").sum()))
```

## 4. How would you remove blank or duplicate text rows without losing the original source IDs?

**Answer**  
Preserve the original ID column, drop rows whose normalized text is null or blank, and deduplicate on the normalized text (or text + source scope) while keeping the first canonical ID—or storing merged alias IDs in metadata. Never overwrite IDs with `reset_index()` before auditing provenance.

```python
clean = df.copy()
clean["text_norm"] = clean["text"].fillna("").astype(str).str.strip()
clean = clean[clean["text_norm"] != ""]
clean = clean.drop_duplicates(subset=["source_id", "text_norm"], keep="first")
```

## 5. Which fields should you combine into the searchable text of a helpdesk FAQ?

**Answer**  
Combine the FAQ question, verified answer, and essential context such as product name, platform, plan tier, or policy category into the indexed text. Including the question bridges phrasing gaps between user queries and declarative answers, while qualifiers prevent a billing rule for "Pro" from matching "Free" queries. Keep operational fields like `owner`, `status`, and `updated_at` in filterable metadata instead.

## 6. What belongs in a LangChain Document's `page_content` and what belongs in `metadata`?

**Answer**  
`page_content` holds the semantic text that gets embedded, chunked, and shown to the LLM as evidence. `metadata` holds structured, filterable attributes—such as `source`, `doc_id`, `page`, `version`, `effective_date`, `department`, and `access_role`—that support filtering, deduplication, and citation mapping without polluting the embedding vector.

## 7. How would you convert a Pandas text column into a list for a Chroma collection?

**Answer**  
Drop missing or blank values on the whole DataFrame first (to preserve alignment with IDs and metadata), cast values explicitly to strings, strip whitespace, and call `.tolist()`. Passing `NaN` or non-string entries directly to Chroma raises type errors.

```python
valid = df[df["text"].notna()].copy()
valid["text"] = valid["text"].astype(str).str.strip()
valid = valid[valid["text"] != ""]
texts: list[str] = valid["text"].tolist()
```

## 8. How would you keep IDs, document strings and metadata aligned after dropping incomplete rows?

**Answer**  
Filter a single DataFrame (or list of record dicts) before extracting parallel `ids`, `documents`, and `metadatas` lists—never filter each list independently. Assert equal lengths and non-duplicate IDs immediately before calling `collection.add()` or `upsert()`.

```python
records = [
    r for r in raw_records
    if r.get("id") and (r.get("text") or "").strip()
]
ids = [str(r["id"]) for r in records]
documents = [r["text"].strip() for r in records]
metadatas = [dict(r.get("metadata", {})) for r in records]
assert len(ids) == len(documents) == len(metadatas) == len(set(ids))
```

## 9. How could you tell whether a missing answer was absent in the file or lost during preparation?

**Answer**  
Run a stage-by-stage trace for an exact key phrase from the expected answer: first check the raw source file (PDF/HTML/CSV), then the extracted text, then the cleaned text, then the chunk list, and finally the vector store records. Where the phrase vanishes pinpoints the bug—for example, OCR/table-extraction failure if absent after extraction, or bad splitting/deduplication if lost during chunking.

## 10. How would you retain source offsets while cleaning whitespace?

**Answer**  
Keep the original immutable text alongside the cleaned string and record an index mapping (or per-chunk `(start_char, end_char)` spans referencing the raw text) as you collapse whitespace. That lets UI highlights and citation auditors jump straight back to the exact unedited characters in the source document.

```python
def collapse_ws_with_map(raw: str) -> tuple[str, list[int]]:
    cleaned, orig_idx, prev_ws = [], [], False
    for i, ch in enumerate(raw):
        if ch.isspace():
            if not prev_ws and cleaned:
                cleaned.append(" ")
                orig_idx.append(i)
            prev_ws = True
        else:
            cleaned.append(ch)
            orig_idx.append(i)
            prev_ws = False
    if cleaned and cleaned[-1] == " ":
        cleaned.pop()
        orig_idx.pop()
    return "".join(cleaned), orig_idx
```

## 11. How would you assign stable identifiers to chunks after reprocessing?

**Answer**  
Compose deterministic IDs from the canonical `doc_id`, `version` (or revision), chunk index, and a short SHA-256 hash of the normalized chunk text—for example, `policy-refund:v3:04:9f2a1c8b`. This avoids random UUID churn across reruns, makes idempotent `upsert()` safe, and lets diffs immediately spot unchanged vs. modified chunks.

```python
import hashlib

def chunk_id(doc_id: str, version: str, index: int, text: str) -> str:
    digest = hashlib.sha256(text.strip().encode("utf-8")).hexdigest()[:8]
    return f"{doc_id}:{version}:{index:04d}:{digest}"
```

## 12. How would you compare the number of expected chunks with the number stored in the collection?

**Answer**  
Check both the total count (`collection.count() == len(expected_ids)`) and set difference between expected unique IDs and stored IDs. Counts alone can hide silent bugs where one extra stale chunk cancels out one dropped new chunk.

```python
expected_ids = set(ids)
stored_ids = set(collection.get(include=[])["ids"])
missing = expected_ids - stored_ids
extra = stored_ids - expected_ids
assert collection.count() == len(expected_ids) and not missing and not extra, (
    f"missing={len(missing)}, extra={len(extra)}"
)
```

## 13. How would you check that a retrieved chunk can still be traced to the original source row?

**Answer**  
Query using a known golden question, read `source_id` and `row` (or `page` + character span) from the returned chunk's metadata, and look up that exact row in the raw source file. Verify that the retrieved passage text is an exact substring (after expected normalization) of the original row, catching misaligned metadata lists immediately.

## 14. What should happen to old chunks when a policy is replaced?

**Answer**  
First ingest, embed, and validate the replacement policy under its new `version` ID, then either delete the old chunks (`where={"doc_id": ..., "version": old_ver}`) or mark them `status="superseded"` so default queries exclude them. Never delete old chunks before the new version passes smoke checks—otherwise a failed ingestion leaves the knowledge base empty.
