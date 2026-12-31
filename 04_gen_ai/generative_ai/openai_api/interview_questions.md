1. What does an application send to a text generation API?
2. How do input messages convey roles?
3. What do the system, user and assistant roles mean in a chat history?
4. How would you represent a two-turn conversation using a Python list of dictionaries?
5. What happens if the second request includes only a follow-up such as “What about the second one?”?
6. How would you initialize `OpenAI(base_url="https://openrouter.ai/api/v1", api_key=...)` with a key read from the environment?
7. What does the base URL determine independently of the model name?
8. What arguments would you supply to `client.chat.completions.create` for a simple classification task?
9. How would you access the first assistant reply using `response.choices[0].message.content`?
10. How does reading the SDK result differ from accessing nested keys in a Python dictionary returned by `response.json()`?
11. What would you do if the response has an empty list of choices?
12. How would you pass the assistant's previous reply into the next request without duplicating the history?
13. How would you read usage information to estimate cost?
14. How would you set output limits for a short classification task?
15. How would you distinguish an invalid request from a transient service error?
16. How would you test the integration without calling the live provider?
17. What should you record for troubleshooting without retaining user prompts?
18. How would you wrap a chat completion call in a reusable `ask_llm` function that returns only the reply text?
