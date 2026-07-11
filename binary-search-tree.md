# Binary search tree (BST)

A BST is a binary tree where every left descendant is smaller and every right descendant is larger, giving O(log n) search on a **balanced** tree.

## Detail

Each node has up to two children. The **BST invariant**: for any node, everything in its left subtree is less and everything in its right subtree is greater. So searching is like binary search — compare, then go left or right, halving the remaining nodes each step.

That O(log n) holds only when the tree is **balanced** (short and bushy). Insert already-sorted data and the tree degrades into a straight line — effectively a linked list — and search becomes O(n). Self-balancing variants (AVL, red-black) fix this. Bonus: an **in-order** traversal of a BST visits values in sorted order.

## Minimal example

```python
def search(node, key):
    while node:
        if key == node.val: return node
        node = node.left if key < node.val else node.right
    return None
```

Why: the `key < node.val` test is the invariant in action — it discards a whole subtree each step, which is what buys O(log n).

## Recall

> How does the BST invariant let a search discard half the tree at each step, and what input collapses that back to O(n)?
