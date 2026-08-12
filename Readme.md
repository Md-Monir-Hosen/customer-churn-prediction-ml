# Customer Churn Prediction using Machine Learning

A machine learning project for predicting whether a customer is likely to churn based on customer demographic, service, tenure, and billing-related information.

## Project Overview

Customer churn is an important problem for subscription-based businesses. Identifying customers who are likely to leave can help businesses take appropriate retention actions.

In this project, customer data is processed through a complete machine learning workflow:

Raw Customer Data
        ↓
Data Cleaning
        ↓
Exploratory Data Analysis
        ↓
Feature Engineering
        ↓
Categorical Encoding
        ↓
Train/Test Split
        ↓
Multiple Machine Learning Models
        ↓
Accuracy Comparison

## Dataset

The project uses customer-level data containing information such as:

- Gender
- Senior Citizen status
- Partner
- Dependents
- Tenure
- Phone Service
- Online Security
- Device Protection
- Tech Support
- Streaming TV
- Streaming Movies
- Paperless Billing
- Monthly Charges
- Total Charges
- Churn

The target variable is:

- `Churn`

where:

- `1` = Customer churned
- `0` = Customer did not churn

## Project Structure

```text
customer-churn-prediction-ml/
│
├── data/
│   ├── Raw_data/
│   │   └── customer.csv
│   │
│   └── processed_data/
│       ├── cleaned_data.csv
│       └── encoded_data.csv
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── eda.ipynb
│   ├── feature_engineering.ipynb
│   └── Model_building.ipynb
│
├── README.md
└── requirements.txt
Workflow
