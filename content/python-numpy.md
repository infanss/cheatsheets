---
title: "numpy"
slug: python-numpy
lang: python
category: data
tags: [numpy, np, ndarray, array, arange, linspace, random, dtype, slicing, mask, broadcasting, newaxis, axis, reshape, argsort, polyfit]
level: beginner
order: 2
source_slides: "CursP_2.pdf 7-16, 21-46"
packages:
  - name: numpy
    version: "2.3.5"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Create, index, reshape and combine arrays; masks, broadcasting, statistics by axis, sorting and polynomial fits."
sources:
  - title: "NumPy user guide"
    url: "https://numpy.org/doc/stable/user/index.html"
  - title: "NumPy reference"
    url: "https://numpy.org/doc/stable/reference/index.html"
---

## TL;DR
- `a[rows, columns]`; the stop of a slice is excluded.
- `axis=0` gives one result per column, `axis=1` one per row.
- A slice shares memory with the original array; a mask or an index list makes a copy.
- Combine conditions with `&`, `|`, `~` and put each comparison in parentheses.

Results in comments leave out the `array(...)` wrapper.

## Install and import
```bash
pip install numpy
```
```python
import numpy as np
```

## Create arrays
### Arrays & shape
`np.array()` creates an array. Attributes have no parentheses, methods do.
```python
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6]], dtype=np.int32)
type(a).__name__            # 'ndarray'
a.ndim                      # 2
a.shape                     # (2, 3)
len(a)                      # 2
a.size                      # 6
a.dtype.name                # 'int32'
a.sum()                     # 21

a[1, 2] = 9                 # changes the array itself
a[1]                        # [4, 5, 9]

np.array([1, 2, 3]).shape   # (3,)
np.zeros((2, 2, 1)).ndim    # 3
```
`ndim` is the number of axes, `len(a)` the length of the first axis, `size` the total number of elements.

### Sequences: arange vs linspace
`arange(start, stop, step)` sets the step; `linspace(start, stop, num)` sets the number of points.
```python
import numpy as np

np.arange(1, 9, 2)                    # [1, 3, 5, 7]
np.linspace(0, 1, 6)                  # [0, .2, .4, .6, .8, 1]
np.linspace(0, 1, 5, endpoint=False)  # [0, .2, .4, .6, .8]

points, step = np.linspace(0, 1, 5, retstep=True)
step                                  # 0.25
```

### Matrices & patterns
```python
import numpy as np

np.zeros((2, 3), dtype=int)   # [[0, 0, 0], [0, 0, 0]]
np.ones((2, 2))               # [[1., 1.], [1., 1.]]
np.eye(2)                     # [[1., 0.], [0., 1.]]

np.diag([2, 3])               # [[2, 0], [0, 3]]
np.diag([2, 3], k=-1)         # [[0, 0, 0], [2, 0, 0], [0, 3, 0]]
np.diag([[1, 2], [3, 4]])     # [1, 4]

np.tile([4, 3], (2, 2))       # [[4, 3, 4, 3], [4, 3, 4, 3]]
```

### Random sampling
```python
import numpy as np

rng = np.random.default_rng(42)
rng.random((2, 3))             # 2 x 3, uniform on [0, 1)
rng.standard_normal(4)         # 4 values from N(0, 1)
rng.normal(50, 10, size=5)     # mean 50, standard deviation 10
rng.integers(0, 20, size=15)   # integers from 0 to 19
```

| Older code | Now |
|---|---|
| `np.random.rand(4)` | `rng.random(4)` |
| `np.random.randn(4)` | `rng.standard_normal(4)` |
| `np.random.randint(0, 20, 15)` | `rng.integers(0, 20, 15)` |
| `np.random.seed(42)` | `rng = np.random.default_rng(42)` |

`np.random.seed()` controls the old global generator only. The same seed does not give the same numbers in the old and new generators.

