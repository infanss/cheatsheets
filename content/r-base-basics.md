---
title: "Base R essentials"
slug: r-base-basics
lang: r
category: basics
tags: [base-r, swirl, vectors, factors, functions, ellipsis, operators, scope, apply, pipe, mhedas]
source_lessons: [L1]
level: beginner
order: 1
packages:
  - name: base R
    version: "4.6.1"
language_version: "R 4.6"
last_verified: "2026-11-18"
summary: "The core of R without packages: pipe, vectors, NA, subsetting, data frames, factors, functions (arguments, ..., custom operators, scope), the apply family, simulation, dates and base plots."
sources:
  - title: "swirl: R Programming course"
    url: "https://swirlstats.com/scn/rprog.html"
  - title: "An Introduction to R (CRAN manual)"
    url: "https://cran.r-project.org/doc/manuals/r-release/R-intro.html"
---

## TL;DR
- Everything is a vector; operations apply element by element.
- Indexing starts at `1`. Negative indices drop elements.
- Test for missing values with `is.na(x)`, never `x == NA`.
- `lapply` always returns a list, `sapply` simplifies, `vapply` simplifies with a guaranteed type.

## Basics
### Arithmetic and assignment
```r
x <- 5 + 7      # assign with <-
x / 2           # 6
2 ^ 3           # 8
10 %% 3         # 1  (remainder)
10 %/% 3        # 3  (integer division)
sqrt(16); abs(-5); log(10); exp(2)
```

### Native pipe
`|>` (R >= 4.1) passes the left side as the first argument. Use the `_` placeholder for a named argument.
```r
ages <- c(18, 22, 33, NA)
ages |> mean(na.rm = TRUE) |> round(1)            # 24.3
mtcars |> aggregate(mpg ~ cyl, data = _, FUN = mean)
```

### Workspace and help
```r
getwd()                # current working directory
setwd("path/to/dir")   # change it
list.files()           # files in the directory
ls()                   # objects in memory
rm(x)                  # remove an object
?mean                  # help page
example(mean)          # run the examples from the help page
help.search("mean")    # search the docs
install.packages("dplyr")   # once per machine
library(dplyr)              # once per session
packageVersion("dplyr")
```

### Files
```r
dir.create("data")
file.create("a.txt")
file.exists("a.txt")             # TRUE
file.rename("a.txt", "b.txt")
file.copy("b.txt", "copy.txt")
file.remove("b.txt", "copy.txt")
```

## Vectors
### Sequences and repeats
`seq()` builds a sequence, `rep()` repeats values.
```r
1:5                            # 1 2 3 4 5
seq(1, 10, by = 2)             # 1 3 5 7 9
seq(0, 1, length.out = 5)      # 0.00 0.25 0.50 0.75 1.00
seq_len(5)                     # 1 2 3 4 5, safe when the length is 0
seq_along(c("a", "b", "c"))    # 1 2 3
rep(1:3, times = 2)            # 1 2 3 1 2 3
rep(1:3, each = 2)             # 1 1 2 2 3 3
```

### Create, inspect, convert
```r
x <- c(10, 20, 30)
numeric(3)          # 0 0 0
length(x)           # 3
class(x)            # "numeric"
typeof(x)           # "double"
as.character(x)     # "10" "20" "30"
as.numeric("3.5")   # 3.5
```

### Vectorized math and summaries
```r
x * 2               # 20 40 60
x + c(1, 2, 3)      # 11 22 33
sum(x); mean(x); median(x); min(x); max(x)
sd(x); var(x)
sort(x, decreasing = TRUE); rev(x); unique(c(1, 1, 2))
```

### Strings
`sep` goes between arguments, `collapse` joins a vector into one string.
```r
paste("Hello", "world")                    # "Hello world"
paste0("Hello", "world")                   # "Helloworld"
paste(c("A", "B", "C"), collapse = ", ")   # "A, B, C"
```

## Missing values
### NA, NaN and NULL
`NA` is a missing value, `NaN` an undefined number (`0/0`), `NULL` the absence of an object.
```r
x <- c(1, 2, NA, 4)
is.na(x)                # FALSE FALSE TRUE FALSE
anyNA(x)                # TRUE
sum(is.na(x))           # 1
mean(x)                 # NA
mean(x, na.rm = TRUE)   # 2.333333
x[!is.na(x)]            # 1 2 4
```

### Rows without missing values
```r
df <- data.frame(a = c(1, NA, 3), b = c("x", "y", NA))
complete.cases(df)      # TRUE FALSE FALSE
na.omit(df)             # keeps row 1 only
colSums(is.na(df))      # NA count per column
```

