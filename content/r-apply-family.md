---
title: "The apply family"
slug: r-apply-family
lang: r
category: basics
tags: [base-r, apply, lapply, sapply, vapply, tapply, mapply, rapply, eapply, iteration, purrr, mhedas]
source_lessons: [L1]
level: beginner
order: 2
packages:
  - name: base R
    version: "4.6.1"
language_version: "R 4.6"
last_verified: "2026-12-15"
summary: "apply, lapply, sapply, vapply, tapply and mapply side by side, plus rapply and eapply: what each iterates over, what it returns, and how to choose."
sources:
  - title: "R documentation: apply"
    url: "https://stat.ethz.ch/R-manual/R-devel/library/base/html/apply.html"
  - title: "R documentation: lapply, sapply, vapply"
    url: "https://stat.ethz.ch/R-manual/R-devel/library/base/html/lapply.html"
  - title: "R documentation: tapply"
    url: "https://stat.ethz.ch/R-manual/R-devel/library/base/html/tapply.html"
  - title: "R documentation: mapply"
    url: "https://stat.ethz.ch/R-manual/R-devel/library/base/html/mapply.html"
---

## TL;DR
- Each function runs another function many times, once per piece of the input, and collects the results.
- They differ in what the pieces are (rows, list elements, groups, several vectors) and in what they return.
- `lapply()` always returns a list; `sapply()` guesses a simpler shape; `vapply()` checks the shape you declare.
- In your own functions and scripts, prefer `vapply()` over `sapply()`: same result, but it fails loudly instead of changing shape.

## Overview
### Which function iterates over what
| Function | Iterates over | Returns | Typical use |
|---|---|---|---|
| `apply()` | rows or columns of a matrix | vector, matrix or list | row sums of a lab-value matrix |
| `lapply()` | elements of a list or vector | always a list | read many files into a list of data frames |
| `sapply()` | elements of a list or vector | simplified: vector or matrix, else list | quick summaries at the console |
| `vapply()` | elements of a list or vector | exactly the declared type and length | the same, inside functions and scripts |
| `tapply()` | groups of one vector | vector or array, one cell per group | mean age per group (like `GROUP BY`) |
| `mapply()` | several vectors in parallel | simplified result, or a list | combine name and age into a label |
| `rapply()` *(advanced)* | every leaf of a nested list | depends on `how` | transform numbers deep inside a list |
| `eapply()` *(advanced)* | objects in an environment | named list | inspect everything in an environment |

## apply(): rows or columns of a matrix
### Syntax
`apply(X, MARGIN, FUN, ...)`: `X` is a matrix, `MARGIN = 1` runs `FUN` on each row, `MARGIN = 2` on each column, `...` passes extra arguments to `FUN`.
```r
m <- matrix(1:6, nrow = 2)
m
apply(m, 1, sum)    # each row
apply(m, 2, mean)   # each column
```
```output
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
[1]  9 12
[1] 1.5 3.5 5.5
```

### Caveat: a data frame becomes a matrix first
A matrix holds one type, so a data frame with any text column turns entirely into text.
```r
df <- data.frame(age = c(30, 45), sex = c("F", "M"))
apply(df, 2, class)
apply(df, 1, function(r) r[["age"]])   # ages come back as strings
```
```output
        age         sex 
"character" "character" 
[1] "30" "45"
```
For columns of a data frame use `sapply(df, class)`, `colMeans()` or dplyr's `across()`.

## lapply(): always a list
### Syntax
`lapply(X, FUN, ...)`: `X` is a list or vector; the result is a list with one element per element of `X`, names kept.
```r
x <- list(a = 1:3, b = 4:6)
lapply(x, mean)
lapply(list(a = c(1, NA, 3)), mean, na.rm = TRUE)   # extra arguments go to FUN
```
```output
$a
[1] 2

$b
[1] 5

$a
[1] 2
```
Use it when each result is something bigger than one number, such as a data frame per file: `lapply(files, read.csv)`.

## sapply(): tries to simplify
### Syntax
`sapply(X, FUN, ...)`: like `lapply()`, then simplifies: all results of length 1 → a vector, all of the same length → a matrix, otherwise a list.
```r
sapply(x, mean)
sapply(x, range)      # each result has length 2 → a matrix
sapply(list(), length) # empty input → an empty list, not a vector
```
```output
a b 
2 5 
     a b
[1,] 1 4
[2,] 3 6
list()
```

