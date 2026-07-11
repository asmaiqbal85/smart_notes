# Linked list

A linked list stores each value in a **node** that points to the next node, so items live anywhere in memory instead of in one contiguous block.

## Detail

Each **node** holds a value and a reference (`next`) to the following node; the list is just a pointer to the first node (the **head**). The last node points to nothing (`None`).

Trade-off vs. an array:

- **Insert/delete at a known spot: O(1)** — just rewire two pointers, no shifting.
- **Access by index: O(n)** — no jumping; you must walk from the head.

So reach for a linked list when you rewire the middle a lot and rarely index. The universal bug is losing the rest of the list by overwriting a `next` before you've saved it.

## Minimal example

```python
def reverse(head):
    prev = None
    while head:
        nxt = head.next   # save before overwriting
        head.next = prev
        prev, head = head, nxt
    return prev
```

Why: saving `head.next` into `nxt` first is the crux — once you set `head.next = prev`, the original link is gone, so you'd lose the rest of the list without it.

## Recall

> Why is inserting into a linked list O(1) but indexing O(n), and what must you save before reversing a pointer?
