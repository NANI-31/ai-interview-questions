# LLMs — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does a language model predict at each generation step?

**Answer**  
At each step, an autoregressive LLM predicts a probability distribution over its entire vocabulary for the next token, conditioned on all preceding tokens in the context. A decoding strategy (greedy, temperature sampling, top-p) then picks one token, appends it to the context, and repeats. Remember: the model outputs token likelihoods, not calibrated probabilities of factual truth.

## 2. How do tokens differ from words?

**Answer**  
A token is a subword unit from a tokenizer's vocabulary—it can be a whole word, a word fragment, a digit cluster, punctuation, or leading whitespace. Common words like `"apple"` are usually one token, while rare words, URLs, or non-English scripts often split into several. Estimating cost or context limits by word count therefore systematically undercounts complex inputs.

## 3. Why can identical text use different token counts across models?

**Answer**  
Different model families train different tokenizers (for example BPE with distinct merge tables or SentencePiece) with different vocabulary sizes and regex splitting rules. As a result, the exact same paragraph, JSON payload, or non-Latin text produces different token boundaries and totals across providers. Always count tokens with the target model's own tokenizer rather than reusing another model's count.

## 4. What does a context window contain?

**Answer**  
The context window holds every token processed in a single call: system/developer instructions, conversation history, tool definitions, retrieved evidence, the current user prompt, and the tokens generated in the response (including reasoning tokens on reasoning models). Anything exceeding the limit must be dropped, truncated, or rejected—so silent truncation of early instructions is a frequent bug when history grows unchecked.

## 5. How would you explain a token ID to someone who has only worked with words?

**Answer**  
Think of a token ID as an arbitrary index number in the model's fixed dictionary—like a catalog SKU pointing to a specific word piece or punctuation chunk. Nearby numbers do not imply similar meaning: token `100` and token `101` can be completely unrelated. The model later converts each ID into a learned vector (embedding) that actually captures semantic relationships.

## 6. What does `tiktoken.get_encoding("cl100k_base")` return?

**Answer**  
It returns a `tiktoken.Encoding` object loaded with the `cl100k_base` byte-pair encoding vocabulary and merge rules used by OpenAI models such as GPT-4 and `text-embedding-3`. You call `encoding.encode(text)` to convert strings into integer token IDs and `encoding.decode(ids)` to reverse them. Note that newer models (like GPT-4o) use `o200k_base`, so verify the encoding matches your model.

## 7. How would you count the tokens in a sentence using `encoding.encode`?

**Answer**  
Encode the sentence into token IDs and take the list length. Pass `disallowed_special=()` if untrusted user text might contain literal special-token strings such as `<|endoftext|>` so `tiktoken` doesn't raise a `ValueError`.

```python
import tiktoken

encoding = tiktoken.get_encoding("cl100k_base")
token_count = len(encoding.encode(sentence, disallowed_special=()))
```

## 8. How would you use `encoding.decode` to reconstruct text from a list of token IDs?

**Answer**  
Pass the integer ID list directly to `encoding.decode`, which maps each ID back to its byte sequence and joins them into a UTF-8 string. Invalid or out-of-range IDs raise a `KeyError`, so validate untrusted token arrays before decoding.

```python
import tiktoken

encoding = tiktoken.get_encoding("cl100k_base")
text = encoding.decode([9906, 1917])  # "Hello world"
```

## 9. Why might the strings `"hello"` and `" hello"` have different token IDs?

**Answer**  
Many BPE tokenizers attach leading spaces to the following word so common prose compresses into fewer tokens (`" hello"` is one token, while `"hello"` at the start of a string is a different vocabulary entry). That subtle boundary difference affects prompt caching, exact token-biasing (`logit_bias`), and word-level heuristics when developers inspect raw token lists.

## 10. How would you compare token counts for a sentence, a number sequence and a code snippet?

**Answer**  
Encode all three samples with the exact same `Encoding` instance and inspect both token counts and characters-per-token ratio. That highlights why dense punctuation, identifiers, and digits tokenize much less efficiently than plain English prose.

```python
import tiktoken

encoding = tiktoken.get_encoding("cl100k_base")
samples = {
    "sentence": "The order shipped yesterday afternoon.",
    "numbers": "10485920384719203847",
    "code": "def add(a: int, b: int) -> int: return a + b",
}
counts = {
    name: (len(ids := encoding.encode(text)), round(len(text) / max(len(ids), 1), 2))
    for name, text in samples.items()
}
```

## 11. Why is a character limit an unreliable substitute for a token budget?

**Answer**  
Characters per token swing widely across content types: English prose averages ~4 characters/token, whereas code, JSON punctuation, UUIDs, and non-Latin scripts (such as Hindi, Japanese, or emoji) can drop to 1–2 characters/token or fewer. A 4,000-character limit can therefore hold ~1,000 English tokens or ~3,000+ tokens of dense JSON, unexpectedly overflowing context or blowing up cost.

## 12. How do you calculate the available response budget if the context limit is 8,000 tokens and input uses 6,300?

