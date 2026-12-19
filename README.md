# Customer Churn Analysis | Exploratory Data Analysis & Tableau Dashboard

An end-to-end data analytics project using **Python** and **Tableau** to analyze customer churn patterns in the telecommunications industry. This project explores customer demographics, service subscriptions, contract types, and account information to identify key factors associated with customer attrition and generate actionable business insights for improving customer retention.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Key Features & Workflow](#key-features--workflow)
- [Tech Stack](#tech-stack)
- [Dataset Description](#dataset-description)
- [Tableau Dashboard](#tableau-dashboard)
- [Key Insights](#key-insights)
- [Business Recommendations](#business-recommendations)
- [Future Scope](#future-scope)
- [Conclusion](#conclusion)

---

## Project Overview

Customer churn is a significant challenge in the telecommunications industry, as losing existing customers directly impacts business growth and revenue. 

This project analyzes the **Telco Customer Churn Dataset** to understand customer behavior and identify patterns associated with customer attrition. Using Python for exploratory data analysis (EDA) and Tableau for interactive visualization, the project aims to:
- Understand customer demographics and service usage patterns.
- Identify customer segments with higher churn rates.
- Examine the relationship between contract types and customer churn.
- Explore how customer tenure and other attributes relate to churn behavior.
- Generate meaningful business insights to support customer retention strategies.

---

## Project Objectives
- Analyze the overall customer churn rate.
- Identify patterns in customer demographics and account information.
- Examine churn behavior across different contract types.
- Understand the relationship between customer tenure and churn.
- Explore customer service subscriptions and their distribution.
- Develop visualizations to communicate analytical findings.
- Provide data-driven recommendations to improve customer retention.

---

## Key Features & Workflow

The project follows a structured data analysis workflow using Python and Tableau:

### 1. Data Loading & Preprocessing
- **Data Ingestion:** Importing the Telco Customer Churn dataset into Python using Pandas.
- **Data Inspection:** Examining dataset dimensions, column names, data types, and statistical summaries.
- **Data Cleaning:** Checking for missing values, duplicate records, and inconsistencies.
- **Data Preparation:** Preparing relevant columns and variables for exploratory analysis.

### 2. Exploratory Data Analysis (EDA)
- **Customer Demographics:** Exploring customer distribution based on gender, senior citizen status, partners, and dependents.
- **Contract Analysis:** Examining customer distribution across month-to-month, one-year, and two-year contracts.
- **Tenure Analysis:** Investigating customer distribution across different tenure groups.
- **Service Analysis:** Exploring internet services, streaming TV, and other subscribed services.
- **Churn Analysis:** Comparing churned and retained customers across different attributes.

### 3. Data Visualization
Using Python visualization libraries to explore patterns and relationships within the dataset:
- **Distribution Analysis:** Understanding customer demographics and service preferences.
- **Comparative Analysis:** Comparing churn behavior across different customer segments.
- **Relationship Analysis:** Exploring associations between customer attributes and churn.
- **Graphical Representation:** Presenting analytical findings through charts and plots.

### 4. Tableau Dashboard Development
An interactive Tableau dashboard was developed to present Key Performance Indicators (KPIs) and customer churn patterns, including:
- Total Customers
- Total Churned Customers
- Overall Churning Rate
- Total Charges
- Average Monthly Charges
- Churn by Contract Type
- Customer Distribution by Gender
- Customer Churn by Gender
- Customer Tenure Analysis
- Churn by Dependents
- Gender Distribution by Streaming TV

---

## Tech Stack
- **Programming Language:** Python 3.x
- **Environment:** Jupyter Notebook
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Dashboard Development:** Tableau Public

---

## Dataset Description

**Dataset:** Telco Customer Churn Dataset  

The dataset contains information about **7,043 telecommunications customers**, including their demographic details, account information, subscribed services, and churn status. It is included in this repository as `Telco-Customer-Churn.csv`.

### Key Features
- **Customer Demographics:** Gender, Senior Citizen, Partner, Dependents.
- **Account Information:** Customer ID, Tenure, Contract, Payment Method, Paperless Billing.
- **Service Information:** Phone Service, Internet Service, Online Security, Streaming TV, Streaming Movies.
- **Financial Information:** Monthly Charges, Total Charges.
- **Target Variable:** Churn (`Yes` / `No`).

---

## Tableau Dashboard

The project includes an interactive dashboard developed using Tableau Public to visualize customer churn patterns and important business metrics.

### Dashboard Preview
![Telco Customer Churn Dashboard](telco-tableau.png)

### Key Performance Indicators (KPIs)

| Metric | Value |
| :--- | :--- |
| **Total Customers** | 7,043 |
| **Total Churned Customers** | 1,869 |
| **Churn Rate** | 26.54% |
| **Total Charges** | $16,056,168.70 |
| **Average Monthly Charges** | $64.76 |

**Tableau Workbook:** `telco dataset.twbx`  
*The packaged Tableau workbook is available in the repository for download and exploration using Tableau Desktop or Tableau Public.*

---

## Key Insights

Based on the exploratory analysis and Tableau dashboard, the following observations were identified:
- **Overall Customer Churn:** Out of 7,043 customers, 1,869 customers have churned, representing an overall churn rate of **26.54%**.
- **Contract Type:** Month-to-month contracts account for the highest number of churned customers, with **1,655 churned customers**.
- **Long-Term Contracts:** One-year contracts have **166 churned customers**, while two-year contracts have only **48 churned customers**.
- **Gender Distribution:** The customer base is almost equally distributed between male and female customers.
- **Churn by Gender:** Female customers account for **939 churned customers**, while male customers account for **930**.
- **Customer Tenure:** Customer distribution spans three key tenure groups: `0–2 years`, `2–4 years`, and `more than 4 years`.
- **Customer Services:** Streaming TV subscriptions show distinct patterns across gender groups, highlighting differences in service preferences.

---

## Business Recommendations

Based on the analytical findings, the following strategies can help improve customer retention:
1. **Promote Long-Term Contracts:** Encourage customers to switch to one-year or two-year contracts through discounts, loyalty rewards, and exclusive benefits.
2. **Focus on High-Risk Segments:** Pay close attention to customers on month-to-month contracts and conduct surveys or feedback loops to address their pain points.
3. **Improve Customer Onboarding:** Provide proactive support and engagement during the initial `0–2 year` window of the customer lifecycle.
4. **Customer Segmentation:** Develop targeted retention campaigns based on customer demographics, tenure, contract types, and service preferences.
5. **Personalized Offers:** Introduce customized plans and bundled services tailored to individual usage patterns.

---

## Future Scope
- **Advanced Churn Analysis:** Explore deeper multivariate relationships between customer attributes and churn behavior.
- **Predictive Modeling:** Build and evaluate machine learning models (e.g., Logistic Regression, Random Forest, XGBoost) to predict customers likely to churn.
- **Feature Importance:** Quantify the most influential factors driving customer attrition.
- **Interactive Dashboard Enhancements:** Add dynamic filters and parameter controls to improve dashboard exploration.
- **Targeted Retention Strategies:** Design automated churn-alert workflows using predictive insights.

---

## Conclusion

This project demonstrates how data analytics and visualization can be used to understand customer churn in the telecommunications industry.
By combining Python-based exploratory data analysis with Tableau dashboard development, the project identifies important customer patterns and highlights contract type as an area of particular interest for customer retention.
The insights generated through this project can help businesses better understand customer behavior, identify potential retention opportunities, and make more informed, data-driven decisions.
