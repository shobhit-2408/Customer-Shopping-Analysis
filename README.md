# 🛍️ Customer Shopping Behavior Analysis

An end-to-end retail analytics project analyzing customer purchasing behavior across 3,900 transactions using **Python, PostgreSQL, and Power BI**. The project focuses on data cleaning, exploratory data analysis (EDA), SQL-based business problem solving, and interactive dashboard creation to generate actionable business insights.

---

## 📌 Project Overview

This project analyzes customer demographics, purchasing habits, discounts, subscriptions, shipping preferences, and product performance to help businesses understand customer behavior and improve decision-making.

### 🔄 Workflow
- 🐍 Data Cleaning & Feature Engineering using Python
- 🗄️ Business Analysis using PostgreSQL
- 📊 Dashboard Development using Power BI
- 📑 Insight Reporting & Recommendations

---

## 📂 Dataset Information

- **Total Records:** 3,900 customer transactions
- **Total Features:** 18 columns

### 📋 Categories Covered
- Customer Demographics
- Purchase Information
- Behavioral Metrics

### 🔑 Key Attributes
- Age
- Gender
- Category
- Purchase Amount
- Shipping Type
- Subscription Status
- Review Rating
- Payment Method
- Discount Applied
- Purchase Frequency

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Data Cleaning & EDA |
| pandas & NumPy | Data Manipulation |
| PostgreSQL | Business Query Analysis |
| Power BI | Dashboard & Visualization |
| Jupyter Notebook | Development Environment |

---

## ⚙️ Project Workflow

### 1️⃣ Data Cleaning & Preprocessing
Performed using Python:
- Handled missing values in `review_rating`
- Converted column names to snake_case
- Created derived features:
  - `age_group`
  - `purchase_frequency_days`
- Removed redundant columns
- Loaded cleaned dataset into PostgreSQL

### 2️⃣ SQL Business Analysis
Solved multiple business problems including:
- Revenue by gender
- Subscriber vs non-subscriber spending
- Top-rated products
- Discount dependency analysis
- Customer segmentation
- Repeat buyer analysis
- Revenue contribution by age group

### 3️⃣ Power BI Dashboard
Interactive dashboard with:
- 📌 KPI cards
- 📈 Revenue analysis
- 👥 Customer segmentation
- 🛒 Product insights
- 💳 Subscription analysis
- 🚚 Shipping comparison
- 🎛️ Dynamic filters & slicers

---

## 📊 Key Insights

### 💰 Revenue Analysis
- Male customers contributed higher total revenue compared to female customers
- Young adults generated the highest revenue contribution
- Clothing category generated the highest overall revenue

### 👥 Customer Behavior
- Majority of customers were repeat/loyal buyers
- Subscription users showed minimal spending difference compared to non-subscribers
- Loyalty was not strongly driven by subscription membership

### 🏷️ Product & Discount Analysis
- Certain products relied heavily on discounts
- High-value customers still made purchases even after applying discounts
- Product ratings showed very low variance

### 🚚 Shipping Insights
- Express shipping customers spent slightly more on average

---

## 💡 Business Recommendations

- Improve customer acquisition strategies
- Re-evaluate subscription program benefits
- Optimize discount strategies for low-margin products
- Create loyalty campaigns targeting high-value discount users
- Improve female customer targeting strategies

---

## 📌 Dashboard KPIs

| KPI | Value |
|-----|------|
| Total Customers | 3,900 |
| Average Purchase Amount | $59.76 |
| Average Rating | 3.75 / 5 |
| Subscriber Share | 27% |

---

## 📁 Project Structure

```bash
customer-shopping-behavior-analysis/
│
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_shopping_behavior_dataset.xlsx
├── customer_behavior_sql_queries.sql
├── customer_behavior_dashboard.pbix
├── Customer-Shopping-Behavior-Analysis.pptx
├── customer_behaviour_analysis_report.pdf
├── Business Problem Statement.pdf
└── README.md
```

---

## ▶️ How to Run the Project

### 📥 Clone the Repository

```bash
git clone https://github.com/your-username/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis
```

### 📦 Install Required Libraries

```bash
pip install pandas numpy sqlalchemy psycopg2
```

### 🧪 Run Jupyter Notebook

```bash
jupyter notebook Customer_Shopping_Behavior_Analysis.ipynb
```

### 🗃️ Run SQL Queries

```bash
psql -U <username> -d <database_name> -f customer_behavior_sql_queries.sql
```

### 📊 Open Dashboard

Open `customer_behavior_dashboard.pbix` in Power BI Desktop.

---

## 🚀 Future Improvements

- Add machine learning-based customer segmentation
- Perform predictive sales analysis
- Integrate real-time database connectivity
- Include customer lifetime value analysis
- Add churn prediction models

---

## 👨‍💻 Author

**Shobhit Sharma**  
B.Tech CSE | GGSIPU, Delhi

- Portofolio: https://shobhitsdatahouse.lovable.app
- LinkedIn: https://www.linkedin.com/in/shobhit-sharma910