# DocuMind — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What problem does DocuMind solve for an organization handling many documents?

**Answer**  
DocuMind lets teams securely ingest, classify, search, ask questions over, extract structured clauses from, and compare PDF and DOCX documents—while keeping every tenant's data strictly isolated. It replaces slow manual document review with cited, grounded answers (`[Page N]` jump links) and automatic refusal when evidence is too weak.

## 2. How would you demonstrate the main user journey in two minutes?

**Answer**  
I would sign in under a tenant account, upload a PDF or DOCX into Cloudflare R2, show automatic SHA-256 deduplication and `LogisticRegression` classification, then ask a question and stream the answer with clickable `[Page N]` jump citations. Finally, I would trigger an out-of-scope question to demonstrate the `< 0.20` refusal, extract structured clauses via Instructor, and run `/compare` to view diffs.

## 3. Which parts of the application did you personally implement?

**Answer**  
I built DocuMind end-to-end across the full stack: the React interface with streaming citations and `/compare` diffs, the FastAPI backend with PyJWT multi-tenant RBAC and audit logging, the Cloudflare R2 ingestion and SHA-256 deduplication pipeline, `LogisticRegression` document classification, 384-dim MongoDB Atlas Vector Search with MMR retrieval, and Instructor/Pydantic clause extraction.

## 4. What made a multi-tenant design necessary?

**Answer**  
Enterprise teams store confidential contracts and internal policies side by side on shared infrastructure, so accidental cross-organization retrieval or leaked file links would be a severe security failure. Multi-tenancy isolates every upload, vector search query, audit log, and download link by `organizationId` so users can only access their own organization's documents.

## 5. How do React, FastAPI, Cloudflare R2 and MongoDB Atlas interact during an upload?

**Answer**  
React uploads the PDF or DOCX with the user's JWT to FastAPI, which validates `organizationId` and role permissions and computes the file's SHA-256 hash to skip duplicates. FastAPI stores the raw file in Cloudflare R2, runs parsing, `LogisticRegression` classification, chunking, and 384-dim embedding, then saves metadata, vectors, and an audit entry in MongoDB Atlas.

## 6. Where do you establish the active `organizationId` for an authenticated request?

**Answer**  
I always derive `organizationId` on the server from the verified PyJWT access token claims inside a FastAPI dependency—never trusting an `organizationId` passed in the request body or query string. That guarantees clients cannot spoof another tenant simply by editing a request payload.

```python
def get_tenant_context(token: str = Depends(oauth2_scheme)) -> dict:
    payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    return {"user_id": payload["sub"], "org_id": payload["organizationId"], "role": payload["role"]}
```

## 7. How is a user's organization membership checked when a token is refreshed?

**Answer**  
During PyJWT token rotation, the refresh endpoint validates the refresh token, queries MongoDB to confirm the user still belongs to that `organizationId` and retrieves their current role, and then mints a fresh rotated token pair. If a user was removed or downgraded, refresh is denied or scoped down immediately. [Personalize: note whether refresh tokens are revoked via a stored hash/jti allowlist.]

## 8. How do the admin, reviewer and member roles differ in your application?

**Answer**  
DocuMind enforces three RBAC tiers scoped to `organizationId`: **`admin`** has full tenant control including managing access and destructive operations, **`reviewer`** handles review/approval or comparison workflows beyond basic consumption, and **`member`** gets standard document viewing and grounded Q&A access. Every protected FastAPI route checks role membership explicitly. [Personalize: list the exact endpoint permissions per role from your repo.]

## 9. Which operations generate audit entries and what does each entry contain?

**Answer**  
Security-relevant actions—such as authentication/token events, document uploads, deletions, RBAC or policy changes, and document queries/exports—write immutable audit records scoped to `organizationId`. Each entry captures who acted, their role, the tenant, the action type, target document ID, timestamp, and outcome metadata. [Personalize: insert your exact audit-log collection schema.]

## 10. How would you verify that a citation link cannot reveal another organization's file?

**Answer**  
I write a negative integration test where Tenant B copies Tenant A's document ID or citation URL and calls the download and Q&A endpoints using Tenant B's JWT. Because every MongoDB lookup and R2 key resolution filters by the JWT's `organizationId`, the request must fail with 403/404 and leak zero metadata or signed URLs.

## 11. How do you handle two departments uploading identical documents?

**Answer**  
DocuMind computes a **SHA-256** hash of the uploaded file bytes to detect exact duplicates. Crucially, deduplication must be scoped by **`organizationId`** so one tenant cannot infer that another tenant already uploaded the same file—avoiding cross-tenant existence leaks while preventing redundant storage and embedding inside the same tenant. [Personalize: clarify whether within-org duplicate departments share one record or reference existing chunks.]

