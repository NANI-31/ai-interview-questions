# NumPy — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What distinguishes an ndarray from a nested Python list?

**Answer**  
A NumPy `ndarray` is a rectangular, homogeneous block of contiguous typed memory governed by `shape`, `strides`, and a single `dtype`, enabling vectorized C-speed math and broadcasting. Nested Python lists hold heterogeneous object pointers and may be ragged (unequal row lengths). The trade-off: `ndarray` excels at numeric computation, whereas `list` handles arbitrary mixed types and frequent `O(1)` amortized appends.

## 2. How do shape, size, ndim and dtype describe an array?

**Answer**  
`shape` is a tuple giving the length along each axis (e.g., `(3, 4)`), `size` is the total element count (`12`, the product of `shape`), `ndim` is the number of axes (`2`, equal to `len(shape)`), and `dtype` specifies the fixed byte layout and type of every element (e.g., `int64`, `float32`). Checking these four attributes first catches most broadcasting and silent-truncation bugs.

## 3. Why can homogeneous arrays use less memory than lists?

**Answer**  
A Python `list` of `10⁶` integers stores a `list` header plus `10⁶` 8-byte pointers referencing `10⁶` separate `int` objects (~28+ bytes each, ≈36 MB total). A contiguous `int64` `ndarray` packs raw 8-byte values back to back with only one small metadata header (~8 MB total)—and `int32`/`float32` cuts that in half again while dramatically improving CPU cache locality.

## 4. What does `np.array([1, 2, 3]) * 2` produce compared with `[1, 2, 3] * 2`?

**Answer**  
`np.array([1, 2, 3]) * 2` broadcasts `* 2` elementwise to produce `array([2, 4, 6])`. By contrast, Python list multiplication repeats the sequence to produce `[1, 2, 3, 1, 2, 3]`. The same split applies to `+` (elementwise addition vs. concatenation), which is a classic bug when passing plain lists into code expecting NumPy arrays.

## 5. How does NumPy choose a common type for `np.array([1, 2.5, 3])`?

**Answer**  
NumPy applies type promotion to find the narrowest common `dtype` that avoids losing information across all inputs. Mixing integers (`1`, `3`) with a float (`2.5`) promotes the entire array to `float64` (producing `[1.0, 2.5, 3.0]`). Beware that including a single string promotes *everything* to `<U...` Unicode strings, and mixing incompatible Python objects falls back to slow `dtype=object`.

## 6. How would you create a two-row array from two lists of three numbers each?

**Answer**  
Pass a nested list of equal-length rows to `np.array()`, optionally specifying `dtype` so integer vs. floating-point semantics stay explicit.

```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6]], dtype=float)
# arr.shape == (2, 3), arr.ndim == 2
```

## 7. What is the difference between shapes `(4,)`, `(1, 4)` and `(4, 1)`?

**Answer**  
All three hold `4` elements (`size == 4`), but `(4,)` is a 1D vector (`ndim == 1`), `(1, 4)` is a 2D single-row matrix (`ndim == 2`), and `(4, 1)` is a 2D single-column matrix (`ndim == 2`). This distinction drives broadcasting and linear algebra: adding `(4, 1) + (1, 4)` yields a `(4, 4)` grid, whereas `(4,) + (4,)` stays `(4,)`.

## 8. How would you initialize a three-by-four table of integer counts with `np.zeros`?

**Answer**  
Pass the shape as a tuple `(3, 4)` and explicitly set `dtype=int` (because `np.zeros()` defaults to `float64`).

```python
import numpy as np

counts = np.zeros((3, 4), dtype=int)
```

## 9. How do `np.arange` and `np.linspace` differ in their third argument?

**Answer**  
`np.arange(start, stop, step)` treats its third argument as a **step size** with an *exclusive* `stop`, whereas `np.linspace(start, stop, num)` treats it as the **exact number of samples** with an *inclusive* `stop` by default (`endpoint=True`). Prefer `linspace` for floating-point intervals, because binary rounding errors in `arange` steps can unpredictably include or drop the final endpoint.

## 10. What values does `np.arange(2, 11, 3)` produce?