### Dtypes & casting
```python
import numpy as np

np.array([1, 2], dtype=float).dtype.name   # 'float64'
np.array([True, False]).dtype.name         # 'bool'
np.array(["A", "BC"]).dtype.kind           # 'U'
np.array([1+2j, 3+4j]).imag                # [2., 4.]

a = np.array([1.9, -1.9, 2.5, 3.5])
a.astype(int)                              # [1, -1, 2, 3]
np.around(a).astype(int)                   # [2, -2, 2, 4]

b = np.array([1, 2], dtype=int)
b + 0.5                                    # [1.5, 2.5]
b[0] = 3.9                                 # stored as 3: b stays int
b                                          # [3, 2]
```
`astype(int)` cuts off the fraction. `np.round` and `np.around` send exact halves to the nearest even number.

## Select elements
### Indexing & slicing
`a[rows, columns]`, each as `start:stop:step`, stop excluded.
```python
import numpy as np

np.arange(10)[2:9:3]   # [2, 5, 8]

a = 10 * np.arange(6)[:, None] + np.arange(6)
a[1, -1]               # 15
a[0, 3:5]              # [3, 4]
a[:, 2]                # [2, 12, 22, 32, 42, 52]
a[4:, 4:]              # [[44, 45], [54, 55]]
a[2::2, ::2]           # [[20, 22, 24], [40, 42, 44]]
a[::-1, 0]             # [50, 40, 30, 20, 10, 0]

a[:, 2].shape          # (6,)
a[:, 2:3].shape        # (6, 1)
```

### Views & copies
```python
import numpy as np

a = np.arange(6)
view = a[::2]
copy = a[::2].copy()
picked = a[[0, 2, 4]]

view[0] = 99
a                             # [99, 1, 2, 3, 4, 5]
copy                          # [0, 2, 4]
picked                        # [0, 2, 4]

np.shares_memory(a, view)     # True
np.shares_memory(a, picked)   # False
```
A plain slice shares memory with the original. Reading by a mask or an index array makes a copy, but assigning `a[mask] = value` changes `a`.

### Boolean masks
Put parentheses around each comparison and use `&`, `|`, `~`.
```python
import numpy as np

a = np.array([0, 3, 6, 8, 12])
mask = (a >= 3) & (a < 10)
a[mask]                          # [3, 6, 8]
a[~mask]                         # [0, 12]
a[(a == 0) | (a > 10)]           # [0, 12]

np.logical_and(a >= 3, a < 10)   # [False, True, True, True, False]
np.logical_or(a == 0, a > 10)    # [True, False, False, False, True]
np.any(a == 0), np.all(a >= 0)   # (True, True)

a[a % 3 == 0] = -1
a                                # [-1, -1, -1, 8, -1]
```

### Fancy indexing
Two index lists pick pairs; `np.ix_()` picks every combination.
```python
import numpy as np

x = np.arange(10)
x[[2, 3, 2]]                    # [2, 3, 2]
x[np.array([[3, 4], [9, 7]])]   # [[3, 4], [9, 7]]
x[[9, 7]] = -10
x                               # [0, 1, 2, 3, 4, 5, 6, -10, 8, -10]

a = 10 * np.arange(6)[:, None] + np.arange(6)
a[[0, 1, 2], [1, 2, 3]]         # [1, 12, 23]
a[np.ix_([0, 1], [1, 2])]       # [[1, 2], [11, 12]]
a[3:, [0, 2, 5]]                # [[30, 32, 35], [40, 42, 45], [50, 52, 55]]

rows = np.array([1, 0, 1, 0, 0, 1], dtype=bool)
a[rows, 2]                      # [2, 22, 52]
```

## Compute
### Elementwise & matrix operations
`*` multiplies element by element; `@` is matrix multiplication.
```python
import numpy as np

a = np.array([[1, 2], [3, 4]])
b = np.array([[2, 0], [1, 2]])
a ** 2     # [[1, 4], [9, 16]]
a * b      # [[2, 0], [3, 8]]
a > b      # [[False, True], [True, True]]

a @ b      # [[4, 4], [10, 8]]
a.dot(b)   # [[4, 4], [10, 8]]
```

