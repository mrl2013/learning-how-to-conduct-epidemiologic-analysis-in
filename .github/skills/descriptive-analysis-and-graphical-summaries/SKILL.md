---
name: descriptive-analysis-and-graphical-summaries
description: Use when summarizing a dataset before regression, creating a Table 1, or deciding which graphs and statistics to use for normally distributed versus skewed variables.
---

## Overview

Descriptive analysis is the foundation. Before you run a single regression, you should know your data: sample size, distributions, missingness, and the rough shape of key variables. A good descriptive analysis can reveal errors, guide analytical decisions, and sometimes answer the research question on its own.

Table 1 in a paper is not decoration. It tells readers whether the sample is what you say it is.

## When to Use

Use at multiple stages: once on raw data to guide cleaning rules, then again after cleaning to confirm the cleaning worked. Also use when presenting data to collaborators or writing the Methods/Results section of a paper. Descriptive analysis catches anomalies that signal cleaning was wrong, so it's both a diagnostic tool during cleaning and a summary tool after.

## Core Pattern

For continuous variables: check distribution (normal vs. skewed), report mean/SD or median/IQR accordingly, visualize with histogram or boxplot. For categorical variables: frequencies and percentages. Stratify by exposure group when feasible, especially in cohort or case-control studies where the question is whether baseline characteristics are balanced across exposure groups.

## Step-by-Step Process

**Step 1: Assess normality for continuous variables.**
Histograms are your first tool. Look for a long tail in one direction, or values compressed on one side with a thin tail extending far the other way. If the mean and median are visibly separated on the histogram, or if a tail extends more than two bin-widths beyond the main mass, that's enough to push toward median/IQR. In R: `hist()`, `shapiro.test()`. In SAS: `PROC UNIVARIATE` with histogram option.

Shapiro-Wilk technically tests normality, but in large samples it flags trivial departures as significant. In small samples, the histogram is nearly unreadable and the test has low power to catch real skew. When both tools fail you, fall back on subject-matter knowledge. If the variable is something like income or hospital stay length that is skewed by definition in the literature, use median/IQR regardless of what the histogram or test shows.

**Step 2: Summarize continuous variables.**
Normally distributed: mean (SD). Skewed: median (IQR). Report range if outliers concern you. If you're unsure whether a variable is normally distributed, align your summary choice with your planned analytic method. If you're running a t-test or ANOVA, report mean/SD and note the distribution was approximately normal. If the analytic method doesn't depend on normality, lean toward median/IQR. In R: `mean()`, `sd()`, `median()`, `quantile()`. In SAS: `PROC MEANS` with the options you need.

**Step 3: Check for outliers.**
An outlier looks like a maximum or minimum value that is implausible: an age of 150, a lab value ten times the clinical ceiling, a negative count. Those trigger a data quality check before any analytic decision. If you find a genuine outlier, determine whether it's a data error or a real extreme value. Errors get corrected or flagged for exclusion with documentation. Real extremes get noted in the table and may prompt a sensitivity analysis excluding them. Run the primary analysis with and without the outlier to check whether conclusions hold.

**Step 4: Summarize categorical variables.**
Frequencies (n) and percentages (%). Include missingness for all variables. In R: `table()`, `prop.table()`. In SAS: `PROC FREQ`.

**Step 5: Visualize distributions.**
Histograms for continuous variables. Bar charts for categorical (pie charts are almost always less clear). Boxplots to compare distributions across groups. Scatter plots to explore relationships between two continuous variables before running correlation or regression.

**Step 6: Run correlation analysis if relevant.**
Pearson correlation for normally distributed continuous variables. Spearman for skewed or ordinal variables. Use correlation to flag multicollinearity candidates: if two predictors correlate above 0.7, decide whether to include both in the model or choose one at the descriptive stage. Also use it as a sanity check. If two variables you expect to be related show near-zero correlation, that signals a possible data problem, coding error, or real null finding worth noting before building a model.

Skip correlation when variables are all categorical, when sample size is too small to interpret a coefficient meaningfully, or when exploratory variable screening isn't needed.

Correlation coefficients around 0.1-0.3 are weak, 0.3-0.5 moderate, above 0.5 strong. Don't anchor to these thresholds. A 0.6 correlation becomes functionally weak when the outcome has high baseline variability and the exposure is one of dozens of contributors—it explains little variance that matters for prediction. A 0.3 correlation deserves to be called strong when it appears between two variables where even small associations have clinical consequences, like a biomarker and a rare but severe outcome where effect sizes are inherently modest. In very large samples, a 0.15 Pearson r can be statistically significant and practically meaningless. Ask whether the magnitude would change a clinical or policy decision, not just whether it clears a benchmark.

**Step 7: Build Table 1.**
Rows = variables. Columns = overall plus stratified by exposure group (if your study has a categorical exposure). In case-control studies where exposure is categorical, stratify by exposure to assess balance. Stratify by outcome when the study is primarily descriptive or when characterizing who gets the outcome is itself the research question. Don't stratify when the study has no clear comparison group, when the sample is too small to make stratified summaries meaningful, or when the goal is simply characterizing the full cohort for a methods or data paper.

Report appropriate summary statistics for each variable type. Include sample size and missingness.

## Judgment & Heuristics

Let the analytic method drive the summary statistic choice. If you're running a mean-based test, report mean/SD. If you're staying descriptive or using a method that doesn't assume normality, median/IQR is safer for skewed data.

When neither histogram nor test is reliable, use a conservative default: median/IQR unless the variable is one where the normal assumption is well-established from prior literature, and flag the uncertainty explicitly in the methods.

Stratified descriptive tables are often more informative than overall summaries. They let you see whether your sample is balanced and spot obvious differences early.

## Common Mistakes

- Reporting mean and SD for clearly skewed variables like income, lab values, or length of hospital stay.
- Skipping the descriptive phase during cleaning and jumping straight to regression. You'll miss data problems.
- Using pie charts. Bar charts are almost always clearer.
- Treating Pearson correlation as equivalent to regression. Correlation is symmetric and doesn't imply directionality.
- Not reporting missingness. Reviewers will ask. Include it in Table 1.
- Reporting median/IQR in the descriptive table when you plan to use a mean-based analytic method downstream. Align the summary to the method.

## Quick Reference

| Variable Type | Summary Statistic | Visualization | R Function | SAS Procedure |
|---|---|---|---|---|
| Continuous, normal | Mean (SD) | Histogram, boxplot | `mean()`, `sd()`, `hist()` | `PROC MEANS`, `PROC UNIVARIATE` |
| Continuous, skewed | Median (IQR) | Histogram, boxplot | `median()`, `quantile()` | `PROC MEANS` with MEDIAN option |
| Categorical | n (%) | Bar chart | `table()`, `prop.table()` | `PROC FREQ` |
| Two continuous vars | Correlation (r) | Scatter plot | `cor()`, `plot()` | `PROC CORR` |