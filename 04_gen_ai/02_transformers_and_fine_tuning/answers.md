# Transformers and Fine-Tuning — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is a Transformer in plain English, and why did it revolutionize AI and NLP?

**Answer**  
A Transformer is a neural network architecture that reads all words in a sentence together and learns which words relate most strongly to each other. Earlier models read one word at a time and struggled with long passages. Because Transformers process text in parallel, they train much faster on modern GPUs and power today's chatbots, translators, and code assistants.

## 2. What is self-attention in simple words, using an everyday sentence example?

**Answer**  
Self-attention lets each word look at every other word in the sentence and assign importance weights to understand context. Take "The animal didn't cross the street because it was too tired." Self-attention helps the model link "it" strongly back to "animal" rather than "street," because animals get tired while streets do not.

## 3. What does a Large Language Model (LLM) actually do when it generates a reply word by word?

**Answer**  
At its core, an LLM is a next-token prediction engine. Given your prompt and everything it has written so far, it calculates a probability score for every token in its vocabulary and picks one to append. Then it repeats that loop over and over—using each newly generated token as input—until it outputs a stop token.

## 4. What is a token versus a word in an LLM, and roughly how many words is 100 tokens?

**Answer**  
A word is a full English term, while a token is the smaller chunk of text an LLM actually reads—usually a common word, part of a longer word, or punctuation. For example, "unbelievable" may split into "un," "believ," and "able." As a rule of thumb in English, 100 tokens is roughly 75 words.

## 5. What is a context window, and what happens when a conversation exceeds it?

**Answer**  
A context window is the maximum number of tokens an LLM can see at once, combining your instructions, conversation history, attached documents, and its reply. Think of it as the model's short-term working memory. Once a chat exceeds that limit, older messages get dropped or summarized, or the API rejects the request with a length error.

## 6. What is the difference between pre-training and fine-tuning an LLM?

**Answer**  
Pre-training teaches a base model general language skills by having it predict the next token across massive amounts of text, which costs millions of dollars and takes weeks. Fine-tuning starts from that already smart model and trains it briefly on a much smaller, targeted dataset—teaching it to follow chat instructions, adopt a brand voice, or handle a specific task.

## 7. What is fine-tuning in simple terms, and what are two simple real-world examples of when you would do it?

**Answer**  
Fine-tuning is giving an already-trained LLM focused practice on your own examples so it consistently behaves the way you want. Two simple real-world examples are training a customer-support bot to always reply in your company's polite tone and policy format, or teaching a smaller model to convert messy medical notes into a strict JSON summary.

## 8. What is the difference between an open-weights model (like Llama or Mistral) and a closed API model (like GPT-4o or Claude)?

**Answer**  
An open-weights model lets you download its trained parameters and run, customize, or fine-tune it on your own servers, giving full privacy and control—though you manage the GPUs. A closed API model keeps its weights private on the provider's servers; you simply send prompts over HTTP and pay per token, trading custom control for convenience and top frontier capability.

## 9. What is a hallucination in an LLM, and can you give a simple everyday example?

**Answer**  
A hallucination is when an LLM confidently states something that sounds believable and fluent but is actually false or completely made up. For example, you might ask for a beginner book recommendation with its ISBN, and the model invents a realistic-sounding author, title, and ten-digit number that do not exist because it predicts plausible patterns rather than checking facts.

## 10. What does "temperature = 0" versus "temperature = 1" mean in plain English?

**Answer**  
Temperature controls how predictable or creative an LLM's word choices are. At `temperature = 0`, the model plays it completely safe and picks the single highest-probability next token, making answers consistent and ideal for extraction or coding. At `temperature = 1`, it samples more freely from lower-probability options, giving livelier, more varied wording for brainstorming or creative writing.

## 11. How does scaled dot-product self-attention work using Q, K, and V, and why do we divide by `√dₖ`?

**Answer**  
Each token projects into a query (Q), key (K), and value (V) vector. Attention scores measure similarity via `Q Kᵀ`, normalize with softmax to form weights, and sum V vectors: `softmax((Q Kᵀ) ÷ √dₖ) V`. Dividing by `√dₖ` keeps dot-product variance near `1` as head dimension grows, preventing saturated softmax gradients and vanishing updates during training.

```python
import math

def scaled_dot_product(q: list[float], k: list[float]) -> float:
    dot = sum(a * b for a, b in zip(q, k))
    return dot / math.sqrt(len(q))
```

## 12. Why do transformers use multi-head attention instead of a single large attention head?

