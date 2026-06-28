# MSCS 634: Advanced Data Analytics - Lab 4

## Purpose
This lab explores multiple regression analysis tools, polynomial feature expansion, and regularization methods using the Scikit-Learn Diabetes dataset to project quantitative disease progress markers.

## Key Insights Gained
* **Feature Scope:** Moving from a simple model using a single metric (BMI) to a full Multiple Linear Regression model increased our model performance ($R^2$ accuracy score).
* **Overfitting Risks:** High-degree Polynomial expansions (such as Degree 5) caused extreme overfitting, leading to exceptional training metrics but failing on testing validation.
* **Regularization Impact:** Deploying Ridge and Lasso methods counterbalanced variance issues, stabilizing prediction variances across unseen data splits.

## Challenges & Engineering Decisions
* **Alpha Parameters:** Finding the right balance for the alpha constraint required tuning to prevent over-penalizing the regression models. 
* **Data Scale:** Because the baseline Scikit-Learn dataset properties are pre-standardized, typical scaling operations were bypassed.
