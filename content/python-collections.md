---
title: "Mutability, Dictionaries, Tuples & Sets"
slug: python-collections
lang: python
category: basics
tags: [mutable, immutable, aliasing, copy, deepcopy, dict, dictionary, tuple, unpacking, set, union, intersection]
level: beginner
order: 3
source_slides: "50-65"
packages:
  - name: standard library
    version: "3.14"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "What assignment really copies, plus dict, tuple and set syntax."
sources:
  - title: "Python tutorial: Data structures"
    url: "https://docs.python.org/3/tutorial/datastructures.html"
  - title: "Python docs: copy"
    url: "https://docs.python.org/3/library/copy.html"
---

## Mutable vs immutable
### Which is which
| Type | Literal | Mutable |
|---|---|---|
| `int`, `float`, `complex`, `bool` | `32`, `0.1`, `2+3j`, `True` | no |
| `str` | `"text"` | no |
| `tuple` | `(1, 2)` | no |
| `list` | `[1, 2]` | yes |
| `dict` | `{"a": 1}` | yes |
| `set` | `{1, 2}` | yes |

### Immutable: assigning a new value rebinds one name
```python
x = 32
y = x
x = 10
y        # 32
```

### Mutable: two names, one object
Assignment shares the reference, so a change is visible through both names.
```python
left = [32, 10]
right = left
left[1] = 5
right    # [32, 5]
```

### Copy: shallow vs deep
`copy()` copies the outer container only; `deepcopy()` copies everything inside too.
```python
import copy

original = [1, [2, 3]]
shallow = original.copy()
deep = copy.deepcopy(original)
original[1].append(4)
shallow  # [1, [2, 3, 4]]
deep     # [1, [2, 3]]
```

### Equal values (`==`) vs same object (`is`)
```python
a = [1, 2]
b = [1, 2]
c = a
a == b   # True
a is b   # False
a is c   # True
```

## Dictionaries
### Create, read, add, delete
Keys and values can have different types; keys must be immutable.
```python
tel = {"anna": 5752, "bob": 5578}
tel["anna"]              # 5752
tel["eva"] = 5915        # {'anna': 5752, 'bob': 5578, 'eva': 5915}
tel.get("unknown", 0)    # 0
tel.pop("bob")           # 5578
del tel["eva"]
tel                      # {'anna': 5752}
mixed = {"a": 1, "b": 2, 3: "hello"}
mixed[3]                 # 'hello'
```

### Keys, values, items
Insertion order is kept. `in` checks keys.
```python
tel = {"anna": 5752, "bob": 5578}
list(tel.keys())      # ['anna', 'bob']
list(tel.values())    # [5752, 5578]
list(tel.items())     # [('anna', 5752), ('bob', 5578)]
"anna" in tel         # True
5752 in tel           # False
for key, value in tel.items():
    print(key, value)
```

### Merge and build
```python
defaults = {"sep": ",", "header": True}
defaults | {"sep": ";"}               # {'sep': ';', 'header': True}
dict(zip(["a", "b"], [1, 2]))         # {'a': 1, 'b': 2}
{n: n**2 for n in range(3)}           # {0: 0, 1: 1, 2: 4}
```

## Tuples
### Create and index
Parentheses are optional; the comma makes the tuple.
```python
t = 12345, 54321, "hello"
t[0]             # 12345
t[-1]            # 'hello'
t[1:]            # (54321, 'hello')
single = (42,)   # (42,)
len(single)      # 1
t.count(12345)   # 1
t.index("hello") # 2
```

### Unpack
```python
first, second = (10, 20)
first                            # 10
first, second = second, first    # swap
first                            # 20
head, *rest = [1, 2, 3]
rest                             # [2, 3]
```

## Sets
### Create and change
Unique items, no order, no indexing.
```python
s = set(["a", "b", "c", "a"])   # {'a', 'b', 'c'}
s.add("d")                      # {'a', 'b', 'c', 'd'}
s.discard("b")                  # {'a', 'c', 'd'}
s.discard("zzz")                # {'a', 'c', 'd'}
"a" in s                        # True
```

### Compare two sets
| Operator | Method | Meaning |
|---|---|---|
| `a & b` | `a.intersection(b)` | in both |
| `a \| b` | `a.union(b)` | in either |
| `a - b` | `a.difference(b)` | in `a` only |
| `a ^ b` | `a.symmetric_difference(b)` | in exactly one |
| `a <= b` | `a.issubset(b)` | all of `a` is in `b` |

```python
{1, 2, 3} & {2, 3, 4}               # {2, 3}
{1, 2} | {2, 3}                     # {1, 2, 3}
{1, 2, 3} - {2}                     # {1, 3}
{1, 2} ^ {2, 3}                     # {1, 3}
{1, 2} <= {1, 2, 3}                 # True
{"a", "b", "c"}.difference(("a", "b"))   # {'c'}
```

## Common pitfalls
- **`{}` is an empty dict**; an empty set is `set()`.
- **`(42)` is just 42**; a one-element tuple needs the comma, `(42,)`.
- **`tel["missing"]`** raises `KeyError`; `tel.get("missing")` returns `None`.
- **`remove()` on a set** raises `KeyError` for a missing item; `discard()` does not.
- **`is` for values**: compare values with `==`; keep `is` for `None`.
