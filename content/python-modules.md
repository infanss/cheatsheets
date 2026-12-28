---
title: "Scripts, Imports & Modules"
slug: python-modules
lang: python
category: basics
tags: [script, import, module, sys, argv, main, reload, importlib, ipython, run, command-line]
level: beginner
order: 8
source_slides: "100-108"
packages:
  - name: standard library
    version: "3.14"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Run scripts, read command-line arguments, import modules and write your own."
sources:
  - title: "Python tutorial: Modules"
    url: "https://docs.python.org/3/tutorial/modules.html"
  - title: "Python docs: importlib.reload"
    url: "https://docs.python.org/3/library/importlib.html#importlib.reload"
---

## Run a script
### From the terminal
```bash
python script.py
python script.py test arguments
```

### From IPython or Jupyter
IPython commands, not valid inside a `.py` file. After `%run`, the script's variables stay available.
```ipython
%run script.py
%run script.py test arguments
```

### Command-line arguments
`python script.py test arguments` gives `['script.py', 'test', 'arguments']`.
```python
import sys

sys.argv         # script path, then the arguments
sys.argv[1:]     # arguments only, always strings
```

## Import
### Import styles
```python
import os
from os import listdir
from os import path as p

os.listdir(".")     # full name
listdir(".")        # imported name
p.exists(".")       # True
```

### Short alias for an external package
Needs `pip install numpy`.
```python template
import numpy as np

np.linspace(0, 10, 6)    # array([ 0.,  2.,  4.,  6.,  8., 10.])
```

### Look inside a module
```python
import os

dir(os)             # all names in the module
help(os.listdir)    # documentation
os.__name__         # 'os'
```
```ipython
os.listdir?
who
whos
```
In IPython, `?` shows help, `who` and `whos` list your variables.

## Write your own module
### File 1: `demo.py`
```python
# demo.py
"""A demo module."""

def print_a():
    """Return the letter a."""
    return "a"

c = 2
```

### File 2: `another_script.py`, in the same folder
```python template
# another_script.py
import demo

demo.print_a()    # 'a'
demo.c            # 2
```

### Main guard: script and module in one file
The block runs with `python file.py`, but not on `import file`.
```python
def main():
    print("Running as a script")

if __name__ == "__main__":
    main()
```
```output
Running as a script
```

### Reload after editing
A module is loaded once per session; `import` again does not pick up changes.
```python template
import importlib
import demo

importlib.reload(demo)
```

## Common pitfalls
- **Your file named like a library** (`random.py`, `numpy.py`) is imported instead of the real one.
- **`from module import *`** hides where names come from and can overwrite yours.
- **`sys.argv` values are strings**: convert with `int()` or `float()`.
- **`ModuleNotFoundError` for your own module**: run the script from the folder that contains it.
- **`from demo import c` keeps the old value** after `reload(demo)`; use `demo.c`.
