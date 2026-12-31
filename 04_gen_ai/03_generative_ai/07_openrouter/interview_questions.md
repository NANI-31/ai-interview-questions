1. What role does OpenRouter play between an application and a model provider?
2. How do a model choice and a provider choice differ?
3. Why might a team use one interface for several models?
4. How would you read an OpenRouter API key using `os.environ.get` and stop early if it is missing?
5. Which HTTP method, endpoint and headers would you use for a chat completion with OpenRouter?
6. How would you construct the JSON payload for a `requests.post` call containing a model, messages and temperature?
7. What is the difference between the `json` argument to `requests.post` and the `response.json()` method?
8. How would you use `status_code` to distinguish a successful request from an authentication problem or rate limit?
9. Why would retrying an unchanged request with an invalid key be unhelpful?
10. How would you write an `extract_reply` function to handle missing choices or missing message content?
11. What should a bounded retry loop do after an HTTP 429 response?
12. If the wait is `2 ** attempt` seconds and attempt starts at zero, what are the first four delays?
13. Where would you place `time.sleep` so a successful call incurs no delay?
14. How would you stop after three attempts and report that no usable response arrived?
15. How would you keep a multi-turn conversation separate for two users in a notebook?
16. How would you classify five reviews using one reusable Python function and preserve their input order?
17. How would you verify that the selected model supports the required output format?
18. How would you compare two models on the same sample of support tickets?
19. What could explain a latency change with the same model name?
20. How would you detect an unexpected increase in cost per resolved ticket?
