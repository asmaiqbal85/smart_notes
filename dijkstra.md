# Dijkstra's algorithm

Dijkstra finds the shortest path from one source to every node in a graph with **non-negative** edge weights, using a min-heap to always expand the closest unsettled node.

## Detail

Keep a tentative distance to every node (source = 0, others = ∞) and a **min-heap** (priority queue) of `(distance, node)`. Repeatedly pop the smallest-distance node, mark it **settled**, and **relax** its edges: if going through it reaches a neighbor more cheaply, update that neighbor's distance and push it.

The key claim: because all weights are non-negative, the first time a node is popped its distance is already final — no later path can beat it. That's exactly why a **negative** edge breaks Dijkstra: it could improve a node you already settled, but you never revisit it. Time is O((V+E) log V) with a heap.

## Minimal example

```python
import heapq
def dijkstra(graph, src):          # graph: node -> [(nbr, weight)]
    dist = {src: 0}
    pq = [(0, src)]
    while pq:
        d, u = heapq.heappop(pq)
        if d > dist.get(u, float("inf")): continue   # stale entry
        for v, w in graph[u]:
            nd = d + w
            if nd < dist.get(v, float("inf")):
                dist[v] = nd
                heapq.heappush(pq, (nd, v))
    return dist
```

Why: the `if d > dist[u]: continue` skip is essential — heapq can't update a key, so outdated `(distance, node)` pairs linger and must be ignored when popped.

## Recall

> Why does a single negative edge weight break Dijkstra, given how it settles nodes?
