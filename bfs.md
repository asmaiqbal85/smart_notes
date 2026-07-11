# Breadth-first search (BFS)

BFS explores a graph level by level from a start node, using a **queue**, so it finds the shortest path in an unweighted graph.

## Detail

A **graph** is nodes joined by edges. BFS visits all neighbors at distance 1, then all at distance 2, and so on. It uses a **queue** (first in, first out) to hold nodes waiting to be explored, and a **visited** set so it never processes a node twice.

Because it fans out in rings of increasing distance, the *first* time BFS reaches a node it has done so by a path with the fewest edges — that's why it gives shortest paths when every edge counts the same. Time is O(V + E): each node and edge seen once.

## Minimal example

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    q = deque([start])
    while q:
        node = q.popleft()
        for nb in graph[node]:
            if nb not in visited:
                visited.add(nb)     # mark on enqueue, not dequeue
                q.append(nb)
```

Why: mark visited *when you enqueue*, not when you dequeue — otherwise a node can be queued several times before it's processed and you do duplicate work.

## Recall

> Why does BFS find the shortest path in an unweighted graph, and what data structure drives it?
