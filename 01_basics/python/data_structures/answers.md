# Data Structures — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How do Python lists, tuples, dictionaries and sets differ in ordering, duplicate handling and access?

**Answer**  
Lists (mutable) and tuples (immutable) are ordered sequences that allow duplicates and support `O(1)` positional indexing. Dictionaries preserve insertion order (guaranteed since Python 3.7), enforce unique hashable keys, and offer `O(1)` average key lookup. Sets store unique hashable elements with `O(1)` average membership testing and no positional indexing. Choosing the right one communicates intent and prevents accidental `O(n)` scans.

## 2. What does mutability mean for a Python collection?

**Answer**  
A mutable object (`list`, `dict`, `set`) can change its contents in place while keeping the exact same `id()` (memory identity), whereas an immutable object (`tuple`, `str`, `frozenset`) cannot be altered after creation—any apparent update creates a new object. Mutability enables efficient incremental updates (`append`), but introduces aliasing bugs and prevents mutable collections from being hashed as dictionary keys.

## 3. Which collection would you use for a fixed latitude and longitude pair?

**Answer**  
Use a `tuple` (e.g., `(12.9716, 77.5946)`)—or a `NamedTuple`/frozen `dataclass` for self-documenting field names. A tuple preserves coordinate order, signals fixed heterogeneous structure, blocks accidental position reassignment, uses less memory than a list, and is hashable so it can serve directly as a dictionary key or set element (e.g., caching geocoded locations).

## 4. How do you create a tuple containing exactly one value?

**Answer**  
Include a trailing comma: `(42,)` (or simply `42,`). Parentheses alone only group expressions, so `(42)` evaluates to the integer `42`, not a tuple—a frequent bug when passing single-element parameter tuples to SQL drivers like `cursor.execute(sql, (user_id,))`. For an empty tuple, use `()`.

## 5. What happens if a tuple contains a list and the list is modified?

**Answer**  
The inner list mutates in place while the tuple itself stays intact, still holding the exact same object reference at that slot—immutability in Python tuples is shallow (frozen references, not frozen contents). Consequently, `t = ([1],); t[0].append(2)` succeeds and yields `([1, 2],)`, and attempting `hash(t)` raises `TypeError` because the contained list is unhashable.

## 6. What is the difference between `{}` and `set()`?

**Answer**  
`{}` creates an empty dictionary (`dict`), while `set()` creates an empty set—there is no empty-set literal because `{}` was historically claimed by dicts. Nonempty braces distinguish them by syntax: `{"a": 1}` is a `dict`, whereas `{"a"}` is a `set`. Calling `seen.add(x)` on `seen = {}` immediately raises `AttributeError: 'dict' object has no attribute 'add'`.

## 7. How do `append()`, `extend()` and `insert()` change a list?

**Answer**  
`append(x)` adds `x` as a single element at the end (`O(1)` amortized), `extend(iterable)` iterates and appends each item individually (`O(k)` amortized), and `insert(i, x)` places `x` before index `i` by shifting trailing elements right (`O(n)`). A classic mistake is calling `nums.append([4, 5])` (producing a nested list) when you meant `nums.extend([4, 5])`.

## 8. How do `pop()` and `remove()` select the item to remove?

**Answer**  
`pop(index=-1)` removes by position (defaulting to the last element) and returns the removed item—`O(1)` at the end, `O(n)` from the front or middle, raising `IndexError` if empty or out of bounds. `remove(value)` scans linearly (`O(n)`), deletes only the *first* equal element, returns `None`, and raises `ValueError` if absent.

## 9. What happens when you assign the result of `items.append(4)` to `items`?

**Answer**  
The underlying list gets `4` appended in place, and then `items` is rebound to `None`—because `list.append()` mutates in place and returns `None` by Python convention (just like `sort()`, `reverse()`, and `extend()`). Subsequent operations like `items.append(5)` fail with `AttributeError: 'NoneType' object has no attribute 'append'`. Simply write `items.append(4)` on its own line.

## 10. How would you use negative indexing to read the last two purchases?

**Answer**  
Slice with `purchases[-2:]`—it returns a new list containing up to the last two elements in their original order, and safely handles empty or single-element lists without raising `IndexError` (unlike `purchases[-2]`).

