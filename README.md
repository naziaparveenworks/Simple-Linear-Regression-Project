# Simple-Linear-Regression-Project
Salary Prediction Using Simple Linear Regression


Objective

Predict employee salary based on years of experience using Simple Linear Regression.

Dataset

Features: YearsExperience
Target: Salary

Technologies Used-
Python,Pandas,NumPy,Matplotlib,Scikit-learn,Google Colab

Workflow-
Import Libraries - Load Dataset - Data Cleaning - Exploratory Data Analysis (EDA) - Train-Test Split - Model Training - Prediction - Model Evaluation - Visualization- Model Performance

Results:

MAE  : 6286.45

RMSE : 7059.04

R² Score : 0.9024


Key Findings

Salary increases with years of experience.
Strong positive linear relationship exists.
The model explains approximately 90% of the variation in salary.
Average prediction error is around ₹6,286.

# Data Cleaning

Removed the unnecessary 'Unnamed: 0' column because it was an index column saved during CSV export.

Then:

# Exploratory Data Analysis

Checked for:
- Missing values
- Duplicate records
- Data types
- Correlation
- Scatter plot

Then:

# Model Evaluation

The Linear Regression model achieved an R² score of 0.9024, indicating that approximately 90% of the variation in salary is explained by years of experience.
