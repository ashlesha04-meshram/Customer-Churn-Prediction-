# Customer-Churn-Prediction

Project Overview

Customer Churn Prediction is a Data Analytics and Machine Learning project developed to analyse customer information and predict whether a customer is likely to leave a service.

Project Objectives

- Analyse customer data and identify churn patterns.
- Perform data cleaning and preprocessing.
- Explore customer churn based on contract type.
- Build a Logistic Regression classification model.
- Evaluate model performance using classification metrics and a confusion matrix.

Dataset Information

- Total Records: 1,000
- Total Columns: 14
- Target Variable: Churn
- Training Records: 800
- Testing Records: 200

Tools & Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Machine Learning – Logistic Regression

Project Workflow

1. Data Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Data Preprocessing
6. Model Building
7. Model Evaluation

Model Results

- Model: Logistic Regression
- Accuracy: 77.0%

Classification Report

Metric| No Churn| Churn
Precision| 0.81| 0.55
Recall| 0.91| 0.35
F1-score| 0.86| 0.42

Confusion Matrix

Actual / Predicted| No Churn| Churn
No Churn| 137| 14
Churn| 32| 17

Key Business Insight

The exploratory analysis shows that month-to-month contract customers have a higher churn count compared with one-year and two-year contract customers.

Limitations

The model achieved 77% accuracy, but churn recall was 35%. Further improvements are needed to identify more customers who are likely to churn.

Conclusion

This project demonstrates the application of Python, data analysis, data visualisation and machine learning to understand customer churn behaviour.