```python
last_two = purchases[-2:]  # [] if empty, [x] if len==1, [a, b] otherwise
```

## 11. What does `b = a` do when a is a list?

**Answer**  
`b = a` binds a second name (`b`) to the exact same list object in memory—it creates an alias, not a copy. Afterward `a is b` is `True`, so any in-place mutation through either name (`b.append(...)`, `b[0] = ...`, `b.clear()`) is immediately visible through the other. Rebinding (`b = [...]`) only redirects `b` without affecting `a`.

## 12. If `a = [1, 2]`, `b = a` and `b.append(3)`, what does a contain?

**Answer**  
`a` contains `[1, 2, 3]`, because `b = a` aliased the same list object rather than allocating a copy. Both variables point to that single object (`id(a) == id(b)`), so appending via `b` mutates what `a` references. To avoid side effects on `a`, assign `b = a.copy()` (or `list(a)`).

## 13. If `a = [1, 2]`, `b = a.copy()` and `b.append(3)`, which values do a and b contain?

**Answer**  
`a` remains `[1, 2]` and `b` becomes `[1, 2, 3]`, because `.copy()` creates a new outer list (`a is not b`) holding the same element references. Since integers are immutable, appending `3` to `b` leaves `a` untouched. Remember this is a *shallow* copy—if `a` contained nested mutable objects like inner lists, mutating those inner objects would still affect both.

## 14. Why does editing a nested list sometimes affect both the original and its shallow copy?

**Answer**  
A shallow copy (`a.copy()`, `a[:]`, or `list(a)`) allocates only a new outer container and copies the *references* to inner elements, so nested lists or dicts remain shared objects (`a[0] is b[0]`). Modifying `b[0].append(99)` therefore mutates `a[0]` too. Use `copy.deepcopy(a)` when nested mutable structures must be completely isolated—noting its higher CPU and memory cost.

## 15. What makes an object suitable for use as a dictionary key?

**Answer**  
A dictionary key must be **hashable**: it defines a `__hash__()` value that stays constant throughout its lifetime and obeys the contract that `a == b` implies `hash(a) == hash(b)`. Immutable built-ins (`str`, `int`, `float`, `bytes`, `frozenset`, and tuples of hashables) qualify; mutable built-ins (`list`, `dict`, `set`) do not and raise `TypeError: unhashable type`. Also beware `1 == True == 1.0`—they share one dict slot.

## 16. How do `student["grade"]` and `student.get("grade", 0)` differ when the grade is absent?

**Answer**  
`student["grade"]` raises `KeyError` when `"grade"` is missing, which is desirable for required fields so schema bugs fail loudly. `student.get("grade", 0)` returns the fallback `0` without inserting `"grade"` into the dict—useful for optional fields, though dangerous when `0` is a valid score that gets confused with "missing" (prefer `default=None` in that case).

## 17. What does membership testing check in a dictionary?

**Answer**  
`x in d` checks dictionary **keys** in `O(1)` average time via hash lookup—it never scans values. To test values, use `x in d.values()`, which performs an `O(n)` linear scan (and `x in d.items()` checks `(key, value)` pairs in `O(1)` average time when looking up by key). A common pitfall is checking `if "paid" in orders_by_id:` expecting to match a status value.

## 18. How would you iterate over product names and prices with `items()`?

**Answer**  
Unpack each `(key, value)` pair returned by the lazy `dict.items()` view so you avoid redundant `products[name]` lookups and keep loops readable in `O(n)` time.

```python
for name, price in products.items():
    print(f"{name}: {price:.2f}")
```

## 19. What happens when you assign a new value to an existing dictionary key?

**Answer**  
Python overwrites the value stored under that key in place in `O(1)` average time without creating a duplicate entry, and preserves the key's original insertion position (unlike deleting and reinserting it, which moves it to the end). Remember that equal numeric keys like `1` and `1.0` overwrite each other while keeping the *first* key object inserted.

## 20. How would you build a frequency table from a list of city names?

**Answer**  
Use `counts.get(city, 0) + 1` in a plain dict (or `collections.Counter(cities)` in standard library code) to count in `O(n)` time. Normalize whitespace/case if `"Pune "` and `"pune"` should merge.

