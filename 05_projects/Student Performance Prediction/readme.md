# Student Performance Prediction

## About the Project

This project explores the relationship between students' sleep patterns, screen time, study habits and academic performance.

The objective is to develop regression models that predict student CGPA using relevant lifestyle and academic features.

This project is part of my journey to strengthen my Machine Learning fundamentals through practical implementation.

## Dataset

**Dataset:** Student Sleep, Screen Time & Academic Performance

**Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/aamir28/student-sleep-screen-time-and-academic-performance)

- Records: 500 students
- Features: 25 columns
- Numerical and categorical variables
- Target variable: `cgpa`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

## Project Workflow

### 1. Data Understanding
- Loaded and inspected the dataset.
- Examined data types and dataset dimensions.
- Generated descriptive statistics.

### 2. Exploratory Data Analysis (EDA)
- Analysed missing values.
- Investigated numerical and categorical features.
- Examined statistical distributions.
- Identified potential outliers in weekly study hours.
- Explored relationships between academic and lifestyle variables.

### 3. Data Preprocessing
- Selected CGPA as the prediction target.
- Excluded student IDs from model features.
- Created circular representations of bedtime.
- Prepared numerical and categorical preprocessing pipelines.
- Planned missing-value imputation and feature scaling.
- Split the dataset into training and testing sets.

### 4. Machine Learning Models

The following algorithms are planned:

- Linear Regression
- Ridge Regression
- Lasso Regression

### 5. Model Evaluation

Planned evaluation metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- Cross-validation

## Current Progress

- [x] Dataset collection and loading
- [x] Initial data exploration
- [x] Missing-value analysis
- [x] Descriptive statistical analysis
- [x] Initial outlier investigation
- [x] Feature and target preparation
- [x] Preprocessing pipeline preparation
- [x] Train-test split
- [ ] Train regression models successfully
- [ ] Evaluate and compare models
- [ ] Analyse model coefficients and residuals
- [ ] Save the final model
- [ ] Complete project documentation

## Project Status

**Currently in development.**

Model training, evaluation and final results will be documented after implementation.

## Learning Objectives

- Understand regression algorithms.
- Learn data preprocessing and feature engineering.
- Understand regularisation using Ridge and Lasso.
- Evaluate regression model performance.
- Build an end-to-end Machine Learning workflow.