## 12. What happens when metadata is written but the R2 upload fails?

**Answer**  
Because R2 object storage and MongoDB Atlas do not share an ACID transaction, I treat the upload as a saga: upload to R2 first or track an ingestion status (`pending` → `indexed` / `failed`). If R2 fails, metadata is rolled back or marked failed so Vector Search never indexes or cites an unviewable document.

## 13. How does the ingestion process differ between PDF and DOCX files?

**Answer**  
PDFs are organized into fixed physical pages, so extraction reads text page by page and records the real `page` number directly for `[Page N]` citations. DOCX files are flow-based XML (paragraphs, tables, and headings) without guaranteed fixed pagination, so extraction traverses document elements structurally and maps logical sections or estimated page markers. [Personalize: name the exact PDF/DOCX parsing libraries used.]

## 14. How do you handle pages with no extractable text?

**Answer**  
Pages that yield empty or whitespace-only text—such as scanned images, blank separators, or full-page graphics—are flagged during ingestion rather than silently creating empty vectors. They are skipped from vector indexing with a warning metadata note (or routed to OCR when enabled) so the UI knows why a page has no searchable text. [Personalize: state whether OCR is integrated or flagged for manual review.]

## 15. How do you map a passage back to the correct location after splitting?

**Answer**  
I split text while preserving per-page boundaries or attaching `page`, `documentId`, `organizationId`, and chunk-index metadata to every chunk before embedding. Because each vector carries its originating page reference inside Atlas metadata, downstream retrieval always traces every cited passage straight back to the exact `[Page N]`. [Personalize: insert your exact chunk size and overlap settings.]

## 16. What text representation and labels did you use for logistic document classification?

**Answer**  
During ingestion, extracted document text is transformed into a numeric feature representation (such as TF-IDF over token n-grams) and classified with Scikit-learn's `LogisticRegression`. That provides a fast, interpretable, zero-LLM-cost classification step before vector indexing. [Personalize: insert your exact vectorizer settings and document class labels.]

## 17. How did you evaluate classification mistakes independently of retrieval errors?

**Answer**  
I evaluate the `LogisticRegression` classifier on its own labeled document split using a confusion matrix and per-class precision/recall/F1 before plugging it into RAG. Keeping classification evaluation separate ensures that a mislabeled document is caught as a classifier error rather than mistakenly blamed on vector search or the LLM. [Personalize: add your held-out classifier metric if tracked.]

## 18. What does the document class change about the downstream workflow?

**Answer**  
Knowing the predicted document class at ingestion tags every chunk with structured metadata in MongoDB Atlas, enabling class-aware metadata filtering, tailored structured clause extraction schemas (via Instructor), and targeted `/compare` workflows across matching document types. [Personalize: specify exact class-conditioned behaviors in your repo.]

## 19. How did you obtain the 384-dimensional vectors mentioned in the résumé?

**Answer**  
DocuMind uses **OpenAI Embeddings** configured to produce **384-dimensional** vectors for storage in MongoDB Atlas Vector Search (for example, using the `dimensions=384` parameter on models that support Matryoshka dimension reduction, such as `text-embedding-3-small`). Using 384 dimensions reduces index storage and search latency while preserving strong retrieval quality. [Personalize: confirm the exact OpenAI model name and `dimensions` parameter used.]

## 20. How did you verify that stored and query vectors have matching dimensions?

**Answer**  
The ingestion pipeline and query pipeline share one embedding helper/configuration and define the Atlas Vector Search index with `numDimensions: 384`. Before writing or querying, checking `len(vector) == 384` catches configuration drift early—before Atlas rejects a query or silently returns empty matches.

## 21. Why did you choose Atlas Vector Search for this application?

**Answer**  
DocuMind already uses MongoDB Atlas for multi-tenant document metadata, user memberships, and audit logs. Atlas Vector Search keeps embeddings, RBAC/tenant metadata, and pre-filtering inside one database—eliminating sync drift between a separate vector store and the primary metadata database.

## 22. Which metadata filters apply before ranking results?

**Answer**  
Every Atlas Vector Search query applies mandatory **pre-filters**—starting with `organizationId` for strict tenant isolation, plus any user-selected document IDs, document classes, or access scopes—inside the `$vectorSearch` `filter` block before ranking nearest neighbors. That guarantees cross-tenant chunks can never consume top-k slots or leak into MMR.

