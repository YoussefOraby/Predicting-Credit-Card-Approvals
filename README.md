# Predicting-Credit-Card-Approvals

This project builds a machine learning model to automate the credit card approval process.

## Problem

Banks receive a large number of credit card applications.  
Manual evaluation is slow, error-prone, and inefficient.  

Machine learning can automatically evaluate applications and predict whether they should be approved.

## Dataset

The dataset is derived from the Credit Card Approval dataset from the UCI Machine Learning Repository.

The final column represents the target variable:

1 → Application Approved  
0 → Application Rejected

The dataset includes multiple applicant attributes such as financial history, credit status, and demographic information.

## Method

The workflow follows standard machine learning preprocessing and classification steps.

### Data preprocessing

- Replace missing values
- Convert categorical variables using one-hot encoding
- Handle missing data with imputation
- Normalize numerical values

### Model

Logistic Regression classifier is used to predict credit card approval.

### Workflow

1 Load dataset  
2 Clean missing values  
3 Encode categorical features  
4 Normalize features  
5 Train Logistic Regression model  
6 Evaluate model accuracy

## Libraries

pandas  
numpy  
scikit-learn

Run the model

python src/credit_card_model.py
