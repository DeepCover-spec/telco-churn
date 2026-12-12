# Telco Customer Churn Prediction

Binary classification of customer churn using KNN, Logistic Regression and Random Forest (CM2604 Machine Learning, Part 01).

## Contents
- `notebooks/churn.ipynb`: EDA, preprocessing, tuning, evaluation, threshold tuning, feature importance, fairness audit
- `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`: IBM Telco Customer Churn dataset

## Setup
    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt

## Run
Open `notebooks/churn.ipynb` and Run All. A fixed random seed (42) makes results reproducible.