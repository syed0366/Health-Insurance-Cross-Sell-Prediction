<p align="center">
  <img src="Assets/Banner.png" width="100%" alt="Health Insurance Cross-Sell Prediction">
</p>

# Health Insurance Cross-Sell Analytics & Customer Response Prediction

## 📌 Project Overview

This project analyzes customer data from a health insurance company to identify customers who are most likely to purchase vehicle insurance. It combines **Data Analysis, Machine Learning, and Power BI Dashboarding** to generate actionable business insights and support targeted cross-sell marketing strategies.

The project demonstrates an end-to-end analytics workflow, including data preprocessing, exploratory data analysis, predictive modeling, and interactive dashboard development.

---

# 🎯 Business Problem

Insurance companies often struggle to identify existing customers who are most likely to purchase additional insurance products.

The objective of this project is to:

- Predict customer response toward vehicle insurance.
- Analyze customer demographics and purchasing behavior.
- Identify key factors influencing insurance purchase decisions.
- Support data-driven marketing strategies through interactive dashboards and machine learning models.

---

# 📂 Dataset Information

| Attribute | Details |
|------------|---------|
| Dataset | Health Insurance Cross Sell Prediction |
| Domain | Insurance |
| Records | 381,109 |
| Features | 12 |
| Target Variable | Response |
| Positive Response Rate | 12.26% |

---

# 📊 Key Features

- Gender
- Age
- Driving License
- Region Code
- Previously Insured
- Vehicle Age
- Vehicle Damage
- Annual Premium
- Policy Sales Channel
- Vintage
- Response

---

# 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI
- DAX
- Power Query

---

# 🔄 Project Workflow

## 1. Data Preparation

- Data loading
- Data inspection
- Missing value analysis
- Duplicate record removal
- Data type validation
- Data cleaning

---

## 2. Exploratory Data Analysis

- Customer demographics
- Vehicle analysis
- Insurance behavior
- Premium analysis
- Regional analysis
- Response distribution

---

## 3. Feature Engineering

- Categorical encoding
- Train-Test Split
- Feature Scaling
- Feature Preparation

---

## 4. Machine Learning

The following classification models were implemented and compared:

- Logistic Regression
- Decision Tree
- Random Forest

Evaluation Metrics:

- Accuracy
- Precision
- Recall
- F1 Score

---

# 📈 Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|------|---------:|----------:|-------:|---------:|
| Logistic Regression | **87.73%** | **40.00%** | 0.19% | 0.38% |
| Random Forest | 86.66% | 36.32% | 11.73% | 17.74% |
| Decision Tree | 82.42% | 29.10% | **30.26%** | **29.67%** |

---

# 🤖 Machine Learning Insights

- Logistic Regression achieved the highest **Accuracy (87.73%)**.
- Decision Tree achieved the highest **Recall (30.26%)** and **F1 Score (29.67%)**.
- Customers aged **36–55** have the highest likelihood of purchasing vehicle insurance.
- Previously insured customers show significantly lower purchase intent than uninsured customers.
- Vehicle damage is one of the strongest indicators of customer interest.
- Machine learning enables targeted cross-sell campaigns by identifying high-potential customers.
- Model selection should align with the business objective, as different algorithms perform best on different evaluation metrics.

---

# 📌 Key Business Insights

- Only **12.26%** of customers expressed interest in vehicle insurance.
- Customers aged **36–55** have the highest conversion potential.
- Customers with vehicle damage are significantly more likely to purchase insurance.
- Previously uninsured customers have much higher purchase intent.
- Vehicles aged **1–2 years** generate the highest customer interest.
- Regional conversion rates vary considerably.
- Sales channels perform differently across customer segments.
- Predictive analytics enables more effective customer targeting.

---

# 📊 Power BI Dashboard

The dashboard consists of **four interactive pages**.

---

## 📄 Page 1 – Executive Summary

Provides a high-level overview of:

- Total Customers
- Interested Customers
- Conversion Rate
- Average Premium
- Average Age
- Customer Response Distribution
- Customer Distribution by Age Group
- Customer Distribution by Gender
- Vehicle Damage Distribution

**Business Focus**

Understand the customer base and overall conversion performance.

---

## 📄 Page 2 – Customer Conversion Behavior Analysis

Analyzes customer purchasing behavior using:

- Interested Customers by Age Group
- Interested Customers by Vehicle Age
- Conversion Rate by Previous Insurance Status
- Conversion Rate by Vehicle Damage

**Business Focus**

Identify customer segments with the highest purchase intent.

---

## 📄 Page 3 – Regional & Premium Analysis

Regional and sales performance analysis including:

- Top 10 Regions by Customers
- Top 5 Regions by Conversion Rate
- Conversion Rate by Age Group
- Top Performing Sales Channels

**Business Focus**

Identify high-performing regions and optimize marketing channels.

---

## 📄 Page 4 – Machine Learning Insights

Model evaluation dashboard including:

- Model Metrics Comparison
- Model Performance Summary
- Machine Learning Insights

**Business Focus**

Compare classification models and translate predictive results into business recommendations.

# Dashboard Screenshots

## Executive Summary

![Executive Summary](Dashboard_Screenshots/01_Executive_Summary.png)

---

## Customer Conversion Behavior Analysis

![Customer Behavior](Dashboard_Screenshots/02_Customer_Behavior.png)

---

## Regional & Premium Analysis

![Regional Analysis](Dashboard_Screenshots/03_Regional_Analysis.png)

---

## Machine Learning Insights

![Machine Learning](Dashboard_Screenshots/04_Machine_Learning_Insights.png)

# 🚀 Project Highlights

✔ Interactive Power BI Dashboard

✔ End-to-End Data Analysis

✔ Customer Segmentation

✔ Predictive Machine Learning Models

✔ Business Recommendation Dashboard

✔ Regional Performance Analysis

✔ Sales Channel Analysis

✔ Customer Conversion Analytics

---

# 👨‍💻 Author

## Asif Abbas

**Aspiring Data Analyst**

### Skills

- Power BI
- SQL
- Python
- Machine Learning
- Data Analysis
- Data Visualization

---

⭐ If you found this project useful, please consider giving it a Star.
