---
title: "Exploratory data analysis (EDA)"
slug: r-eda
lang: r
category: data
tags: [eda, exploration, data-quality, missing-data, duplicates, skimr, dataexplorer, health-data]
level: beginner
order: 3
packages:
  - name: base R
    version: "4.6.1"
  - name: skimr
    version: "2.2.2"
  - name: DataExplorer
    version: "0.10.0"
language_version: "R 4.6"
last_verified: "2026-12-15"
summary: "A first look at any new dataset: unit of observation, structure and types, descriptive statistics, missing values, duplicates, quality checks, distributions and relationships, plus a checklist."
sources:
  - title: "R for Data Science, 2e: Exploratory data analysis"
    url: "https://r4ds.hadley.nz/EDA.html"
  - title: "skimr documentation"
    url: "https://docs.ropensci.org/skimr/"
  - title: "DataExplorer documentation"
    url: "https://boxuancui.github.io/DataExplorer/"
---

## TL;DR
- First question: what is one row? A patient, a visit, a measurement? Rows are not patients by default.
- Then structure, types, statistics, missing values, duplicates, impossible values, distributions, relationships.
- Missing values and outliers are findings to explain, not rows to delete on sight.
- Explore before cleaning, understand before modelling.

## Install and load
```r
install.packages(c("skimr", "DataExplorer"))
library(skimr)
library(DataExplorer)
```

### Example data with planted problems
Visit-level data: several rows per patient. Problems are planted on purpose so every check below finds something. With your own data, start from `df <- read.csv(...)` instead.
```r
set.seed(42)
n_pat <- 60
patients <- data.frame(
  patient_id = sprintf("P%03d", 1:n_pat),
  sex = sample(c("Female", "Male"), n_pat, replace = TRUE),
  age = round(rnorm(n_pat, mean = 52, sd = 14))
)
df <- patients[rep(1:n_pat, sample(1:4, n_pat, replace = TRUE)), ]
df$visit_id <- ave(seq_len(nrow(df)), df$patient_id, FUN = seq_along)
df$visit_date <- as.Date("2025-01-01") + sample(0:600, nrow(df), replace = TRUE)
df$bmi <- round(rnorm(nrow(df), mean = 27, sd = 5), 1)
df$disease_status <- sample(c("none", "mild", "severe"), nrow(df),
                            replace = TRUE, prob = c(0.5, 0.35, 0.15))
rownames(df) <- NULL

df$bmi[sample(nrow(df), 12)] <- NA     # missing values
df$age[3] <- 150                       # impossible value
df$sex[7] <- "female"                  # inconsistent category
df$visit_date[10] <- Sys.Date() + 30   # date in the future
df <- rbind(df, df[c(5, 20), ])        # two exact duplicate rows
```

## Unit of observation
### What is one row?
Patient-level, visit-level, admission-level or measurement-level data need different checks and different denominators.
```r
nrow(df)                         # records
length(unique(df$patient_id))    # unique patients: fewer than records
table(table(df$patient_id))      # how many patients have 1, 2, 3... rows
```

## Structure and types
### First look
`str()` is the most useful single command: every column with its type and first values.
```r
dim(df)
names(df)
str(df)
head(df); tail(df)
summary(df)
dplyr::glimpse(df)               # the same, more compact
```

### Types of all columns
An ID made of digits is still an identifier: keep it as text. Dates must be `Date`, not text.
```r
sapply(df, class)
df$patient_id <- as.character(df$patient_id)
df$sex <- factor(df$sex)
class(df$visit_date)             # "Date"
```

| Type | Typical health data example |
|---|---|
| `numeric` / `double` | BMI, glucose, blood pressure |
| `integer` | number of admissions |
| `character` | patient ID, free-text diagnosis |
| `factor` | sex, disease stage |
| `logical` | TRUE / FALSE flags |
| `Date` / `POSIXct` | visit date / measurement time |

## Descriptive statistics
### Numeric variables
Mean and SD suit roughly symmetric data; median and IQR suit skewed data and outliers.
```r
summary(df$bmi)
c(mean = mean(df$bmi, na.rm = TRUE), sd = sd(df$bmi, na.rm = TRUE))
c(median = median(df$bmi, na.rm = TRUE), IQR = IQR(df$bmi, na.rm = TRUE))
quantile(df$age, probs = c(0.05, 0.25, 0.5, 0.75, 0.95), na.rm = TRUE)
```

### Categorical variables
`prop.table(table(x))` gives shares among non-missing values, because `table()` drops `NA` unless told otherwise.
```r
table(df$sex, useNA = "ifany")
round(prop.table(table(df$sex)) * 100, 1)
sort(table(df$disease_status), decreasing = TRUE)
```

### Unique values in every column
`unique()` counts `NA` as one more value when it is present.
```r
sapply(df, function(x) length(unique(x)))
```

## Missing values
### Count and percent per column
```r
anyNA(df)
sum(!complete.cases(df))         # rows with at least one NA

missing <- data.frame(
  variable = names(df),
  n_missing = colSums(is.na(df)),
  pct_missing = round(colMeans(is.na(df)) * 100, 2)
)
missing[order(-missing$pct_missing), ]
```

