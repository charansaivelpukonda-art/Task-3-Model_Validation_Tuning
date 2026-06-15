# Task-3-Model_Validation_Tuning
# California Housing Price Prediction: Model Validation & Hyperparameter Tuning

## Project Overview
[cite_start]This repository contains **Task 3** of the Artificial Intelligence & Machine Learning Internship[cite: 5]. [cite_start]Building directly upon the baseline regression models developed in Task 2 [cite: 8, 31][cite_start], this phase shifts focus from raw training accuracy to **model reliability, overfitting control, and robust generalization**[cite: 15, 20]. 

[cite_start]Using the **California Housing Dataset** [cite: 37, 42][cite_start], we implement professional machine learning workflows to detect overfitting [cite: 15, 29][cite_start], validate model performance stably using Cross-Validation [cite: 16][cite_start], and systematically tune hyperparameters using `GridSearchCV`[cite: 17, 39].

## Key Learning Outcomes & Objectives
* [cite_start]**Overfitting Detection:** Analyze and identify the variance gap between training and testing performance[cite: 15, 39, 86].
* [cite_start]**K-Fold Cross-Validation:** Move beyond a single train-test split to estimate production readiness reliably[cite: 26, 39, 111].
* [cite_start]**Hyperparameter Optimization:** Systematically search parameter spaces using `GridSearchCV` to improve model behavior[cite: 17, 39, 113].
* [cite_start]**Bias-Variance Tradeoff:** Understand model stability and learn how to constrain tree-based architectures professionally[cite: 24, 39, 99].

## Dataset
* [cite_start]**Source:** California Housing Dataset (fetched via `sklearn.datasets`)[cite: 42, 57].
* [cite_start]**Target Variable:** `Median House Value`[cite: 43].
* [cite_start]**Input Features:** Demographics and location attributes including median income, housing median age, total rooms, population, households, latitude, and longitude[cite: 44].

## Tools & Technologies Used
* [cite_start]**Language:** Python 
* [cite_start]**Environment:** Jupyter Notebook [cite: 47]
* [cite_start]**Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib` 

## Pipeline Workflow

1. [cite_start]**Data Preprocessing & Scaling:** Loading data into a structured format and using `StandardScaler` for learning stability[cite: 64, 75, 79].
2. [cite_start]**Baseline Overfitting Assessment:** Training an unconstrained `DecisionTreeRegressor` to isolate and diagnose training vs. testing performance gaps[cite: 86, 87, 99].
3. [cite_start]**Cross-Validation Benchmarking:** Executing a 5-Fold cross-validation (`cv=5`) loop to establish an industry-standard baseline[cite: 101, 105, 166].
4. [cite_start]**Grid Search Optimization:** Configuring a parameter grid testing variations of `max_depth` and `min_samples_split`[cite: 113, 117, 118].
5. [cite_start]**Evaluation & Matrix Comparison:** Evaluating the optimized configuration using RMSE and $R^2$ against Task 2's Linear and Ridge baselines[cite: 129, 134, 136, 140].
