# Comprehensive AI Application - Breast Cancer Diagnosis Prediction

## Student
Ali Raza

## Project Overview
This project builds a complete AI application to predict whether a breast tumor is malignant or benign using the Wisconsin Diagnostic Breast Cancer dataset from scikit-learn/UCI.

## Problem Type
Supervised binary classification.

## Dataset
Wisconsin Diagnostic Breast Cancer dataset. It contains 30 diagnostic features extracted from digitized images of breast mass cells.

## Notebook Contents
- Problem definition and dataset selection
- Data loading and exploratory data analysis
- Missing value and outlier review
- Feature engineering
- Train/test split
- Logistic Regression baseline
- Random Forest with GridSearchCV hyperparameter tuning
- Cross-validation
- Accuracy, precision, recall, F1-score, ROC-AUC
- Confusion matrix and ROC curve
- Feature importance analysis
- Interactive deployment function in Google Colab
- Ethical considerations and recommendations

## How to Run
1. Open the notebook in Google Colab.
2. Click Runtime > Run all.
3. Review the visualizations and model metrics.
4. Use the prediction function to input values and generate predictions.

## Main Files
- `Comprehensive_AI_Application_Ali_Raza_executed.ipynb`
- `Comprehensive_AI_Application_Report_Ali_Raza.pdf`
- `Comprehensive_AI_Application_Report_Ali_Raza.docx`
- `README.md`
- `charts/`

## Model Summary
              Model  Accuracy  Precision   Recall  F1-score  ROC-AUC
Logistic Regression  0.973684    0.97561 0.952381  0.963855 0.996032
      Random Forest  0.973684    1.00000 0.928571  0.962963 0.994709

## Ethical Note
This model is for educational decision-support demonstration only. It should not be used as a standalone medical diagnosis tool.
