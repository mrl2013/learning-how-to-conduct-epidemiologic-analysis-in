---
name: confounding-and-adjustment-methods
description: Use when analyzing an exposure-outcome relationship in observational data and needing to decide which variables to adjust for and how.
---

## Overview

Confounding is what happens when a third variable is associated with both your exposure and your outcome, and sits outside the causal pathway between them. It makes an association look bigger, smaller, or even reversed compared to the true effect. Getting this wrong is one of the most common ways epi analyses mislead.

The good news: confounding is manageable with the right adjustment strategy. The bad news: you have to know what you're doing, because blindly adjusting for every available variable can make things worse.

## When to Use

Use this when your goal is to estimate a specific exposure-outcome effect and you care about the coefficient on the exposure variable itself, not just predictive accuracy. This includes causal inference and effect estimation in observational data.

Not applicable if you're building a pure prediction model and don't interpret individual coefficients causally. In prediction modeling, you include variables because they improve out-of-sample accuracy, not because they sit in a particular causal position. Those are fundamentally different optimization targets.

## Core Pattern

Identify potential confounders using subject matter knowledge and causal reasoning, not just statistical associations in your dataset. Draw a causal diagram to see what role each variable plays. Adjust for confounders in a multivariable regression model. Compare crude (unadjusted) and adjusted estimates to see if confounding was present.

## Step-by-Step Process

**Step 1: List candidate confounders.**
A confounder must be: (1) associated with the exposure, (2) associated with the outcome, and (3) not on the causal pathway from exposure to outcome. Use prior literature and biological plausibility.

**Step 2: Draw a simple causal diagram (DAG).**
Even a rough sketch on paper forces you to think about directionality. Look at the arrows touching each variable.

A confounder has arrows pointing to both the exposure and the outcome. It's a common cause. Think of it as a source feeding into both sides of your relationship.

A mediator sits on the causal path. An arrow from the exposure points to it, and another arrow leaves it toward the outcome. It's how the exposure works.

A collider has arrows pointing into it from both the exposure and the outcome. Both sides feed into it. It's a common effect. Adjusting for a collider opens a spurious path and introduces bias.

If all arrows into a variable come from sources outside the exposure-outcome system, it's a candidate confounder. If the exposure itself produces the variable, it's not a confounder.

**Step 3: Run the crude analysis.**
Get your unadjusted estimate first. Odds ratio, risk ratio, regression coefficient, whatever's appropriate. Write it down.

**Step 4: Run the adjusted analysis.**
Add confounders to the model as covariates.

**Step 5: Assess change in estimate.**
Does the exposure coefficient change by 10% or more after adding a confounder? That signals confounding was present. But this is a heuristic, not a law.

What matters more: did your DAG clearly identify confounding paths? Then adjust regardless of whether the estimate moved. The 10% rule is useful for flagging confounding you didn't anticipate, but it can't tell you confounding is absent.

Watch out for cancellation. Two confounders pointing in opposite directions can make the estimate look stable even when both are real. If you know from prior literature that strong confounders should exist but your adjusted estimate barely moves, that's a red flag. Run the confounders one at a time and note which direction each one pushes the estimate. If some shift it upward and others downward and they roughly cancel in the fully adjusted model, report that explicitly.

**Step 6: Report both estimates.**
Show crude and adjusted results. Show your work.

## Judgment & Heuristics

Don't use stepwise variable selection to find confounders. Stepwise optimizes for statistical significance, not for causal structure. You can end up with a model that predicts well but misses genuine confounders.

Age, sex, and socioeconomic status confound almost everything in epi. When you sit down to sketch your DAG, include those three as candidate nodes by default. But whether they end up as adjusted covariates depends on what role the DAG assigns them, not on the heuristic alone. A variable that is actually a collider in your specific study introduces bias if you adjust for it, even if it usually confounds.

When in doubt about a variable, ask: is there a plausible reason this variable affects both exposure and outcome, independent of the exposure causing it? If yes, it's likely a confounder and belongs in the model.

If it might be a mediator, think harder before including it. Ask yourself: do I want the total effect of the exposure, or only the direct effect not running through this pathway? If the mediator is part of how the exposure works, adjusting for it gives you a direct effect estimate that's usually not what you want for a policy question. If a funder is asking "should we change this exposure," you want the total effect and should exclude the mediator. If the question is specifically about mechanism or how much of the effect runs through a particular pathway, that's mediation analysis, which is a different procedure.

Small samples can't support many covariates. A rough heuristic: one covariate per 10-15 events in logistic regression. Including too many bleeds precision without adding value.

When assessing a change in estimate, context matters. A 7% shift in an odds ratio near 1.0 is trivial, but a 7% shift in a very large odds ratio might represent a clinically meaningful change. Strong theoretical reasons to expect confounding lower your threshold for taking a small shift seriously. In a large precise study, a 7% shift that's far outside what sampling variability alone could produce is worth flagging. In a smaller study with wide confidence intervals, a 15% shift might just be sampling noise.

## Common Mistakes

- Adjusting for mediators. If physical activity mediates the relationship between neighborhood walkability and BMI, adjusting for physical activity blocks the effect you're trying to measure.
- Treating the 10% change rule as a bright line. It's a heuristic. If two confounders cancel each other out, the estimate barely moves and the rule gives a false negative. Trust your DAG.
- Forgetting to check for effect modification. Confounding and effect modification are different things. If the association differs across strata of a third variable, that's effect modification, not confounding.
- Concluding there's no confounding because the estimate barely changed. Could mean no confounding, could mean two confounders canceled each other out.
- Adjusting for a collider. Colliders are trickier than confounders because two common associations can look like confounding. A biomarker that the exposure worsens and that also predicts the outcome through a separate pathway is a collider, not a confounder. The diagnostic question is: could this variable take its value independently of the exposure, or is the exposure itself producing it? If the exposure produces it, don't adjust.

## Quick Reference

| Concept | Definition | Visual Signal in DAG | Action |
|---|---|---|---|
| Confounder | Associated with exposure AND outcome, not on causal path | Two arrows leaving the variable, one toward exposure, one toward outcome | Adjust in regression |
| Mediator | On the causal path from exposure to outcome | Arrow from exposure to variable to outcome (a chain) | Do NOT adjust (usually) |
| Collider | Caused by both exposure and outcome | Two arrows pointing into the variable from both exposure and outcome | Do NOT adjust |
| Crude estimate | Unadjusted exposure-outcome association | — | Run first, report |
| Adjusted estimate | Estimate after including confounders | — | Primary result in causal analysis |
| 10% change rule | If coef changes >10% after adjustment, confounding present | — | Use as heuristic to flag unexpected patterns, not as decision rule |