```python
from collections import Counter

def city_frequencies(cities: list[str]) -> dict[str, int]:
    counts: dict[str, int] = {}
    for city in cities:
        key = city.strip().casefold()
        counts[key] = counts.get(key, 0) + 1
    return counts

# Idiomatic alternative:
# counts = Counter(c.strip().casefold() for c in cities)
```

## 21. How would you retrieve the distinct customer IDs from a list with duplicates?

**Answer**  
Convert the list to a `set` to deduplicate hashable IDs in `O(n)` average time (or `list(dict.fromkeys(customer_ids))` if downstream logic depends on first-seen order).

```python
unique_ids = set(customer_ids)
```

## 22. Why can conversion to a set lose information about the original ordering?

**Answer**  
A `set` organizes elements in a hash table by hash slot rather than insertion sequence, so iteration order reflects hash values and table resizes—not input order—and Python explicitly provides no ordering guarantee for sets (unlike `dict` since 3.7). It also collapses duplicate counts. If you need both uniqueness and original first-seen order, use `list(dict.fromkeys(items))`.

## 23. How could you find customers who bought in both January and February using sets?

**Answer**  
Take the set intersection with `&` (or `.intersection()`), which iterates the smaller set and probes the larger in `O(min(|A|, |B|))` average time after building the sets.

```python
repeat_customers = set(january) & set(february)
```

## 24. How would you find IDs in the orders list that are missing from the customers list?

**Answer**  
Use set difference (`-`) to isolate orphan IDs in `O(|orders| + |customers|)` average time—note that set difference is asymmetric (`A - B != B - A`), so put `order_customer_ids` on the left.

```python
missing_customer_ids = set(order_customer_ids) - set(customer_ids)
```

## 25. How would you remove duplicate IDs while preserving their first appearance?

**Answer**  
Leverage Python 3.7+ insertion-ordered dicts with `dict.fromkeys()`, which deduplicates hashable IDs in `O(n)` average time while preserving each ID's first occurrence.

```python
deduped_ids = list(dict.fromkeys(ids))
```

## 26. Why might repeated membership checks be faster with a set than a list?

**Answer**  
Each `x in list` performs a linear scan averaging `O(n)` comparisons, so `m` checks take `O(m·n)` time. A `set` hashes `x` straight to a bucket for `O(1)` average lookup, cutting `m` checks to `O(n + m)` total (including `O(n)` build cost). Lists still win for tiny collections (e.g., <10 items) or when a single check is performed.

## 27. How would you account for the cost of building the set when measuring lookup times?

**Answer**  
Include `set(items)` construction time *inside* the benchmarked workload alongside all `m` lookups, then compare that end-to-end total against scanning the already-built list—varying `m` to locate the break-even query count.

```python
import time

def compare_membership(items: list[int], queries: list[int]) -> tuple[float, float]:
    t0 = time.perf_counter()
    list_hits = sum(q in items for q in queries)
    t_list = time.perf_counter() - t0

    t0 = time.perf_counter()
    lookup = set(items)
    set_hits = sum(q in lookup for q in queries)
    t_set = time.perf_counter() - t0

    assert list_hits == set_hits
    return t_list, t_set
```

## 28. How would you group a list of transaction dictionaries by payment status?

**Answer**  
Use `collections.defaultdict(list)` (or `dict.setdefault`) to append each transaction under its status in `O(n)` time, using `.get("status", "unknown")` so missing keys don't crash the grouping.

```python
from collections import defaultdict

def group_by_status(transactions: list[dict]) -> dict[str, list[dict]]:
    groups: dict[str, list[dict]] = defaultdict(list)
    for tx in transactions:
        groups[tx.get("status", "unknown")].append(tx)
    return dict(groups)
```

## 29. Which collection would you use to count distinct products per customer and why?

**Answer**  
Use a `dict[str, set[str]]` (conveniently `defaultdict(set)`): the outer dict maps each customer ID to their purchased products in `O(1)` average time, and the inner `set` automatically deduplicates repeat purchases in `O(1)` average time so `len(products)` yields the exact distinct count without scanning or post-deduplicating lists.

```python
from collections import defaultdict

def distinct_products_per_customer(events: list[tuple[str, str]]) -> dict[str, int]:
    seen: dict[str, set[str]] = defaultdict(set)
    for customer_id, product_id in events:
        seen[customer_id].add(product_id)
    return {cid: len(prods) for cid, prods in seen.items()}
```