**Answer**  
A single attention head averages all relationships into one weighted distribution, so strong syntactic links can drown out subtle coreference or semantic clues. Multi-head attention projects Q, K, and V into several smaller subspaces in parallel, letting distinct heads track grammar, distant entity references, or positional offsets simultaneously. Their outputs are concatenated and projected back to the model dimension.

## 13. Why do transformers need positional encoding, and why is RoPE (Rotary Position Embedding) preferred in modern LLMs?

**Answer**  
Self-attention is permutation-equivariant: without positional signals, shuffling input words yields identical pairwise scores. Early sinusoidal or learned absolute embeddings stamp fixed indices onto tokens, hurting extrapolation past training length. RoPE rotates query and key vectors by position-dependent angles so their dot product depends solely on relative distance, giving strong long-context generalization and clean KV-cache compatibility.

## 14. How do encoder-only, decoder-only, and encoder-decoder transformer architectures differ in attention masks and ideal use cases?

**Answer**  
Encoder-only models (such as BERT) use bidirectional attention, letting every token see the full sequence—ideal for classification, embeddings, and NER. Decoder-only models (such as GPT and Llama) apply a causal mask blocking future tokens, optimizing autoregressive generation and unified prompting. Encoder-decoder models (such as T5) pair bidirectional encoding with causal decoding, excelling at structured translation or summarization tasks.

## 15. How does Byte Pair Encoding (BPE) tokenization work, and how does it affect API cost, context capacity, and arithmetic bugs?

**Answer**  
BPE starts from bytes or characters and iteratively merges the most frequent adjacent pairs into a fixed subword vocabulary. Common words become single tokens, while rare terms, non-English text, and formatted JSON split into many pieces—inflating API cost and consuming context faster. Arbitrary digit splits (like `12345` → `123` + `45`) also obscure place value, causing fragile arithmetic and character-counting bugs.

## 16. What determines an LLM's effective context window, and why does accuracy degrade in the middle of long prompts?

**Answer**  
Maximum context length is bounded by positional encoding range, training sequence distribution, and GPU memory for the KV cache. Effective context is often shorter than the advertised limit because attention dilutes across tens of thousands of tokens, producing a U-shaped recall curve that favors prompt beginnings and endings. Mitigate by pruning noise and placing critical instructions or evidence at the edges.

## 17. How do `temperature`, `top_p`, `top_k`, and `frequency_penalty` control decoding behavior?

**Answer**  
`temperature` rescales logits before softmax—lower values sharpen high-probability tokens for deterministic extraction, while higher values raise randomness. `top_k` retains only the `k` likeliest tokens, and nucleus `top_p` keeps the smallest set whose cumulative probability reaches `p`. `frequency_penalty` subtracts a penalty proportional to each token's repeat count, curbing loops without completely banning necessary terms like JSON keys.

```python
import math

def softmax_with_temperature(logits: list[float], temperature: float = 0.7) -> list[float]:
    scaled = [x / max(temperature, 1e-6) for x in logits]
    m = max(scaled)
    exps = [math.exp(x - m) for x in scaled]
    total = sum(exps)
    return [e / total for e in exps]
```

## 18. What happens during the prefill phase versus the decode phase, and how does a KV cache reduce latency?

**Answer**  
Prefill processes the entire input prompt in parallel, saturating GPU compute to populate keys and values for every layer and driving time-to-first-token (TTFT). Decode generates one output token per step sequentially, which is memory-bandwidth bound. A KV cache stores past keys and values so each decode step computes attention for only the newest token instead of recomputing the whole prefix.

## 19. Why do autoregressive LLMs inherently hallucinate, and which decoding, prompting, or system-level controls reduce it?

**Answer**  
Autoregressive models maximize next-token plausibility rather than factual truth, and standard training rewards confident fluent guesses even when evidence is missing. Lowering `temperature` reduces random drift but cannot fix missing knowledge. Combine system-level controls instead: ground answers via RAG, permit explicit abstention, constrain outputs to JSON schemas, verify claims against sources, and run alignment training against ungrounded answers.

## 20. When should you choose prompt engineering, RAG, or fine-tuning for a production LLM problem?

**Answer**  
Start with prompt engineering and few-shot examples—fastest to iterate and zero training cost. Add RAG when answers depend on private, changing, or citable knowledge that must be updated without retraining. Choose fine-tuning to lock in specialized tone, strict output formats, domain jargon, or cheaper smaller-model latency when prompting plateaus. Production systems commonly combine RAG for facts with fine-tuning for behavior.

