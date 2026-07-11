# Union-Find (disjoint set union)

Union-Find tracks a collection of disjoint groups and answers "are these two elements in the same group?" in near-constant time, using **find** (which group?) and **union** (merge two groups).

## Detail

Each element points to a **parent**; following parents leads to a **root** that names the group. Two elements are in the same group iff they share a root.

- **find(x)** — walk to x's root.
- **union(x, y)** — attach one root under the other, merging the groups.

Naively these degrade toward O(n) as chains grow. Two optimizations fix that:

- **Path compression** — during `find`, repoint each visited node straight at the root, flattening the tree for next time.
- **Union by rank/size** — always attach the smaller tree under the larger, keeping trees shallow.

Together they give **amortized near-O(1)** per operation (inverse-Ackermann, effectively constant). Used for connected components, cycle detection in Kruskal's MST, and grouping.

## Minimal example

```python
def find(parent, x):
    while parent[x] != x:
        parent[x] = parent[parent[x]]   # path compression: point at grandparent
        x = parent[x]
    return x
```

Why: the `parent[x] = parent[parent[x]]` line is path compression — it flattens the chain as it climbs, so repeated `find`s on the same branch stay fast instead of re-walking a long path.

## Recall

> How does path compression keep `find` fast, and what does it change about the tree as it runs?
