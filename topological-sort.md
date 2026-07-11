# Topological sort

A topological sort orders the nodes of a **DAG** (directed acyclic graph) so that every edge points forward — each node comes before all nodes it points to.

## Detail

A **DAG** is a directed graph with no cycles. A topological order answers "what sequence respects all the dependencies?" — e.g. course prerequisites or build steps.

**Kahn's algorithm** (BFS style): compute each node's **indegree** (number of edges pointing into it). Start a queue with all indegree-0 nodes (nothing depends on them). Repeatedly remove one, append it to the order, and decrement its neighbors' indegrees; any that hit 0 enter the queue.

The cycle test falls out for free: if the final order has fewer than V nodes, some nodes never reached indegree 0, so a **cycle** exists and no valid order is possible.

## Minimal example

```python
from collections import deque
def toposort(graph, indeg):        # indeg: node -> incoming edge count
    q = deque([n for n in graph if indeg[n] == 0])
    order = []
    while q:
        u = q.popleft()
        order.append(u)
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0: q.append(v)
    return order if len(order) == len(graph) else None   # None = cycle
```

Why: `len(order) == len(graph)` is the cycle check — a leftover node never dropped to indegree 0, which only happens when a cycle keeps feeding it edges.

## Recall

> How does Kahn's algorithm both build the order and detect that the graph has a cycle?
