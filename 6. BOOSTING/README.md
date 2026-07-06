# Boosting Regression Algorithms

This folder contains the implementation of ensemble boosting regression algorithms developed in Python using Jupyter Notebook as part of my Machine Learning and Artificial Intelligence learning journey.

Unlike conventional regression algorithms, boosting methods combine multiple weak learners to build a stronger predictive model, often resulting in improved prediction accuracy and better generalization.

## Algorithms Included

### AdaBoost Regression
- Adaptive Boosting using Decision Tree as the base estimator
- Hyperparameter tuning
- Model evaluation
- Pickle model deployment

### XGBoost Regression
- Extreme Gradient Boosting
- Feature importance analysis
- Tree visualization
- Hyperparameter tuning
- Pickle model deployment

### LightGBM Regression
- Light Gradient Boosting Machine
- Feature importance analysis
- Hyperparameter tuning
- Model serialization using Pickle

## Folder Contents

- Jupyter Notebook implementation (.ipynb)
- Insurance Charges dataset
- Trained model files (.sav)
- Saved scaler files
- Tree visualization images
- PowerPoint presentation explaining Boosting algorithms

## Machine Learning Workflow

The following workflow was implemented consistently for each boosting algorithm:

1. Import required libraries
2. Load dataset
3. Data preprocessing
4. Feature encoding
5. Train-Test Split
6. Model training
7. Hyperparameter tuning
8. Model evaluation (R² Score)
9. Feature importance analysis
10. Model serialization using Pickle
11. Prediction using saved model

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- LightGBM
- Pickle
- Jupyter Notebook

## Learning Objective

The objective of this assignment is to understand the theory and practical implementation of boosting regression algorithms, compare their performance, and develop reusable machine learning models for predictive analytics applications.
