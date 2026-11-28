# Heart Disease Prediction Using Machine Learning

## Overview
This project focuses on predicting the presence of heart disease using machine learning classification algorithms. It explores patient health-related data, performs preprocessing, trains multiple models, and evaluates their performance.

## Dataset
The project uses the following files:

- `values.csv` – Contains patient input features.
- `labels.csv` – Contains the target variable.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Project Workflow
1. Data Loading and Understanding
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Categorical Feature Encoding
5. Feature Scaling
6. Train-Test Split
7. Model Building
8. Hyperparameter Tuning using GridSearchCV
9. Model Evaluation and Comparison

## Machine Learning Models
**1. K-Nearest Neighbors (KNN)**

A distance-based classification algorithm used to classify patients based on their nearest data points.

**2. Support Vector Machine (SVM)**

A classification algorithm that identifies an optimal decision boundary between classes.

**3. XGBoost Classifier**

A gradient boosting algorithm that builds an ensemble of decision trees to improve predictive performance.

## Model Evaluation
The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Project Structure

```text
Heart-Disease-Prediction/
│
├── Heart_disease_prediction.ipynb
├── values.csv
├── labels.csv
└── README.md
```

## Key Learnings
- Data preprocessing and feature engineering
- Handling categorical variables
- Feature scaling
- Classification algorithms
- Hyperparameter optimization
- Model performance evaluation

## Disclaimer
This project is created for educational purposes only. It is not intended for medical diagnosis or clinical decision-making.