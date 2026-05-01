---
name: data-management-cleaning-epi
description: Use when importing raw data into R or SAS, preparing it for analysis, or performing quality checks before running any statistical models.
---

## Overview

Bad data produces bad results regardless of how sophisticated your analysis is. Data management is where most of the actual work in an epi study happens. Importing, cleaning, merging, and error-checking a dataset takes longer than running the models. Plan accordingly.

This isn't glamorous work, but getting it wrong means your regression results are meaningless. Garbage in, garbage out.

## When to Use

Use at the start of every analysis, before any descriptive statistics or regression. Also use when merging datasets, after receiving updated data, or when results look unexpected and you want to trace back to the data.

## Core Pattern

Import the data. Inspect it. Apply cleaning rules. Check your work. Only then proceed to analysis.

## Step-by-Step Process

**Step 1: Import the data.**
R handles CSV, Excel, SAS files, SPSS files, and more. Common functions: `read.csv()`, `read_excel()` (readxl package), `haven::read_sas()`. SAS uses `PROC IMPORT` or a DATA step with INFILE. Know what format your raw data is in before you start.

**Step 2: Print and inspect.**
Look at the first and last rows. Check variable names. In R: `head()`, `str()`, `summary()`. In SAS: `PROC PRINT`, `PROC CONTENTS`, `PROC MEANS`. Never assume the data looks like you expect it to.

**Step 3: Check for out-of-range values.**
Age of 999, blood pressure of 0, negative income. These don't happen in reality. Look at the minimum and maximum of every variable. If a value is biologically or logically impossible, it's likely a coding error or missing value placeholder.

**Step 4: Handle missing data.**
Decide how missing is coded (blank, 99, 999, NA). Recode appropriately. In R, missing is `NA`. Understand what `na.rm=TRUE` is doing in your summary functions. SAS uses a period (`.`) for numeric missing.

**Step 5: Recode and operationalize variables.**
Create new variables from raw ones. Age in years to age categories. Continuous BMI to BMI groups. Likert scale items to a composite score. Write the logic as clear conditional statements. In R: `ifelse()`, `case_when()` (dplyr). In SAS: `IF...THEN` in a DATA step.

**Step 6: Sort and merge.**
If you have multiple datasets (lab data, survey data, follow-up data), merge them on a unique ID. In R: `merge()` or `left_join()` (dplyr). In SAS: `PROC SORT` followed by DATA step MERGE. Always check row counts before and after merging.

**Step 7: Validate cleaned data.**
Run frequencies on key variables. Cross-tabulate exposure and outcome to make sure counts make sense. Compare against original data documentation if available.

## Judgment & Heuristics

Never modify your raw data file. Work from a copy. Write every transformation in code, not by hand in a spreadsheet. If you can't reproduce your cleaned dataset from the raw file using your code, you've made an error in your workflow.

Comment your code as you go. "Recode 99 to missing for age" is the kind of comment that saves hours when you revisit the script six months later.

If a merge produces more rows than expected, you have duplicate IDs or a many-to-many merge. Stop and figure out why before continuing.

SAS and R handle missing values differently in calculations. In R, one NA in a vector makes the mean NA unless you use `na.rm=TRUE`. SAS excludes missing by default in most procedures. Know which behavior you're getting.

## Common Mistakes

- Treating out-of-range values as valid data. Always check your ranges.
- Forgetting to inspect the data after a merge. Row count changes are your first signal something went wrong.
- Overwriting raw variables with recoded ones. Create new variables instead.
- Using Excel as an intermediary. Dates and numbers often get reformatted silently. Load raw files directly into R or SAS.
- Assuming software-generated output is correct without sanity-checking against known values.

## Quick Reference

| Task | R Function/Approach | SAS Procedure/Statement |
|---|---|---|
| Import CSV | `read.csv()` | `PROC IMPORT` |
| Import SAS file | `haven::read_sas()` | Native DATA step |
| View structure | `str()`, `head()` | `PROC CONTENTS`, `PROC PRINT` |
| Descriptive stats | `summary()`, `table()` | `PROC MEANS`, `PROC FREQ` |
| Recode variable | `ifelse()`, `case_when()` | `IF...THEN` in DATA step |
| Sort data | `arrange()` (dplyr) | `PROC SORT` |
| Merge datasets | `merge()`, `left_join()` | `PROC SORT` + DATA MERGE |
| Handle missing | Set to `NA`, use `na.rm` | Period (`.`) for numeric missing |