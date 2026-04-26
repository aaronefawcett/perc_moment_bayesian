# A Tale of Two Models

Bayesian approaches to disattenuated correlation in perceptual timing tasks.

## Overview
Comparison of a two-step and one-step Bayesian hierarchical model for 
estimating correlations between two perceptual timing tasks (fusion and 
simultaneity) while accounting for measurement error.

## Files
- `pm_two_step_model.Rmd` — Two-step model using summary statistics and delta method SE
- `pm_one_step_model_rouder.Rmd` — One-step hierarchical model (Rouder, in preparation)
- `pm3_summary_updated.csv` — Per-person summary statistics
- `pm3_all_updated.csv` — Trial-level raw data

## Data
Raw data from the PerceptionCognitionLab:
https://github.com/PerceptionCognitionLab/data6/tree/main/percMoment

## Dependencies
- R packages: `rjags`, `tidyverse`
- JAGS must be installed: https://mcmc-jags.sourceforge.io
