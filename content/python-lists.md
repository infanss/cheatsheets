---
title: "Python Lists & Slicing"
slug: python-lists
lang: python
category: basics
tags: [list, slicing, indexing, append, extend, insert, pop, remove, sort, sorted, reverse, copy]
level: beginner
order: 1
source_slides: "35-43"
packages:
  - name: standard library
    version: "3.14"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Index, slice, change, sort and combine lists."
sources:
  - title: "Python tutorial: More on lists"
    url: "https://docs.python.org/3/tutorial/datastructures.html#more-on-lists"
---

## Indexing and slicing
### One element: `items[i]`
Counting starts at 0; negative indices count from the end.
```python
items = [1, 2, 3, 4, 5]
items[0]       # 1
items[2]       # 3
items[-1]      # 5
items[-2]      # 4
```

### Several elements: `items[start:stop:step]`
`start` is included, `stop` is excluded. All three parts are optional.
```python
items = [1, 2, 3, 4, 5]
items[2:4]     # [3, 4]
items[:3]      # [1, 2, 3]
items[3:]      # [4, 5]
items[::2]     # [1, 3, 5]
items[1:5:2]   # [2, 4]
items[::-1]    # [5, 4, 3, 2, 1]
items[:-2]     # [1, 2, 3]
```

### Mixed types and nesting
```python
mixed = [3, 2 + 3j, "hello", [10, 20]]
mixed[1], mixed[2]   # ((2+3j), 'hello')
mixed[3][0]          # 10
```

## Add, remove, replace
### Add
All three change the list in place and return `None`.
```python
items = [1, 2, 3]
items.append(4)         # [1, 2, 3, 4]
items.extend([5, 6])    # [1, 2, 3, 4, 5, 6]
items.insert(1, 99)     # [1, 99, 2, 3, 4, 5, 6]
```

### Remove
`pop()` returns the removed element; `remove()` deletes the first matching value.
```python
items = [1, 99, 2, 3, 4]
items.pop()        # 4
items.pop(1)       # 99
items.remove(3)    # [1, 2]
del items[0]       # items is now [2]
```

### Replace
```python
items = [1, 2, 3, 4]
items[0] = 10         # [10, 2, 3, 4]
items[1:3] = [7, 8]   # [10, 7, 8, 4]
```

## Order and combine
### Sort
`sort()` changes the list and returns `None`; `sorted()` returns a new list.
```python
items = [3, 1, 2]
sorted(items)                  # [1, 2, 3]
sorted(items, reverse=True)    # [3, 2, 1]
items.sort()                   # [1, 2, 3]
sorted(["bbb", "a", "cc"], key=len)   # ['a', 'cc', 'bbb']
```

### Reverse
`reverse()` works in place; `[::-1]` makes a new list.
```python
items = [1, 2, 3]
items[::-1]        # [3, 2, 1]
items.reverse()    # [3, 2, 1]
```

### Concatenate and repeat
```python
[1, 2] + [3, 4]    # [1, 2, 3, 4]
[1, 2] * 3         # [1, 2, 1, 2, 1, 2]
```

## Inspect and copy
### Length, count, position, membership
```python
items = [3, 1, 2, 1]
len(items)         # 4
items.count(1)     # 2
items.index(2)     # 2
2 in items         # True
7 not in items     # True
```

### Copy
`copy()` is shallow: the new list is separate, nested objects are still shared.
```python
items = [1, [2, 3]]
clone = items.copy()    # same as items[:]
clone[0] = 100
clone[1].append(4)
items                   # [1, [2, 3, 4]]
clone                   # [100, [2, 3, 4]]
```

### List all methods
```python
[name for name in dir(list) if not name.startswith("_")]
```
In IPython: type `items.` and press Tab.

## Common pitfalls
- **`items = items.sort()`** sets `items` to `None`; use `items.sort()` or `items = sorted(items)`.
- **`append([5, 6])`** adds one nested list; `extend([5, 6])` adds two elements.
- **`other = items`** is a second name for the same list, not a copy: see [Mutability, Dictionaries, Tuples & Sets](#/python/python-collections).
