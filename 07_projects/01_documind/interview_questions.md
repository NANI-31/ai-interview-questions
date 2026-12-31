1. What problem does DocuMind solve for an organization handling many documents?
2. How would you demonstrate the main user journey in two minutes?
3. Which parts of the application did you personally implement?
4. What made a multi-tenant design necessary?
5. How do React, FastAPI, Cloudflare R2 and MongoDB Atlas interact during an upload?
6. Where do you establish the active `organizationId` for an authenticated request?
7. How is a user's organization membership checked when a token is refreshed?
8. How do the admin, reviewer and member roles differ in your application?
9. Which operations generate audit entries and what does each entry contain?
10. How would you verify that a citation link cannot reveal another organization's file?
11. How do you handle two departments uploading identical documents?
12. What happens when metadata is written but the R2 upload fails?
13. How does the ingestion process differ between PDF and DOCX files?
14. How do you handle pages with no extractable text?
15. How do you map a passage back to the correct location after splitting?
16. What text representation and labels did you use for logistic document classification?
17. How did you evaluate classification mistakes independently of retrieval errors?
18. What does the document class change about the downstream workflow?
19. How did you obtain the 384-dimensional vectors mentioned in the résumé?
20. How did you verify that stored and query vectors have matching dimensions?
21. Why did you choose Atlas Vector Search for this application?
22. Which metadata filters apply before ranking results?
23. How did you choose the number of candidates passed to MMR?
24. What evidence led you to choose an MMR weight of 0.65?
25. What does the 0.20 refusal cutoff refer to and which direction indicates a weaker match?
26. How does the system handle a strong match that still fails to answer the question?
27. What does the document evidence wrapper do and what checks happen outside the model?
28. How do you prevent a generated page reference from pointing to a page that was never retrieved?
29. How does the React interface connect a streamed citation to a page jump?
30. What does the user see if the stream ends halfway through a citation?
31. How do Instructor and Pydantic handle clauses with missing or ambiguous terms?
32. How does the comparison endpoint identify additions, deletions and wording changes?
33. How do you compare similar clauses that appear in different sections of two files?
34. How did you select the 20 evaluation questions and label relevant pages?
35. How would you reconstruct Recall@3 of 0.9667 from individual relevance judgments?
36. How did you compute the reported MRR of 0.9000?
37. What does 100% page coverage mean in your evaluation and what does it leave unmeasured?
38. How could page coverage be perfect while Recall@3 remains below one?
39. Which settings were tuned on the same examples used to report results?
40. What additional cases would make the evaluation more representative?
41. How would you investigate a correct quotation attached to the wrong page?
42. How would you remove an obsolete document from storage, search and cached answers?
43. Which stage would you profile first if indexing time doubled?
44. What would you change before onboarding organizations with much larger document collections?
