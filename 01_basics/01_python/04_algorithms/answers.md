# Algorithms — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What do Big O, Big Theta and Big Omega describe?

**Answer**  
Big O (`O`) gives an asymptotic upper bound on growth rate, Big Omega (`Ω`) gives an asymptotic lower bound, and Big Theta (`Θ`) gives a tight bound when both upper and lower bounds match. For example, merge sort is `Θ(n log n)` in all cases, whereas linear search is `O(n)` worst case and `Ω(1)` best case (not `Θ(n)` across all inputs).

## 2. How do worst-case cost and amortized cost differ?

**Answer**  
Worst-case cost bounds the maximum time of any single operation, while amortized cost bounds the average time per operation over any worst-case sequence—with no probabilistic assumptions. Appending to a Python `list` (dynamic array) costs `O(n)` in the worst case when it resizes, yet `O(1)` amortized because geometric doubling spreads resize copies across prior inserts.

## 3. What distinguishes stable sorting from unstable sorting?

**Answer**  
A stable sort preserves the original relative order of records that share equal keys; an unstable sort may reorder them. Stability matters for multi-key sorting—for instance, sorting orders by amount and then stably sorting by date leaves orders on the same day ordered by amount. Timsort and merge sort are stable, while standard in-place quicksort and heapsort are unstable.

## 4. When would you choose merge sort over quicksort?