## 23. How did you choose the number of candidates passed to MMR?

**Answer**  
MMR needs an initial candidate pool (`fetch_k`) larger than the final returned count (`k`) so it has meaningful diversity to select from—otherwise it merely reorders the same chunks. Too small a pool misses secondary pages; too large wastes latency and drifts off-topic. [Personalize: insert your exact `fetch_k` and `k` values used in DocuMind.]

## 24. What evidence led you to choose an MMR weight of 0.65?

**Answer**  
I evaluated retrieval with MMR weight **`λ = 0.65`**—leaning slightly toward query relevance while applying a 0.35 diversity penalty—because it achieved **0.9667 Recall@3**, **0.9000 MRR**, and **100% page coverage** on my 20 Q&A benchmark. Lower `λ` risked pulling off-topic pages, while pure top-k (`λ = 1.0`) duplicated chunks from one page. [Personalize: note the exact alternate `λ` values you compared.]

## 25. What does the 0.20 refusal cutoff refer to and which direction indicates a weaker match?

**Answer**  
The **`< 0.20`** refusal cutoff gates generation on the top retrieved similarity score: lower scores indicate **weaker** semantic similarity between the question and the document chunks. Whenever the best score falls below `0.20`, DocuMind refuses to answer rather than letting the LLM hallucinate from unrelated text. [Personalize: confirm the exact similarity metric returned by your Atlas index.]

## 26. How does the system handle a strong match that still fails to answer the question?

**Answer**  
High vector similarity only confirms topical overlap—not that the chunk contains the requested fact. DocuMind pairs the `< 0.20` pre-generation cutoff with strict grounded-prompting instructions inside `<document_evidence>` tags telling the model to state clearly when the evidence is insufficient instead of guessing.

## 27. What does the document evidence wrapper do and what checks happen outside the model?

**Answer**  
Wrapping retrieved chunks in `<document_evidence>` delimiters separates untrusted document text from system instructions to reduce prompt-injection risk inside uploaded PDFs/DOCXs. Outside the model, deterministic FastAPI code enforces `organizationId` filtering, the `< 0.20` similarity refusal, audit logging, and citation validation against the retrieved page set.

## 28. How do you prevent a generated page reference from pointing to a page that was never retrieved?

**Answer**  
During and after generation, I compare every `[Page N]` citation emitted by the LLM against the allowlist of page numbers actually present in the retrieved `<document_evidence>` chunks. Any fabricated or out-of-set citation is stripped, flagged, or rejected before being presented as a verified jump link.

## 29. How does the React interface connect a streamed citation to a page jump?

**Answer**  
As FastAPI streams answer tokens to React, the client parses `[Page N]` markers against the structured metadata array of retrieved sources sent alongside the stream. Clicking a citation chip passes the document ID and verified page number directly to the viewer component to jump straight to that page.

## 30. What does the user see if the stream ends halfway through a citation?

**Answer**  
If a stream disconnects mid-token—leaving something like `[Page 1` incomplete—the parser avoids rendering a broken link and falls back to plain text while showing a clean interrupted-stream status or retry action. Only complete, validated `[Page N]` markers are hydrated into interactive jump buttons.

## 31. How do Instructor and Pydantic handle clauses with missing or ambiguous terms?

**Answer**  
Using Instructor with Pydantic models forces clause extraction into a typed schema where absent terms are explicitly typed as `Optional` (returning `null`) or carry an ambiguity/confidence flag instead of inventing values. If the LLM breaks schema rules, Instructor triggers validation-error feedback and retries automatically. [Personalize: share key fields from your clause Pydantic model.]

## 32. How does the comparison endpoint identify additions, deletions and wording changes?

**Answer**  
The `/compare` endpoint parses both target documents into normalized segments/clauses and computes a structured diff separating **additions** (present only in doc B), **deletions** (present only in doc A), and **modified wording** (matched items with changed text), returning structured JSON so React can highlight edits cleanly. [Personalize: note the exact diff library/method used, e.g., `difflib` or LLM-assisted alignment.]

## 33. How do you compare similar clauses that appear in different sections of two files?

**Answer**  
Positional line-by-line diffs fail when a clause shifts sections between contract revisions. To handle reordered clauses, I match clauses by semantic/title similarity or structured extraction type before running a text diff within each matched pair—preventing a moved clause from appearing as an unrelated deletion plus addition. [Personalize: specify your exact matching strategy in `/compare`.]

## 34. How did you select the 20 evaluation questions and label relevant pages?

