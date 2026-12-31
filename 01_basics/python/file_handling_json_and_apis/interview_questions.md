1. How does a relative file path depend on the working directory?
2. When would you choose read, write or append mode in `open()`?
3. What happens to an existing file when it is opened in write mode?
4. How does `with open(...)` affect file closing when reading fails?
5. How do `read()`, `readline()` and `readlines()` differ?
6. Why can a second call to `read()` on the same open file return an empty string?
7. How would you count nonblank lines without storing the whole file in a list?
8. What happens to spaces and newline characters when you call `strip()`?
9. How do `write()` and `writelines()` handle line separators?
10. How would you append a new sales record on a separate line?
11. How would you create a `pathlib.Path` for a file named `orders.json` under a data directory?
12. What does `mkdir(exist_ok=True)` do when the directory already exists?
13. What do you still need to check if `Path.exists()` returns true?
14. What is the difference between a JSON string and a Python dictionary?
15. How do JSON null, true and arrays appear after parsing in Python?
16. When would you use `json.load` rather than `json.loads`?
17. What distinguishes `json.dump` from `json.dumps`?
18. How would you save a list of product dictionaries as readable JSON and load it again?
19. What happens when you try to serialize a Python set as JSON?
20. How would you extract the second customer name from `{"customers":[{"name":"Asha"},{"name":"Ravi"}]}` after parsing it?
21. How would you handle a response that contains invalid JSON?
22. What is the purpose of `timeout=10` in `requests.get(url, timeout=10)`?
23. What is the difference between `response.text` and `response.json()`?
24. Which checks would you make before processing a response with `status_code` 200?
25. What would you check first after receiving a 401 response?
26. How would you handle a missing field in an otherwise valid API response?
27. Why should an API key stay out of Python source files?
28. How do `load_dotenv()` and `os.environ.get()` work together?
29. How does `os.getenv("REGION", "IN")` behave if REGION is absent?
30. How would you write a function that downloads a JSON list, checks the response and saves only records with a nonempty ID?