## 21. How do full fine-tuning, LoRA, and QLoRA differ in trainable parameters, GPU memory, and task suitability?

**Answer**  
Full fine-tuning updates every weight, delivering maximum capacity for major domain shifts but requiring large VRAM for weights, gradients, and optimizer states. LoRA freezes the base model and trains tiny low-rank adapter matrices (`ΔW = (α ÷ r) × B A`), slashing trainable parameters and checkpoint size. QLoRA adds 4-bit NF4 base quantization plus paged optimizers, fitting large-model tuning onto a single GPU.

```python
def lora_delta(x: list[float], a: list[list[float]], b: list[list[float]], alpha: float, r: int) -> list[float]:
    hidden = [sum(row[j] * x[j] for j in range(len(x))) for row in a]
    scale = alpha / r
    return [scale * sum(row[i] * hidden[i] for i in range(r)) for row in b]
```

## 22. How do you choose LoRA rank `r`, scaling factor `α`, and target modules for a fine-tuning run?

**Answer**  
Start with `r = 8` or `16` for style, formatting, or narrow tasks, and increase to `32`–`64` when learning richer domain patterns or reasoning behaviors. Set `α` around `r` to `2 × r` so the update scale (`α ÷ r`) stays balanced without destabilizing weights. Target all attention and MLP linear layers (`q, k, v, o, gate, up, down`) rather than only `q` and `v`.

## 23. What is catastrophic forgetting during fine-tuning, and how do you prevent it?

**Answer**  
Catastrophic forgetting happens when aggressive updates overwrite pretrained general knowledge and reasoning while memorizing narrow task data. Prevent it with lower learning rates, fewer epochs, early stopping on validation loss, and mixing a replay buffer (5%–15%) of general instruction examples into training. Parameter-efficient methods like LoRA also constrain weight drift and let you dial back adapter strength at inference.

## 24. How do supervised fine-tuning (SFT), instruction tuning, RLHF, and DPO differ in training signal and alignment goals?

**Answer**  
SFT trains on curated input-output pairs via cross-entropy to teach desired content or schemas; instruction tuning is broad multi-task SFT so models follow arbitrary user prompts. RLHF fits a reward model on human preferences and optimizes the policy with PPO for helpful, safe answers. DPO skips the separate reward model and RL loop, directly widening log-probability margin between chosen and rejected pairs.

## 25. How do FP16, INT8, and 4-bit NF4 quantization compare in memory footprint, speed, and quality loss?

**Answer**  
FP16 stores `2` bytes per parameter as the standard baseline with virtually no loss versus FP32. INT8 halves memory to `1` byte per parameter with minimal degradation on most workloads and strong tensor-core throughput. 4-bit NF4 uses normal-float bins matched to pretrained weight distributions (`≈ 0.5` bytes/param), enabling huge VRAM savings with slight quality drop—ideal for QLoRA or memory-bound serving.

```python
def approx_weight_gb(params_billions: float, bits_per_param: int) -> float:
    return round(params_billions * (bits_per_param / 8), 2)
```

## 26. What causes out-of-memory (OOM) errors during LLM fine-tuning, and which techniques reduce VRAM without changing the base model?

**Answer**  
Weights are often the smallest VRAM cost—optimizer states (AdamW stores two FP32 moments per trainable weight), gradients, and long-sequence activations dominate memory. Reduce VRAM using gradient checkpointing (recompute activations during backward), smaller micro-batches with gradient accumulation, mixed precision (BF16), 8-bit or paged optimizers, FlashAttention, and LoRA/QLoRA to shrink trainable parameters and optimizer footprint dramatically.

## 27. How do you evaluate a fine-tuned model before deployment without overfitting to training loss?

**Answer**  
Falling training loss only shows memorization. Split a clean, deduplicated held-out test set stratified by task type and compare the tuned model directly against the base model and prompted baseline. Measure task metrics (exact match, JSON validity, F1), blind LLM-judge or human win rate, safety refusals, and a general regression suite to catch forgetting alongside latency and token usage.

## 28. When should you merge LoRA adapter weights into the base model versus serving adapters dynamically?

**Answer**  
Merge LoRA weights (`W_merged = W + (α ÷ r) × B A`) when deploying a single static model to eliminate runtime adapter overhead and simplify quantized inference or export. Serve unmerged adapters dynamically when hosting many customer- or task-specific variants over one shared base model in GPU memory—trading a small latency cost for massive VRAM savings and instant hot-swapping.
