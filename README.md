# Medical Insurance Cost Prediction using Multiple Linear Regression

## Overview

This project investigates the relationship between demographic and health-related factors and individual medical insurance charges using multiple linear regression in R.

Starting from a baseline linear regression model, several model improvement strategies were explored, including backward model selection using AIC, interaction modeling, logarithmic transformation, and model validation using 10-fold cross validation.

The objective of this project is not only to build an accurate predictive model, but also to understand the statistical assumptions behind linear regression and evaluate different approaches for improving model performance.

---

## Dataset

**Dataset:** Medical Cost Personal Dataset

**Number of observations:** 1,338

### Predictor Variables

- Age
- Sex
- BMI
- Number of Children
- Smoking Status
- Region

### Response Variable

- Medical Insurance Charges

---

## Project Workflow

The analysis followed the standard regression modeling workflow.

```
Data Cleaning
      ↓
Exploratory Data Analysis (EDA)
      ↓
Multiple Linear Regression
      ↓
Residual Diagnostics
      ↓
Cross Validation
      ↓
Backward Model Selection (AIC)
      ↓
Interaction Modeling
      ↓
Log Transformation
      ↓
Model Comparison
      ↓
Final Model Selection
```

---

## Methods

The following statistical techniques were applied:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Multiple Linear Regression
- Residual Diagnostics
  - Residual Plot
  - Normal Q-Q Plot
  - Shapiro-Wilk Test
- Leverage Analysis
- Cook's Distance
- 10-fold Cross Validation
- Backward Selection using AIC
- Interaction Term Modeling
- Log Transformation

---

## Model Comparison

| Model | Adjusted R² | 10-fold CV RMSE |
|------|------------:|----------------:|
| Full Linear Regression | 0.7496 | 6087.67 |
| Backward AIC Model | Similar to Full Model | Similar |
| BMI × Smoker Interaction Model | **0.8398** | **4863.74** |
| Log-transformed Interaction Model | Improved diagnostics | RMSE measured on log scale |

---

## Key Findings

- The baseline multiple linear regression model explained approximately **75%** of the variation in medical insurance charges.

- Backward model selection based on AIC removed only one predictor and resulted in only a marginal improvement.

- Introducing the interaction between **BMI** and **smoking status** substantially improved model performance.

- The interaction model achieved:
  - Higher adjusted R²
  - Lower cross-validated RMSE
  - Better overall predictive performance

- A logarithmic transformation of the response variable was also explored. Although it improved some regression diagnostics, prediction errors were measured on the logarithmic scale and therefore were not directly comparable with models fitted on the original response scale.

---

## Final Model

The final selected model was the interaction model including the BMI × Smoker interaction term.

This model provided the best balance between:

- Predictive performance
- Statistical validity
- Model interpretability

---

## Skills Demonstrated

- R Programming
- Multiple Linear Regression
- Exploratory Data Analysis
- Statistical Model Diagnostics
- Cross Validation
- Model Selection
- Interaction Modeling
- Statistical Interpretation
- Data Visualization

---

## Repository Structure

```
Medical-Insurance-Cost-Prediction/

├── README.md
├── insurance_analysis.Rmd
├── insurance_analysis.html
├── insurance.csv
```

---

## Future Improvements

Possible future work includes:

- Applying regularized regression methods (Ridge/LASSO)
- Comparing regression with machine learning approaches
- Incorporating additional predictors related to health and socioeconomic status
- Improving visualization using ggplot2