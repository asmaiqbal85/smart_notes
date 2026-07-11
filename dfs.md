# Depth-first search (DFS)

DFS explores a graph by going as deep as possible down one path before backtracking, using a **stack** (or recursion).

## Detail

DFS commits to a neighbor, then that node's neighbor, diving until it dead-ends, then **backtracks** to the last node with an unexplored branch. It's driven by a **stack** (last in, first out) — explicitly, or implicitly via the call stack when written recursively. A **visited** set prevents revisiting.

DFS does *not* give shortest paths (it may reach a node by a long route first). Use it for: does a path exist, cycle detection, topological sort, and exploring/counting connected regions. Time O(V + E), like BFS; the difference is *order*, not cost.

## Minimal example

```python
def dfs(graph, node, visited):
    if node in visited:
        return
    visited.add(node)
    for nb in graph[node]:
        dfs(graph, nb, visited)
```

Why: the `if node in visited: return` guard is the base case — without it, any cycle in the graph recurses forever.

## Recall

> How does DFS differ from BFS in traversal order, and why can't it be trusted for shortest paths?
