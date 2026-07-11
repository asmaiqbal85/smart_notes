# Recursion

A recursive function solves a problem by calling itself on a smaller version, stopping at a **base case** that needs no further calls.

## Detail

Every recursion needs two parts: a **base case** (the smallest input, answered directly) and a **recursive case** (reduce the input, then call yourself). Miss or never reach the base case and you recurse forever — a **stack overflow**, because each call adds a frame to the call stack.

Mental model: trust that the recursive call returns the right answer for the smaller input, then just combine. Recursion shines on nested/branching structures (trees, nested lists) where the shape is itself recursive.

## Minimal example

```python
def factorial(n):
    if n <= 1:        # base case
        return 1
    return n * factorial(n - 1)   # smaller input
```

Why: `n <= 1` (not `n == 1`) is the safe base case — it also stops `factorial(0)` and negative slips, so you can't blow the stack by overshooting.

## Recall

> Why does every recursion need a base case, and what happens at runtime if it's never reached?
