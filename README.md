Customer Churn Analysis & Prediction (SQL + Power BI + Python)
Project Overview

This project focuses on analyzing customer churn patterns and predicting which customers are likely to leave the company in the future. The goal is to help businesses improve customer retention and reduce revenue loss by identifying high-risk customers early.

Tools & Technologies Used

SQL (Data extraction and cleaning)

Python (Pandas, NumPy, Scikit-learn)

Random Forest Classifier (Machine Learning model)

Power BI (Dashboard and churn insights visualization)

Excel / CSV Dataset

Workflow Followed
1. Data Extraction & Cleaning (SQL)

Extracted churn-related customer data using SQL queries.

Cleaned and prepared the dataset for analysis.

2. Data Preprocessing (Python)

Removed unnecessary columns (Customer_ID, Churn_Category, Churn_Reason).

Handled missing values.

Converted categorical columns into numeric values using Label Encoding.

Converted target column Customer_Status into binary format:

Stayed = 0

Churned = 1

3. Power BI Dashboard (Churn Analysis)

Created an interactive dashboard to analyze churn trends based on:

Gender

Age group

Tenure group

Contract type

State-wise churn rate

Internet type and services

4. Machine Learning Model (Random Forest)

Split dataset into training and testing sets.

Trained a Random Forest Classifier model.

Evaluated model performance using:

Confusion Matrix

Classification Report

5. Prediction on New Customers

Applied the trained model on new customer data.

Filtered only customers predicted as churn.

Exported churn customer list into a CSV file.

Project Output

Generated a final churn prediction report containing 377 customers predicted as high churn risk.

Exported results as:
Predictions.csv

Business Impact

This project helps businesses:

Identify customers likely to churn

Take early retention actions (offers, customer support)

Improve customer lifetime value

Reduce revenue loss

Future Improvements

Add churn probability score for risk ranking

Hyperparameter tuning for better accuracy

Deploy model using Streamlit / Flask
