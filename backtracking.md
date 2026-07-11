# Backtracking

Backtracking builds a solution one choice at a time and abandons a path (backtracks) the moment it can't lead to a valid answer.

## Detail

It's a guided brute force over a tree of choices: **choose** an option, **explore** the rest recursively, then **un-choose** (undo the choice) before trying the next option. The undo is what makes it backtracking — you reuse the same state instead of copying it.

The speed-up over blind brute force is **pruning**: if a partial solution already violates a constraint, you skip its entire subtree instead of finishing it. Used for permutations, combinations, subsets, N-queens, Sudoku, and word-search grids.

## Minimal example

```python
def permute(nums, path, used, out):
    if len(path) == len(nums):
        out.append(path[:])          # copy the completed path
        return
    for i, n in enumerate(nums):
        if used[i]: continue
        used[i] = True; path.append(n)      # choose
        permute(nums, path, used, out)      # explore
        used[i] = False; path.pop()         # un-choose
```

Why: the `path[:]` copy is essential — `path` is mutated in place, so appending it directly would store a reference that later ends up empty.

## Recall

> Why does the un-choose step let backtracking reuse one shared state, and how does pruning make it faster than plain brute force?
