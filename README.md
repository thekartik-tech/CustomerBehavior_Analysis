🛒 Customer Shopping Behavior Analysis
---
Data-driven insights from 3,900+ e-commerce transactions to improve revenue, loyalty, and marketing strategy

📌 Project Overview

This project analyzes customer purchase behavior using a real-world retail dataset containing 3,900 transactions. The goal is to uncover patterns in spending, loyalty, discounts, shipping preferences, and subscriptions to help businesses improve revenue and customer retention.

The project applies data analytics, feature engineering, and customer segmentation techniques to transform raw transaction data into actionable business insights.

---
📊 Dataset Summary
Feature	Value
Total Transactions	3,900
Total Columns	18
Missing Values	37 (Review Rating column)
Data Type	Customer demographics, purchases, and behavior
⚙️ Data Processing Pipeline

The dataset was processed using the following steps:

Data Loading – Imported using Pandas

Initial Exploration – Structure, data types, and statistics

Missing Value Handling – Review ratings filled using median

Feature Engineering – Created age groups and purchase frequency

Database Integration – Stored and queried data using PostgreSQL

🔍 Key Analysis Performed
1️⃣ Revenue Analysis

Female customers generate slightly more revenue than male customers

Express shipping users spend 12% more per order

2️⃣ Customer Segmentation

Customers were grouped into:

New (50%)

Returning (35%)

Loyal (15%) – Highest revenue contributors

3️⃣ Discount Behavior

Identified high-value customers who use discounts — premium shoppers who maximize value while spending above average.

4️⃣ Subscription Impact

Subscribers show:

68% higher spending

45% of total revenue

78% repeat purchase rate

🏆 Top Performing Products
Product	Customer Rating
Blouse	⭐ 5.0
Dress	⭐ 5.0
Shirt	⭐ 4.0

These products were recommended for marketing and promotions.

📈 Business Insights

Subscription users and express-shipping customers generate the highest revenue

Loyal customers should be prioritized for retention

Discount strategies can be optimized for premium buyers

Top-rated products should be highlighted in campaigns

🧠 Technologies Used

Python

Pandas

PostgreSQL

Data Analysis

Feature Engineering

Customer Segmentation

🎯 Use Cases

This project is useful for:

E-commerce businesses

Marketing analytics

Customer retention strategy

Revenue optimization

🚀 Future Improvements

Predictive modeling for churn and customer lifetime value

Recommendation system for products

Interactive dashboard using Power BI or Streamlit
