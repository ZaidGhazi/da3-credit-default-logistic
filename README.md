# Credit Default Logistic Regression

## Overview
This project models credit-card default risk using interpretable logistic regression workflows in R. The repository includes rendered HTML artifacts for both the detailed analysis and a polished report, giving reviewers context on preprocessing, model design, validation, and performance interpretation without committing raw data.

## Problem Statement
Predict whether a credit-card account will default using customer attributes, credit limit, repayment history, bill statements, and payment behavior, then evaluate whether logistic-regression variants produce useful and well-calibrated risk scores.

## Key Features
- Stratified split of 30,000 accounts into 20,000 training observations and 10,000 held-out test observations.
- Interpretable recoding of gender, education, and marital-status predictors.
- Baseline logistic regression using credit limit, age, and categorical customer attributes.
- Calibration, ROC, fitted-probability histograms, and held-out test metrics.
- PCA on payment-behavior variables to summarize repayment, billing, and payment history.
- Updated logistic regression with retained principal components.
- SMOTE workflow with `over_ratio` tuning at 0.5, 0.75, and 1.0 using ROC AUC.

## Data Source
The project uses a course-provided credit-card default dataset with 30,000 account-level observations. Raw data is not committed; the repository is intended to share the modeling workflow and report artifacts only. If you have authorized access to the data, copy `.Renviron.example` to `.Renviron` and point `CREDIT_DEFAULT_CSV` to your local CSV.

## Methods and Tools
- R, Quarto/R Markdown rendered to HTML
- `tidyverse`, `tidymodels`, `themis`, `janitor`, `probably`, `forcats`, `tidytext`, `knitr`, `kableExtra`
- Logistic regression, recipe-based preprocessing, PCA, SMOTE, ROC AUC, calibration, Brier score, sensitivity, specificity, accuracy, and Cohen's Kappa

## How to Run Locally
Open the rendered HTML files directly in a browser for review:

- `Report_DA3.html`
- `DA3.html`

The original source notebook/script is not currently committed. If you add the source later, install the R packages below and configure the local data path through `.Renviron`.

```r
install.packages(c(
  "tidyverse", "tidymodels", "themis", "janitor", "probably",
  "forcats", "tidytext", "knitr", "kableExtra"
))
```

## Required Packages
- `tidyverse`
- `tidymodels`
- `themis`
- `janitor`
- `probably`
- `dplyr`
- `forcats`
- `tidytext`
- `knitr`
- `kableExtra`

## Main Files to Review
- `Report_DA3.html`: polished final report for quick review.
- `DA3.html`: detailed rendered analysis with code, prompts, plots, and outputs.
- `.Renviron.example` provides a placeholder data path for a future local CSV.

## Screenshots
Screenshots are not committed yet. Suggested additions:

- `screenshots/roc-curve.png`
- `screenshots/confusion-matrix.png`
- `screenshots/feature-effects.png`

## Limitations
- Raw data is not committed.
- The original `.qmd`, `.Rmd`, or notebook source file is not currently committed; code is reviewable through the rendered `DA3.html` output.
- Rendered HTML artifacts can be large because plots and dependencies are embedded.

## Future Improvements
- Add the original source notebook/script if available.
- Add a data dictionary for the credit-card default fields.
- Add screenshots from the ROC, calibration, and PCA sections.
- Add a PDF export of the polished report for easier recruiter viewing.
