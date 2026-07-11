# Quicksort

Quicksort picks a **pivot**, partitions the array into smaller-than and larger-than the pivot, then recurses on each side — O(n log n) average, in place.

## Detail

Choose a **pivot** element. **Partition**: rearrange so everything smaller sits left of the pivot and everything larger sits right — now the pivot is in its final position. Recurse on the left and right chunks.

- **Average: O(n log n)**, and fast in practice with a small constant and no extra array (in place).
- **Worst: O(n²)** — a consistently bad pivot (e.g. always the smallest, which happens on already-sorted input with a naive end-pivot) splits off just one element each time.
- **Not stable** — equal elements can be reordered.

Randomizing or median-of-three pivot selection makes the worst case vanishingly unlikely. It's the default sort in many libraries for its speed on random data.

## Minimal example

```python
def quicksort(a):
    if len(a) <= 1: return a
    pivot = a[len(a) // 2]           # middle, not end
    less  = [x for x in a if x < pivot]
    equal = [x for x in a if x == pivot]
    more  = [x for x in a if x > pivot]
    return quicksort(less) + equal + quicksort(more)
```

Why: picking the *middle* (or random) pivot dodges the O(n²) trap that a fixed end-pivot hits on already-sorted input.

## Recall

> What causes quicksort's O(n²) worst case, and how do you make it unlikely?
