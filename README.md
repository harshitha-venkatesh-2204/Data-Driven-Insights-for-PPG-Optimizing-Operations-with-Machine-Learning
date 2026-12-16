<p><a href="https://github.com/harshitha-venkatesh-2204"><img src="https://raw.githubusercontent.com/harshitha-venkatesh-2204/harshitha-venkatesh-2204/main/assets/strip.svg" width="100%" alt="Harshitha Venkatesh"></a></p>

# Paint color regression and classification in R

<p><img src="https://img.shields.io/badge/Course_project-cfc8e3?style=flat-square" alt="Course project"> <img src="https://img.shields.io/badge/R-f4e4a6?style=flat-square" alt="R"> <img src="https://img.shields.io/badge/tidyverse-bfe3cb?style=flat-square" alt="tidyverse"> <img src="https://img.shields.io/badge/caret-bfe3cb?style=flat-square" alt="caret"></p>

R Markdown analyses of a paint color dataset. The inputs are color model values. One task predicts a continuous response and the other classifies a binary outcome.

## Overview

The inputs are `R`, `G`, `B`, `Hue`, `Lightness` and `Saturation`. The work is split into five parts:

| Part | What it covers |
| --- | --- |
| Exploratory data analysis | Distributions of the variables and how the inputs relate to the outputs |
| Linear regression | Linear models, Bayesian linear models, predictions, and models tuned with 5 fold cross validation in caret |
| Classification | Logistic regression, Bayesian logistic regression, predictions, and models tuned with repeated cross validation |
| Interpretation | Input importance, input insights and prediction insights |
| Holdout | Predictions for the holdout set |

The tuned models include elastic net, neural network, random forest, gradient boosting, support vector machine and k nearest neighbors.

## Contents

| File | Description |
| --- | --- |
| `Harshitha_Venkatesh_HAV41_EDA.Rmd` | Exploratory data analysis |
| `Harshitha_Venkatesh_HAV41_LinearRegression.Rmd` | Regression |
| `Harshitha_Venkatesh_HAV41_Classification.Rmd` | Classification |
| `Harshitha_Venkatesh_HAV41_Interpretations.Rmd` | Interpretation |
| `Harshitha_Venkatesh_HAV41_Holdout.Rmd` | Holdout predictions |
| `*.html` | Each analysis rendered to HTML |
| `*.png` | Two saved figures, one of them a ROC curve |

## How to open

Open the HTML files in a browser to read each analysis with its outputs. The training and holdout data are not included, so the `.Rmd` files cannot be rerun from this repository alone.

## Notes

The project was done in association with the University of Pittsburgh.

---

<sub>Part of <a href="https://github.com/harshitha-venkatesh-2204">Harshitha Venkatesh's work on GitHub</a>.</sub>
