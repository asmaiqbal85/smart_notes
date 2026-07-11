# Big-O notation

Big-O describes how an algorithm's cost grows as the input grows, keeping only the dominant term and ignoring constants.

## Detail

It answers "what happens as n gets large?", not "how many milliseconds?". You drop constants and lower-order terms because they stop mattering at scale: 3n + 50 becomes O(n). It usually describes the **worst case** unless stated otherwise.

Common growth rates, best to worst:

- **O(1)** constant — same cost regardless of n (hash lookup).
- **O(log n)** — halves the problem each step (binary search).
- **O(n)** linear — one pass (scanning a list).
- **O(n log n)** — good sorts (mergesort).
- **O(n²)** quadratic — nested loop over the same data.
- **O(2ⁿ)** exponential — every subset; infeasible fast.

Rule of thumb: nested loops over the same input multiply (two → n²); halving each step adds a log n.

## Recall

> Why does 3n + 50 simplify to O(n), and what does Big-O actually measure?
