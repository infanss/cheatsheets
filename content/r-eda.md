---
title: "Exploratory data analysis (EDA)"
slug: r-eda
lang: r
category: data
tags: [eda, swirl, looking-at-data, str, summary, head, dim, names, table]
level: beginner
order: 3
packages:
  - name: base R
    version: "4.6.1"
language_version: "R 4.6"
last_verified: "2026-12-15"
summary: "Looking at data, understanding a new dataset: objects in the workspace, class, dimensions, memory size, column names, first and last rows, summary statistics, frequencies and structure. Follows swirl's Looking at Data lesson."
sources:
  - title: "swirl: R Programming course"
    url: "https://swirlstats.com/scn/rprog.html"
  - title: "R documentation: str"
    url: "https://stat.ethz.ch/R-manual/R-devel/library/utils/html/str.html"
  - title: "R documentation: summary"
    url: "https://stat.ethz.ch/R-manual/R-devel/library/base/html/summary.html"
---

## TL;DR
- Meet a new dataset in this order: what objects exist, what class it is, how big it is, what the columns are called, what the rows look like, what the numbers summarise to, and how it is structured.
- `str()` gives most of that in one call: start there when short on time.
- This is the first look only; missing values, duplicates and data quality are in [Data quality checks](#/r/r-data-quality).

## Quick reference
### The 12 functions of the lesson
| Function | Purpose |
|---|---|
| [`ls()`](#1-workspace-and-object-types) | list objects in the workspace |
| [`class()`](#1-workspace-and-object-types) | class of an object |
| [`dim()`](#2-dimensions) | rows and columns |
| [`nrow()`](#2-dimensions) | number of rows |
| [`ncol()`](#2-dimensions) | number of columns |
| [`object.size()`](#3-object-size) | memory used by the object |
| [`names()`](#4-variable-names) | column names |
| [`head()`](#5-previewing-observations) | first rows |
| [`tail()`](#5-previewing-observations) | last rows |
| [`summary()`](#6-descriptive-statistics) | descriptive statistics per column |
| [`table()`](#7-categorical-variables-and-frequencies) | counts per category |
| [`str()`](#8-dataset-structure) | structure: class, size, names, types, values |

## Two ways to follow along
### A. Inside the swirl lesson: `plants`
`plants` is a data frame that exists only inside the swirl lesson; it is not part of R. The `plants` lines on this page show what the lesson does.
```r
# not run: interactive course
install.packages("swirl")
library(swirl)
swirl()   # then choose: R Programming → Looking at Data
```

### B. On your own: `iris`
`iris` ships with every R installation, so all examples below run anywhere. Output shown is real.
```r
df <- iris
```

## 1. Workspace and object types
### ls(): objects in the workspace
`ls()` lists the objects in the current environment, not the columns of a table. In swirl it shows `plants`.
```r
ls()
```
```output
[1] "df"
```

### class(): what kind of object
A `data.frame` is a two-dimensional table: rows and columns, each column with its own type. In swirl: `class(plants)` returns `"data.frame"`.
```r
class(df)
```
```output
[1] "data.frame"
```

`ls()` vs `names()`: `ls()` lists objects in the environment (`df`, `plants`); `names(df)` lists the columns inside one object.

## 2. Dimensions
### dim(), nrow(), ncol()
Rows are observations, columns are variables. `dim()` returns both: rows first. In swirl: `dim(plants)` is `5166 10`, so 5,166 plants described by 10 variables.
```r
dim(df)
nrow(df)
ncol(df)
```
```output
[1] 150   5
[1] 150
[1] 5
```

### How a data frame is laid out
```text
                 columns = variables  →
              Sepal.Length  Sepal.Width  ...  Species
rows      1        5.1          3.5      ...  setosa
=         2        4.9          3.0      ...  setosa
observ.  ...       ...          ...      ...  ...
↓       150        5.9          3.0      ...  virginica

dim(df) = c(nrow(df), ncol(df)) = c(150, 5)
```

## 3. Object size
### object.size(): memory used
Approximate memory the object takes in R, not the size of a CSV file on disk. Useful before copying or joining large tables.
```r
object.size(df)
format(object.size(df), units = "auto")
```
```output
7256 bytes
[1] "7.1 Kb"
```

## 4. Variable names
### names(): column names
Returns a character vector, one name per column. In swirl, `names(plants)` gives `Scientific_Name`, `Duration`, `Active_Growth_Period`, `Foliage_Color`, `pH_Min`, `pH_Max`, `Precip_Min`, `Precip_Max`, `Shade_Tolerance` and `Temp_Min_F`.
```r
names(df)
```
```output
[1] "Sepal.Length" "Sepal.Width"  "Petal.Length" "Petal.Width"  "Species"     
```

## 5. Previewing observations
### head() and tail()
Six rows by default; the second argument sets how many. In swirl: `head(plants, 10)`, `tail(plants, 15)`.
```r
head(df)        # first 6 rows
head(df, 3)     # first 3
tail(df, 3)     # last 3
```
```output
  Sepal.Length Sepal.Width Petal.Length Petal.Width Species
1          5.1         3.5          1.4         0.2  setosa
2          4.9         3.0          1.4         0.2  setosa
3          4.7         3.2          1.3         0.2  setosa
4          4.6         3.1          1.5         0.2  setosa
5          5.0         3.6          1.4         0.2  setosa
6          5.4         3.9          1.7         0.4  setosa
  Sepal.Length Sepal.Width Petal.Length Petal.Width Species
1          5.1         3.5          1.4         0.2  setosa
2          4.9         3.0          1.4         0.2  setosa
3          4.7         3.2          1.3         0.2  setosa
    Sepal.Length Sepal.Width Petal.Length Petal.Width   Species
148          6.5         3.0          5.2         2.0 virginica
149          6.2         3.4          5.4         2.3 virginica
150          5.9         3.0          5.1         1.8 virginica
```

## 6. Descriptive statistics
### summary() of a whole data frame
One block per column. Numeric columns get statistics, a factor gets counts per category. In swirl, look at numeric columns such as `pH_Min` or `Precip_Min`.
```r
summary(df)
```
```output
  Sepal.Length    Sepal.Width     Petal.Length    Petal.Width   
 Min.   :4.300   Min.   :2.000   Min.   :1.000   Min.   :0.100  
 1st Qu.:5.100   1st Qu.:2.800   1st Qu.:1.600   1st Qu.:0.300  
 Median :5.800   Median :3.000   Median :4.350   Median :1.300  
 Mean   :5.843   Mean   :3.057   Mean   :3.758   Mean   :1.199  
 3rd Qu.:6.400   3rd Qu.:3.300   3rd Qu.:5.100   3rd Qu.:1.800  
 Max.   :7.900   Max.   :4.400   Max.   :6.900   Max.   :2.500  
       Species  
 setosa    :50  
 versicolor:50  
 virginica :50  
```

### Reading the numbers
| Line | Meaning |
|---|---|
| `Min.` | smallest value |
| `1st Qu.` | Q1: 25% of values are below it |
| `Median` | middle value: 50% below, 50% above |
| `Mean` | average; pulled by extreme values, unlike the median |
| `3rd Qu.` | Q3: 75% of values are below it |
| `Max.` | largest value |
| `NA's` | number of missing values; appears only when there are some |

### The output depends on the column type
A character column gets no counts per category; the same values as a factor do. (R 4.6 shows length, unique values and string lengths for text; older R shows only `Length`, `Class` and `Mode`.)
```r
mixed <- data.frame(
  ph = c(5.5, 6.2, NA),
  colour = c("Green", "Red", "Green"),
  colour_f = factor(c("Green", "Red", "Green"))
)
summary(mixed)
```
```output
       ph              colour   colour_f
 Min.   :5.500   Length   :3   Green:2  
 1st Qu.:5.675   N.unique :2   Red  :1  
 Median :5.850   N.blank  :0            
 Mean   :5.850   Min.nchar:3            
 3rd Qu.:6.025   Max.nchar:5            
 Max.   :6.200                          
 NAs    :1                              
```

## 7. Categorical variables and frequencies
### table(): counts per category
In swirl: `table(plants$Active_Growth_Period)` counts plants per growth period.
```r
table(df$Species)
```
```output

    setosa versicolor  virginica 
        50         50         50 
```

### Show missing values too
`table()` leaves out `NA` unless you ask; `useNA = "ifany"` adds a count of missing values when there are any.
```r
growth <- c("Spring", "Summer", NA, "Spring")
table(growth)
table(growth, useNA = "ifany")
```
```output
growth
Spring Summer 
     2      1 
growth
Spring Summer   <NA> 
     2      1      1 
```

### factor vs character
Both hold categories, but differently. A `character` column is plain text. A `factor` stores a fixed set of levels, which `summary()` counts and models use as groups. In the swirl lesson, `str(plants)` shows several categorical columns as `chr`, not factors, even though they are categories conceptually. Convert with `factor()` when you need levels.

## 8. Dataset structure
### str(): the most useful single command
One call shows the class, the number of observations and variables, every column name, its type and its first values. On an unfamiliar dataset it answers most of sections 1–7 at once.
```r
str(df)
```
```output
'data.frame':	150 obs. of  5 variables:
 $ Sepal.Length: num  5.1 4.9 4.7 4.6 5 5.4 4.6 5 4.4 4.9 ...
 $ Sepal.Width : num  3.5 3 3.2 3.1 3.6 3.9 3.4 3.4 2.9 3.1 ...
 $ Petal.Length: num  1.4 1.4 1.3 1.5 1.4 1.7 1.4 1.5 1.4 1.5 ...
 $ Petal.Width : num  0.2 0.2 0.2 0.2 0.2 0.4 0.3 0.2 0.2 0.1 ...
 $ Species     : Factor w/ 3 levels "setosa","versicolor",..: 1 1 1 1 1 1 1 1 1 1 ...
```

### Type abbreviations in str()
| Abbreviation | Meaning |
|---|---|
| `int` | integer |
| `num` | numeric (double) |
| `chr` | character |
| `logi` | logical |
| `Factor` | categorical factor, with its levels |

## Knowledge check
### Test yourself
```quiz
? Which function returns both the number of rows and the number of columns?
- `nrow()`
+ `dim()`
- `names()`
- `object.size()`
= `dim(df)` returns `c(rows, columns)`; `nrow()` and `ncol()` return one each.

? What does `head(df, 10)` return?
- the first 10 columns
+ the first 10 rows
- 10 random rows
- the last 10 rows
= The second argument of `head()` is the number of rows; without it you get 6.

? What does `class(df)` tell you?
- the type of every column
- the number of rows
+ what kind of object `df` is, e.g. `"data.frame"`
- the names of the columns
= `class()` describes the object as a whole; column types come from `str()` or `sapply(df, class)`.

? Which function gives the count of each category?
- `summary()` on a character column
+ `table()`
- `names()`
- `dim()`
= `table(df$Species)` counts each category; add `useNA = "ifany"` to see missing values.

? What does `str()` show that `dim()` does not?
- the number of rows
- the number of columns
+ column names, types and first values
- the memory size
= `dim()` gives only the size; `str()` adds every column with its type and a preview of values.

? What is the difference between `ls()` and `names(df)`?
+ `ls()` lists objects in the workspace, `names(df)` lists columns of `df`
- they are the same
- `ls()` lists columns, `names(df)` lists objects
- `ls()` lists files in the working directory
= `ls()` looks at the environment; `names()` looks inside one object. Files are `list.files()`.
```

## Quick start
### First look at any data frame
Replace `df` with your object.
```r
# 1. Available objects
ls()
# 2. Class
class(df)
# 3. Dimensions
dim(df); nrow(df); ncol(df)
# 4. Memory usage
object.size(df)
# 5. Variable names
names(df)
# 6. Preview observations
head(df); tail(df)
# 7. Descriptive statistics
summary(df)
# 8. Structure
str(df)
```

### Optional: a categorical column
`category` is a placeholder: use one of your column names, e.g. `df$Species`.
```r
# not run: replace category with a real column name
table(df$category)
table(df$category, useNA = "ifany")
```

## Common pitfalls
- **`plants` not found**: it exists only inside the swirl lesson; outside it, use your own data or `iris`.
- **`ls()` instead of `names()`**: `ls()` lists objects, not columns.
- **`summary()` of a text column**: no counts per category; use `table()` or convert to a factor.
- **Missing values hidden in `table()`**: add `useNA = "ifany"`.
- **`object.size()` as file size**: it measures memory in R, which differs from the size of the file on disk.

## Next steps
### Where to go from here
- [Data quality checks](#/r/r-data-quality): missing values, duplicates, impossible values, distributions, skimr and DataExplorer.
- [The apply family](#/r/r-apply-family): run one check on every column, e.g. `sapply(df, class)`.

## Further reading
- [swirl: R Programming](https://swirlstats.com/scn/rprog.html): the interactive course, lesson "Looking at Data".
- [R documentation: str](https://stat.ethz.ch/R-manual/R-devel/library/utils/html/str.html): options such as `max.level` and `vec.len`.
