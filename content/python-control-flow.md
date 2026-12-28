---
title: "Control Flow, Iteration & Comprehensions"
slug: python-control-flow
lang: python
category: basics
tags: [if, elif, else, for, while, break, continue, range, enumerate, zip, comprehension, any, all, truthiness]
level: beginner
order: 4
source_slides: "66-76"
packages:
  - name: standard library
    version: "3.14"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Conditions, loops, comprehensions and the built-ins that go with them."
sources:
  - title: "Python tutorial: More control flow tools"
    url: "https://docs.python.org/3/tutorial/controlflow.html"
  - title: "Python docs: Built-in functions"
    url: "https://docs.python.org/3/library/functions.html"
---

## Conditions
### if / elif / else
Blocks are defined by indentation.
```python
score = 75
if score >= 90:
    grade = "A"
elif score >= 70:
    grade = "B"
else:
    grade = "C"
grade                                # 'B'
"pass" if score >= 50 else "fail"    # 'pass'
```

### Comparison and boolean operators
```python template
value == other
value != other
low <= value < high
value in collection
value not in collection
value is None
value is not None
not condition
condition_a and condition_b
condition_a or condition_b
```

### What counts as False
Zero, `None` and empty containers are false; everything else is true.
```python
bool(0), bool(0.0), bool(0j)      # (False, False, False)
bool([]), bool({}), bool("")      # (False, False, False)
bool(None)                        # False
bool("data"), bool([0])           # (True, True)
2 in [1, 2, 3]                    # True
"a" in {"a": 1}                   # True
```

## Loops
### for with range(): `range(start, stop, step)`
`stop` is excluded.
```python
for i in range(4):
    print(i)
list(range(4))           # [0, 1, 2, 3]
list(range(1, 10, 2))    # [1, 3, 5, 7, 9]
list(range(3, 0, -1))    # [3, 2, 1]
```
```output
0
1
2
3
```

### for over any sequence
Lists, strings, words, dictionary keys, lines of a file.
```python
for word in "Hello how are you?".split():
    print(word)

for letter in "powerful":
    if letter in "aeiou":
        print(letter)
```
```output
Hello
how
are
you?
o
e
u
```

### enumerate(): index and item
```python
words = ["cool", "powerful", "readable"]
for index, item in enumerate(words):
    print(index, item)
list(enumerate(words, start=1))   # [(1, 'cool'), (2, 'powerful'), (3, 'readable')]
```
```output
0 cool
1 powerful
2 readable
```

### items(): keys and values of a dict
```python
data = {"a": 1, "b": 1.2, "c": 1j}
for key, value in data.items():
    print(f"Key: {key} has value: {value}")
```
```output
Key: a has value: 1
Key: b has value: 1.2
Key: c has value: 1j
```

### zip(): several sequences in parallel
Stops at the shortest one; `strict=True` raises an error on different lengths.
```python
xs, ys = [1, 2, 3], [10, 20, 30]
for x, y in zip(xs, ys):
    print(x + y)
list(zip(xs, ys))   # [(1, 10), (2, 20), (3, 30)]
```
```output
11
22
33
```

### while, break, continue
`break` leaves the loop, `continue` jumps to the next iteration.
```python template
while condition:
    if stop_condition:
        break
    if skip_condition:
        continue
    # remaining work
```
```python
z = 1 + 1j
while abs(z) < 100:
    z = z**2 + 1
z                         # (-134+352j)

for element in [1, 0, 2, 4]:
    if element == 0:
        continue
    print(1 / element)
```
```output
1.0
0.5
0.25
```

## Comprehensions
### List: `[expression for item in iterable if condition]`
```python
[x**2 for x in range(4)]                 # [0, 1, 4, 9]
[x for x in range(10) if x % 2 == 0]     # [0, 2, 4, 6, 8]
values = [-2, 3, 0, 5]
[x**2 for x in values if x > 0]          # [9, 25]
["pos" if x > 0 else "other" for x in values]   # ['other', 'pos', 'other', 'pos']
```

### Dict, set, generator
```python
{word: len(word) for word in ["a", "bb"]}   # {'a': 1, 'bb': 2}
{x % 3 for x in range(10)}                  # {0, 1, 2}
sum(x**2 for x in range(4))                 # 14
```

## Useful built-ins
### Summaries and checks
```python
values = [3, 1, 2]
sum(values), min(values), max(values)    # (6, 1, 3)
sorted(values)                           # [1, 2, 3]
all([True, True, False])                 # False
any([True, True, False])                 # True
any(x > 2 for x in values)               # True
```

### Numbers and types
```python
abs(-3)                    # 3
divmod(17, 5)              # (3, 2)
round(3.14159, 2)          # 3.14
isinstance(3, int)         # True
int("42"), float("0.5")    # (42, 0.5)
list(map(str, [1, 2]))     # ['1', '2']
list(reversed([1, 2, 3]))  # [3, 2, 1]
```

## Common pitfalls
- **`=` vs `==`**: `=` assigns, `==` compares.
- **Changing a list while looping over it** skips elements; loop over a copy or build a new list.
- **`range()`, `zip()`, `enumerate()`, `map()`** are lazy; wrap them in `list()` to see the values.
- **`if x:` when 0 is valid**: use `if x is not None:`.