**Answer**  
It returns `array([2, 5, 8])`: starting at `2`, adding step `3` repeatedly, and stopping strictly before `11`. Because `11` is excluded (even if a step landed exactly on `11`), `11` is never emitted. This mirrors Python's built-in `range(2, 11, 3)`, except `np.arange` eagerly allocates an `ndarray` and supports floating-point steps.

## 11. How would you generate five evenly spaced values from 0 to 1 including both endpoints?

**Answer**  
Use `np.linspace(0, 1, 5)`, which includes both `0.0` and `1.0` by default (`endpoint=True`) and produces exact step spacing `0.25`.

```python
import numpy as np

grid = np.linspace(0.0, 1.0, 5)
# array([0.  , 0.25, 0.5 , 0.75, 1.  ])
```

## 12. How would you extract the first column and last row of a two-dimensional array?

**Answer**  
Use slice indexing with `:`—both return **views** sharing memory with `a`, so call `.copy()` if you plan to mutate the extracted data independently.

```python
first_col = a[:, 0]   # view of shape (rows,)
last_row = a[-1, :]   # view of shape (cols,)
# Call .copy() if independent mutation is required
```

## 13. What does `np.arange(12).reshape(3, 4)[1, 2]` return?

**Answer**  
It returns `6`. By default NumPy uses C (row-major) order: `reshape(3, 4)` arranges `0..11` into rows `[0,1,2,3]`, `[4,5,6,7]`, and `[8,9,10,11]`, so row index `1`, column index `2` selects `1 * 4 + 2 = 6`. Zero-based indexing means `[1, 2]` is the second row and third column.

## 14. Why does reshaping ten elements into three rows and four columns fail?

**Answer**  
`reshape()` rearranges how existing elements are indexed without adding, dropping, or padding data, so the product of the new shape must exactly match `arr.size`. Since `3 × 4 = 12 ≠ 10`, NumPy raises `ValueError: cannot reshape array of size 10 into shape (3,4)`. Pad/slice explicitly first—or resize intentionally—if element count must change.

## 15. How does NumPy infer the missing dimension in `reshape(-1, 3)`?

**Answer**  
A single `-1` tells NumPy to compute `arr.size // 3` automatically so the total element count stays conserved (e.g., `12` elements become `(4, 3)`). It raises `ValueError` if `arr.size` is not evenly divisible by `3`, or if you supply more than one `-1` (which leaves the factorization ambiguous).

## 16. How would you convert a two-dimensional table into a one-dimensional array with `flatten()`?

**Answer**  
Call `a.flatten()` to get a guaranteed 1D **copy** in row-major (`order="C"`) order by default. Contrast with `a.ravel()`, which avoids allocating memory by returning a **view** whenever the layout is contiguous.

```python
flat_copy = a.flatten()         # always allocates a new 1D array
flat_view = a.ravel()           # view when possible (zero-copy)
```

## 17. If you change a value in a flattened copy, what happens to the original table?

**Answer**  
The original table remains completely unchanged because `flatten()` always allocates a separate memory buffer and copies the elements. By contrast, mutating the result of `ravel()` or a basic slice *can* silently overwrite the original array whenever NumPy returned a view—so check `np.shares_memory(orig, derived)` if you are unsure.

## 18. What does elementwise multiplication mean for two arrays of equal shape?

**Answer**  
Elementwise multiplication (`a * b` or `np.multiply(a, b)`)—the Hadamard product—computes `out[i, j] = a[i, j] * b[i, j]` independently at every matching coordinate, producing an array of the exact same shape. It is distinct from matrix multiplication (`a @ b` or `np.matmul`), which contracts inner dimensions and requires `(m, k) @ (k, n) → (m, n)`.

## 19. How would you convert an array of Celsius readings to Fahrenheit without a loop?

**Answer**  
Convert input to a floating array first (so integer dtypes or plain Python lists still vectorize cleanly), then apply the linear formula directly.

```python
import numpy as np

celsius = np.asarray(readings, dtype=float)
fahrenheit = celsius * 9.0 / 5.0 + 32.0
```

## 20. What does `np.sqrt` return for the array [0, 1, 4, 9]?

