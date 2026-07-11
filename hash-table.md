# Hash table

A hash table stores key–value pairs and gives average **O(1)** lookup, insert, and delete by turning each key into an array index.

## Detail

A **hash function** maps a key to a bucket (an array slot). To read a key, you hash it and jump straight to its bucket — no scanning. Two keys can hash to the same bucket (a **collision**); the common fix is **chaining**, where each bucket holds a small list of entries that share that slot.

Average operations are O(1). **Worst case** is O(n): if every key collides into one bucket, lookup degrades to scanning a list. A good hash function plus keeping the table from getting too full keeps you near the average.

## Minimal example

```python
counts = {}
for word in text.split():
    counts[word] = counts.get(word, 0) + 1
```

Why: `.get(word, 0)` supplies a default so the first sighting of a key doesn't raise `KeyError` — the standard "count things" pattern.

## Recall

> What gives a hash table O(1) average lookup, and what turns it into O(n)?
