# Predictive Modeling of Mental Distress in Wisconsin Counties

## Overview

This project investigates how demographic and behavioral factors relate to frequent mental distress prevalence across Wisconsin's 72 counties. Multiple linear regression was used to examine these relationships and evaluate the predictive performance of a county-level statistical model.

This analysis was completed in Fall 2026 as part of a collaborative public health project through BioKind Analytics at the University of Wisconsin–Madison. This repository contains my individual contribution to the broader project.

**[View the complete analysis](https://griffhar06.github.io/wisconsin-mental-distress-modeling/)**

## Data

The analysis integrates county-level public health and demographic data from two sources:

- [CDC PLACES](https://www.cdc.gov/places/about/index.html)
- [U.S. Census Bureau American Community Survey](https://www.census.gov/programs-surveys/acs.html)

The final dataset contains one observation for each of Wisconsin's 72 counties.

| Variable | Description |
|---|---|
| Frequent mental distress | Estimated percentage of adults experiencing frequent mental distress |
| Physical inactivity | Estimated percentage of adults reporting no leisure-time physical activity |
| Median household income | Median household income in U.S. dollars |
| Median age | Median age of county residents |
| Educational attainment | Percentage of adults with a high school diploma or higher |

## Methodology

- Integrated and cleaned public health and demographic datasets.
- Conducted exploratory data analysis and correlation analysis.
- Developed a multiple linear regression model using four predictors.
- Evaluated regression assumptions, multicollinearity, and influential observations.
- Assessed model sensitivity to influential counties.
- Evaluated predictive performance using leave-one-out cross-validation (LOOCV).

## Results

The model explained approximately 78% of the variation in published county-level frequent mental distress estimates and retained similar predictive performance under leave-one-out cross-validation.

| Evaluation metric | Value |
|---|---:|
| Training R² | 0.779 |
| Adjusted R² | 0.766 |
| Cross-validated R² | 0.738 |
| Cross-validated MAE | 0.511 percentage points |
| Cross-validated RMSE | 0.624 percentage points |

![Observed versus predicted mental distress prevalence](figures/loocv_predictions.png)

Higher physical inactivity was associated with higher frequent mental distress prevalence, while higher median age and household income were associated with lower prevalence, holding the other predictors constant. Educational attainment exhibited a reversal in the direction of its association after accounting for the other variables.

## Limitations

- CDC PLACES estimates are themselves model-based and incorporate some demographic and socioeconomic variables, potentially contributing to the observed predictive performance.
- County-level associations cannot establish causation or be generalized directly to individuals.
- Geographic dependence between counties and differences in data collection periods were not explicitly accounted for.
- Validation was restricted to Wisconsin counties and does not establish generalizability to other states or future years.

## Technologies

R, RStudio, R Markdown, tidyverse, car, corrplot, and statistical visualization and modeling tools.

## Repository Contents

- `analysis.Rmd` — Complete reproducible analysis, including R code and interpretation.
- `analysis.html` — Rendered version of the analysis.
- `data/` — Source datasets and integrated county-level dataset.
- `figures/` — Selected figures from the rendered analysis.

## Reproducing the Analysis

1. Clone or download this repository.
2. Ensure the required CSV files are located in the `data/` directory.
3. Open `analysis.Rmd` in RStudio.
4. Install the required R packages using `install.packages(c("rmarkdown", "knitr", "tidyverse", "car", "corrplot"))` and knit the document to HTML.

## Author

Griffin Harris

Data Science and Statistics, University of Wisconsin–Madison

Completed through BioKind Analytics, Fall 2026.
