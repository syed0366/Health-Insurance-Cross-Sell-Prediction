# Health Insurance Cross-Sell Analysis & Customer Response Prediction

## Project Overview

This project analyzes customer data from a health insurance company to identify customers most likely to purchase vehicle insurance. The project combines Data Analysis, Machine Learning, and Power BI Dashboarding to generate actionable business insights and support targeted marketing strategies.

---

## Business Problem

Insurance companies often face challenges in identifying existing customers who are likely to purchase additional insurance products. This project aims to predict customer response toward vehicle insurance and uncover the key factors driving purchase decisions.

---

## Dataset Information

* Records: 381,109
* Features: 12
* Target Variable: Response
* Domain: Insurance

### Key Features

* Gender
* Age
* Driving License
* Region Code
* Previously Insured
* Vehicle Age
* Vehicle Damage
* Annual Premium
* Policy Sales Channel
* Vintage
* Response

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Scikit-Learn
* Jupyter Notebook
* Power BI

---

## Project Workflow

### Data Audit

* Dataset inspection
* Missing value analysis
* Duplicate checks
* Data type validation

### Exploratory Data Analysis

* Customer demographics analysis
* Insurance behavior analysis
* Vehicle analysis
* Regional analysis
* Premium analysis

### Feature Engineering

* Categorical encoding
* Train-test split
* Feature scaling
* Feature preparation

### Machine Learning

* Logistic Regression
* Decision Tree
* Random Forest

### Power BI Dashboard

* Executive Summary
* Customer Conversion Behavior Analysis
* Regional & Premium Analysis
* Machine Learning Insights

---

## Model Performance

| Model               | Accuracy | Precision | Recall | F1 Score |
| ------------------- | -------- | --------- | ------ | -------- |
| Logistic Regression | 87.73%   | 40.00%    | 0.19%  | 0.38%    |
| Random Forest       | 86.66%   | 36.32%    | 11.73% | 17.74%   |
| Decision Tree       | 82.42%   | 29.10%    | 30.26% | 29.67%   |

### Recommended Model

**Random Forest**

Reason:

* Strong overall predictive performance
* Better balance between precision and recall
* Suitable for business deployment and customer targeting

---

## Key Business Insights

* Only 12.26% of customers expressed interest in vehicle insurance.
* Customers aged 36–55 show the highest conversion potential.
* Vehicle damage is the strongest predictor of insurance purchase.
* Previously uninsured customers are significantly more likely to buy insurance.
* Vehicles aged 1–2 years generate the highest customer interest.
* Regional and sales channel performance vary considerably.
* Machine learning can improve cross-sell campaign effectiveness.

---

## Dashboard Pages

### Page 1 – Executive Summary

High-level overview of customer distribution, demographics, vehicle damage, and conversion metrics.

### Page 2 – Customer Conversion Behavior Analysis

Analysis of customer interest by age group, vehicle age, insurance status, and vehicle damage.

### Page 3 – Regional & Premium Analysis

Regional performance, conversion rates, premium trends, and sales channel effectiveness.

### Page 4 – Machine Learning Insights

Model comparison, performance evaluation, and business recommendations.

---

## Dashboard Preview

### Executive Summary

![Executive Summary](Dashboard_Screenshots/01_Executive_Summary.png)

### Customer Conversion Behavior Analysis

![Customer Behavior](Dashboard_Screenshots/02_Customer_Behavior.png)

### Regional & Premium Analysis

![Regional Analysis](Dashboard_Screenshots/03_Regional_Analysis.png)

### Machine Learning Insights

![Machine Learning Insights](Dashboard_Screenshots/04_Machine_Learning_Insights.png)

---

## Author

**Asif Abbas**

Master's in Data Science & Analytics with AI

Aspiring Data Analyst | Power BI | SQL | Python | Machine Learning