### Axis, reductions & statistics
```python
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6]])
a.sum()                         # 21
np.sum(a, axis=0)               # [5, 7, 9]
a.sum(axis=1)                   # [6, 15]
a.mean(axis=1, keepdims=True)   # [[2.], [5.]]
np.median(a, axis=-1)           # [2., 5.]

a.min(), a.max()                # (1, 6)
a.argmin(), a.argmax()          # (0, 5)
a.argmax(axis=1)                # [2, 2]

a.std(ddof=0).round(3)          # 1.708
a.std(ddof=1).round(3)          # 1.871
```
`axis=-1` is the last axis. `argmin()` and `argmax()` without `axis` return a position in the flattened array. `ddof=0` divides by N, `ddof=1` by N − 1 (sample standard deviation).

### Broadcasting & new axes
Shapes are compared from the right: sizes must match, or one of them must be 1. Missing axes on the left count as 1.
```python
import numpy as np

x = np.array([0, 3, 8])
x.shape                           # (3,)
x[:, np.newaxis].shape            # (3, 1)
x[None, :].shape                  # (1, 3)
np.abs(x[:, None] - x)            # [[0, 3, 8], [3, 0, 5], [8, 5, 0]]

a = np.arange(6).reshape(2, 3)
a + np.array([10, 20, 30])        # [[10, 21, 32], [13, 24, 35]]
a + np.array([10, 20])[:, None]   # [[10, 11, 12], [23, 24, 25]]
a - a.mean(axis=1, keepdims=True) # [[-1., 0., 1.], [-1., 0., 1.]]
```

| Shapes | Result |
|---|---|
| `(2, 3) + (3,)` | `(2, 3)` |
| `(2, 3) + (2, 1)` | `(2, 3)` |
| `(2, 3) + (2,)` | `ValueError`: 3 and 2 do not match |

## Rearrange
### Reshape, transpose & flatten
`-1` lets NumPy work out one size.
```python
import numpy as np

a = np.arange(1, 7).reshape(2, 3)
a.T                     # [[1, 4], [2, 5], [3, 6]]
a.reshape(3, -1).shape  # (3, 2)
a.ravel()               # [1, 2, 3, 4, 5, 6]
a.T.ravel()             # [1, 4, 2, 5, 3, 6]
a.flatten()             # [1, 2, 3, 4, 5, 6]
```
`ravel()` returns a view when it can, `flatten()` always a copy. For a 1-D `x`, `x.T` keeps the shape `(n,)`.

### Sorting & indices
`np.sort()` returns a new array; `a.sort()` changes `a` and returns `None`. `argsort()` gives the order as indices.
```python
import numpy as np

a = np.array([[4, 3, 5], [1, 2, 1]])
np.sort(a, axis=1)          # [[3, 4, 5], [1, 1, 2]]
np.sort(a, axis=0)          # [[1, 2, 1], [4, 3, 5]]
a.sort(axis=1)              # [[3, 4, 5], [1, 1, 2]]

scores = np.array([4, 3, 1, 2])
idx = np.argsort(scores)    # [2, 3, 1, 0]
scores[idx]                 # [1, 2, 3, 4]
scores[idx[::-1]]           # [4, 3, 2, 1]
```

## Fit
### Polynomials & fitting
Coefficients go from the highest power to the lowest: `[3, 2, -1]` is 3x² + 2x − 1.
```python
import numpy as np

p = np.poly1d([3, 2, -1])
p(0), p.order                 # (-1, 2)
np.sort(p.roots).round(3)     # [-1., 0.333]

x = np.linspace(0, 1, 20)
y = np.cos(x)
coef = np.polyfit(x, y, deg=3)
fit = np.poly1d(coef)
fit(0.5).round(3)             # 0.877
```
Plot the points with the fitted line: [matplotlib, Curve fitting](#/python/python-matplotlib/curve-fitting-points-fitted-line).

## Common pitfalls
- **`a >= 3 & a < 10`** without parentheses raises an error: `&` binds tighter than comparisons.
- **`and` / `or` with arrays** raise `ValueError`; use `&` / `|`.
- **Changing a slice changes the original**; add `.copy()` when you need an independent array.
- **Float assigned into an `int` array** loses its fraction without a warning.

## Further reading
- [NumPy user guide](https://numpy.org/doc/stable/user/index.html): indexing, broadcasting and copies in detail.
