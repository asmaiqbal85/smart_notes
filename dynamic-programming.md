# Dynamic programming (DP)

DP solves a problem by breaking it into overlapping subproblems and storing each subproblem's answer once, so it's never recomputed.

## Detail

DP applies when two things hold: **overlapping subproblems** (the same smaller problem shows up again and again) and **optimal substructure** (the best answer is built from best answers to subproblems). Storing solved subproblems turns exponential recomputation into polynomial time.

Two styles:

- **Top-down (memoization)** — ordinary recursion plus a cache; compute lazily, only what's needed.
- **Bottom-up (tabulation)** — fill a table from the smallest subproblem up; no recursion.

The hard part is naming the **state** (what inputs identify a subproblem) and the **recurrence** (how a state's answer combines smaller states). Get those two right and the code is mechanical.

## Minimal example

```python
from functools import lru_cache

@lru_cache(None)
def fib(n):
    if n < 2: return n
    return fib(n - 1) + fib(n - 2)
```

Why: `@lru_cache` is the whole idea in one line — it caches each `fib(n)`, collapsing the exponential O(2ⁿ) call tree down to O(n).

## Recall

> Why does DP require overlapping subproblems to pay off, and how do memoization and tabulation differ in the order they fill answers?
