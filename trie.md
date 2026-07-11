# Trie (prefix tree)

A trie stores strings by character along a tree path, so each node represents a **prefix** and lookups or prefix queries cost O(length of the key), independent of how many keys are stored.

## Detail

A **prefix** is a leading part of a string ("ca" is a prefix of "cat"). In a trie, each edge is labelled with a character; walking from the root spells out a prefix, and shared prefixes share the same path. So "cat" and "car" share the `c → a` nodes and split at the last character.

Because you follow one node per character, insert/search take O(L) for a key of length L — you never compare against other stored keys. This makes tries strong for autocomplete and prefix matching. The cost is memory: many sparse child pointers.

The subtlety: a node being present does **not** mean a word ends there. You need an explicit **end-of-word marker**, or "car" being stored would make "ca" look like a stored word too.

## Minimal example

```python
def insert(root, word):
    node = root
    for ch in word:
        node = node.setdefault(ch, {})   # descend, creating child nodes
    node["$"] = True                     # end-of-word marker
```

Why: the `"$"` marker distinguishes a stored word from a mere prefix on the path — without it you can't tell "car" (a word) from "ca" (just a waypoint).

## Recall

> Why does a trie need an explicit end-of-word marker rather than treating every node as a stored word?