**Answer**  
`np.sqrt(np.array([0, 1, 4, 9]))` returns a floating-point array `array([0., 1., 2., 3.])` (typically `float64`), because square roots aren't closed over integers. For negative inputs, real `np.sqrt` emits a `RuntimeWarning` and inserts `nan` at those positions rather than crashing; cast to `complex` (`np.sqrt(a.astype(complex))`) if imaginary roots are intended.

## 21. How do `max()` and `argmax()` differ when finding the hottest day?

**Answer**  
`temps.max()` returns the highest temperature **value** (e.g., `41.5`), whereas `temps.argmax()` returns the **flat index** of its first occurrence (e.g., `14`). On a 2D array without `axis=`, `argmax()` returns a flattened index—pair it with `np.unravel_index(a.argmax(), a.shape)` to recover `(row, col)`. Use `np.nanmax`/`np.nanargmax` when `NaN` values may be present.

## 22. For `a = np.array([[1,2,3],[4,5,6]])`, what do `a.sum()`, `a.sum(axis=0)` and `a.sum(axis=1)` return?

**Answer**  
`a.sum()` collapses all elements to scalar `21`. `a.sum(axis=0)` sums **down** axis 0 (collapsing rows) to give column sums `array([5, 7, 9])`. `a.sum(axis=1)` sums **across** axis 1 (collapsing columns) to give row sums `array([6, 15])`. A reliable mental rule: the axis named in `axis=` is the dimension that *disappears* (unless `keepdims=True`).

## 23. How would you calculate each student's mean score if rows represent students and columns represent subjects?

**Answer**  
Average across the subject axis (`axis=1`), using `np.nanmean()` if absent exams are encoded as `NaN` so a single missing test doesn't turn the student's entire average into `NaN`.

```python
import numpy as np

student_means = np.nanmean(scores, axis=1)  # shape: (n_students,)
```

## 24. How do you count the values greater than 50 with a boolean mask?

**Answer**  
Compare `a > 50` to produce a boolean mask (where `True` acts as `1` and `False` as `0`) and sum it—wrapping in `int()` if a plain Python integer is desired. Note that `NaN > 50` evaluates to `False`, so `NaN`s are naturally excluded.

```python
count_over_50 = int((a > 50).sum())
```

## 25. How would you select entries between 10 and 20 inclusive using two conditions?

