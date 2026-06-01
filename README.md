💳 Credit Card Customer Attrition Predictor
 
> A machine learning web app that predicts whether a credit card customer is likely to churn — built with Gaussian Naive Bayes and a clean, finance-grade UI.
 
🔗 **Live Demo:** [https://serene-centaur-35a017.netlify.app/](https://serene-centaur-35a017.netlify.app/)
 
---
 
## 📌 Overview
 
Customer attrition is one of the most costly problems in the banking industry. This project uses a **Gaussian Naive Bayes classifier** trained on real-world credit card customer data to predict the likelihood of a customer leaving — giving banks and analysts an early-warning signal to act before it's too late.
 
The app takes 19 behavioral, demographic, and financial features as input and outputs a **churn probability score** along with a breakdown of key risk signals compared against historical benchmarks.

## 🧠 Model Details
 
| Metric         | Score    |
|----------------|----------|
| Algorithm      | Gaussian Naive Bayes |
| Accuracy       | 88.8%    |
| Precision      | 91.9%    |
| Recall         | 95.0%    |
| F1 Score       | 93.4%    |
| Training Set   | ~8,100 samples |
| Test Set       | ~2,026 samples |
| Base Attrition Rate | 16.1% |
 
The model was trained using **scikit-learn's `GaussianNB`** on the [Credit Card Customers Prediction](https://www.kaggle.com/datasets/whenamancodes/credit-card-customers-prediction) dataset from Kaggle. Label encoding was applied to all categorical features before training.
 

 ## 📥 Input Features
 
The model uses **19 features** grouped into three categories:
 
**Demographics**
- Customer Age, Gender, Number of Dependents
- Education Level, Marital Status, Income Category
**Account Information**
- Card Category, Months on Book
- Total Relationship Count, Months Inactive (12mo), Contacts Count (12mo)
**Financial Metrics**
- Credit Limit, Total Revolving Balance, Avg Open to Buy
- Total Transaction Amount & Count
- Amount Change Q4→Q1, Count Change Q4→Q1
- Average Utilization Ratio