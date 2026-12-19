📊 Customer Churn Analysis
An Exploratory Data Analysis and Tableau Dashboard Project

📌 Project Overview

Customer churn is one of the major challenges faced by businesses in the telecommunications industry. It refers to customers discontinuing their services or switching to another service provider.

This project focuses on analyzing the Telco Customer Churn Dataset to understand customer behavior, identify patterns associated with customer churn, and uncover insights that can help businesses improve customer retention.

The project involves data analysis using Python and data visualization using Tableau to explore customer demographics, contract types, tenure, service subscriptions, and churn behavior.

🎯 Project Objectives
Understand customer churn patterns in the telecommunications industry.
Analyze the overall customer churn rate.
Identify customer segments with higher churn.
Explore the relationship between churn and contract types.
Analyze customer behavior based on gender, tenure, and dependent status.
Create meaningful visualizations to communicate findings.
Develop business recommendations to improve customer retention.
🛠️ Tools & Technologies
Tool	Purpose
Python	Data analysis and preprocessing
Pandas	Data manipulation and analysis
NumPy	Numerical operations
Matplotlib & Seaborn	Data visualization
Jupyter Notebook	Interactive analysis
Tableau	Interactive dashboard creation

📂 Dataset Description

Dataset: Telco Customer Churn Dataset

The dataset contains information about telecommunications customers, including their demographics, account information, subscribed services, and churn status.

Some of the important attributes include:

Customer ID
Gender
Senior Citizen
Partner
Dependents
Tenure
Contract Type
Internet Service
Streaming TV
Monthly Charges
Total Charges
Churn Status

The dataset is included in this repository as Telco-Customer-Churn.csv.

🔍 Project Workflow

The project follows these major steps:

Data Loading: Imported the Telco Customer Churn dataset into Python.
Data Cleaning: Examined the dataset and prepared the data for analysis.
Exploratory Data Analysis (EDA): Explored customer characteristics and churn patterns.
Data Visualization: Used charts and graphs to identify trends and relationships.
Dashboard Development: Created an interactive Tableau dashboard to present important metrics and findings.
Insights & Recommendations: Identified important observations and potential customer retention strategies.
📊 Tableau Dashboard

The Tableau dashboard provides an overview of customer churn through key performance indicators (KPIs) and multiple visualizations.

Dashboard Preview

!Telco Customer Churn Dashboard

Key Performance Indicators (KPIs)
Metric	Value
Total Customers	7,043
Total Churned Customers	1,869
Churn Rate	26.54%
Total Charges	$16,056,168.70
Average Monthly Charges	$64.76
Dashboard Visualizations

1. Churn by Contract Type

Compares churned and retained customers across month-to-month, one-year, and two-year contracts.

2. Customer Distribution by Gender

Displays the proportion of male and female customers in the dataset.

3. Customer Churn by Gender

Compares the number of churned and retained customers across genders.

4. Customer Gender by Streaming TV

Explores streaming TV subscription categories across male and female customers.

5. Customer Tenure Analysis

Displays customer distribution across different tenure groups: 0–2 years, 2–4 years, and more than 4 years.

6. Churn by Dependents

Compares customer distribution based on dependent status and churn.

💡 Key Insights

Based on the analysis and Tableau dashboard, the following observations were identified:

Overall Churn: Out of 7,043 customers, 1,869 customers have churned, resulting in an overall churn rate of 26.54%.
Contract Type: Month-to-month contracts account for the highest number of churned customers, with 1,655 customers.
Long-Term Contracts: One-year contracts have 166 churned customers, while two-year contracts have only 48 churned customers.
Gender Distribution: The customer base is almost equally distributed between male and female customers.
Gender-Based Churn: Female customers account for 939 churned customers, while male customers account for 930.
Customer Tenure: The dashboard provides a breakdown of customers across different tenure groups to explore customer retention patterns.
Service Usage: Streaming TV subscriptions provide another dimension for understanding customer preferences and service usage.
📈 Business Recommendations

Based on the observations, the following strategies could help businesses improve customer retention:

Promote Long-Term Contracts: Encourage customers to choose one-year and two-year contracts through attractive offers and loyalty benefits.
Focus on New Customers: Improve the onboarding experience and provide better support to customers during their initial months.
Customer Segmentation: Develop targeted retention strategies based on customer demographics, contract types, and service usage.
Improve Customer Satisfaction: Collect customer feedback and identify the reasons behind service cancellations.
Personalized Offers: Provide customized plans and offers based on individual customer preferences and requirements.


📝 Conclusion

This project demonstrates how data analysis and visualization can be used to understand customer churn in the telecommunications industry.

The analysis highlights contract type as an important factor to investigate, with month-to-month contracts accounting for the largest number of churned customers.

By combining Python-based analysis with Tableau visualizations, this project provides insights into customer behavior and identifies potential opportunities for improving customer retention.

The overall goal is to turn customer data into meaningful insights that support better business decisions.