## Subsetting
### By position, condition and name
```r
x <- c(10, 20, 30, 40, 50)
x[1]                    # 10
x[c(1, 3)]              # 10 30
x[-1]                   # all but the first
x[x > 25]               # 30 40 50
x[x >= 20 & x < 50]     # 20 30 40
which(x > 25)           # 3 4 5  (positions)
x %in% c(20, 40)        # FALSE TRUE FALSE TRUE FALSE

scores <- c(Ana = 90, Bob = 80)
scores["Ana"]           # 90
```

## Matrices and data frames
### Matrices
A matrix holds one type. It fills by column unless `byrow = TRUE`.
```r
m <- matrix(1:6, nrow = 2)
m[1, 2]                 # row 1, column 2
m[1, ]                  # row 1
m[, 2]                  # column 2
dim(m); nrow(m); ncol(m)
t(m)                    # transpose
```

### Data frames
Columns can have different types.
```r
df <- data.frame(name = c("Ana", "Bob"), age = c(25, 30))
df$age                  # column as a vector
df["age"]               # column as a data frame
df[1, ]                 # first row
df[df$age > 26, ]       # rows by condition
names(df)
df <- cbind(df, score = c(8, 9))                              # add a column
df <- rbind(df, data.frame(name = "Eva", age = 22, score = 7)) # add a row
```

### Factors
A factor stores categories as levels. Models compare each level with the reference (first) level.
```r
smoke <- factor(c(0, 1, 0), levels = 0:1, labels = c("no", "yes"))
levels(smoke)                       # "no" "yes"
smoke <- relevel(smoke, ref = "yes")
levels(smoke)                       # "yes" "no"
```

### Lists
A list holds elements of any type and length.
```r
obj <- list(name = "PBC", n = 418, ages = c(45, 51))
obj$name                # "PBC"
obj[["n"]]              # 418
str(obj)
```

### Look at the data
```r
head(df); tail(df)      # first / last 6 rows
str(df)                 # structure and column types
summary(df)             # descriptive statistics
dim(df)
table(df$name)          # frequencies
identical(df, df)       # TRUE: exact comparison
```

## Logic
### Comparisons and combining
`&` and `|` work element by element on vectors. `&&` and `||` take a single `TRUE`/`FALSE` and belong in `if`.
```r
x <- c(5, 10, 15)
x > 8                   # FALSE TRUE TRUE
x > 5 & x < 15          # FALSE TRUE FALSE
x < 6 | x > 12          # TRUE FALSE TRUE
!(x > 8)                # TRUE FALSE FALSE
any(x > 12)             # TRUE
all(x > 0)              # TRUE
```

### Vectorized if: ifelse
`NA` in the condition stays `NA` in the result.
```r
ifelse(c(4, 12, NA) >= 10, "high", "low")   # "low" "high" NA
```

## Functions
### Define and call
The last evaluated expression is returned; `return()` is only needed to exit early.
```r
square <- function(x) {
  x^2
}
square(4)               # 16

add <- function(x, y) {
  result <- x + y
  return(result)        # explicit return, same result
}
add(5, 3)               # 8
```

### Default, positional and named arguments
Arguments without a default are required. Named arguments can come in any order.
```r
power <- function(x, n = 2) {
  x^n
}
power(3)                # 9   (n uses its default)
power(3, 3)             # 27  (matched by position)
power(n = 3, x = 2)     # 8   (matched by name)
```

### Anonymous functions
A function without a name, written where it is used. `\(x)` is short for `function(x)` (R >= 4.1).
```r
sapply(1:4, function(x) x^2)    # 1 4 9 16
sapply(1:4, \(x) x^2)           # same
(function(x) x + 10)(5)         # 15
```

### if / else
```r
check_age <- function(age) {
  if (age >= 18) {
    "Adult"
  } else {
    "Minor"
  }
}
check_age(20)           # "Adult"
```

### Any number of arguments: `...`
`...` collects extra arguments and passes them on to another function.
```r
telegram <- function(...) {
  paste("START", ..., "STOP")
}
telegram("Good", "morning")             # "START Good morning STOP"

my_mean <- function(x, ...) {
  mean(x, ...)                          # na.rm = TRUE travels through ...
}
my_mean(c(1, NA, 3), na.rm = TRUE)      # 2
```

### Unpack `...` by position or name
```r
mad_libs <- function(...) {
  args <- list(...)
  paste(args[[1]], args[[2]], args[[3]])
}
mad_libs("London", "angry", "robots")   # "London angry robots"

add_values <- function(...) {
  args <- list(...)
  args[["alpha"]] + args[["beta"]]
}
add_values(alpha = 5, beta = 10)        # 15
```
`length(list(...))` counts the arguments, `names(list(...))` gives their names.

