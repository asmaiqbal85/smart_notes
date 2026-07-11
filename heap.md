# Heap / priority queue

A heap is a tree that always keeps the smallest (or largest) element at the top, giving O(log n) insert and O(log n) removal of that extreme.

## Detail

A **priority queue** hands out items by priority rather than arrival order; a **heap** is the usual way to build one. A **min-heap** keeps the minimum at the root: every parent is ≤ its children (the *heap property*). It's stored compactly in an array, no pointers.

- **Peek** the min: O(1) — it's just the root.
- **Push / pop**: O(log n) — the element bubbles up or down one level per step to restore the heap property.

Reach for it when you repeatedly need "the current best/worst": Dijkstra, merging k sorted lists, or top-k. To get **top-k largest**, keep a min-heap of size k and evict the smallest.

## Minimal example

```python
import heapq
h = []
heapq.heappush(h, 5)
heapq.heappush(h, 1)
heapq.heappop(h)     # -> 1  (smallest)
```

Why: Python's `heapq` is a **min**-heap only — for a max-heap push negated values (`-x`) and negate again on the way out.

## Recall

> Why is peeking the top of a heap O(1) while push and pop are O(log n)?
