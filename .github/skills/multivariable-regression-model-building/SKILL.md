---
name: multivariable-regression-model-building
description: Use when building a linear or logistic regression model in an epidemiologic analysis, deciding which variables to include, and interpreting output.
---

## Overview

Multivariable regression lets you estimate an exposure-outcome association while holding other variables constant. Linear regression handles continuous outcomes. Logistic regression handles binary outcomes. Both are workhorses of epi analysis.

Model building is not just running a regression with whatever variables you have. You make decisions: what goes in, what stays out, how to code variables, and how to interpret what comes back.

## When to Use

Use when the outcome is continuous (linear regression) or binary (logistic regression) and you want to estimate adjusted associations between one or more predictors and that outcome.

## Core Pattern

Define your outcome and key exposure. Add covariates based on subject matter knowledge and causal reasoning. Fit the model. Interpret coefficients and confidence intervals. Compare crude and adjusted estimates.

## Step-by-Step Process

**Step 1: Define the outcome variable.**
Continuous outcome = linear regression. Binary outcome = logistic regression. Ordinal, count, or time-to-event outcomes need different models entirely.

**Step 2: Identify your primary exposure.**
One variable is usually the focus. Everything else is a covariate. Keep that distinction in mind when reporting.

**Step 3: Draw a causal diagram (even a rough one).**
Before running anything, sketch a DAG or write down which variables you think cause both the exposure and the outcome. This is how you distinguish confounders from mediators and colliders. A confounder is a cause of both exposure and outcome that's not on the causal pathway between them. A mediator is on the pathway (leave it out if you want the direct effect). A collider is a common effect of exposure and outcome (including it opens spurious associations). This step separates reasoning about causality from data-driven variable selection.

**Step 4: Code categorical variables as indicators (dummy variables).**
If a categorical variable has k categories, create k-1 indicator variables. The omitted category becomes the reference group. Never enter a nominal variable as a continuous number (like coding race 1, 2, 3, 4). That implies an ordering that doesn't exist.

For ordinal variables (e.g., education in ordered categories, self-rated health 1-5), do exploratory analysis first. Tabulate the outcome against each category and assess whether the effect looks linear across the ordering. If yes, you can treat it as continuous. If the effect is non-linear, use full dummy coding and acknowledge you're not using the ordering information.

The choice of reference group matters for interpretation. Pick one that makes the estimate meaningful to report.

**Step 5: Fit the crude model.**
Exposure only, no covariates. Record the coefficient/odds ratio and its 95% CI.

**Step 6: Fit the adjusted model.**
Include all variables you identified in your DAG as confounders acting together. In R: `lm(outcome ~ exposure + confounder1 + confounder2, data=df)`. In SAS: `PROC REG` or `PROC LOGISTIC` with the relevant MODEL statement.

If precision is a concern and you suspect some confounders are not meaningfully changing the exposure estimate, try backward selection: remove candidates one at a time and check whether the effect of interest changes by more than 5-10%. If it doesn't, that variable isn't doing confounding work in your specific data and you can drop it.

**Step 7: Interpret the output.**
Linear regression: coefficient = change in outcome per one-unit increase in predictor, holding others constant. Logistic regression: exponentiated coefficient = odds ratio for a one-unit increase in predictor. Report both coefficients and 95% confidence intervals. A wide CI with p=0.04 is less informative than it looks.

**Step 8: Check model fit and assumptions.**
Linear regression: check residual plots for non-linearity and heteroscedasticity. Logistic regression: check for separation and look at fit statistics.

Separation in logistic regression means a predictor or combination of predictors nearly or perfectly predicts the outcome. Look for it in your output as extremely large confidence intervals. You detect it by tabulating each categorical predictor against the outcome and looking for zero cells (perfect separation) or near-zero cells (quasi-complete separation), and by inspecting the model output for implausibly large coefficients (e.g., OR of 500 with a CI spanning from 0.001 to 10^8). If you see convergence warnings or notes about the Hessian not being positive definite, separation may be the cause.

When you find separation, identify which variable is causing it. Then decide: Is this variable a key confounder? If yes, use Firth penalized logistic regression, which is designed to handle separation by adding a small penalty that pulls extreme estimates toward finite values. If no, consider collapsing sparse categories or dropping the variable. Report transparently that you found separation and how you addressed it.

## Judgment & Heuristics

The goal of model building for causal inference is different from prediction. For causal inference, you include confounders identified through domain knowledge and causal reasoning. For prediction, you include whatever improves fit. Don't mix these goals in one model without knowing which you're doing.

Confounders are variables you're confident—based on the literature, domain theory, or prior studies—cause or are strongly associated with both exposure and outcome. You identify them before you look at the data. If you're uncertain about whether a variable is a confounder, include it by default and run sensitivity analyses. If you're agnostic about it, leave it out unless your sample size is large enough that including it costs little.

Never run stepwise regression as your model-building strategy for causal analysis. Instead, use directed expert judgment. List candidate confounders, rank them by strength of prior evidence, include the top tier unconditionally, and treat the rest as sensitivity analyses where you add them in theoretically motivated blocks and report whether your main estimate changes. If prior theory is weak and you have many candidates, include all plausible confounders and accept the precision cost rather than let data-driven selection optimize the sample instead of the population.

Correlation tells you whether two continuous variables are linearly related. It's a useful first step before regression but doesn't replace it. Regression handles multiple predictors and gives you a coefficient with proper inference.

P-values tell you whether the association is statistically distinguishable from zero. Confidence intervals tell you the range of plausible effect sizes. Report both.

## Common Mistakes

- Running stepwise regression as your model-building strategy for causal analysis. Don't.
- Forgetting to dummy-code nominal categorical variables. Software might treat them as continuous if you don't specify. This is especially important for variables like race/ethnicity, region, or any unordered category.
- Treating an ordinal variable as continuous without checking whether the effect is actually linear across categories.
- Interpreting logistic regression coefficients directly as probabilities. They're log-odds. Exponentiate to get odds ratios.
- Reporting only p-values without confidence intervals.
- Dropping a genuine confounder because it's collinear with another variable. Collinearity among confounders inflates standard errors but dropping a true confounder introduces bias. Bias is the worse trade. Include both confounders and acknowledge wide confidence intervals.
- Ignoring separation in logistic regression output. Extremely large confidence intervals are a sign. Address it before interpreting the model.

## Quick Reference

| Element | Linear Regression | Logistic Regression |
|---|---|---|
| Outcome type | Continuous | Binary (0/1) |
| Coefficient interpretation | Change in Y per 1-unit X | Log-odds change per 1-unit X |
| Exponentiated coefficient | Not standard | Odds ratio |
| R function | `lm()` | `glm(..., family=binomial)` |
| SAS procedure | `PROC REG` | `PROC LOGISTIC` |
| Dummy variables needed | Yes for categorical predictors | Yes for categorical predictors |
| Check assumptions | Residual plots | Separation, fit statistics |
| What to do with collinear confounders | Include both, accept precision cost | Include both, accept precision cost |