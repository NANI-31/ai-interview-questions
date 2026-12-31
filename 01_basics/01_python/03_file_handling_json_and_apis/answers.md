# File Handling, JSON, and APIs — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does a relative file path depend on the working directory?

**Answer**  
A relative path like `"data/orders.json"` resolves against the process's current working directory (`Path.cwd()`), not the location of the Python script. Running `python src/job.py` from the repo root vs. inside `src/` resolves to two different paths and often causes `FileNotFoundError`. Anchor project paths to `Path(__file__).resolve().parent` (or pass explicit config paths) for reproducible runs.

## 2. When would you choose read, write or append mode in `open()`?

**Answer**  
Use `"r"` (the default) to read an existing file without modifying it, `"w"` to create a new file or completely overwrite an existing one, and `"a"` to preserve existing content and write exclusively at the end (e.g., logs). Add `"x"` for exclusive creation that fails if the file already exists, `"b"` for binary data (images, parquet), and always pass `encoding="utf-8"` for text files.

## 3. What happens to an existing file when it is opened in write mode?

**Answer**  
The moment `open(path, "w")` succeeds, the operating system immediately truncates the file to zero bytes—even before a single `.write()` call executes and even if an exception aborts your code later. To prevent data loss during crashes, write to a temporary file in the same directory and atomically replace the target with `os.replace(tmp, path)`.

## 4. How does `with open(...)` affect file closing when reading fails?

**Answer**  
The `with` statement uses the file object's context-manager protocol (`__enter__`/`__exit__`) to guarantee `.close()` runs whenever the block exits—whether normally, via `return`, or on an unhandled exception. This flushes buffered writes and prevents leaking OS file descriptors under load, unlike manual `f = open(...)` followed by `f.close()` which gets skipped if reading raises mid-block.

## 5. How do `read()`, `readline()` and `readlines()` differ?

**Answer**  
`read(size=-1)` returns the entire remaining content as one `str` (or up to `size` characters), `readline()` returns just the next line (including its trailing `\n`, or `""` at EOF), and `readlines()` returns a `list[str]` of all remaining lines. For large files, avoid `read()`/`readlines()` because they load everything into RAM; iterate `for line in f:` directly to stream in `O(1)` memory.

## 6. Why can a second call to `read()` on the same open file return an empty string?

**Answer**  
File objects behave like stateful streams with an internal cursor; the first `f.read()` advances that cursor all the way to EOF, so a second `f.read()` has zero bytes left to read and returns `""` without raising an error. Call `f.seek(0)` to rewind a seekable file (or save the string in a variable instead of rereading).

## 7. How would you count nonblank lines without storing the whole file in a list?

**Answer**  
Stream the file line by line inside a generator expression passed to `sum()`, using `encoding="utf-8"` so it runs in `O(1)` memory even on multi-gigabyte logs.

```python
def count_nonblank_lines(path: str) -> int:
    with open(path, encoding="utf-8") as f:
        return sum(1 for line in f if line.strip())
```

## 8. What happens to spaces and newline characters when you call `strip()`?

**Answer**  
`str.strip()` removes all leading and trailing whitespace characters—including spaces, tabs (`\t`), carriage returns (`\r`), and newlines (`\n`)—while leaving internal spaces completely untouched. Use `rstrip("\r\n")` instead if leading indentation or trailing spaces carry meaning in your file format. Remember strings are immutable, so `.strip()` returns a new string rather than modifying in place.

## 9. How do `write()` and `writelines()` handle line separators?

**Answer**  
Neither `f.write(s)` nor `f.writelines(lines)` inserts newline characters automatically—`writelines()` simply concatenates each string verbatim, despite its misleading name. Always include `\n` explicitly (e.g., `f.write(f"{row}\n")`), and remember `open(..., newline="\n")` if you need consistent Unix line endings across Windows and Linux.

## 10. How would you append a new sales record on a separate line?

**Answer**  
Open in `"a"` mode with `encoding="utf-8"`, and—if appending to an existing file that might lack a trailing newline—check or write `record + "\n"` cleanly (for structured records, prefer CSV or JSONL over ad-hoc strings).

```python
def append_record(path: str, record: str) -> None:
    needs_newline = False
    try:
        with open(path, "rb") as check:
            check.seek(0, 2)
            if check.tell() > 0:
                check.seek(-1, 2)
                needs_newline = check.read(1) != b"\n"
    except FileNotFoundError:
        pass

    with open(path, "a", encoding="utf-8") as f:
        if needs_newline:
            f.write("\n")
        f.write(record + "\n")
```

## 11. How would you create a `pathlib.Path` for a file named `orders.json` under a data directory?

**Answer**  
Join path segments with `Path`'s `/` operator so separators stay cross-platform across Windows, macOS, and Linux instead of hand-concatenating slashes.

