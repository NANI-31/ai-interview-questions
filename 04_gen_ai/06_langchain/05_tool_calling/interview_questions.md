1. How does a tool call differ from a natural-language answer?
2. Who executes the requested operation?
3. How do a tool name, description and argument schema affect selection?
4. How would you distinguish two tools with similar descriptions?
5. How does the `@tool` decorator turn a Python function into a tool an agent can select?
6. Why does the function's docstring matter for tool selection?
7. How do argument names and type annotations help describe a tool's input?
8. How would you wrap a dictionary lookup as a `check_order_status` tool?
9. How should the order tool respond when the requested ID is absent?
10. How would you test `search_faq.invoke(...)` before connecting it to an agent?
11. How would you make a simple FAQ lookup insensitive to capitalization?
12. What should the FAQ tool return if several topics match equally well?
13. How would you implement a calculator tool limited to two numeric inputs and a fixed set of operations?
14. How would you handle division by zero in a calculator tool?
15. What information should a retrieval tool return along with a matching passage?
16. How do you pass a tool result back to a model?
17. What should happen when a requested tool is unavailable?
18. How would you measure tool selection errors separately from execution failures?
