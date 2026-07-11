# smart-notes — pack index

Fast-review coding notes for exams and interviews. Each note is a single-screen retrieval cue that leads with the answer and ends with one recall prompt.

**How to use this index:** it's a map, not a study surface. Don't revise *from* this page — open a note, answer its recall prompt from memory first, then check. Space your passes over days. (See [CLAUDE.md](./CLAUDE.md) for the review protocol, [spec.md](./spec.md) for the note format, and [PROCESS.md](./PROCESS.md) to add more.)

22 notes, grouped by theme:

## Foundations
- [Big-O notation](./big-o-notation.md) — how cost grows with input; drop constants and lower-order terms
- [Recursion](./recursion.md) — a function calling itself toward a base case

## Linear structures
- [Hash table](./hash-table.md) — key→index for average O(1) lookup; collisions degrade it
- [Linked list](./linked-list.md) — nodes chained by pointers; O(1) rewire, O(n) index
- [Stack](./stack.md) — LIFO; add/remove at the same end
- [Queue](./queue.md) — FIFO; add at back, remove at front

## Trees & heaps
- [Binary search tree (BST)](./binary-search-tree.md) — left < node < right; O(log n) when balanced
- [Heap / priority queue](./heap.md) — smallest (or largest) always at the root
- [Trie (prefix tree)](./trie.md) — strings stored char-by-char; O(length) prefix queries

## Graphs
- [Graph representation](./graph-representation.md) — adjacency list vs matrix trade-off
- [Breadth-first search (BFS)](./bfs.md) — level-by-level via a queue; shortest path unweighted
- [Depth-first search (DFS)](./dfs.md) — dive then backtrack via a stack/recursion
- [Dijkstra's algorithm](./dijkstra.md) — shortest path with non-negative weights via a min-heap
- [Topological sort](./topological-sort.md) — dependency order of a DAG; detects cycles
- [Union-Find (disjoint set union)](./union-find.md) — near-O(1) group membership with path compression

## Searching & array techniques
- [Binary search](./binary-search.md) — halve a sorted range each step, O(log n)
- [Two pointers](./two-pointers.md) — two indices over a sorted array, O(n) instead of O(n²)
- [Sliding window](./sliding-window.md) — a moving contiguous run for best-subarray questions

## Sorting
- [Merge sort](./merge-sort.md) — divide, sort halves, merge; guaranteed O(n log n), stable
- [Quicksort](./quicksort.md) — pivot-partition-recurse; O(n log n) average, in place

## Paradigms
- [Dynamic programming (DP)](./dynamic-programming.md) — cache overlapping subproblems
- [Backtracking](./backtracking.md) — choose / explore / un-choose with pruning