**Answer**  
I curated a **20-question** Q&A benchmark directly from ingested documents and manually recorded the ground-truth relevant page numbers for each question before scoring retrieval. That let me measure **Recall@3**, **MRR**, and **page coverage** reproducibly whenever changing chunking or MMR settings. [Personalize: describe the mix of document types and question difficulty.]

## 35. How would you reconstruct Recall@3 of 0.9667 from individual relevance judgments?

**Answer**  
For each of the 20 queries, compute the fraction of its ground-truth relevant pages found inside the top 3 retrieved results (`|retrieved@3 ∩ relevant| / |relevant|`), then average those 20 scores: `Recall@3 = (1/20) × ∑ Recall@3ᵢ`. Getting **0.9667** reflects nearly complete capture of labeled relevant pages across the benchmark. [Personalize: insert your per-query hits breakdown if logged.]

## 36. How did you compute the reported MRR of 0.9000?

**Answer**  
Mean Reciprocal Rank takes the reciprocal rank of the **first** relevant page for each query (`1 / rankᵢ`, or `0` if absent) and averages across all 20 queries: `MRR = (1/20) × ∑ (1 / rankᵢ)`. An **MRR of 0.9000** means the sum of reciprocal ranks is `18.0 / 20`, placing the first relevant page at rank 1 on most queries. [Personalize: insert your exact rank-1/rank-2/miss counts.]

## 37. What does 100% page coverage mean in your evaluation and what does it leave unmeasured?

**Answer**  
**100% page coverage** across the 20 Q&A benchmark means every expected ground-truth page appeared among the retrieved candidates for its question. What it leaves unmeasured is **ranking precision**, noise/distractor chunks, exact answer faithfulness, citation accuracy, and whether the model phrased the final answer accurately.

## 38. How could page coverage be perfect while Recall@3 remains below one?

**Answer**  
If total retrieval returns more than 3 chunks (or measures coverage over a broader candidate pool than top-3), every ground-truth page can eventually be present (**100% coverage**) while one relevant page still lands at rank 4+—pushing **Recall@3** slightly below `1.0` at **0.9667**. Even within top-3, differing definitions of multi-page queries produce that gap.

## 39. Which settings were tuned on the same examples used to report results?

**Answer**  
I am transparent about evaluation hygiene: tuning parameters like **`λ = 0.65`** or the **`< 0.20`** refusal cutoff on the same 20 Q&A examples risks mild overfitting to that small set. To get an unbiased generalization score, I would freeze hyperparameters and evaluate on a fresh, held-out document and question set. [Personalize: specify which thresholds were tuned vs. fixed beforehand.]

## 40. What additional cases would make the evaluation more representative?

**Answer**  
I would expand beyond 20 questions to include multi-hop questions spanning 3+ pages, unanswerable/near-miss traps testing `< 0.20` refusal, scanned or table-heavy PDFs, cross-tenant authorization attacks, prompt-injection strings buried inside uploaded files, and ambiguous wording requiring abstention.

## 41. How would you investigate a correct quotation attached to the wrong page?

**Answer**  
I trace the chunk's `documentId`, `page`, and raw text back through three stages: confirm the PDF extractor's page counter matches human-printed page labels (e.g., cover pages/Roman numerals cause offsets), verify the splitter did not merge text across page boundaries without updating metadata, and check the React viewer's 0-based vs. 1-based page jump index.

## 42. How would you remove an obsolete document from storage, search and cached answers?

**Answer**  
Deletion should remove the raw object from Cloudflare R2, delete all matching vector chunks and metadata rows in MongoDB Atlas (scoped to `organizationId`), invalidate any cached answers or extracted clauses referencing that `documentId`, and write a deletion entry to the audit log. Using a soft-delete marker first prevents serving dangling citations mid-cleanup.

## 43. Which stage would you profile first if indexing time doubled?

**Answer**  
I would time the ingestion pipeline stage by stage: R2 upload, PDF/DOCX text extraction, `LogisticRegression` classification, chunking, OpenAI embedding API calls, and MongoDB bulk writes. In practice, external embedding API latency/rate limits or large PDF parsing almost always dominate wall-clock time, so I would batch embeddings and inspect API retries first.

## 44. What would you change before onboarding organizations with much larger document collections?

**Answer**  
I would move ingestion out of synchronous FastAPI requests onto an async background worker queue (with retry and progress status polling), batch and cache embeddings, enforce per-tenant storage/rate quotas, optimize Atlas Vector Search index partitioning and `numCandidates` tuning, and add automated backup/deletion reconciliation between R2 and MongoDB.
