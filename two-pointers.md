# Two pointers

Walk two indices through a **sorted** array instead of nesting two loops, turning an O(n²) search into O(n).

## Detail

You keep two indices — often `left` at the start and `right` at the end — and move them toward each other based on what you see. Because the array is **sorted**, each comparison tells you which pointer to move, so you never re-scan: every element is visited at most once.

Classic use: "find two numbers that sum to a target." If the current pair sums too low, move `left` up (need a bigger number); too high, move `right` down. The sortedness is what makes this valid — without it, moving a pointer tells you nothing.

## Minimal example

```python
def two_sum(a, target):        # a is sorted
    left, right = 0, len(a) - 1
    while left < right:
        s = a[left] + a[right]
        if s == target: return (left, right)
        if s < target: left += 1
        else: right -= 1
    return None
```

Why: moving the pointer *toward* the needed value is the whole trick — it discards a candidate every step, which is why it's O(n) not O(n²).

## Recall

> In two-pointer two-sum, why does the array have to be sorted, and which pointer moves when the sum is too small?
