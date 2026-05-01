---
name: ai-prompt-engineering-for-statistical-code
description: Use when writing prompts to get R or SAS code from a generative AI tool, or when AI-generated code needs to be evaluated, debugged, or adapted for a specific analysis.
---

## Overview

Generative AI tools can write statistical code reasonably well. They know R and SAS syntax, common procedures, and standard analytical patterns. What they don't know is your specific dataset, your research question, or the subtleties of your study design. That gap is where things go wrong.

The skill here is not typing into a chatbot. It's writing prompts specific enough to get useful output, then evaluating that output critically before running it.

## When to Use

Use when you need to write statistical code in R or SAS and want to accelerate the process. Also use when stuck on syntax, debugging an error, or translating code between R and SAS.

Not when you're still deciding which analysis is appropriate. AI can surface options you hadn't considered, but it won't flag when an approach is problematic for your study design. Settle on the method first, ideally with a human expert or methods literature, then use AI for code.

## Core Pattern

Give the AI enough context: what software, what data structure, what analysis, what output you want. Evaluate the code before running it. Test on a small subset. Revise the prompt or the code as needed.

## Step-by-Step Process

**Step 1: Specify the software.**
Always say "in R" or "in SAS." AI tools can write both but will default to one if you don't specify. Also mention the version if you're using packages with known version differences.

**Step 2: Describe your data structure.**
Include: what the dataset is called, what key variables are named, whether the outcome is continuous or binary, how many observations approximately. The more specific you are, the less you have to edit.

Example: "I have a dataframe called `survey_data` with variables `age` (continuous), `bmi` (continuous), `diabetes` (binary, 0/1), and `race` (categorical, 4 levels coded 1-4)."

**Step 3: State the exact analysis.**
Don't say "run a regression." Say "run a logistic regression predicting diabetes from bmi, adjusting for age and race as a categorical variable with race=1 as the reference group."

This assumes you've already decided the analysis is appropriate. If you're exploring whether an analysis is suitable, ask the AI to describe candidate approaches and their assumptions in plain language first, then verify that description against a methods source you trust. Only once you've settled on the approach should you prompt for code.

**Step 4: Specify the output you want.**
Odds ratios and 95% confidence intervals? A formatted table? A specific plot? Ask for it explicitly. Including an example of expected output, even fake data, tends to produce better code than word-only descriptions. A header row and two fake data rows is usually enough to give the AI a visual target instead of an ambiguous description.

**Step 5: Evaluate the output before running it.**
Read the code. Does it reference your variable names correctly? Does it handle missing values the way you want? Is the reference group set correctly for categorical variables? AI hallucinates function names and arguments. When you encounter a function you don't recognize, search the exact function name in the package documentation and check whether the argument names the AI used are real arguments for that function. A hallucinated function often has a plausible name but wrong arguments, or the code treats the output as a class it doesn't produce.

**Step 6: Test on a subset.**
Run on 20-50 rows before the full dataset. You're looking beyond "did it run without errors." Check whether the output structure is what you expected: right number of rows in the results, right variable names appearing, reference category coded correctly. Watch for silent failures like unexpected missingness or factor levels that got dropped. Check sample size flowing into the model against what you expect. Compare the direction of a key coefficient to what you know should happen. If something seems off, stop and investigate before running the full dataset.

**Step 7: Iterate.**
If the output isn't right, refine the prompt. Add constraints, correct errors, ask for a different approach. Treat it as a conversation.

## Judgment & Heuristics

AI is excellent for syntax on standard procedures. It's unreliable for analytical judgment. It will write you a stepwise regression if you ask for one, without warning you that stepwise is problematic for causal analysis. You have to know what good analysis looks like to evaluate what the AI gives you.

The "excellent for syntax" claim holds on canonical procedures but starts breaking down when syntax and analytical structure are inseparable. For a marginal structural model or a custom bootstrap for complex survey data, the AI may produce syntactically valid code that implements the wrong estimator. Treat AI-generated code for non-standard analyses as a rough draft that requires expert review, not a starting point you can verify by reading alone.

When translating between R and SAS, AI does a reasonable job but sometimes gets procedure options wrong or omits important statements. Always verify SAS output against expected procedure behavior.

If code runs cleanly, produces plausible-looking numbers, and something still feels analytically off, trace the analysis decision tree: is the estimand what you specified, is the reference group correct, are observations being filtered as intended? Usually the nagging sense points at one of those three. If it still doesn't resolve, manually compute a simple version of the key estimate on a small slice of data and compare it to what the model produces. Plausible-looking output from a misspecified model is harder to catch than an error message.

## Common Mistakes

- Running AI-generated code without reading it. The code may work syntactically and still do the wrong analysis.
- Asking vague questions and then blaming the AI for bad output. "Help me analyze my data" is not a prompt.
- Assuming the AI knows your variable coding. It doesn't. Tell it explicitly.
- Using AI-generated interpretation text without verifying it against your actual output. There are two failure modes here. Never use pre-run AI interpretation at all, because it will confidently describe numbers it invented. For post-run interpretation, treat it as a first draft and fact-check every claim against your actual results before it goes anywhere. AI will mischaracterize interaction terms or complex model structures even when given real numbers.
- Not checking whether the AI-suggested package is available in your R environment or SAS license.

## Quick Reference

| Prompt Element | What to Include | Example |
|---|---|---|
| Software | R or SAS, specific packages if relevant | "in R using tidyverse and broom" |
| Data structure | Dataset name, variable names, types | "dataframe `epi_data`, outcome `case` (binary)" |
| Analysis | Specific model, adjustments, reference groups | "logistic regression, adjust for age and sex, sex=male as reference" |
| Output format | What you want back, ideally with an example | "output odds ratios and 95% CIs as a table with columns: variable, OR (95% CI)" |
| Missing data | How to handle | "exclude rows with missing on any covariate" |
| Validation step | Ask AI to explain the code | "briefly explain what each line does" |