**Answer**  
Combine elementwise masks with bitwise `&` (not Python's `and`, which raises `ValueError: ambiguous truth value`) and wrap each comparison in parentheses because `&` binds tighter than `>=` and `<=`. Note that boolean indexing always returns a **copy**, not a view.

```python
selected = a[(a >= 10) & (a <= 20)]
```

## 26. What does `np.where(a >= 40, "pass", "fail")` return for `a = np.array([39,40,41])`?

**Answer**  
It returns `array(['fail', 'pass', 'pass'], dtype='<U4')`, because `40 >= 40` is `True` and NumPy chooses the common Unicode string length (`4` characters for `"pass"`/`"fail"`). Beware that if you assign a longer string like `"incomplete"` into that array later, NumPy silently truncates it to `"inco"` to fit `dtype='<U4'`.

## 27. What changes if you replace np.where with boolean indexing?

**Answer**  
Three-argument `np.where(cond, x, y)` preserves the **original shape**, selecting either `x[i]` or `y[i]` at every coordinate (a vectorized if/else). Boolean indexing `a[cond]` **filters** down to a 1D copy containing *only* elements where `cond` is `True`, dropping non-matching entries and changing the array's length and shape.

## 28. How could you replace negative entries with zero without changing the input?

**Answer**  
Use `np.maximum(a, 0)` or `np.where(a < 0, 0, a)` (or `np.clip(a, 0, None)`)—all return a new array while leaving `a` untouched. Note how `np.where` preserves `NaN` (`np.nan < 0` is `False`), whereas `np.maximum` propagates `NaN`.

```python
import numpy as np

non_negative = np.where(a < 0, 0, a)  # leaves `a` unchanged; preserves NaN
# Or: non_negative = np.clip(a, 0, None)
```

## 29. How does broadcasting compare dimensions?

**Answer**  
NumPy aligns shapes from the **trailing (rightmost) dimension** leftward, mentally prepending `1`s to the shorter shape. Two aligned axes are compatible iff they are **equal** or **one of them is `1`** (which stretches virtually without copying memory). If any aligned pair disagrees and neither is `1`, NumPy raises `ValueError: operands could not be broadcast together`.

## 30. What shape results from adding arrays of shapes (3,1) and (1,4)?

**Answer**  
The result has shape `(3, 4)`. Aligning right to left compares `(3, 1)` and `(1, 4)`: the trailing axis stretches `1 → 4`, and the leading axis stretches `1 → 3`, yielding a full 2D outer grid with zero extra copying of the input buffers before producing the output.

## 31. Why might adding shapes (4,3) and (4,) fail?

**Answer**  
Broadcasting aligns from the right, so `(4,)` is treated as `(1, 4)` and compared against `(4, 3)`. The trailing pair `(3, 4)` neither matches nor contains `1`, triggering `ValueError: operands could not be broadcast together with shapes (4,3) (4,)`. To align along rows instead of columns, explicitly reshape the 1D array to `(4, 1)` (e.g., `v[:, None]`).

## 32. How would you add a different discount to each product column in a store-by-product matrix?

**Answer**  
Ensure the 1D vector has length `n_products` (matching axis 1 so it broadcasts across store rows), and apply additive adjustments with `+` or percentage discount rates with `prices * (1 - rates)`.

```python
import numpy as np

# prices: shape (n_stores, n_products)
adjusted_prices = prices + adjustments[None, :]        # additive amount per column
discounted_prices = prices * (1.0 - rates[None, :])    # fractional rate per column
```

## 33. How would you reshape three row totals so that each row of a three-by-four table can be divided by its own total?

**Answer**  
Convert the length-3 totals to a `(3, 1)` column vector via `totals.reshape(-1, 1)` (or `totals[:, np.newaxis]`, or `table.sum(axis=1, keepdims=True)`) so broadcasting pairs each row total with all four columns of its own row.

```python
row_totals = table.sum(axis=1, keepdims=True)  # shape (3, 1)
proportions = table / row_totals
```

## 34. What happens to a percentage calculation when a row total is zero?

**Answer**  
Floating-point division by `0` emits a `RuntimeWarning` and produces `nan` (for `0/0`) or `±inf` (for nonzero/`0`), poisoning downstream sums and means. Guard explicitly with `np.divide(..., out=..., where=...)` so zero-total rows yield a clean sentinel such as `np.nan` or `0.0` without warnings.

```python
import numpy as np

row_totals = table.sum(axis=1, keepdims=True)
pct = np.full_like(table, np.nan, dtype=float)
np.divide(table * 100.0, row_totals, out=pct, where=row_totals != 0)
```

## 35. How would you use `np.random.randint` to generate simulated dice rolls from 1 through 6?

**Answer**  
Pass `high=7` because the upper bound is **exclusive**; in modern NumPy, prefer the isolated `np.random.default_rng()` generator over legacy global `np.random.randint`.

```python
import numpy as np

rng = np.random.default_rng(42)
rolls = rng.integers(1, 7, size=100)  # inclusive 1..6
# Legacy equivalent: np.random.randint(1, 7, size=100)
```

## 36. What does `np.random.seed(42)` change when you rerun an experiment?

**Answer**  
`np.random.seed(42)` resets NumPy's legacy *global* Mersenne Twister PRNG state so rerunning the exact same sequence of random calls reproduces identical numbers. However, because the state is global, any unrelated library call or reordered line shifts every subsequent draw. Modern NumPy recommends creating an isolated generator with `rng = np.random.default_rng(42)` instead.

## 37. How would you compare the total of a million numbers using a list and a NumPy array without timing data creation?

**Answer**  
Build both containers before timing, run a warmup, measure only `sum(values)` vs. `arr.sum()` across repeated trials with `time.perf_counter()`, and assert both totals match to ensure an apples-to-apples benchmark.

```python
import time
import numpy as np

values = list(range(1_000_000))
arr = np.asarray(values, dtype=np.int64)

# Warmup
assert sum(values) == int(arr.sum())

def bench(fn, reps=5) -> float:
    times = []
    for _ in range(reps):
        t0 = time.perf_counter()
        fn()
        times.append(time.perf_counter() - t0)
    return min(times)

print(f"list={bench(lambda: sum(values)):.4f}s, numpy={bench(lambda: arr.sum()):.4f}s")
```
