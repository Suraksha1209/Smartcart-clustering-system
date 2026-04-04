# Smartcart-clustering-system

🛒 SmartCart Customer Segmentation using Clustering

The SmartCart Clustering Project focuses on analyzing customer data to identify distinct groups of customers based on their purchasing behavior, demographics, and engagement patterns. The main goal is to help businesses better understand their customers and apply targeted marketing strategies.

🔍 Objective

To perform customer segmentation using clustering techniques so that the company can:

Identify high-value customers
Understand spending patterns
Improve personalized marketing
Increase overall business revenue
📊 Dataset Overview

The dataset contains customer-related information such as:

Demographics (Age, Income, Education, Marital Status)
Purchase behavior (Spending on wines, fruits, meat, etc.)
Customer engagement (Joining date, tenure)
Household details (Number of children)
⚙️ Data Preprocessing

Several preprocessing steps were applied to clean and prepare the data:

Handled missing values (Income filled with median)
Converted dates into meaningful features (Customer tenure)
Created new features:
Age
Total Spending
Total Children
Simplified categorical data (Education, Marital Status)
Removed unnecessary columns
🧠 Feature Engineering

Important features were created to improve clustering performance:

Age = Current Year − Birth Year
Customer Tenure = Days since joining
Total Spending = Sum of all product purchases
Living_With = Grouped marital status
Total Children = Kids + Teens

🤖 Clustering Technique
Applied K-Means Clustering to segment customers
Optimal number of clusters determined using methods like:
Elbow Method
Silhouette Score

🚀 Conclusion

This project demonstrates how unsupervised machine learning (clustering) can be used to uncover hidden patterns in customer data. It provides valuable insights for customer segmentation, targeted marketing, and business growth strategies.
