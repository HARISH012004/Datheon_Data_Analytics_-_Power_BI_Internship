# Task 3: Customer Cohort & Churn Analytics

## Project Overview
This project focuses on analyzing customer retention behaviour and identifying the factors associated with customer churn using the IBM Telco Customer Churn dataset.

The objective is to understand why customers leave a telecom service provider, analyze customer tenure, contract types, payment methods, and monthly charges, and develop strategies to improve customer retention.

## Objectives
- Calculate the overall customer churn and retention rates.
- Analyze customer behaviour based on subscription tenure.
- Identify churn patterns across different contract types.
- Evaluate the relationship between payment methods and churn.
- Analyze monthly charges and their association with customer churn.
- Examine service-wise churn patterns.
- Develop customer churn probability predictions using Machine Learning.
- Identify high-risk customers and suggest retention strategies.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
**IBM Telco Customer Churn Dataset**

The dataset contains customer information, including:
- Customer ID
- Gender and Senior Citizen status
- Tenure
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Internet and Additional Services
- Churn Status

## Project Workflow
1. Dataset Loading and Exploration
2. Data Cleaning and Preprocessing
3. Missing Value Handling
4. Baseline Churn and Retention Rate Calculation
5. Customer Tenure Analysis
6. Contract-wise Churn Analysis
7. Payment Method Analysis
8. Monthly Charges Analysis
9. Service-wise Churn Analysis
10. Tenure-based Cohort Analysis
11. Customer Retention Visualization
12. Logistic Regression Model Development
13. Model Evaluation
14. High-Risk Customer Identification
15. Business Findings and Recommendations

## Analytical Techniques
- Exploratory Data Analysis (EDA)
- GroupBy and Aggregation
- Customer Segmentation
- Tenure-based Cohort Analysis
- Churn Rate Calculation
- Retention Rate Calculation
- Correlation Analysis
- Logistic Regression Classification
- Confusion Matrix and ROC-AUC Evaluation

## Visualizations
The project includes:
- Customer Churn Distribution
- Churn Percentage Pie Chart
- Churn Rate by Customer Tenure
- Contract-wise Churn Comparison
- Payment Method Churn Analysis
- Monthly Charges vs Churn Boxplot
- Service-wise Churn Analysis
- Customer Retention Heatmap
- Retention Curve
- Machine Learning Confusion Matrix

## Machine Learning Approach
A Logistic Regression classification model is developed to estimate customer churn probability.

The dataset is divided into training and testing sets. Numerical and categorical features are preprocessed using StandardScaler and OneHotEncoder respectively.

The model is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Customers are also categorized into Low, Medium, and High churn-risk groups based on their predicted probabilities.

## Business Recommendations
1. **Contract Optimization:** Encourage customers to choose long-term subscription plans through suitable benefits.
2. **Customer Retention:** Focus on customers with shorter subscription tenure.
3. **Payment Convenience:** Investigate payment methods associated with higher churn.
4. **Technical Support:** Improve technical support services and customer assistance.
5. **Pricing Strategy:** Review monthly charges and introduce suitable pricing packages.
6. **Predictive Analytics:** Identify high-risk customers early and implement targeted retention campaigns.

## Project Deliverables
- Python Jupyter Notebook (`.ipynb`)
- Cleaned customer dataset
- Customer churn analysis
- Data visualizations
- Machine Learning model
- High-risk customer predictions
- Business findings and recommendations

## Conclusion
This project demonstrates the application of data analytics and machine learning in understanding customer retention behaviour. By analyzing customer tenure, contracts, payment methods, and service usage, businesses can identify churn patterns, estimate customer churn probability, and develop effective customer retention strategies.

**Internship:** Datheon – Data Analytics & Power BI Internship  
**Task:** 3 – Customer Cohort & Churn Analytics
