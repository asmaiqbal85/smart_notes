# Stack

A stack adds and removes items at the **same** end, so the most recently added item comes out first (LIFO).

## Detail

**LIFO** = last in, first out — like a stack of plates: you take the top one. Two operations: **push** (add to the top) and **pop** (remove the top). Both are O(1).

Reach for a stack whenever you need to undo or reverse the most recent thing: undo history, browser back, matching brackets, and the call stack behind recursion and backtracking.

## Minimal example

```python
stack = []
stack.append(1); stack.append(2)
stack.pop()          # -> 2  (newest)
```

Why: `list.pop()` with no index removes from the *end* in O(1) — that's what makes a bare list a valid stack; popping the front (`pop(0)`) would be O(n).

## Recall

> Why does a bare Python list work as a stack, and what breaks if you pop from the front instead of the end?
