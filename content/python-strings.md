---
title: "Python Strings & Formatting"
slug: python-strings
lang: python
category: basics
tags: [string, str, slicing, split, join, replace, strip, f-string, formatting, percent-formatting]
level: beginner
order: 2
source_slides: "44-49"
packages:
  - name: standard library
    version: "3.14"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Slice, split, join and format strings with f-strings and % formatting."
sources:
  - title: "Python docs: String methods"
    url: "https://docs.python.org/3/library/stdtypes.html#string-methods"
  - title: "Python docs: Format specification"
    url: "https://docs.python.org/3/library/string.html#format-specification-mini-language"
---

## Create and slice
### Quotes and multi-line strings
Triple quotes let a string span several lines.
```python
single = 'Hello, how are you?'
double = "Hi, what's up"
multi = """First line
Second line"""
multi                # 'First line\nSecond line'
multi.splitlines()   # ['First line', 'Second line']
```

### Index and slice: `s[start:stop:step]`
Same rules as lists.
```python
s = "hello, world!"
s[0]       # 'h'
s[-1]      # '!'
s[3:6]     # 'lo,'
s[2:10:2]  # 'lo o'
s[::3]     # 'hl r!'
s[::-1]    # '!dlrow ,olleh'
```

### Strings are immutable
Build a new string instead of assigning to an index.
```python
s = "hello, world!"
try:
    s[0] = "H"
except TypeError as exc:
    print(exc)       # 'str' object does not support item assignment

"H" + s[1:]          # 'Hello, world!'
s.replace("h", "H")  # 'Hello, world!'
```

## Split, join, clean
### split() and join()
```python
text = "Hello how are you?"
words = text.split()       # ['Hello', 'how', 'are', 'you?']
" ".join(words)            # 'Hello how are you?'
"a,b,c".split(",")         # ['a', 'b', 'c']
"-".join(["2026", "01"])   # '2026-01'
```

### Everyday methods
Each returns a new value; the original string does not change.
```python
"  data \n".strip()            # 'data'
"Hello".lower()                # 'hello'
"Hello".upper()                # 'HELLO'
"data.csv".endswith(".csv")    # True
"data.csv".startswith("raw")   # False
"banana".count("a")            # 3
"banana".find("n")             # 2
"nan" in "banana"              # True
len("banana")                  # 6
```

## Formatting
### f-strings: `f"{value:spec}"`
```python
name = "Ana"
value = 3.14159
f"Patient: {name}"        # 'Patient: Ana'
f"Value: {value:.2f}"     # 'Value: 3.14'
f"dataset_{7:03d}.txt"    # 'dataset_007.txt'
f"{0.256:.1%}"            # '25.6%'
f"{1234567:,}"            # '1,234,567'
f"{name!r}"               # "'Ana'"
f"{value=:.1f}"           # 'value=3.1'
```

### % formatting
Older style, still common in existing code. Several values go in a tuple.
```python
"Integer: %d" % 7                      # 'Integer: 7'
"Float: %.2f" % 0.1                    # 'Float: 0.10'
"Text: %s" % "sample"                  # 'Text: sample'
"dataset_%03d.txt" % 7                 # 'dataset_007.txt'
"%i; %f; %s" % (1, 0.1, "string")      # '1; 0.100000; string'
```

### Format codes
| f-string | `%` | Result |
|---|---|---|
| `{x:d}` | `%d`, `%i` | integer |
| `{x:.2f}` | `%.2f` | fixed number of decimals |
| `{x:03d}` | `%03d` | zero-padded to width 3 |
| `{x}` | `%s` | `str(x)` |
| `{x!r}` | `%r` | `repr(x)`, with quotes for strings |

## Common pitfalls
- **`s.upper()` alone changes nothing**: keep the result, `s = s.upper()`.
- **`"n=" + 5`** raises `TypeError`; use `f"n={5}"` or `str(5)`.
- **`find()` returns `-1`** when nothing is found; `index()` raises `ValueError`.
