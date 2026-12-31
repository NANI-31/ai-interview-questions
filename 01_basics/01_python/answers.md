# Python — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How would you describe a Python variable to a beginner?

**Answer**  
A variable is a label bound to an object in memory rather than a fixed box holding bytes. Assigning `price = 50` points the name `price` at the integer object `50`; reassigning `price = "free"` simply rebinds the same name to a different object without mutating `50`. A common pitfall is assuming two variables assigned the same object cannot interfere—with mutable types like lists, both labels see in-place edits.

## 2. How do `type()` and `len()` answer different questions about a value?

**Answer**  
`type(x)` returns the object's class (what operations it supports), whereas `len(x)` returns the number of items in a sized container (its size). For example, `type("abc")` is `str` and `len("abc")` is `3`, while `len(42)` raises `TypeError` because integers are not collections. In general, `len()` runs in `O(1)` time on built-in containers because they store their current length.

## 3. What happens when you add the strings `"12"` and `"3"` instead of the numbers 12 and 3?

**Answer**  
The `+` operator is polymorphic: `"12" + "3"` concatenates the strings to produce `"123"`, while `12 + 3` performs arithmetic addition and yields `15`. Mixing them (`"12" + 3`) raises `TypeError` because Python refuses implicit string-to-number coercion. This frequently causes bugs when CSV or `input()` values are summed before casting with `int()` or `float()`.

## 4. How would you convert a list of numeric strings to integers?

**Answer**  
Use a list comprehension with `int()` when inputs are trusted, or loop with `try`/`except ValueError` to isolate malformed entries and whitespace without aborting the whole batch.

```python
def parse_ints(values: list[str]) -> tuple[list[int], list[str]]:
    parsed, invalid = [], []
    for raw in values:
        try:
            parsed.append(int(raw.strip()))
        except ValueError:
            invalid.append(raw)
    return parsed, invalid
```

## 5. How do `/`, `//` and `%` differ for positive integers?

**Answer**  
For positive integers, `/` performs true floating-point division, `//` performs floor division (quotient rounded down toward −∞), and `%` returns the remainder. For `7` and `3`, `7 / 3` is `2.333...`, `7 // 3` is `2`, and `7 % 3` is `1`, satisfying `(a // b) * b + (a % b) == a`. A common pitfall with negative numbers is assuming `//` truncates toward zero—in Python `-7 // 3` is `-3`, not `-2`.

## 6. What does `range(2, 10, 3)` produce when converted to a list?

**Answer**  
`list(range(2, 10, 3))` produces `[2, 5, 8]`, starting at `2`, stepping by `3`, and stopping strictly before `10`. Because `range` is a lazy sequence rather than a materialized list, it consumes `O(1)` memory regardless of span. A frequent mistake is assuming `10` is included or forgetting that a negative step requires `start > stop`.

## 7. Why is the end value of a Python slice usually excluded?

**Answer**  
Half-open intervals `[start, stop)` make slice length equal `stop - start` for unit-step forward slices and let adjacent partitions like `s[:k]` and `s[k:]` join cleanly with zero overlap or gap. This also simplifies off-by-one boundary checks in loops and matches zero-based indexing. With a step or negative indices, the same half-open rule applies once Python normalizes endpoints to `[0, len(s)]`.

## 8. What does `"analytics"[1:7:2]` return?

**Answer**  
It returns `"nlt"`, selecting characters at indices `1` (`'n'`), `3` (`'l'`), and `5` (`'t'`), stopping before index `7` (`'c'`). The slice uses the syntax `[start:stop:step]`, so advancing by `2` from `1` visits `1, 3, 5` and stops before `7`. Remember that Python slicing never mutates strings (they are immutable) and gracefully clamps out-of-range endpoints instead of raising `IndexError`.

## 9. How would you remove surrounding whitespace and compare two names ignoring case?

**Answer**  
Strip leading and trailing whitespace with `.strip()` and normalize case with `.casefold()`, which handles Unicode edge cases (like German `"ß"` → `"ss"`) more accurately than `.lower()`.

```python
def same_name(a: str, b: str) -> bool:
    return a.strip().casefold() == b.strip().casefold()
```

## 10. How do you distinguish `None`, an empty string and zero in a sales record?

**Answer**  
Check identity with `is None` for missing data, equality with `""` for blank text, and numeric equality (`== 0` while excluding `bool`, since `isinstance(False, int)` is `True`) for an actual zero sale.

```python
def classify_amount(x: object) -> str:
    if x is None:
        return "missing"
    if isinstance(x, str) and x.strip() == "":
        return "blank"
    if isinstance(x, (int, float)) and not isinstance(x, bool) and x == 0:
        return "zero_sale"
    return "present"
```

## 11. How do `and`, `or` and `not` combine conditions?

**Answer**  
`and` succeeds if both operands are truthy, `or` succeeds if either is truthy, and `not` negates truthiness into a strict `bool`. Crucially, `and` and `or` short-circuit and return the deciding operand itself rather than forcing a `bool`: `"" or "guest"` yields `"guest"`, while `0 and 5` yields `0`. Use this for safe guards like `d is not None and "k" in d`.

