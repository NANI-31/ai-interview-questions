1. What is a guardrail in a model-assisted application?
2. How do input checks differ from output checks?
3. Which rules can be enforced without a language model?
4. Why is a prompt instruction insufficient for an authorization decision?
5. How would you write an `input_guardrail()` function using a short list of blocked phrases?
6. Why would you normalize case and whitespace before testing for a phrase?
7. How could a simple substring check reject an ordinary support message?
8. Where should you check an input so a blocked request never reaches a tool?
9. How would you design `redact_pii()` to replace email addresses and phone numbers in sample text using a regular expression?
10. How would you use `re.sub` to replace every match with the same placeholder?
11. What should happen when a message contains no personal details?
12. How would you check that a masked message keeps the meaning of the original customer request?
13. How would you handle an unsupported policy question when retrieval returns no relevant context?
14. How would you check that an answer cites an allowed source?
15. How would you prevent an unsupported promise from reaching a customer?
16. What are the costs of unnecessary refusals?
17. How would you test that a forbidden action never reaches its handler?
18. How would you audit a blocked action without recording private input?
