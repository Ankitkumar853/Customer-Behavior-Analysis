🛍️ Customer Shopping Behavior Analysis
🧭 Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across multiple product categories. The goal is to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior — helping businesses make data-driven marketing and sales decisions.

📂 Dataset

  Rows: 3,900
  Columns: 18
  Key Features:
      Customer demographics: Age, Gender, Location, Subscription Status
      Purchase details: Item Purchased, Category, Purchase Amount, Season, Size, Color
      Shopping behavior: Discount Applied, Promo Code Used, Previous Purchases, Frequency of         Purchases, Review Rating, Shipping Type
  Missing Data: 37 missing values in the Review Rating column (handled using median imputation per product category).

🧰 Tools & Technologies
Category	Tools Used
Programming	Python (Pandas, NumPy, Matplotlib, Seaborn)
Database	PostgreSQL
Visualization	Power BI
Reporting	Gamma App
Environment	Jupyter Notebook, VS Code
⚙️ Steps Performed
1. Data Loading & Cleaning (Python)

  Imported the dataset using pandas.
  Inspected structure using .info() and .describe().
  Imputed missing values in Review Rating using median per category.
  Standardized column names to snake_case.
  Created derived features:
      age_group by binning customer ages.
      purchase_frequency_days from historical purchase data.
  Removed redundant columns (promo_code_used).
  Uploaded the cleaned dataset into PostgreSQL for SQL analysis.

2. SQL-Based Analysis (PostgreSQL)
  Performed structured business analysis to answer key questions:
    Revenue by Gender: Compared total revenue between male and female customers.
    High-Spending Discount Users: Identified customers who used discounts but still spent above     average.
    Top 5 Products by Rating: Ranked products based on customer reviews.
    Shipping Type Comparison: Compared average spend between Standard and Express shipping.
    Subscribers vs Non-Subscribers: Compared average spend and revenue contribution.
    Discount-Dependent Products: Listed products most frequently bought with discounts.
    Customer Segmentation: Grouped customers as New, Returning, or Loyal.
    Top Products per Category: Displayed top 3 best-selling items by category.
    Repeat Buyers & Subscriptions: Checked correlation between frequent buyers and                  subscriptions.
    Revenue by Age Group: Analyzed total revenue contributions by demographic segments.

3. Dashboard (Power BI)

An interactive Power BI dashboard was built to visualize:
  Revenue by gender, age, and subscription status.
  Purchase frequency and review distributions.
  Discount vs non-discount performance.
  Top-performing product categories and customer segments.



📈 Results & Insights

  Subscribers have higher average spending than non-subscribers.
  Express shipping users tend to spend more per purchase.
  Loyal customers contribute significantly to total revenue.
  Top-rated products align with the highest purchase volumes.
  Discounts increase sales volume but impact average margins.

💡 Business Recommendations

  Boost Subscriptions: Offer targeted benefits to increase member retention.
  Loyalty Programs: Reward repeat customers to promote the “Loyal” segment.
  Discount Strategy: Balance promotions with profitability controls.
  Product Positioning: Promote high-rated and top-selling items in marketing campaigns.
  Targeted Marketing: Focus campaigns on high-revenue age groups and shipping preferences.

▶️ How to Run

Clone the Repository

git clone https://github.com/Ankitkumar853/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis


Install Dependencies

pip install -r requirements.txt


Run the Notebook

jupyter notebook


Open customer_behavior_analysis.ipynb to execute Python and EDA steps.

Load Data into PostgreSQL

Import cleaned dataset into your PostgreSQL database.

Execute SQL scripts from the /sql_queries/ folder.

Open Power BI Dashboard

Load the .pbix file from /dashboard/ to explore visuals.

View Final Report

Access the Gamma presentation/report link: (insert link)

👨‍💻 Author

Ankit Kumar
📍 Bangalore, India
📧 ak4094486@gmail.com
