# Graph representation

A graph is usually stored either as an **adjacency list** (each node keeps its neighbors) or an **adjacency matrix** (a V×V grid of edge flags).

## Detail

For a graph with **V** nodes and **E** edges:

- **Adjacency list** — a map from each node to the list of its neighbors. Space is **O(V + E)**, and iterating a node's neighbors is fast. "Is there an edge u→v?" costs O(degree of u). Best for **sparse** graphs (few edges), which is most real-world graphs.
- **Adjacency matrix** — a V×V table where cell `[u][v]` marks an edge. Space is **O(V²)** regardless of edge count, but "is there an edge u→v?" is O(1). Best for **dense** graphs or when you constantly test specific edges.

Most algorithms (BFS, DFS, Dijkstra) assume an adjacency list because they walk neighbors.

## Minimal example

```python
# adjacency list: node -> neighbors
graph = {
    "A": ["B", "C"],
    "B": ["C"],
    "C": [],
}
for neighbor in graph["A"]:   # iterate A's edges
    ...
```

Why: the list stores only edges that exist (O(V+E)), so on a sparse graph it uses far less memory than a matrix's fixed O(V²) — the deciding factor in the choice.

## Recall

> When would you pick an adjacency matrix over a list, given their O(V²) vs O(V+E) space costs?
