---
title: "Exceptions & Error Handling"
slug: python-exceptions
lang: python
category: basics
tags: [exception, error, try, except, else, finally, raise, ValueError, TypeError, KeyError, IndexError, input]
level: beginner
order: 5
source_slides: "77-79"
packages:
  - name: standard library
    version: "3.14"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Common exception types, try / except / else / finally, raise and input validation."
sources:
  - title: "Python tutorial: Errors and exceptions"
    url: "https://docs.python.org/3/tutorial/errors.html"
  - title: "Python docs: Built-in exceptions"
    url: "https://docs.python.org/3/library/exceptions.html"
---

## Exception types
### What raises what
| Exception | Raised by |
|---|---|
| `ZeroDivisionError` | `1 / 0` |
| `TypeError` | `1 + "e"` |
| `KeyError` | `{1: 1}[3]` |
| `IndexError` | `[1, 2, 3][4]` |
| `AttributeError` | `[1, 2].foobar` |
| `ValueError` | `int("a")` |
| `NameError` | using an undefined name |
| `FileNotFoundError` | `open("missing.txt")` |

## Handle errors
### try / except / else / finally
`else` runs if nothing was raised; `finally` always runs.
```python
raw_value = "42"
try:
    value = int(raw_value)
except ValueError:
    value = None
else:
    print("valid number")
finally:
    print("always runs")
value    # 42
```
```output
valid number
always runs
```

### Several types, error details
```python
def ratio(a, b):
    try:
        return a / b
    except (TypeError, ZeroDivisionError) as exc:
        print(type(exc).__name__, "-", exc)

ratio(1, "e")
ratio(1, 0)
ratio(1, 2)    # 0.5
```
```output
TypeError - unsupported operand type(s) for /: 'int' and 'str'
ZeroDivisionError - division by zero
```

### finally without except
Cleanup runs, then the error continues up.
```python template
try:
    result = process(data)
finally:
    cleanup()
```
For files use `with open(...)`: see [File I/O, Paths & OS](#/python/python-files-os).

## Raise errors
### raise
```python
def check_age(age):
    if age < 0:
        raise ValueError("age must be non-negative")
    return age

check_age(30)    # 30
try:
    check_age(-1)
except ValueError as exc:
    print(exc)
```
```output
age must be non-negative
```

### Re-raise and chain
A bare `raise` passes the same error on; `raise ... from exc` keeps the original cause.
```python template
try:
    config = load(path)
except FileNotFoundError:
    log("config missing")
    raise
except ValueError as exc:
    raise RuntimeError("bad config") from exc
```

## Validate input
### Ask until the value is valid
```python template
while True:
    try:
        number = int(input("Enter an integer: "))
        break
    except ValueError:
        print("Not a valid number, try again")
```

## Common pitfalls
- **Bare `except:`** also hides typos and Ctrl+C; name the exception type.
- **Too much inside `try`**: keep only the line that can fail, the rest goes to `else`.
- **`except A, B:` instead of a tuple**: write `except (A, B) as exc:`, which works in every Python 3 version.
- **`input()` returns a string**; convert it with `int()` or `float()`.