## 12. How is `x > 0 and x < 10` evaluated for x equal to zero?

**Answer**  
Python evaluates left to right: `0 > 0` is `False`, so `and` short-circuits, skips `x < 10`, and immediately returns `False`. This is why Python guards like `denom != 0 and total / denom > 1` never trigger `ZeroDivisionError`. Idiomatically, you can write the chained comparison `0 < x < 10`, which also short-circuits and evaluates `x` only once.

## 13. What values count as false in an `if` statement?

**Answer**  
Built-in falsy values are `False`, `None`, numeric zeros (`0`, `0.0`, `0j`, `Decimal(0)`), and empty sequences, strings, or mappings (`""`, `[]`, `()`, `{}`, `set()`). Every other built-in value is truthy—including nonempty whitespace strings like `" "` and containers holding falsy items like `[0]` or `[None]`. That makes `if not x:` dangerous when `0` or `""` is a valid recorded value instead of missing data.

## 14. How would you classify a score as low, medium or high using `if`, `elif` and `else`?

**Answer**  
Order mutually exclusive thresholds strictly from lowest to highest in an `if`/`elif`/`else` chain, and validate non-numeric or out-of-range inputs explicitly so `None` or negative scores are not silently mislabeled.

```python
def classify_score(score: float) -> str:
    if not (0 <= score <= 100):
        raise ValueError(f"score out of range: {score}")
    if score < 40:
        return "low"
    elif score < 70:
        return "medium"
    return "high"
```

## 15. What happens when several independent `if` conditions match the same input?

**Answer**  
Every matching independent `if` block executes sequentially, whereas an `if`/`elif`/`else` chain stops after the first truthy branch. Use independent `if` statements for additive rules (e.g., attaching multiple validation warnings to a record) and `if`/`elif`/`else` for mutually exclusive buckets (e.g., assigning a single tax bracket). A classic bug occurs when an earlier `if` mutates the variable checked by a later `if`.

## 16. How do `break` and `continue` affect a loop?

**Answer**  
`break` immediately terminates the innermost enclosing loop and skips its optional `else` clause, while `continue` abandons the rest of the current iteration and jumps to the next step. For example, use `break` once a search finds its target, and `continue` to skip invalid rows in a batch. In nested loops, both only affect the innermost loop, so extract a function when you need to exit multiple levels.

## 17. When would you choose a `while` loop over a `for` loop?

**Answer**  
Use a `for` loop when iterating over a known iterable or fixed range; use a `while` loop when termination depends on a dynamic condition whose iteration count isn't known upfront, such as polling a queue, retrying with backoff, or reading until valid user input. Always ensure the loop body advances toward the exit condition to avoid accidental infinite loops.

## 18. How would you count the nonempty strings in a list without modifying it?

**Answer**  
Pass a generator expression to `sum()` so it runs in `O(n)` time and `O(1)` extra memory without mutating the input list. Decide explicitly whether whitespace-only strings like `"   "` count as empty (`s.strip()` vs. `s`).

```python
def count_nonempty(values: list[str], ignore_whitespace: bool = False) -> int:
    if ignore_whitespace:
        return sum(1 for s in values if s and s.strip())
    return sum(1 for s in values if s)
```

## 19. What is the difference between printing a result and returning it from a function?

**Answer**  
`print()` writes a formatted side effect to standard output for humans and returns `None`; `return` hands an object back to the caller so code can store, test, compose, or serialize it. A common beginner pitfall is calling `total = add(2, 3)` on a function that only prints `5`, leaving `total` equal to `None` and causing a downstream `TypeError`.

## 20. What does a Python function return if it reaches the end without a return statement?

**Answer**  
It implicitly returns `None`—the same behavior as a bare `return` with no expression. In Python, mutating methods like `list.sort()` and `list.append()` follow this convention deliberately to signal in-place mutation, so writing `items = items.append(4)` overwrites the list reference with `None`.

## 21. How do positional and keyword arguments differ when calling a function?

**Answer**  
Positional arguments bind strictly by order, while keyword arguments bind by parameter name regardless of position (though all positional arguments must appear before any keyword arguments). Keyword arguments improve clarity and prevent silent swaps for similar parameters—compare `connect(host, 5432, True)` with `connect(host, port=5432, ssl=True)`. Passing both positional and keyword values for the same parameter raises `TypeError`.

## 22. How would you write a function that accepts a price and an optional discount percentage?

**Answer**  
Give the discount parameter a sensible default of `0` and validate negative prices or out-of-range percentages so silent bad totals cannot slip through.

```python
def discounted(price: float, percent: float = 0.0) -> float:
    if price < 0:
        raise ValueError("price must be non-negative")
    if not (0 <= percent <= 100):
        raise ValueError("percent must be between 0 and 100")
    return price * (1 - percent / 100)
```

## 23. How would you compute the average of a list of amounts while handling an empty list?

**Answer**  
Guard against an empty sequence before dividing so you avoid `ZeroDivisionError`, returning `None` to distinguish missing data from an actual `0.0` average.

