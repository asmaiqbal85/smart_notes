# Queue

A queue adds at one end and removes at the other, so the oldest item comes out first (FIFO).

## Detail

**FIFO** = first in, first out — like a checkout line: first person in is first served. You **enqueue** at the back and **dequeue** from the front. Both are O(1) when you use the right structure.

Reach for a queue when order of arrival must be preserved: task scheduling, print jobs, and breadth-first search, which processes nodes in the order it discovers them.

## Minimal example

```python
from collections import deque
q = deque()
q.append(1); q.append(2)
q.popleft()          # -> 1  (oldest)
```

Why: use `deque.popleft()`, not `list.pop(0)` — popping a list's front is O(n) because every remaining element shifts down one slot.

## Recall

> Why is `deque.popleft()` O(1) for a queue when `list.pop(0)` is O(n)?
