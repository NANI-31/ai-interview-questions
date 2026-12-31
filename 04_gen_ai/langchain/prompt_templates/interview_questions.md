1. What is a prompt template responsible for?
2. How would you create a `PromptTemplate.from_template` containing placeholders for product and language?
3. What does `template.format(...)` produce before a model is called?
4. How does `ChatPromptTemplate.from_messages` differ from a plain text template?
5. How would you define separate system instructions and user input with a chat template?
6. How would you inspect the role and content of each entry returned by `format_messages`?
7. How would you identify the variables needed to render a template?
8. What happens if a required input is missing?
9. How would you include literal JSON braces in a format-style template?
10. How would you use `.partial(...)` to fix a language while leaving the review text open?
11. How would you insert `parser.get_format_instructions()` once instead of passing it on every invocation?
12. What values must still be supplied after binding a template variable with `partial`?
13. How would you design a prompt that accepts a question and several retrieved passages?
14. How would you represent optional context when retrieval returns no passages?
15. How would you keep examples consistent with a changing output schema?
16. How would you test a template with multiline input and special characters?
17. How would you reuse a template across a list of FAQ questions without changing its instructions?
