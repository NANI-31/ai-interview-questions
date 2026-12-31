1. Why might a chain need an output parser?
2. What does `StrOutputParser()` return when it follows a chat model?
3. How would you use a string parser for a one-sentence summary?
4. Why does a string parser alone fail to enforce a ticket schema?
5. How would you construct `PydanticOutputParser(pydantic_object=SupportTicket)`?
6. What does `get_format_instructions()` provide to the prompt?
7. How would you connect a chat prompt, an LLM and a Pydantic parser using LCEL?
8. How would you check the type and fields of the parsed result?
9. What happens if a parsed review is missing a required rating?
10. What would you do if a model wraps JSON in a Markdown fence?
11. How should a parser handle a required number returned as free text?
12. How would you distinguish a model refusal from invalid output?
13. When should a parsing error trigger a retry?
14. How would you compare the model's raw output with the parsed result to locate an error?
15. How would you build a list of valid `ReviewInsight` records while keeping track of failed input rows?
