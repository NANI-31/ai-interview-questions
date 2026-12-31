# Coding Problem Solving — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What clarifications would you ask for before implementing a duplicate detector?

**Answer**  
Clarify equality and normalization (case, whitespace, Unicode, `NaN`), output shape (boolean, duplicate values, or index pairs), order preservation, mutability constraints, and scale/memory limits (`n` fits in RAM vs. streaming). For example, detecting duplicates among `10⁸` log IDs favors external sorting or approximate structures like Bloom filters rather than an in-memory `set`.

## 2. How would you select a brute-force baseline for a pair-sum problem?

**Answer**  
Check every distinct index pair with `0 <= i < j < len(nums)` so you never pair an element with itself or inspect duplicates twice. This runs in `O(n²)` time and `O(1)` extra space—slow for production, yet ideal in an interview for validating edge cases (duplicates, negatives, empty arrays) and cross-checking your `O(n)` hash-map solution on randomized small tests.

## 3. What approach would you take to return the first nonrepeating character of a string or null if none exists?

**Answer**  
Make two `O(n)` passes: count frequencies with `Counter`, then scan the original string in order and return the first character with count `1` (or `None` if every character repeats or the string is empty).

```python
from collections import Counter

def first_unique_char(s: str) -> str | None:
    counts = Counter(s)
    return next((ch for ch in s if counts[ch] == 1), None)
```

## 4. How would you test whether two phrases are anagrams ignoring case and spaces?

**Answer**  
Normalize both phrases with `.casefold()` and strip spaces before comparing `Counter` frequency maps—this runs in `O(n + m)` time instead of `O(n log n)` sorting and handles Unicode case folding cleanly.

```python
from collections import Counter

def are_anagrams(a: str, b: str) -> bool:
    norm = lambda s: Counter(s.casefold().replace(" ", ""))
    return norm(a) == norm(b)
```

## 5. How would you write code to find two distinct indices whose values sum to a target?

**Answer**  
Store previously seen values mapped to their indices in a dictionary, checking for `target - x` *before* inserting `x` so an element is never paired with itself. This runs in `O(n)` time and `O(n)` space.

```python
def two_sum(nums: list[int], target: int) -> tuple[int, int] | None:
    seen: dict[int, int] = {}
    for i, x in enumerate(nums):
        comp = target - x
        if comp in seen:
            return seen[comp], i
        seen[x] = i
    return None
```

## 6. How would you move zeros to the end of an array while preserving other values in place?

**Answer**  
Maintain a `write` pointer for the next nonzero slot, compact nonzero values forward in one pass, then fill the tail with zeros. This runs in `O(n)` time, `O(1)` extra space, and preserves relative order of nonzeros.

```python
def move_zeros(nums: list[int]) -> None:
    write = 0
    for x in nums:
        if x != 0:
            nums[write] = x
            write += 1
    for i in range(write, len(nums)):
        nums[i] = 0
```

## 7. How could you find a single missing integer in a permutation of 0 through n with one entry removed?

**Answer**  
Subtract the observed sum from the Gauss closed form `n * (n + 1) // 2` where `n = len(values)`, achieving `O(n)` time and `O(1)` extra space. (In fixed-width integer languages, XOR avoids overflow; Python uses arbitrary-precision ints.)

```python
def missing_number(values: list[int]) -> int:
    n = len(values)
    return n * (n + 1) // 2 - sum(values)
```

## 8. What approach would you take to return the length of the longest substring without repeated characters?

**Answer**  
Slide a window `[left, right]` while tracking each character's last seen index; when a repeat falls inside the window (`last[ch] >= left`), jump `left` to `last[ch] + 1` so `left` never moves backward. Runs in `O(n)` time and `O(min(n, |Σ|))` space.

```python
def longest_unique_substring(s: str) -> int:
    last: dict[str, int] = {}
    left = best = 0
    for right, ch in enumerate(s):
        if ch in last and last[ch] >= left:
            left = last[ch] + 1
        last[ch] = right
        best = max(best, right - left + 1)
    return best
```

## 9. How would you validate nested parentheses and square brackets?

**Answer**  
Push opening brackets onto a stack and match each closing bracket against the stack top, rejecting mismatches, empty-stack underflow, or leftover openers at the end. Runs in `O(n)` time and `O(n)` space.

```python
def valid_brackets(s: str) -> bool:
    pairs = {")": "(", "]": "["}
    stack: list[str] = []
    for ch in s:
        if ch in "([":
            stack.append(ch)
        elif ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False
    return not stack
```

## 10. How would you write code to merge overlapping closed intervals?