### Caveat: the shape depends on the data
The same code can return a vector today and a list tomorrow, for example when one group has no rows. Code that expects a vector then breaks far from the cause. Use `vapply()` where that matters.

## vapply(): sapply with a declared result
### Syntax
`vapply(X, FUN, FUN.VALUE, ...)`: `FUN.VALUE` is a template for **one** call of `FUN`: its type and length.
```r
vapply(x, mean, numeric(1))     # each call returns one number
vapply(x, range, numeric(2))    # each call returns two numbers → matrix
```
```output
a b 
2 5 
     a b
[1,] 1 4
[2,] 3 6
```

### FUN.VALUE: one value per call, not per dataset
`character(1)` means each call returns one string; the result still has one string per element. The same holds for `numeric(1)` and `logical(1)`.
```r
vapply(c("aspirin", "metformin"), toupper, character(1))
vapply(x, function(v) any(v > 4), logical(1))
```
```output
    aspirin   metformin 
  "ASPIRIN" "METFORMIN" 
    a     b 
FALSE  TRUE 
```

### When the result does not match, vapply stops
```r
try(vapply(x, range, numeric(1)))
```
```output
Error in vapply(x, range, numeric(1)) : values must be length 1,
 but FUN(X[[1]]) result is length 2
```

## tapply(): one result per group
### Syntax
`tapply(X, INDEX, FUN, ...)`: splits vector `X` by the grouping vector `INDEX` and applies `FUN` to each group. Conceptually `SELECT group, mean(age) ... GROUP BY group`.
```r
age <- c(20, 30, 40, 50)
group <- c("A", "A", "B", "B")
tapply(age, group, mean)
```
```output
 A  B 
25 45 
```

### Two grouping variables
A list of grouping vectors gives a table with one cell per combination.
```r
sex <- c("F", "M", "F", "M")
tapply(age, list(group, sex), mean)
```
```output
   F  M
A 20 30
B 40 50
```

### Caveat: NA in the grouping vector
Rows whose group is `NA` are dropped silently.
```r
tapply(c(20, 30, 40), c("A", NA, "B"), mean)
```
```output
 A  B 
20 40 
```

## mapply(): several vectors in parallel
### Syntax
`mapply(FUN, ..., MoreArgs = NULL, SIMPLIFY = TRUE)`: calls `FUN` with the 1st elements of every vector, then the 2nd elements, and so on.
```r
mapply(function(x, y) x + y, c(1, 2, 3), c(10, 20, 30))
```
```output
[1] 11 22 33
```
For simple arithmetic `c(1, 2, 3) + c(10, 20, 30)` is already vectorized; `mapply()` is for functions that are not.

### Names, fixed arguments and list results
`USE.NAMES` names the result after a character first argument; `MoreArgs` holds arguments that stay the same in every call; results of different lengths come back as a list.
```r
mapply(function(name, age) paste0(name, " (", age, ")"), c("Ana", "Bob"), c(34, 51))
mapply(function(x, y, digits) round(x / y, digits), c(1, 2), c(3, 7),
       MoreArgs = list(digits = 2))
mapply(rep, 1:3, 3:1)
```
```output
       Ana        Bob 
"Ana (34)" "Bob (51)" 
[1] 0.33 0.29
[[1]]
[1] 1 1 1

[[2]]
[1] 2 2

[[3]]
[1] 3
```
`Map(f, x, y)` is `mapply()` that always returns a list.

## Advanced: rapply() and eapply()
### rapply(): every leaf of a nested list
`classes` picks which leaves `f` applies to; `how = "unlist"` flattens the result, `how = "replace"` keeps the structure and leaves other leaves as they were.
```r
nested <- list(a = 1:3, b = list(c = 4:5, d = "text"))
rapply(nested, function(v) v * 10, classes = "integer", how = "unlist")
rapply(nested, function(v) v * 10, classes = "integer", how = "replace")
```
```output
  a1   a2   a3 b.c1 b.c2 
  10   20   30   40   50 
$a
[1] 10 20 30

$b
$b$c
[1] 40 50

$b$d
[1] "text"
```

### eapply(): objects in an environment
The order of the result is not guaranteed; sort by name if it matters.
```r
e <- new.env()
assign("ages", c(34, 51, 47), envir = e)
assign("bmi", c(22.1, 27.4), envir = e)
res <- eapply(e, length)
res[sort(names(res))]
```
```output
$ages
[1] 3

$bmi
[1] 2
```

