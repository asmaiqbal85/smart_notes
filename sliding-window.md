# Sliding window

Track a contiguous run of an array with two moving edges so you can answer "best subarray/substring" questions in one O(n) pass.

## Detail

You keep a **window** — a start and end index. Expand the `right` edge to include a new element; when the window breaks a rule (too long, too many distinct chars, sum too big), shrink from the `left` until it's valid again. Each element enters and leaves the window at most once, so the total work is O(n), not O(n²).

Two flavors: **fixed-size** (window length is constant, slide it along) and **variable-size** (grow/shrink to satisfy a condition, as below). Use it for "longest/shortest/max-sum contiguous ..." on arrays or strings.

## Minimal example

```python
def longest_unique(s):
    seen = {}
    left = best = 0
    for right, c in enumerate(s):
        if c in seen and seen[c] >= left:
            left = seen[c] + 1      # jump past the duplicate
        seen[c] = right
        best = max(best, right - left + 1)
    return best
```

Why: `seen[c] >= left` is the guard that matters — a duplicate *outside* the current window is stale and must be ignored, or you'd shrink the window wrongly.

## Recall

> What makes a sliding window O(n) rather than O(n²), and when do you move the left edge?