**Answer**  
Subtract input tokens from the total context window: 8,000 − 6,300 = 1,700 tokens maximum for the reply. In practice, reserve extra headroom (typically 50–200 tokens) for chat message framing tokens, role markers, tool schemas, or tokenizer mismatch—so cap `max_tokens` below 1,700 (and check any model-specific output-token ceiling, which can be smaller than remaining context).

## 13. What information does the model use to decide which token to generate next?

**Answer**  
It combines its frozen learned parameters (weights encoding language patterns and world knowledge) with the full active context window to compute a raw logit for every vocabulary token. Softmax converts those logits into probabilities, and decoding settings—temperature, top-p, stop sequences, or penalties—determine which token is actually emitted next.

## 14. What does self-attention allow a model to learn?

**Answer**  
Self-attention lets every token dynamically weight and pull information from every earlier (or, in bidirectional encoders, surrounding) token in the sequence regardless of distance. That solves long-range dependencies—like linking `"it"` back to `"the invoice"` three paragraphs earlier—better than sequential RNN bottlenecks. The tradeoff is compute and memory scaling quadratically (`O(n²)`) with context length in standard attention.

## 15. Why does token order need to be represented?

**Answer**  
Self-attention by itself is permutation-equivariant: it treats the input like an unordered bag of tokens. Positional encodings (such as RoPE or sinusoidal embeddings) inject sequence order so the model distinguishes `"dog bites man"` from `"man bites dog"`, tracks nested code blocks, and knows which user turn came last.

## 16. How do temperature and top-p sampling influence generation?

**Answer**  
Temperature rescales logits before softmax: lower values (→ 0) sharpen the distribution around the top token for deterministic outputs, while higher values flatten it for variety. Top-p (nucleus sampling) truncates sampling to the smallest token set whose cumulative probability reaches `p` (e.g., `0.9`), pruning unlikely tail tokens. Tune one at a time—changing both together makes behavior harder to reason about.

## 17. Why can low temperature still produce incorrect answers?

**Answer**  
Low temperature makes the model more deterministic, not more truthful: it simply repeats the highest-probability continuation given the prompt and training data. If the prompt lacks evidence or the model learned a common misconception, greedy decoding confidently emits the exact same fluent mistake every time. Reducing hallucinations requires grounding (retrieval, tools, verification), not just `temperature=0`.

## 18. What determines the end of a generated response?

**Answer**  
Generation stops on whichever condition fires first: the model emits its special end-of-sequence token, hits a configured `stop` sequence, reaches `max_tokens` (truncation), or is cancelled by a timeout or client disconnect. Always inspect `finish_reason` (`"stop"` vs `"length"`): silently accepting `"length"` truncates JSON mid-object or drops crucial caveats at the end of a reply.

## 19. Why can a model answer fluently even when it lacks the relevant facts?

**Answer**  
Training optimizes next-token prediction across vast text, rewarding grammatical fluency and plausible style—not abstention when knowledge is missing. When evidence is absent, the model smoothly interpolates statistically likely phrasing, inventing dates, URLs, or policies with identical confidence. Mitigate this with retrieval grounding, explicit `"unknown"` options, citation checks, and verification rules in code.

## 20. Why does a chat model need earlier messages supplied again in a stateless API call?

**Answer**  
A stateless completion endpoint keeps no memory between HTTP requests; each call runs a fresh forward pass over only the `messages` array sent in that payload. Sending just the latest follow-up erases all prior context and referents. To maintain continuity, your application stores conversation history and resends it (often trimmed or summarized to fit the budget) on every turn.

## 21. How would you handle a document longer than the available context?

**Answer**  
Chunk the document along natural boundaries (headings, paragraphs, or code functions) with small overlaps so facts aren't split mid-sentence. For question answering, retrieve only the top-k relevant chunks (RAG); for whole-document synthesis, use map-reduce or hierarchical summarization while preserving source IDs. Avoid naive truncation, which silently discards late conclusions or legal caveats.

## 22. Why might a model ignore evidence buried in a long prompt?

**Answer**  
Irrelevant filler competes for attention weight, and many models exhibit the "lost in the middle" effect—attending more strongly to the beginning and end of long contexts than the middle. Placing key retrieved passages clearly separated, ordered by relevance, and trimmed of noise measurably improves grounding. Bigger context windows do not automatically eliminate retrieval precision issues.

## 23. How do input length and output length affect cost?

**Answer**  
Total call cost equals (`input_tokens × input_rate`) + (`output_tokens × output_rate`), summed across all attempts including retries. Output tokens are usually priced several times higher than input tokens because autoregressive decoding is sequential and compute-bound per token. Long conversation histories, verbose few-shot prompts, and unconstrained rambling replies (or hidden reasoning tokens) therefore dominate production spend.

## 24. When should an application use a deterministic rule instead of a language model?

**Answer**  
Use deterministic code whenever inputs are structured and rules must be exact, repeatable, auditable, or zero-latency—arithmetic totals, authorization checks, regex ID validation, schema bounds, date calculations, and fixed routing thresholds. LLMs excel at ambiguous unstructured text but can make subtle math or policy errors. A strong production design lets the LLM parse intent while code enforces business logic.