### Custom operators
A function named `%something%` becomes an infix operator, like the built-in `%in%` and `%*%`.
```r
"%p%" <- function(left, right) {
  paste(left, right)
}
"Good" %p% "job!"                       # "Good job!"

"%mult_add_one%" <- function(left, right) left * right + 1
4 %mult_add_one% 5                      # 21
```

### Scope
Variables created inside a function are local. A name not found inside is looked up where the function was defined (lexical scoping).
```r
x <- 10
shadow <- function() {
  x <- 5                # a local x; the global x is untouched
  x * 2
}
shadow()                # 10
x                       # 10

peek <- function() x + 5  # no local x: uses the global one
peek()                  # 15
```

### Inspect a function
```r
args(paste)             # arguments
formals(power)          # arguments with defaults
body(power)             # the code
```

## The apply family
### lapply, sapply, vapply
`vapply` needs a template for each result, here `numeric(1)`: one number.
```r
x <- list(a = 1:3, b = 4:6)
lapply(x, mean)                 # list: $a 2, $b 5
sapply(x, mean)                 # named vector: a 2, b 5
vapply(x, mean, numeric(1))     # like sapply, type-checked
sapply(x, \(v) max(v) - min(v)) # anonymous function
```

### tapply: a function per group
```r
scores <- c(80, 90, 70, 100)
groups <- c("A", "A", "B", "B")
tapply(scores, groups, mean)    # A 85, B 85
```

### apply: rows or columns of a matrix
```r
m <- matrix(1:12, nrow = 3)
apply(m, 1, sum)                # per row: 22 26 30
apply(m, 2, mean)               # per column: 2 5 8 11
```

### aggregate: a summary per group of a data frame
```r
aggregate(mpg ~ cyl, data = mtcars, FUN = mean)
```

Which one: `apply` for matrices, `lapply`/`sapply`/`vapply` for lists, `tapply` for one vector split by groups, `aggregate` for a data frame. All of them side by side, with a practice quiz: [the apply family](#/r/r-apply-family).

## Simulation
### Random numbers
Call `set.seed()` first so the results are reproducible.
```r
set.seed(123)
sample(1:10, 5)                       # without replacement
sample(1:10, 5, replace = TRUE)
rnorm(5, mean = 0, sd = 1)            # normal
runif(5, min = 0, max = 1)            # uniform
rbinom(5, size = 1, prob = 0.5)       # binomial
rpois(5, lambda = 3)                  # Poisson
replicate(100, mean(rnorm(10)))       # repeat a simulation
```

## Dates and times
### Parse, format, compute
```r
d <- as.Date("2026-11-09")
d + 7                                  # "2026-11-16"
format(d, "%d/%m/%Y")                  # "09/11/2026"
format(d, "%Y")                        # "2026"
weekdays(d); months(d)
difftime(as.Date("2026-12-25"), d, units = "days")   # 46 days
Sys.Date(); Sys.time()
as.POSIXct("2026-11-09 14:30:00", tz = "UTC")
```

## Base graphics
### Common plots
```r plot
x <- rnorm(100); y <- 2 * x + rnorm(100)
plot(x, y, main = "My plot", xlab = "X", ylab = "Y", col = "blue", pch = 19)
abline(lm(y ~ x))                      # regression line
abline(h = 0, v = 0, lty = 2)          # reference lines
hist(x)
boxplot(y ~ (x > 0))
barplot(table(c("a", "b", "b")))
```

### Several plots side by side
```r plot
par(mfrow = c(1, 2))
hist(x); hist(y)
par(mfrow = c(1, 1))                   # reset
```

## Common pitfalls
- **`x == NA`** always returns `NA`. Use `is.na(x)`.
- **`1:length(x)` on an empty vector** gives `1 0`. Use `seq_along(x)` or `seq_len(n)`.
- **Recycling**: `c(1, 2, 3, 4) + c(10, 20)` silently repeats the shorter vector.
- **`&&` with a vector**: since R 4.3 it is an error. Use `&` for vectors, or `any()` / `all()`.
- **`sapply` changes shape**: it can return a list, vector or matrix depending on the input. Use `vapply` in functions.
- **Arguments after `...`** must be passed by their full name: in `paste(..., sep = " ")`, an unnamed value would land in `...`.
- **Functions that read globals** (like `peek()` above) change behaviour when the global changes; pass values as arguments instead.

## Further reading
- [swirl: R Programming](https://swirlstats.com/scn/rprog.html): the interactive course this sheet follows.
- [An Introduction to R](https://cran.r-project.org/doc/manuals/r-release/R-intro.html): the official manual.
