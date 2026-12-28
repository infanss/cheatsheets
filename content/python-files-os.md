---
title: "File I/O, Paths & OS"
slug: python-files-os
lang: python
category: basics
tags: [file, open, with, read, write, append, os, path, listdir, mkdir, walk, glob, subprocess, sys]
level: beginner
order: 9
source_slides: "109-117"
packages:
  - name: standard library
    version: "3.14"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Read and write files, build paths, manage folders and find files."
sources:
  - title: "Python tutorial: Reading and writing files"
    url: "https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files"
  - title: "Python docs: os.path"
    url: "https://docs.python.org/3/library/os.path.html"
  - title: "Python docs: subprocess"
    url: "https://docs.python.org/3/library/subprocess.html"
---

## Read and write
### Write
`with` closes the file, even after an error.
```python
with open("workfile.txt", "w", encoding="utf-8") as f:
    f.write("First line\nSecond line\n")
```

### Read
```python
with open("workfile.txt", encoding="utf-8") as f:
    content = f.read()         # whole file as one string
content                        # 'First line\nSecond line\n'

with open("workfile.txt", encoding="utf-8") as f:
    lines = f.readlines()      # list of lines
lines                          # ['First line\n', 'Second line\n']
```

### Line by line
Best for large files: one line in memory at a time.
```python
with open("workfile.txt", encoding="utf-8") as f:
    for line in f:
        print(line.rstrip("\n"))
```
```output
First line
Second line
```

### Append
```python
with open("workfile.txt", "a", encoding="utf-8") as f:
    f.write("Third line\n")
```

### File modes
| Mode | Meaning |
|---|---|
| `"r"` | read (default); the file must exist |
| `"w"` | write; creates the file or erases its content |
| `"a"` | append to the end; creates the file if missing |
| `"x"` | create; error if the file exists |
| `"rb"`, `"wb"` | the same for binary files |

## Folders and files
### Where am I, what is here
```python
import os

os.getcwd()                        # current working directory
os.listdir(".")                    # names in a folder
"workfile.txt" in os.listdir(".")  # True
os.curdir                          # '.'
```

### Create, rename and remove a folder
`rmdir()` works only on an empty folder.
```python
import os

os.mkdir("new_folder")
os.rename("new_folder", "old_folder")
os.rmdir("old_folder")
os.makedirs("reports/2026", exist_ok=True)   # nested folders, no error if they exist
```

### Delete a file
Permanent: it does not go to the trash.
```python
import os

with open("junk.txt", "w") as f:
    pass                          # empty file for the example
os.remove("junk.txt")
os.path.exists("junk.txt")        # False
```

## Paths
### Take a path apart
```python
import os

path = "reports/data.csv"
os.path.split(path)        # ('reports', 'data.csv')
os.path.dirname(path)      # 'reports'
os.path.basename(path)     # 'data.csv'
os.path.splitext(path)     # ('reports/data', '.csv')
```

### Build a path
`join()` uses the right separator for the system. Results shown for macOS and Linux.
```python
import os

os.path.join("reports", "2026", "data.csv")   # 'reports/2026/data.csv'
os.path.abspath("data.csv")                   # full path from the root
os.path.expanduser("~/data")                  # ~ replaced by your home folder
```

### Check a path
```python
import os

os.path.exists("missing.csv")    # False
os.path.isfile("workfile.txt")   # True
os.path.isdir(".")               # True
```

## Find files
### glob: match a pattern
`*` matches any characters; `**` with `recursive=True` includes subfolders.
```python
import glob

glob.glob("*.txt")                      # ['workfile.txt']
glob.glob("**/*.csv", recursive=True)   # CSV files in all subfolders
```

### os.walk(): every folder below
```python
import os

for dirpath, dirnames, filenames in os.walk("."):
    for filename in filenames:
        print(os.path.join(dirpath, filename))
```

## System
### Run an external command
`check=True` raises an error if the command fails.
```python
import subprocess
import sys

done = subprocess.run([sys.executable, "--version"],
                      capture_output=True, text=True, check=True)
done.returncode       # 0
done.stdout.strip()   # e.g. 'Python 3.14.6'
```
`os.system("ls")` in older code does the same with fewer controls; prefer `subprocess.run()`.

### About this Python
```python
import sys

sys.platform    # 'darwin' on macOS, 'linux', 'win32'
sys.version     # full version string
sys.prefix      # folder of this Python installation
```

## Common pitfalls
- **`"w"` erases an existing file** as soon as it is opened; use `"a"` to add.
- **`print(line)` prints blank lines between rows**: each line already ends with `\n`.
- **`os.listdir()` returns names, not paths**: combine with `os.path.join(folder, name)`.
- **Without `encoding="utf-8"`** older Python versions on Windows may misread non-English text.
- **Relative paths** start from `os.getcwd()`, not from the script's folder.