**Answer**  
Choose merge sort when you need stability, a guaranteed worst-case `O(n log n)` bound (avoiding quicksort's `O(n²)` risk on adversarial pivots), linked-list sorting (`O(1)` extra space), or external sorting of files larger than RAM. In contrast, quicksort is often preferred for in-memory arrays because its in-place partition loop has smaller constant factors and better CPU cache locality.

## 5. What changes if you replace breadth-first search with depth-first search?

**Answer**  
Replacing BFS's FIFO queue with DFS's LIFO stack explores one branch deeply before backtracking, sacrificing BFS's shortest-path guarantee on unweighted graphs. Memory trade-offs also flip: DFS uses `O(h)` stack space (great for narrow, deep trees), whereas BFS uses `O(w)` queue space (potentially exponential in branching factor). Both still visit every reachable vertex and edge in `O(V + E)` time.

## 6. How would you explain the difference between greedy algorithms and dynamic programming?

**Answer**  
A greedy algorithm commits irreversibly to the locally best choice at each step, running fast when the greedy-choice property holds. Dynamic programming explores multiple choices and combines optimal results of overlapping subproblems, avoiding wrong local commitments. For coin change with denominations `[1, 3, 4]` and target `6`, greedy picks `4 + 1 + 1` (3 coins), while DP finds the optimal `3 + 3` (2 coins).

## 7. How do memoization and tabulation differ?

**Answer**  
Memoization is top-down DP: recursive calls solve and cache only the subproblems actually needed, at the cost of recursion-stack overhead (and Python's default recursion limit of ~1000). Tabulation is bottom-up DP: nested loops fill a table iteratively in dependency order, eliminating stack risk and often enabling space compression (such as rolling rows from `O(mn)` down to `O(min(m, n))`).

## 8. What distinguishes backtracking from branch and bound?

**Answer**  
Both search a state tree systematically, pruning branches that violate hard constraints. Backtracking targets feasibility or enumeration (like N-Queens or permutations), stopping only on invalid partial states. Branch and bound targets optimization (like TSP or 0/1 knapsack), additionally computing an optimistic bound for each subtree and pruning it whenever that bound cannot beat the best feasible solution found so far.

## 9. How do you prove a loop invariant?

**Answer**  
A loop invariant proof has three parts: **initialization** (show the invariant holds before the first iteration), **maintenance** (assume it holds at the start of an iteration and prove it still holds at the end), and **termination** (combine the invariant with the negated loop condition to deduce correctness, plus show a decreasing variant guarantees the loop ends).

## 10. Why does binary search require a monotonic condition?

**Answer**  
Binary search halves the candidate space in `O(log n)` time only because a single predicate check guarantees every element on one side is strictly disqualified and cannot hide a valid answer. Sorted arrays satisfy this naturally, as do monotonic feasibility tests ("if capacity `c` works, every `c' > c` works"). Without monotonicity, discarding half the range can silently drop the true solution.

## 11. Which inputs make a fixed-pivot quicksort quadratic?

**Answer**  
Inputs that force lopsided `0` and `n - 1` partitions at every step drive quicksort to `O(n²)` time and `O(n)` recursion depth. With a first- or last-element pivot, already-sorted and reverse-sorted arrays trigger this immediately; naive two-way partitioning also degrades on all-equal arrays. Random pivots, median-of-three selection, or three-way partitioning restore expected `O(n log n)` performance.

## 12. How do negative edges affect Dijkstra's algorithm?

**Answer**  
Dijkstra greedily finalizes the closest unvisited vertex assuming future paths through remaining vertices can only add non-negative weight. A negative edge breaks that invariant because a later, longer-looking path can decrease an already-finalized distance and produce wrong shortest paths. Use Bellman-Ford (`O(VE)`) when negative edges are allowed—it also detects reachable negative-weight cycles.

## 13. How does a topological sort detect cycles?

**Answer**  
In Kahn's algorithm, repeatedly dequeue vertices with in-degree `0` and decrement their neighbors' in-degrees; because nodes inside a cycle depend on one another, none ever reaches in-degree `0`, so a cycle exists iff fewer than `|V|` nodes are emitted. Equivalently, DFS-based topological sort detects a cycle when it encounters a back-edge to a currently active (gray) vertex on the recursion stack.

## 14. When does a sliding window fail on signed sums?

**Answer**  
Standard two-pointer sliding windows rely on monotonicity—expanding grows the sum and shrinking reduces it—so each pointer moves strictly forward in `O(n)` time. Negative numbers break this property because adding a negative can shrink the sum and dropping one can enlarge it, causing pointers to miss valid windows. For signed arrays, switch to prefix sums with a hash map (or a monotonic deque for bounded windows).

## 15. What recurrence describes balanced merge sort?

**Answer**  
Balanced merge sort splits an array of size `n` into two halves and merges them in linear time, giving `T(n) = 2T(n/2) + Θ(n)` with `T(1) = Θ(1)`. By Master Theorem Case 2 (`log₂(2) = 1`, matching the `n¹` merge cost), the recursion tree has `log₂ n` levels doing `Θ(n)` work each, yielding `Θ(n log n)` time and `O(n)` auxiliary array space.

## 16. How would you write code to find the first position of a repeated target in a sorted array?

**Answer**  
Use `bisect_left()` in `O(log n)` time and verify that the returned index is in bounds and actually equals `target`—otherwise `bisect_left()` returns the insertion point rather than `-1`.

```python
from bisect import bisect_left

def first_position(nums: list[int], target: int) -> int:
    idx = bisect_left(nums, target)
    if idx < len(nums) and nums[idx] == target:
        return idx
    return -1
```

## 17. How would you merge k sorted streams lazily?

**Answer**  
`heapq.merge()` maintains a min-heap of size `k` holding only the next item from each stream, yielding sorted output lazily in `O(N log k)` time and `O(k)` memory.

```python
import heapq
from collections.abc import Iterable, Iterator
from typing import TypeVar

T = TypeVar("T")

def merge_k_sorted(streams: Iterable[Iterable[T]]) -> Iterator[T]:
    return heapq.merge(*streams)
```

## 18. How could you detect a cycle in a directed dependency graph?

**Answer**  
Use three-color DFS (`0` = unvisited, `1` = active on current path, `2` = fully explored); encountering a neighbor in state `1` proves a directed cycle exists in `O(V + E)` time, while iterating over all keys covers disconnected components.

```python
def has_cycle(graph: dict[str, list[str]]) -> bool:
    state: dict[str, int] = {}

    def dfs(node: str) -> bool:
        state[node] = 1
        for nxt in graph.get(node, ()):
            s = state.get(nxt, 0)
            if s == 1 or (s == 0 and dfs(nxt)):
                return True
        state[node] = 2
        return False

    return any(state.get(n, 0) == 0 and dfs(n) for n in graph)
```

## 19. What approach would you take to find the shortest path through an unweighted maze?

**Answer**  
Run BFS from `start` over walkable (`0`) cells, storing each cell's parent so you can reconstruct the shortest path in `O(R·C)` time once `goal` is dequeued; return `[]` if unreachable or if start/goal is blocked.

```python
from collections import deque

def shortest_maze_path(
    grid: list[list[int]], start: tuple[int, int], goal: tuple[int, int]
) -> list[tuple[int, int]]:
    if not grid or not grid[0]:
        return []
    rows, cols = len(grid), len(grid[0])
    if grid[start[0]][start[1]] or grid[goal[0]][goal[1]]:
        return []

    parent: dict[tuple[int, int], tuple[int, int] | None] = {start: None}
    q = deque([start])
    while q:
        r, c = q.popleft()
        if (r, c) == goal:
            path = []
            cur: tuple[int, int] | None = goal
            while cur is not None:
                path.append(cur)
                cur = parent[cur]
            return path[::-1]
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and not grid[nr][nc] and (nr, nc) not in parent:
                parent[(nr, nc)] = (r, c)
                q.append((nr, nc))
    return []
```

## 20. How would you compute edit distance using two rows?

**Answer**  
Compute Levenshtein distance in `O(m·n)` time and `O(min(m, n))` space by swapping to iterate across the shorter string and retaining only the previous and current DP rows.

```python
def edit_distance(a: str, b: str) -> int:
    if len(a) < len(b):
        a, b = b, a
    prev = list(range(len(b) + 1))
    for i, ch_a in enumerate(a, start=1):
        curr = [i] + [0] * len(b)
        for j, ch_b in enumerate(b, start=1):
            cost = 0 if ch_a == ch_b else 1
            curr[j] = min(prev[j] + 1, curr[j - 1] + 1, prev[j - 1] + cost)
        prev = curr
    return prev[-1]
```

## 21. How would you write code to count ways to climb n steps using jumps of one or two?

**Answer**  
Because `ways(n) = ways(n - 1) + ways(n - 2)` with `ways(0) = ways(1) = 1`, track only the last two counts iteratively for `O(n)` time and `O(1)` space (rejecting negative `n`).

```python
def climb_stairs(n: int) -> int:
    if n < 0:
        raise ValueError("n must be non-negative")
    a, b = 1, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

## 22. How would you select the kth largest value without sorting everything?

**Answer**  
Use iterative Quickselect with a randomized pivot to find target index `len(nums) - k` in `O(n)` average time and `O(1)` extra space without modifying the caller's list; for huge streams with small `k`, prefer a min-heap of size `k` (`O(n log k)`).

```python
import random

def kth_largest(nums: list[int], k: int) -> int:
    if not (1 <= k <= len(nums)):
        raise ValueError("k out of range")
    arr = nums[:]
    target = len(arr) - k
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        pivot_idx = random.randint(lo, hi)
        pivot = arr[pivot_idx]
        arr[pivot_idx], arr[hi] = arr[hi], arr[pivot_idx]
        write = lo
        for i in range(lo, hi):
            if arr[i] < pivot:
                arr[write], arr[i] = arr[i], arr[write]
                write += 1
        arr[write], arr[hi] = arr[hi], arr[write]
        if write == target:
            return arr[write]
        if write < target:
            lo = write + 1
        else:
            hi = write - 1
    raise RuntimeError("unreachable")
```

## 23. How could you generate all unique permutations of a word with repeated letters?

**Answer**  
Count character frequencies with `Counter` and backtrack only over distinct characters with positive remaining counts, decrementing and restoring counts to avoid generating duplicate branches altogether.

```python
from collections import Counter

def unique_permutations(word: str) -> list[str]:
    counts = Counter(word)
    result: list[str] = []
    buf: list[str] = []

    def backtrack() -> None:
        if len(buf) == len(word):
            result.append("".join(buf))
            return
        for ch in list(counts):
            if counts[ch] > 0:
                counts[ch] -= 1
                buf.append(ch)
                backtrack()
                buf.pop()
                counts[ch] += 1

    backtrack()
    return result
```

## 24. How would you verify a greedy scheduling rule using a counterexample or proof?

**Answer**  
First test your rule against small, exhaustive inputs (e.g., all combinations of 3–5 intervals) compared to a brute-force oracle to catch failing heuristics like "shortest duration" or "earliest start." If it survives, prove optimality via an **exchange argument**: take any optimal schedule, swap its first task with your greedy choice (e.g., earliest finish time), and show the resulting schedule remains feasible and no smaller.
