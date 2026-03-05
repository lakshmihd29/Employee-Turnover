# Employee Turnover Prediction System

## Overview

The **Employee Turnover Prediction System** is a machine learning project designed to predict whether an employee is likely to leave an organization.

Employee turnover is an important problem for companies because losing employees increases recruitment costs and affects productivity. This project uses employee data such as salary, satisfaction level, department, and years of service to predict potential turnover.

The system demonstrates a complete **machine learning workflow including data preprocessing, feature encoding, model training, and evaluation.**

---

## Dataset Information

The dataset contains employee-related information used to analyze workforce behavior.

### Important Features

Typical features in the dataset include:

* Employee satisfaction level
* Last evaluation score
* Number of projects
* Average monthly working hours
* Years spent at the company
* Work accidents
* Promotion in last 5 years
* Department
* Salary level

### Target Variable

**Turnover**

* `0` → Employee stays in the company
* `1` → Employee leaves the company

---

## Data Preprocessing

The following steps were performed:

* Handling missing values
* Encoding categorical variables
* Feature selection
* Splitting data into training and testing sets

These steps ensure the dataset is suitable for machine learning models.

---

## Machine Learning Model

A classification model was trained to predict whether an employee will leave the company.

The model analyzes employee characteristics and identifies patterns associated with employee turnover.

---

## Model Evaluation

The model performance is evaluated using classification metrics such as:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

These metrics help measure how effectively the model predicts employee turnover.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Project Structure

```
employee-turnover-prediction
│
├── employee_turnover_prediction.ipynb
├── employee_dataset.csv
└── README.md
```

---

## Possible Improvements

Future improvements for this project may include:

* Using advanced models such as **Random Forest or Gradient Boosting**
* Hyperparameter tuning for better accuracy
* Feature importance analysis
* Building a **dashboard for HR analytics**
* Deploying the model as a **web application**

---

## Author

Lakshmi HD