## lapply vs sapply vs vapply
### Same input, three results
```r
x <- list(A = c(10, 20), B = c(30, 40))
lapply(x, mean)               # a list
sapply(x, mean)               # simplified to a named vector
vapply(x, mean, numeric(1))   # a named vector, checked
```
```output
$A
[1] 15

$B
[1] 35

 A  B 
15 35 
 A  B 
15 35 
```

### When each call returns two values
```r
sapply(x, range)               # simplified to a matrix
vapply(x, range, numeric(2))   # the same matrix, because numeric(2) was declared
```
```output
      A  B
[1,] 10 30
[2,] 20 40
      A  B
[1,] 10 30
[2,] 20 40
```

| | `lapply()` | `sapply()` | `vapply()` |
|---|---|---|---|
| Result | always a list | vector, matrix or list | the declared shape |
| Shape known in advance | yes | no | yes |
| Wrong-shaped result | kept in the list | silently a list | error |
| Best for | complex results | the console | functions and scripts |

## How to choose
### Decision guide
| You need to… | Use |
|---|---|
| process rows or columns of a matrix | `apply()` |
| keep the results as a list | `lapply()` |
| get a quick simplified result | `sapply()` |
| get a predictable type and length | `vapply()` |
| compute a statistic per group | `tapply()` |
| iterate over two or more vectors together | `mapply()` |

### Practice: choose the right function
```quiz
? Mean age separately for each group of patients.
- `apply()`
- `lapply()`
+ `tapply()`
- `mapply()`
= `tapply()` splits one vector by a grouping vector and applies the function to each group, like `GROUP BY` in SQL.

? Row sums of a numeric matrix of lab values (one row per patient, one column per test).
+ `apply()`
- `tapply()`
- `sapply()`
- `mapply()`
= `apply(m, 1, sum)` runs the function on every row (`MARGIN = 1`); `rowSums()` does the same faster.

? Read every CSV file in a vector of file names and keep the data frames together.
- `sapply()`
+ `lapply()`
- `vapply()`
- `apply()`
= Each result is a whole data frame, so a list is the natural container: `lapply(files, read.csv)`.

? At the console, see the mean of each element of a list as one named vector.
- `lapply()`
- `apply()`
+ `sapply()`
- `tapply()`
= `sapply()` simplifies one-number results into a named vector; fine for interactive use.

? Inside a function, get the number of rows of each data frame in a list, and fail if any result is not a single integer.
- `sapply()`
- `lapply()`
- `tapply()`
+ `vapply()`
= `vapply(dfs, nrow, integer(1))` declares one integer per call and errors on anything else.

? Build a label for each patient from two vectors, names and ages, with a function of both.
- `sapply()`
- `tapply()`
+ `mapply()`
- `apply()`
= `mapply()` walks the vectors in parallel: first name with first age, second with second, and so on.
```

## Base R vs tidyverse
### Rough equivalents
Close, not identical: tidyverse versions differ in arguments, output types and how they treat names and `NA`.

| Base R | Tidyverse |
|---|---|
| `tapply()` | `group_by()` + `summarise()`, or `summarise(.by = )` |
| `lapply()` | `purrr::map()` |
| `sapply()` / `vapply()` | `purrr::map_dbl()`, `map_chr()`, `map_lgl()`, `map_int()` |
| `apply()` over columns | `across()` inside `mutate()` / `summarise()` |
| `mapply()` | `purrr::map2()` / `purrr::pmap()` |

## Common pitfalls
- **`apply()` on a data frame** converts it to a matrix: mixed columns all become text.
- **`sapply()` changing shape** with the data; use `vapply()` where the shape matters.
- **`FUN.VALUE` describes one call**: `numeric(1)` is one number per element, not one number in total.
- **`NA` groups in `tapply()`** are dropped without a warning; check `table(group, useNA = "ifany")`.
- **Loops are not forbidden**: a clear `for` loop is better than a confusing nested apply.

## Further reading
- [R documentation: lapply, sapply, vapply](https://stat.ethz.ch/R-manual/R-devel/library/base/html/lapply.html): all arguments, including `simplify` and `USE.NAMES`.
- [Base R essentials](#/r/r-base-basics): where the apply family fits among the basics.