**Answer**  
Sort intervals by start coordinate in `O(n log n)` time, then sweep once—extending the last merged interval whenever `start <= merged[-1][1]` (closed interval overlap) and otherwise appending a new interval.

```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    if not intervals:
        return []
    ordered = sorted(intervals, key=lambda iv: iv[0])
    merged = [ordered[0][:]]
    for start, end in ordered[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged
```

## 11. How would you find the maximum nonempty contiguous sum in an all-negative array?

**Answer**  
Initialize Kadane's algorithm from `nums[0]` (never `0`), updating `curr = max(x, curr + x)` and `best = max(best, curr)` so an all-negative array correctly returns its largest (least negative) element in `O(n)` time and `O(1)` space.

```python
def max_subarray_sum(nums: list[int]) -> int:
    if not nums:
        raise ValueError("nums must be nonempty")
    curr = best = nums[0]
    for x in nums[1:]:
        curr = max(x, curr + x)
        best = max(best, curr)
    return best
```

## 12. How could you return the product of all other elements at each index without division?

**Answer**  
Fill the output with prefix products left to right, then multiply by a running suffix product right to left. This handles zeros cleanly without `ZeroDivisionError` in `O(n)` time and `O(1)` extra space beyond the output array.

```python
def product_except_self(nums: list[int]) -> list[int]:
    n = len(nums)
    out = [1] * n
    prefix = 1
    for i, x in enumerate(nums):
        out[i] = prefix
        prefix *= x
    suffix = 1
    for i in range(n - 1, -1, -1):
        out[i] *= suffix
        suffix *= nums[i]
    return out
```

## 13. What approach would you take to rotate an n by n matrix clockwise in place?

