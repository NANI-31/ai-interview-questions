1. What is observability in simple words, and why do we need it for AI apps?
2. What are logs, metrics, and traces in plain English, using a simple example?
3. What is a token in an LLM API call, and how do input tokens and output tokens affect your bill?
4. What is latency in an LLM app, and why does streaming make an app feel faster?
5. What is caching in simple terms, with one everyday example of caching an LLM answer?
6. What is a rate limit (`HTTP 429`) when calling an LLM API, and what is a simple retry?
7. What is a prompt regression (when tweaking a prompt accidentally breaks an earlier case)?
8. What is the Model Context Protocol (MCP) in plain English, using the "USB-C port for AI" analogy?
9. What is the difference between an MCP tool and an MCP resource in simple terms?
10. Why should you avoid logging raw user messages or API keys in plain-text AI app logs?
11. Why does LLM observability differ from traditional APM?
12. How are traces, spans, and sessions structured in an LLM application?
13. How do LangSmith and Langfuse compare, and what should you redact to avoid leaking PII?
14. How do TTFT, tokens per second, and end-to-end latency differ when monitoring LLM apps?
15. How do you track token usage and enforce cost budgets per user or tenant?
16. How does semantic caching differ from exact caching for LLM requests?
17. How do rate limiting, exponential backoff with jitter, and circuit breakers protect LLM calls?
18. How do you design model fallback routing between a primary model and cheaper or backup models?
19. How should you version prompts and run regression evaluations in CI?
20. How do you detect drift and silent quality degradation in a production LLM system?
21. What is the Model Context Protocol (MCP), and how does it improve on plain tool calling?
22. How do the host, client, and server roles interact in the MCP architecture?
23. What are the three core MCP primitives—tools, resources, and prompts—and when is each used?
24. When should you choose stdio versus Streamable HTTP as an MCP transport?
25. How do you secure MCP servers against unauthorized access and tool-description injection?
26. What fields belong in structured JSON logs for debugging multi-step agent runs?
27. How do you turn user feedback like thumbs up or down into a regression evaluation set?
28. Which production alert thresholds should you configure for an LLM service?