```python
from pathlib import Path

orders_path = Path("data") / "orders.json"
```

## 12. What does `mkdir(exist_ok=True)` do when the directory already exists?

**Answer**  
`mkdir(exist_ok=True)` succeeds silently instead of raising `FileExistsError` when the target already exists *as a directory*. However, it still raises `FileExistsError` if a regular file occupies that exact path, and it fails with `FileNotFoundError` if parent directories are missing—pass `parents=True` too (`path.mkdir(parents=True, exist_ok=True)`) to create the whole chain idempotently.

## 13. What do you still need to check if `Path.exists()` returns true?

**Answer**  
`Path.exists()` only tells you *some* filesystem entry existed at that instant (following symlinks). You must still confirm its type (`is_file()` vs. `is_dir()`) and handle OS exceptions (`PermissionError`, `IsADirectoryError`, or race conditions where the file is removed right after checking—TOCTOU). In Python, EAFP (`try`/`except FileNotFoundError`) is safer and cleaner than check-then-open.

## 14. What is the difference between a JSON string and a Python dictionary?

**Answer**  
A JSON string is serialized UTF-8 text following a language-agnostic syntax (double-quoted keys, no trailing commas), suitable for disk storage and HTTP payloads. A Python `dict` is an in-memory hash table supporting richer types JSON cannot natively encode—such as `datetime`, `Decimal`, `set`, `bytes`, tuple keys, or custom objects. Convert between them via `json.loads()` and `json.dumps()`.

## 15. How do JSON null, true and arrays appear after parsing in Python?