**Answer**  
Transpose across the main diagonal (swapping only upper triangle `j > i` so elements aren't swapped twice), then reverse each row. This runs in `O(n²)` time and `O(1)` extra space.

```python
def rotate_clockwise_90(matrix: list[list[int]]) -> None:
    n = len(matrix)
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
    for row in matrix:
        row.reverse()
```

## 14. How would you count islands of horizontally or vertically adjacent ones in a binary grid?

**Answer**  
Scan every cell; for each unvisited `1`, increment the island count and iteratively flood-fill its 4-connected neighbors using a `seen` set (avoiding input mutation and Python recursion limits on large grids). Runs in `O(R·C)` time.

```python
def count_islands(grid: list[list[int]]) -> int:
    if not grid or not grid[0]:
        return 0
    rows, cols = len(grid), len(grid[0])
    seen: set[tuple[int, int]] = set()
    islands = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1 and (r, c) not in seen:
                islands += 1
                stack = [(r, c)]
                seen.add((r, c))
                while stack:
                    cr, cc = stack.pop()
                    for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                        nr, nc = cr + dr, cc + dc
                        if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1 and (nr, nc) not in seen:
                            seen.add((nr, nc))
                            stack.append((nr, nc))
    return islands
```

## 15. How would you write code to find the first common node of two acyclic linked lists?

**Answer**  
Walk two pointers forward; when either hits `None`, redirect it to the other list's head so both traverse exactly `len(A) + len(B)` nodes. They meet at the first shared node object or both reach `None` in `O(m + n)` time and `O(1)` space.

```python
def intersection_node(head_a, head_b):
    a, b = head_a, head_b
    while a is not b:
        a = head_b if a is None else a.next
        b = head_a if b is None else b.next
    return a
```

## 16. How would you return the rightmost visible node at each depth of a binary tree?

**Answer**  
Run a left-to-right level-order BFS using a `deque`, snapshotting `len(queue)` per depth and appending the last node's value from each level. Runs in `O(n)` time and `O(w)` space (where `w` is max width).

```python
from collections import deque

def right_side_view(root) -> list[int]:
    if root is None:
        return []
    q = deque([root])
    view = []
    while q:
        level_size = len(q)
        for i in range(level_size):
            node = q.popleft()
            if node.left:
                q.append(node.left)
            if node.right:
                q.append(node.right)
            if i == level_size - 1:
                view.append(node.val)
    return view
```

## 17. How could you compute the minimum number of coins for an amount using unlimited positive denominations?

**Answer**  
Use bottom-up DP where `dp[a]` holds the minimum coins to form amount `a` (initialized to `inf` except `dp[0] = 0`). Return `-1` if `dp[amount]` remains unreachable. Runs in `O(amount · |coins|)` time and `O(amount)` space.

```python
def coin_change(coins: list[int], amount: int) -> int:
    if amount < 0:
        return -1
    dp = [float("inf")] * (amount + 1)
    dp[0] = 0
    for a in range(1, amount + 1):
        for c in coins:
            if c > 0 and c <= a:
                dp[a] = min(dp[a], 1 + dp[a - c])
    return -1 if dp[amount] == float("inf") else int(dp[amount])
```

## 18. What approach would you take to find the longest palindromic substring?

**Answer**  
Expand outward from every odd center `(i, i)` and even center `(i, i + 1)` while both sides match, keeping the widest `[start, end]` span. Runs in `O(n²)` time and `O(1)` extra space—simpler and lower-memory than the `O(n²)` DP table.

```python
def longest_palindrome(s: str) -> str:
    if len(s) < 2:
        return s
    best_lo = best_hi = 0

    def expand(lo: int, hi: int) -> None:
        nonlocal best_lo, best_hi
        while lo >= 0 and hi < len(s) and s[lo] == s[hi]:
            if hi - lo > best_hi - best_lo:
                best_lo, best_hi = lo, hi
            lo -= 1
            hi += 1

    for i in range(len(s)):
        expand(i, i)
        expand(i, i + 1)
    return s[best_lo : best_hi + 1]
```

## 19. How would you implement a rate counter for events in the last 60 seconds of an ordered stream?

**Answer**  
Append timestamps to a `collections.deque` and evict expired entries with `timestamp <= now - 60` from the left. Each event is pushed and popped at most once, giving `O(1)` amortized time per call and `O(k)` space for active events.

```python
from collections import deque

class RateCounter:
    def __init__(self, window_seconds: float = 60.0) -> None:
        self.window = window_seconds
        self.events: deque[float] = deque()

    def record_and_count(self, now: float) -> int:
        self.events.append(now)
        cutoff = now - self.window
        while self.events and self.events[0] <= cutoff:
            self.events.popleft()
        return len(self.events)
```

## 20. How would you write code to find the smallest substring containing all characters of a pattern including repetitions?

**Answer**  
Maintain required multiplicities in a sliding window, expanding `right` until `formed == required` unique characters are satisfied, then shrinking `left` while valid to record the shortest span. Runs in `O(|s| + |t|)` time.

```python
from collections import Counter

def min_window(s: str, t: str) -> str:
    if not s or not t:
        return ""
    need = Counter(t)
    have: dict[str, int] = {}
    formed = 0
    required = len(need)
    best = (float("inf"), 0, 0)
    left = 0

    for right, ch in enumerate(s):
        have[ch] = have.get(ch, 0) + 1
        if ch in need and have[ch] == need[ch]:
            formed += 1
        while formed == required:
            if right - left + 1 < best[0]:
                best = (right - left + 1, left, right)
            drop = s[left]
            have[drop] -= 1
            if drop in need and have[drop] < need[drop]:
                formed -= 1
            left += 1

    return "" if best[0] == float("inf") else s[best[1] : best[2] + 1]
```

## 21. How would you merge two sorted files that exceed available memory?

**Answer**  
Stream one line at a time from each file handle (`O(1)` memory), write whichever key is smaller, advance only that handle, and drain the remaining file after EOF. Specify `encoding="utf-8"` and parse keys consistently so lexicographic vs. numeric ordering doesn't corrupt the merge.

```python
def merge_sorted_files(path_a: str, path_b: str, out_path: str, key=lambda s: s) -> None:
    with (
        open(path_a, encoding="utf-8") as fa,
        open(path_b, encoding="utf-8") as fb,
        open(out_path, "w", encoding="utf-8") as fout,
    ):
        a, b = fa.readline(), fb.readline()
        while a and b:
            if key(a) <= key(b):
                fout.write(a)
                a = fa.readline()
            else:
                fout.write(b)
                b = fb.readline()
        while a:
            fout.write(a)
            a = fa.readline()
        while b:
            fout.write(b)
            b = fb.readline()
```

## 22. How would you test a solution that passes examples but times out on repeated values?

**Answer**  
Generate scaling stress cases full of duplicates—all-equal arrays, two-value alternating sequences, and worst-case monotonic inputs—then plot runtime growth (e.g., `n = 10³, 10⁴, 10⁵`) and assert outputs against a small brute-force oracle. Look specifically for stalled pointers, `in list` inside loops (`O(n²)`), repeated slicing copies, or unbalanced quicksort/hash-bucket collisions on duplicate keys.

## 23. How do you explain a space-time tradeoff while coding live?

**Answer**  
State both current and proposed time and space complexities explicitly, then quantify what concrete resource buys the speedup. For example: "Checking pairs with nested loops uses `O(1)` space and `O(n²)` time (~5 × 10⁹ checks for `n = 10⁵`); storing seen numbers in a hash map spends `O(n)` RAM (~8 MB) to drop runtime to `O(n)` (~10 ms)." Mention when you'd pick the opposite tradeoff (e.g., constrained memory).
