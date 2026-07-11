# Binary search

Find a target in a **sorted** array by repeatedly halving the search range, giving O(log n) time.

## Detail

The array must be sorted first. Keep two bounds, `low` and `high`, marking the range that could still contain the target. Look at the middle element: if it's the target, done; if it's too small, discard the left half by moving `low`; if too big, discard the right half by moving `high`. Each step throws away half the remaining elements, so n items take about log₂(n) steps — 1,000,000 items in ~20 checks.

**Sorted** means elements are in order (ascending here). **O(log n)** means the work grows by one step each time the input doubles.

## Minimal example

```python
def bsearch(a, target):
    low, high = 0, len(a) - 1
    while low <= high:
        mid = (low + high) // 2
        if a[mid] == target: return mid
        if a[mid] < target: low = mid + 1
        else: high = mid - 1
    return -1
```

Why: `low <= high` (not `<`) is the classic bug — with `<` you miss the case where the target is the last remaining single element.

## Recall

> Why does binary search need a sorted array, and what makes it O(log n)?