### Missingness by group
Percent of missing BMI per sex; rows with missing `sex` are left out of the groups.
```r
tapply(is.na(df$bmi), df$sex, mean) * 100
```
Missingness can carry information: a test may only be ordered for patients with symptoms. Find out why values are missing before dropping rows.

## Duplicates and keys
### Exact duplicates
```r
sum(duplicated(df))              # repeats after the first occurrence: 2
df[duplicated(df) | duplicated(df, fromLast = TRUE), ]   # all copies, first ones too
```

### IDs and composite keys
A repeated `patient_id` is normal in visit-level data; a repeated patient + visit pair is not.
```r
sum(duplicated(df$patient_id))
sum(duplicated(df[c("patient_id", "visit_id")]))
```

## Quality checks
### Impossible or suspicious values
A threshold like `age > 120` flags rows for review; it does not prove an error.
```r
sum(df$age < 0 | df$age > 120, na.rm = TRUE)
sum(df$bmi <= 0, na.rm = TRUE)
range(df$age, na.rm = TRUE)
quantile(df$bmi, probs = c(0.01, 0.99), na.rm = TRUE)
```

### Categories outside the allowed list
Take the allowed values from the dataset documentation.
```r
unique(df$sex)
sum(!is.na(df$sex) & !(df$sex %in% c("Female", "Male", "Other")))   # finds "female"
```

### Dates
```r
sum(df$visit_date > Sys.Date(), na.rm = TRUE)   # visits in the future
range(df$visit_date, na.rm = TRUE)
```
Also check units (mg/dL vs mmol/L), the order of birth, visit and admission dates, and measurements that contradict each other.

## Distributions
### Histogram and boxplot
The age of 150 shows up immediately as an isolated bar and an outlier point.
```r plot
hist(df$age, main = "Age distribution", xlab = "Age", col = "lightblue")
boxplot(df$bmi, main = "BMI distribution", ylab = "BMI")
```

### Bar plot of a category
```r plot
barplot(table(df$disease_status), main = "Disease status")
```

### Q-Q plot
Points close to the line suggest a roughly normal distribution.
```r plot
qqnorm(df$bmi)
qqline(df$bmi, col = "red")
```
A statistical outlier is not automatically wrong: in clinical data extreme values may be the sickest patients.

## Relationships and groups
### Number vs number
Pearson correlation on complete pairs measures linear association only.
```r plot
plot(df$age, df$bmi, xlab = "Age", ylab = "BMI")
cor(df$age, df$bmi, use = "complete.obs")
```

### Number vs category
```r plot
boxplot(bmi ~ disease_status, data = df)
tapply(df$bmi, df$disease_status, median, na.rm = TRUE)
```

### Category vs category
`margin = 1` gives shares within each row: disease status within each sex.
```r
table(df$sex, df$disease_status)
round(prop.table(table(df$sex, df$disease_status), margin = 1), 2)
```
With several rows per patient, decide whether you compare patients or visits: patients with many visits otherwise weigh more.

## Automated EDA
### skimr: one-call summary
Types, missing counts, numeric summaries and inline histograms per column.
```r
skim(df)
```

### DataExplorer: overview plots
```r plot
plot_intro(df)      # share of missing values, column types
plot_missing(df)    # missing values per column
```

### DataExplorer: full HTML report
Writes `report.html` with every plot; useful for a quick first pass, not a replacement for the checks above.
```r
# not run
create_report(df)
```

## Checklist
### For every new dataset
1. Unit of observation: what is one row?
2. Dimensions, column names, first and last rows.
3. Types: IDs as text, dates as `Date`, categories as factors.
4. Descriptive statistics and unique values per column.
5. Missing values: count, percent, by group, and why.
6. Duplicates: exact rows and key columns.
7. Logical consistency: ranges, categories, dates, units.
8. Distributions of numeric and categorical variables.
9. Group comparisons and relationships.
10. Limitations to report before any modelling.

### Quick start: copy and run on any data frame
```r
dim(df); names(df); str(df); head(df)
summary(df)
sapply(df, class)
sapply(df, function(x) length(unique(x)))
colSums(is.na(df))
round(colMeans(is.na(df)) * 100, 2)
sum(!complete.cases(df))
sum(duplicated(df))
num_df <- df[vapply(df, is.numeric, logical(1))]
if (ncol(num_df) > 0) hist(num_df[[1]])
```

## Common pitfalls
- **Rows counted as patients**: in visit-level data `nrow(df)` overstates the number of patients; count `unique(patient_id)`.
- **ID used as a number**: means and correlations of `patient_id` are meaningless.
- **Dropping every row with `NA`**: shrinks and can bias the sample; report missingness first.
- **Deleting outliers automatically**: check them against the source; they may be real.
- **Percentages without the denominator**: `prop.table(table(x))` excludes `NA`; say so, or use `useNA = "ifany"`.

## Further reading
- [R for Data Science, 2e: Exploratory data analysis](https://r4ds.hadley.nz/EDA.html): the questions to ask of a new dataset.
- [skimr](https://docs.ropensci.org/skimr/): customising `skim()` output.
- [DataExplorer](https://boxuancui.github.io/DataExplorer/): all plot functions and report options.
