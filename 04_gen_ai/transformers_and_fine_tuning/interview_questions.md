1. What is a Transformer in plain English, and why did it revolutionize AI and NLP?
2. What is self-attention in simple words, using an everyday sentence example?
3. What does a Large Language Model (LLM) actually do when it generates a reply word by word?
4. What is a token versus a word in an LLM, and roughly how many words is 100 tokens?
5. What is a context window, and what happens when a conversation exceeds it?
6. What is the difference between pre-training and fine-tuning an LLM?
7. What is fine-tuning in simple terms, and what are two simple real-world examples of when you would do it?
8. What is the difference between an open-weights model (like Llama or Mistral) and a closed API model (like GPT-4o or Claude)?
9. What is a hallucination in an LLM, and can you give a simple everyday example?
10. What does "temperature = 0" versus "temperature = 1" mean in plain English?
11. How does scaled dot-product self-attention work using Q, K, and V, and why do we divide by `√dₖ`?
12. Why do transformers use multi-head attention instead of a single large attention head?
13. Why do transformers need positional encoding, and why is RoPE (Rotary Position Embedding) preferred in modern LLMs?
14. How do encoder-only, decoder-only, and encoder-decoder transformer architectures differ in attention masks and ideal use cases?
15. How does Byte Pair Encoding (BPE) tokenization work, and how does it affect API cost, context capacity, and arithmetic bugs?
16. What determines an LLM's effective context window, and why does accuracy degrade in the middle of long prompts?
17. How do `temperature`, `top_p`, `top_k`, and `frequency_penalty` control decoding behavior?
18. What happens during the prefill phase versus the decode phase, and how does a KV cache reduce latency?
19. Why do autoregressive LLMs inherently hallucinate, and which decoding, prompting, or system-level controls reduce it?
20. When should you choose prompt engineering, RAG, or fine-tuning for a production LLM problem?
21. How do full fine-tuning, LoRA, and QLoRA differ in trainable parameters, GPU memory, and task suitability?
22. How do you choose LoRA rank `r`, scaling factor `α`, and target modules for a fine-tuning run?
23. What is catastrophic forgetting during fine-tuning, and how do you prevent it?
24. How do supervised fine-tuning (SFT), instruction tuning, RLHF, and DPO differ in training signal and alignment goals?
25. How do FP16, INT8, and 4-bit NF4 quantization compare in memory footprint, speed, and quality loss?
26. What causes out-of-memory (OOM) errors during LLM fine-tuning, and which techniques reduce VRAM without changing the base model?
27. How do you evaluate a fine-tuned model before deployment without overfitting to training loss?
28. When should you merge LoRA adapter weights into the base model versus serving adapters dynamically?
