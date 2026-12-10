# Customer-Churn-Analysis-Retention-Strategy

# Customer Churn Analysis using Python & SQL

##  Project Overview

This project is an end-to-end Customer Churn Analysis project that helps identify customers who are likely to leave a subscription-based business. The complete analysis was performed using Python and SQL, starting from data extraction to business insights and visualization.

The project demonstrates the complete data analytics workflow including data cleaning, feature engineering, exploratory data analysis (EDA), KPI calculation, visualization, and business recommendations.

---

##  Objectives

- Connect a SQL database with Python
- Extract customer data from multiple database tables
- Clean and preprocess raw data
- Create new business features
- Analyze customer churn behavior
- Visualize important business metrics
- Generate actionable insights to improve customer retention

---

## 🛠️ Technologies Used

- Python
- SQL
- Jupyter Notebook

---

##  Python Libraries

- pandas
- numpy
- MySQL
- matplotlib
- seaborn

---

##  Database Tables

The project uses three relational tables:

### 1. Customer Table
- Customer ID
- Name
- Gender
- Country
- State
- Date of Birth
- Interests
- Pincode

### 2. Subscription Table
- Subscription Start Date
- Subscription Type
- Renewal Date
- Plan Type
- Contract Type
- Cancellation Date
- Cancellation Reason
- Monthly Charges
- Customer Lifetime Value (CLTV)
- Churn Score

### 3. Support Table
- Complaint Date
- Escalations
- CSAT Score
- Customer Comments

---

## Project Workflow

### Step 1: SQL Data Extraction
- Connected SQLite database with Python
- Retrieved data using SQL queries

### Step 2: Data Cleaning
- Checked data types
- Renamed columns
- Removed unnecessary columns
- Handled missing values
- Performed quality checks

### Step 3: Feature Engineering
- Created calculated columns
- Customer tenure
- Churn status
- Revenue metrics
- Customer ageing

### Step 4: Exploratory Data Analysis (EDA)
- Group By analysis
- Aggregations
- Pivot Tables
- Customer segmentation

### Step 5: Data Visualization
Created different plots using Matplotlib and Seaborn to understand:
- Churn distribution
- Churn by subscription plan
- Monthly churn trend
- State-wise churn
- Revenue analysis
- Customer risk

---

##  Key KPIs Calculated

- Churn Rate
- Retention Rate
- Average Revenue Per User (ARPU)
- Customer Lifetime Value (CLTV)
- Average Customer Tenure
- Revenue at Risk
- Revenue Loss
- Churn by Plan Type
- Churn by State
- Escalation Rate
- Average Complaints per Customer

---

##  Key Insights

- Overall Churn Rate: **28.6%**
- Retention Rate: **71.4%**
- Most churn occurred in the **Basic Subscription Plan**
- Highest churn was observed during **September 2024**
- Karnataka recorded the highest customer churn.
- Average Customer Tenure: **1451 days**
- ARPU: **₹18.8**
- Total Revenue: **₹395**
- Revenue Lost due to churn: **₹74**
- Revenue Loss Percentage: **18%**
- Monthly contracts showed much higher churn compared to annual contracts.

---

##  Business Recommendations

- Investigate the reason for high churn in Karnataka.
- Improve customer experience for Basic Plan users.
- Monitor customer complaints and escalations.
- Focus on customers with high churn scores.
- Increase customer engagement before subscription renewal.
- Offer retention campaigns for high-value customers.

---

##  Project Structure

```
1. Churn_analysis_updated.ipynb
2. Customer_Churn_Database.db
3. Data Analytics Project - Churn Analysis Report.pptx
4. README.md
```

---

##  Skills Demonstrated

- Data Analytics
- SQL
- Python Programming
- Data Cleaning
- Data Wrangling
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Data Visualization
- Business Intelligence
- KPI Reporting
- Customer Analytics
- Business Problem Solving

---

##  Future Improvements

- Build an interactive Power BI dashboard
- Create machine learning models for churn prediction
- Deploy the project as a web application
- Automate data refresh using SQL pipelines

---

##  Author

**Krishnangi Behera**

Integrated masters in Life Sciences | NIT Rourkela | Data Analytics Enthusiast

---

⭐ If you found this project useful, feel free to star this repository.
