1. What does LangChain Expression Language let you express with the pipe operator?
2. What happens at each stage of `prompt | llm | parser`?
3. What is the difference between creating a chain and calling `chain.invoke(...)`?
4. How do input dictionary keys relate to variables in a template?
5. How would you invoke a template with both a topic and an audience variable?
6. If a second chain expects a string under the key `summary`, how would you pass it the output of `prompt | llm | StrOutputParser()`?
7. How would you build a chain that returns only the category of a support request?
8. How would you inspect a formatted prompt before asking the model to process it?
9. How would you use one chain to generate a story premise and another to write its opening line?
10. How would a plain Python wrapper pass the first chain's string into the second chain's input dictionary?
11. How would you keep the original customer message available while summarizing extracted ticket fields?
12. How would you use a loop to run a chain on several reviews and collect the outputs in a list?
13. How would you handle an invalid result from the first step before invoking the next chain?
14. How would you pass an original question and retrieved context to the same prompt?
15. How would you inspect the intermediate value that caused a missing-key error?
16. How would you return both the structured ticket and its one-sentence summary from a two-step function?