**Answer**  
`json.loads()` maps JSON `null` → `None`, `true` → `True`, `false` → `False`, arrays `[...]` → `list`, objects `{...}` → `dict`, strings → `str`, and numbers → `int` or `float`. Watch out for `NaN`/`Infinity` extensions (non-standard JSON accepted by Python's parser by default unless you pass `parse_constant` or `allow_nan=False` when dumping).

## 16. When would you use `json.load` rather than `json.loads`?

**Answer**  
Use `json.load(fp)` when reading directly from a file-like object (`with open(...) as f: data = json.load(f)`), avoiding an extra manual `f.read()` step. Use `json.loads(text)` (think "load **s**tring") when you already have JSON in memory as a `str` or `bytes`, such as an HTTP response body or message-queue payload.

## 17. What distinguishes `json.dump` from `json.dumps`?

**Answer**  
`json.dump(obj, fp)` serializes directly into an open text file-like stream and returns `None`, whereas `json.dumps(obj)` (think "dump **s**tring") returns the serialized JSON text as a `str`—useful for logging, caching, or sending in HTTP request bodies. Both accept formatting options like `indent=2`, `ensure_ascii=False`, and `default=...` for custom types.

## 18. How would you save a list of product dictionaries as readable JSON and load it again?

**Answer**  
Write UTF-8 formatted JSON with `indent=2` and `ensure_ascii=False` (preserving Unicode product names) after ensuring the parent directory exists, then reopen with the same encoding to read it back.

```python
import json
from pathlib import Path

def roundtrip_products(path: Path, products: list[dict]) -> list[dict]:
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("w", encoding="utf-8") as f:
        json.dump(products, f, indent=2, ensure_ascii=False)
    with path.open("r", encoding="utf-8") as f:
        return json.load(f)
```

## 19. What happens when you try to serialize a Python set as JSON?

**Answer**  
Python's default JSON encoder raises `TypeError: Object of type set is not JSON serializable`, because JSON has no native set type. Fix it by converting explicitly to a `list` (or `sorted(s)` for deterministic output) or supplying a `default` handler (`json.dumps(obj, default=lambda x: sorted(x) if isinstance(x, set) else TypeError(...))`).

## 20. How would you extract the second customer name from `{"customers":[{"name":"Asha"},{"name":"Ravi"}]}` after parsing it?

**Answer**  
Parse with `json.loads()`, then index into the `"customers"` list at position `1` (zero-based) and access `"name"`—guarding with `.get()` and a length check if API payloads might return fewer than two records.

```python
import json

payload = '{"customers":[{"name":"Asha"},{"name":"Ravi"}]}'
data = json.loads(payload)
customers = data.get("customers", [])
second_name = customers[1].get("name") if len(customers) > 1 else None  # "Ravi"
```

## 21. How would you handle a response that contains invalid JSON?

**Answer**  
Catch `json.JSONDecodeError` (or `requests.exceptions.JSONDecodeError`), log the HTTP status code, `Content-Type` header, and a truncated snippet of `response.text` (HTML error pages from proxies/CDNs are the most common cause), and retry only on transient `5xx` or gateway errors rather than malformed `200`/`4xx` payloads.

```python
import requests

def parse_json_safely(resp: requests.Response) -> dict | list:
    try:
        return resp.json()
    except requests.exceptions.JSONDecodeError as exc:
        ctype = resp.headers.get("Content-Type", "")
        snippet = resp.text[:200]
        raise ValueError(f"Invalid JSON (status={resp.status_code}, type={ctype}): {snippet!r}") from exc
```

## 22. What is the purpose of `timeout=10` in `requests.get(url, timeout=10)`?

**Answer**  
`timeout=10` sets a 10-second limit on waiting to establish the TCP connection and waiting between consecutive bytes read from the server—preventing threads from hanging forever on stalled endpoints. Crucially, it is **not** a total wall-clock deadline for downloading the entire response (a slow trickle server resets the read timer per chunk). You can also split timeouts via `timeout=(3.05, 10)`.

## 23. What is the difference between `response.text` and `response.json()`?

**Answer**  
`response.text` decodes raw bytes into a plain `str` using the response's detected encoding (or HTTP header charset), never validating JSON structure. `response.json()` parses that body into Python dicts, lists, and primitives, raising `JSONDecodeError` on empty bodies (like `204 No Content`), HTML error pages, or malformed JSON. Use `.text` for logging errors and `.json()` for structured payloads.

## 24. Which checks would you make before processing a response with `status_code` 200?

**Answer**  
Even on HTTP `200 OK`, verify the `Content-Type` includes `application/json`, parse the body inside `try`/`except`, check for application-level error fields (some GraphQL/legacy APIs return `200` with `{"error": ...}`), and validate expected top-level type, required keys, and non-empty payloads before downstream code consumes them.

## 25. What would you check first after receiving a 401 response?

**Answer**  
A `401 Unauthorized` means authentication failed (distinct from `403 Forbidden`, which means authenticated but lacking permission). Check that the credential/API key is actually loaded (not `None` or empty), unexpired/not revoked, matches the target environment (staging vs. prod), and uses the exact header/scheme the API expects (e.g., `Authorization: Bearer <token>` vs. `X-API-Key`).

## 26. How would you handle a missing field in an otherwise valid API response?

**Answer**  
Treat optional and mandatory fields differently: read optional fields with `.get(key, default)` (using `None` if absence differs from `0` or `""`), and explicitly raise a descriptive schema-validation error (or dead-letter the record) when a mandatory field is missing so silent corruption doesn't propagate downstream.

## 27. Why should an API key stay out of Python source files?

**Answer**  
Hardcoded secrets persist forever in Git commit history, forks, CI logs, and shared zips—even after you delete them in a later commit—allowing automated scanners to hijack accounts within minutes. Load secrets at runtime from environment variables or a secret manager, add `.env` to `.gitignore`, and rotate any key immediately if accidentally committed.

## 28. How do `load_dotenv()` and `os.environ.get()` work together?

**Answer**  
`load_dotenv()` (from `python-dotenv`) parses key-value pairs from a local `.env` file into `os.environ` without overwriting variables already set in the shell/CI environment by default (`override=False`). Application code then calls `os.environ.get("API_KEY")` uniformly in both local development and production containers—no `.env` file needed in deployment.

## 29. How does `os.getenv("REGION", "IN")` behave if REGION is absent?

**Answer**  
When `REGION` is completely unset in `os.environ`, `os.getenv("REGION", "IN")` returns `"IN"`. However, if `REGION=""` is explicitly exported as an empty string, `os.getenv()` considers it *present* and returns `""` instead of `"IN"`. Write `os.getenv("REGION") or "IN"` if empty strings should also fall back to the default.

## 30. How would you write a function that downloads a JSON list, checks the response and saves only records with a nonempty ID?

**Answer**  
Fetch with an explicit `(connect, read)` timeout, call `raise_for_status()`, verify JSON decoding and `list` type, filter safely for dicts with a non-whitespace string/number ID (excluding booleans), and write UTF-8 JSON after creating the parent directory.

```python
import json
from pathlib import Path
import requests

def fetch_and_save_valid(url: str, out_path: Path, timeout: tuple[float, float] = (5.0, 15.0)) -> int:
    resp = requests.get(url, timeout=timeout)
    resp.raise_for_status()
    rows = resp.json()
    if not isinstance(rows, list):
        raise ValueError(f"Expected a JSON list, got {type(rows).__name__}")

    valid = [
        r for r in rows
        if isinstance(r, dict)
        and r.get("id") is not None
        and not isinstance(r.get("id"), bool)
        and str(r["id"]).strip() != ""
    ]

    out_path.parent.mkdir(parents=True, exist_ok=True)
    with out_path.open("w", encoding="utf-8") as f:
        json.dump(valid, f, indent=2, ensure_ascii=False)
    return len(valid)
```
