---
title: "Functions & Arguments"
slug: python-functions
lang: python
category: basics
tags: [function, def, return, arguments, default, args, kwargs, unpacking, scope, global, docstring, lambda]
level: beginner
order: 6
source_slides: "83-95"
packages:
  - name: standard library
    version: "3.14"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Define functions, pass arguments, use *args and **kwargs, and understand scope."
sources:
  - title: "Python tutorial: Defining functions"
    url: "https://docs.python.org/3/tutorial/controlflow.html#defining-functions"
---

## Define and call
### def and return
Without `return` the result is `None`.
```python
def disk_area(radius):
    return 3.14 * radius**2

def greet():
    print("hello")

disk_area(2)       # 12.56
greet() is None    # True
```

### Return several values
They come back as one tuple.
```python
def min_max(values):
    return min(values), max(values)

low, high = min_max([3, 1, 2])
min_max([3, 1, 2])    # (1, 3)
```

### Default and named arguments
```python
def multiply(x, factor=2):
    return x * factor

multiply(3)              # 6
multiply(3, 4)           # 12
multiply(3, factor=4)    # 12
multiply(factor=4, x=3)  # 12
```

### Optional parameters with None
```python
def slicer(seq, start=None, stop=None, step=None):
    """Implement basic Python slicing."""
    return seq[start:stop:step]

slicer([1, 2, 3, 4, 5], step=2)                    # [1, 3, 5]
slicer([1, 2, 3, 4, 5], 1, step=2)                 # [2, 4]
slicer([1, 2, 3, 4, 5], start=1, stop=4, step=2)   # [2, 4]
```

## Variable arguments
### Collect: `*args`, `**kwargs`
Extra positional arguments become a tuple, extra named ones a dict.
```python
def collect(*args, **kwargs):
    return args, kwargs

collect("one", "two", x=1, y=2)    # (('one', 'two'), {'x': 1, 'y': 2})
```

### Unpack when calling: `*`, `**`
```python
def scale(x, y, factor=1):
    return (x * factor, y * factor)

point = (2, 3)
options = {"factor": 4}
scale(*point, **options)    # (8, 12)
```

### Keyword-only arguments
Everything after `*` must be passed by name.
```python
def read(path, *, sep=",", header=True):
    return path, sep, header

read("data.csv", sep=";")    # ('data.csv', ';', True)
```

## Defaults and mutability
### Defaults are evaluated once, at definition
```python
bigx = 10
def double_it(x=bigx):
    return x * 2

bigx = 1000
double_it()    # 20
```

### Safe default for a list
```python
def add_item(item, container=None):
    if container is None:
        container = []
    container.append(item)
    return container

add_item(1)         # [1]
add_item(2)         # [2]
add_item(3, [0])    # [0, 3]
```

### What the caller sees
Changing a passed list is visible outside; assigning a new value to the parameter is not.
```python
def try_to_modify(x, y, z):
    x = 23          # new value, local only
    y.append(42)    # changes the caller's list
    z = [99]        # new list, local only

a, b, c = 77, [99], [28]
try_to_modify(a, b, c)
a, b, c    # (77, [99, 42], [28])
```

## Scope
### Read an outer variable
```python
x = 5
def addx(y):
    return x + y

addx(10)    # 15
```

### Local vs global assignment
Assignment inside a function creates a local name unless it is declared `global`.
```python
x = 5
def set_local(y):
    x = y

def set_global(y):
    global x
    x = y

set_local(10)
x    # 5
set_global(10)
x    # 10
```

## Docstrings and functions as objects
### Docstring
```python
def square(n):
    """Return the square of n."""
    return n**2

square.__doc__    # 'Return the square of n.'
help(square)
```
In IPython: `square?`

### Assign, store, pass as an argument
```python
alias = square
alias(3)                              # 9
[f(-4) for f in (abs, square)]        # [4, 16]
sorted(["bbb", "a"], key=len)         # ['a', 'bbb']
sorted([3, -1, 2], key=lambda n: n**2)   # [-1, 2, 3]
```

## Common pitfalls
- **`def f(items=[])`** shares one list between all calls; use `None` as above.
- **`multiply` vs `multiply()`**: without parentheses you get the function, not its result.
- **Positional after named**: `multiply(x=3, 4)` is a `SyntaxError`.
- **`global`** makes code hard to follow; return the value instead when you can.