```python
def average(values: list[float]) -> float | None:
    if not values:
        return None
    return sum(values) / len(values)
```

## 24. How does a local variable differ from a variable defined outside a function?

**Answer**  
A local variable exists only inside one call frame and is discarded when the function returns, whereas an outer (enclosing or global) variable persists across calls and is visible to inner scopes. Python follows the LEGB lookup rule (Local → Enclosing → Global → Built-in); assigning to a name anywhere inside a function marks it local unless declared `global` or `nonlocal`, which is why reading before assigning raises `UnboundLocalError`.

## 25. Why can changing a list inside a function affect the caller?

**Answer**  
Python passes object references by assignment, so the parameter inside the function and the variable in the caller initially alias the exact same list object. In-place mutations like `.append()` or item assignment modify that shared object and remain visible to the caller, whereas rebinding the parameter (`items = items + [1]`) only moves the local name. Copy explicitly (`items.copy()`) when the caller's list must stay unchanged.

## 26. How would you rewrite a loop that squares only even numbers as a list comprehension?

**Answer**  
Place the filter condition after the `for` clause to produce a new list in one readable `O(n)` pass without mutating `numbers`.

```python
even_squares = [x * x for x in numbers if x % 2 == 0]
```

## 27. How would you extract the amounts from paid records in a list of order dictionaries?

**Answer**  
Use a list comprehension with `.get()` guards if records might omit `"status"` or `"amount"`, preventing `KeyError` on partial API payloads.

```python
paid_amounts = [
    order["amount"]
    for order in orders
    if order.get("status") == "paid" and order.get("amount") is not None
]
```

## 28. How would you count words in a sentence after removing extra spaces and normalizing case?

**Answer**  
Use `.casefold().split()`—no-argument `.split()` collapses arbitrary runs of whitespace, tabs, and newlines and strips both ends—then take `len()` for total words or `Counter` for word frequencies.

```python
from collections import Counter

def word_counts(text: str) -> tuple[int, Counter[str]]:
    words = text.casefold().split()
    return len(words), Counter(words)
```

## 29. How would you calculate the total quantity and total revenue from pairs of prices and quantities?

**Answer**  
Loop once (or accumulate in a single pass) to compute both totals in `O(n)` time and `O(1)` extra space, handling empty inputs cleanly with `0`.

```python
def totals(pairs: list[tuple[float, int]]) -> tuple[int, float]:
    total_qty = 0
    total_rev = 0.0
    for price, qty in pairs:
        total_qty += qty
        total_rev += price * qty
    return total_qty, total_rev
```

## 30. How would you find the first score above a threshold and report when no score qualifies?

**Answer**  
Combine `next()` with a generator expression and a `None` default so iteration short-circuits at the very first match in `O(1)` extra memory instead of scanning the entire list.

```python
def first_above(scores: list[float], limit: float) -> float | None:
    return next((s for s in scores if s > limit), None)
```

## 31. How would you trace a loop that skips every second value after removing items from a list?

**Answer**  
Log the loop index, current element, and list snapshot before and after each deletion: removing index `i` shifts index `i + 1` left into `i`, so the iterator's next advance to `i + 1` skips the shifted item. Fix it by building a new filtered list with a comprehension or iterating over a copy (`items[:]`).

```python
# Safe: build a new list instead of mutating during iteration
filtered = [x for x in items if keep(x)]
```

## 32. What would you check after a `KeyError` when reading an order record?

**Answer**  
First print `order.keys()` (and confirm `isinstance(order, dict)`) to check exact spelling, casing, leading/trailing whitespace, or unexpected nesting such as `order["data"]["amount"]`. Next inspect upstream schema logs or API docs to decide whether the field is legitimately optional (use `.get(key, default)`) or a broken contract that should fail loudly.

## 33. How would you handle an invalid numeric string without discarding the rest of a batch?

**Answer**  
Wrap only the conversion inside the loop with `try`/`except (ValueError, TypeError)`, log or collect the bad row with its index and raw value, and continue processing valid records so one dirty entry never aborts the batch.

```python
def parse_batch(rows: list[str]) -> tuple[list[float], list[tuple[int, str]]]:
    good, bad = [], []
    for idx, raw in enumerate(rows):
        try:
            good.append(float(raw.strip()))
        except (ValueError, TypeError):
            bad.append((idx, raw))
    return good, bad
```

## 34. How would you use `time.time()` to compare a Python loop with an array calculation fairly?

**Answer**  
Construct identical inputs outside the timer, run equivalent calculations (with a warmup pass to avoid cold-start noise), repeat over multiple trials, and verify the outputs match numerically; prefer `time.perf_counter()` over `time.time()` in practice because `perf_counter()` is monotonic and higher resolution.

```python
import time
import numpy as np

data = list(range(1_000_000))
arr = np.array(data)

t0 = time.perf_counter()
loop_total = sum(x * x for x in data)
t_loop = time.perf_counter() - t0

t0 = time.perf_counter()
np_total = int(np.sum(arr * arr))
t_np = time.perf_counter() - t0

assert loop_total == np_total
print(f"loop={t_loop:.4f}s, numpy={t_np:.4f}s")
```
