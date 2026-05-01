---
name: epidemiologic-research-question-types
description: Use when developing a research question, deciding what kind of analysis to run, or unsure whether a study is descriptive, explanatory, or causal in nature.
---

## Overview

Not all research questions are the same, and mixing them up leads to the wrong analysis, wrong interpretation, and reviewers pointing out fundamental design flaws. There are three types worth distinguishing: descriptive, variance-explaining, and associational/causal.

Descriptive questions ask: what's happening in this population? Prevalence, incidence, distributions. No exposure-outcome framing needed.

Variance-explaining questions ask: what predicts this outcome? Think R-squared. You're building a model that fits the data well, not necessarily one that tells you what causes what.

Causal/associational questions ask: does exposure X affect outcome Y, holding other things equal? This is where confounding, effect modification, and causal inference methods come in.

## When to Use

Use this framing before touching any data. The question type determines everything downstream: which variables to include, how to build the model, and what to say in your abstract.

## Core Pattern

1. State the question in plain language.
2. Ask: am I describing a population, predicting an outcome, or estimating an effect?
3. Match the analysis strategy to the question type.
4. Don't let a causal question get analyzed like a prediction problem (and vice versa).

## Step-by-Step Process

**Step 1: Write the question out loud.**
If you can't say it in one sentence, it's not specific enough.

**Step 2: Identify the key elements.**
Population, exposure (if any), outcome, time frame. Descriptive questions may not have an exposure.

**Step 3: Classify the question type.**
- No exposure, just outcomes/distributions = descriptive
- Exposure + outcome + "what predicts" framing = variance-explaining
- Exposure + outcome + "does X cause/affect Y" framing = causal/associational

**Step 4: Check whether your data can answer it.**
Cross-sectional data can answer descriptive questions fully. For associational questions, cross-sectional data has real limits: no temporality means you can't establish that exposure preceded outcome, and a single snapshot means prevalence bias can distort selection into your sample. An associational finding from cross-sectional data stops being worth reporting as standalone when reverse causation is a serious competing explanation and you have no analytic way to address it, because then the association is noise dressed as signal.

If your data cannot support a causal question as asked, you have two paths. One: reframe the question to match what the data can answer, becoming an associational question instead. Two: explicitly bound your causal claims as preliminary and directionally suggestive only, with full transparency about what directionality and confounding assumptions you're making. What you should never do is run a causal analysis on cross-sectional data and present the result without naming those limits. Proceeding silently is the failure mode.

**Step 5: Align your model-building strategy.**
Descriptive: frequencies, means, distributions. Variance-explaining: maximize fit, include any predictors that improve R-squared. Causal: include confounders, not mediators, and be deliberate about what goes in the model.

For prediction models applied within the population they were trained on, maximizing R-squared with liberal variable inclusion is defensible. If the model will be applied to a different population, variable selection needs more discipline. Collider conditioning can be transparent in-sample fit but fails badly at transportability, so constrain your variable set accordingly.

## Judgment & Heuristics

Most applied epi analyses are trying to answer causal questions with observational data. That's fine, but be honest about it. "Association" is not a weasel word, it's the correct word when you haven't run a randomized trial.

If a collaborator says "I just want to see what predicts the outcome," they're asking a variance-explaining question. In that context, include strong predictors regardless of their causal role. But do not frame those variables using causal language like "we adjusted for confounding." The confounder label implies a causal framing that prediction models don't require and can't support. This matters downstream: if those results move toward a policymaker, the coefficients will get read as causal effects whether you intended that or not. Have that conversation early. If the prediction coefficients need to support policy decisions, produce a separate causal analysis with appropriate covariate selection based on a DAG, and insist that any presentation includes explicit language that the prediction coefficients reflect statistical association in this sample, not the expected effect of an intervention.

Descriptive analyses get undervalued. A well-done Table 1 with the right stratifications can answer important public health questions on its own.

When timing is ambiguous and a variable could plausibly be either a confounder or mediator, the honest move is to run sensitivity analyses under both assumptions and report what changes. A variable that flips your estimate dramatically is telling you that your causal story is underspecified. That's worth surfacing rather than resolving by assumption.

## When You Need a DAG

A DAG becomes necessary when you're uncertain about the causal role of any covariate. Is it a confounder, a mediator, a collider, or something else? If you can answer that question confidently without drawing the graph, adjusted regression alone is sufficient. If you can't, skipping the DAG means you're making structural assumptions you haven't examined. This is how mediator adjustment and collider bias sneak in.

In simple settings with a single well-established exposure-outcome pair, a small set of known confounders, and no plausible mediators, standard covariate-adjusted regression suffices. But the moment you have variables that might be intermediates, colliders, or mutual causes of other covariates, the DAG stops being optional. It reveals when adjustment makes things worse rather than better.

## Common Mistakes

- Calling everything "exploratory" to avoid committing to a question type. Pick one.
- Adjusting for mediators when you meant to estimate a total causal effect.
- Using prediction model logic (throw in everything) for a causal question. This can introduce collider bias: when you add a variable that is a common effect of the exposure and outcome (or of variables correlated with them), you condition on that collider and open a spurious association pathway between exposure and outcome that didn't exist in the data-generating process. That bias is invisible in fit statistics, which is why causal questions require explicit variable selection logic rather than fit-maximization.
- Writing a causal conclusion from a descriptive or cross-sectional associational analysis. "X was associated with Y" does not mean "X causes Y."
- Silently proceeding as if causal inference is valid when your data cannot support it.

## Quick Reference

| Question Type | Core Goal | Key Method | Watch Out For |
|---|---|---|---|
| Descriptive | Characterize the population | Frequencies, means, graphs | Overgeneralizing findings |
| Variance-explaining | Maximize predictive fit | Regression, R-squared focus | Interpreting coefficients causally; confounding is not a concept here |
| Causal/Associational | Estimate exposure-outcome effect | Adjusted regression, DAGs | Confounding, mediator adjustment, collider bias, reverse causation in cross-sectional data |