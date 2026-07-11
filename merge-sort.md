# Merge sort

Merge sort splits the array in half, sorts each half recursively, then merges the two sorted halves — guaranteed O(n log n).

## Detail

It's **divide and conquer**: keep halving until each piece has one element (already sorted), then **merge** pairs back together in order. Merging two sorted lists is a single linear pass with two pointers, always taking the smaller front element.

- **Time: O(n log n)** always — log n levels of splitting, O(n) work merging each level. No bad inputs.
- **Space: O(n)** — merging needs a scratch array, unlike quicksort's in-place partition.
- **Stable**: equal elements keep their original order.

Prefer it over quicksort when you need a worst-case guarantee or stability (e.g. sorting linked lists, external/large data).

## Minimal example

```python
def merge(a, b):
    out, i, j = [], 0, 0
    while i < len(a) and j < len(b):
        if a[i] <= b[j]: out.append(a[i]); i += 1
        else:            out.append(b[j]); j += 1
    return out + a[i:] + b[j:]
```

Why: `<=` (not `<`) is what keeps the sort **stable** — on a tie it takes from the left half first, preserving original order.

## Recall

> Why is merge sort O(n log n) on *every* input, and what does it cost that quicksort doesn't?
