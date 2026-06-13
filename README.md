# Retail Customer Insights Analytics

## Project Overview

This project analyzes retail customer shopping behavior to identify patterns in customer spending, product performance, discounts, subscriptions, shipping preferences, and customer segments. The goal is to convert raw customer transaction data into useful business insights using Python, SQL, and Power BI.

The project includes data importing, cleaning, transformation, SQL analysis, and dashboard creation.

## Tools Used

* **Python**: Data importing, cleaning, and preprocessing
* **Pandas**: Data manipulation and feature creation
* **PostgreSQL**: SQL querying and business analysis
* **SQLAlchemy / psycopg2**: Loading cleaned data into PostgreSQL
* **Power BI**: Dashboard creation and data visualization
* **Jupyter Notebook**: Step-by-step data preparation workflow

## Dataset

The dataset contains retail customer shopping details such as:

* Customer ID
* Age and Gender
* Item Purchased
* Product Category
* Purchase Amount
* Location
* Season
* Review Rating
* Subscription Status
* Shipping Type
* Discount Applied
* Previous Purchases
* Payment Method
* Frequency of Purchases

## Project Workflow

### 1. Data Importing

The raw customer shopping dataset was imported into a Jupyter Notebook using Python and Pandas.

```python
import pandas as pd

df = pd.read_csv("customer_shopping_behavior.csv")
df.head()
```

This step helped preview the data structure, column names, and sample records before analysis.

### 2. Data Understanding

Initial exploration was performed to understand the dataset size, data types, summary statistics, and missing values.

Key checks included:

```python
df.info()
df.describe(include="all")
df.isnull().sum()
```

This helped identify missing values and understand numeric and categorical fields.

### 3. Data Cleaning

Missing values in the `Review Rating` column were handled by replacing them with the median review rating within each product category.

```python
df["Review Rating"] = df.groupby("Category")["Review Rating"].transform(
    lambda x: x.fillna(x.median())
)
```

This method keeps the replacement value more relevant to each category instead of using one overall median for the full dataset.

### 4. Column Standardization

Column names were cleaned to make them easier to use in SQL and Python.

Steps included:

* Converting column names to lowercase
* Replacing spaces with underscores
* Renaming `purchase_amount_(usd)` to `purchase_amount`

```python
df.columns = df.columns.str.lower()
df.columns = df.columns.str.replace(" ", "_")
df = df.rename(columns={"purchase_amount_(usd)": "purchase_amount"})
```

### 5. Feature Engineering

New fields were created to support better customer analysis.

#### Age Group Creation

Customers were grouped into four age-based segments:

* Young Adult
* Adult
* Middle-aged
* Senior

```python
labels = ["Young Adult", "Adult", "Middle-aged", "Senior"]
df["age_group"] = pd.qcut(df["age"], q=4, labels=labels)
```

#### Purchase Frequency Conversion

Purchase frequency values were converted into approximate number of days for easier comparison.

```python
frequency_mapping = {
    "Fortnightly": 14,
    "Weekly": 7,
    "Monthly": 30,
    "Quarterly": 90,
    "Bi-Weekly": 14,
    "Annually": 365,
    "Every 3 Months": 90
}

df["purchase_frequency_days"] = df["frequency_of_purchases"].map(frequency_mapping)
```

### 6. Removing Redundant Columns

The `promo_code_used` column was removed because it matched the `discount_applied` column and did not add separate analytical value.

```python
df = df.drop("promo_code_used", axis=1)
```

### 7. Loading Data into PostgreSQL

After cleaning and transformation, the dataset was loaded into a PostgreSQL table named `customer`.

```python
from sqlalchemy import create_engine
from urllib.parse import quote_plus

engine = create_engine(
    "postgresql+psycopg2://username:password@localhost:5432/customer_behaviour"
)

df.to_sql("customer", engine, if_exists="replace", index=False)
```

This allowed SQL-based business analysis to be performed on the cleaned dataset.

### 8. SQL Analysis

SQL queries were written to answer key business questions, including:

* Total revenue by gender
* Customers who used discounts and spent above average
* Top 5 products by average review rating
* Average purchase amount by shipping type
* Revenue and spending behavior by subscription status
* Products with the highest discount usage rate
* Customer segmentation based on previous purchases
* Top 3 most purchased products within each category
* Repeat buyer subscription behavior
* Revenue contribution by age group

Example SQL query:

```sql
SELECT subscription_status,
       COUNT(customer_id) AS total_customers,
       ROUND(AVG(purchase_amount), 2) AS avg_spend,
       ROUND(SUM(purchase_amount), 2) AS total_revenue
FROM customer
GROUP BY subscription_status
ORDER BY total_revenue, avg_spend DESC;
```

### 9. Power BI Dashboard

A Power BI dashboard was created to present the insights visually. The dashboard helps users quickly understand customer behavior, sales performance, product trends, and segmentation patterns.

Dashboard visuals can include:

* Total revenue
* Total customers
* Average purchase amount
* Revenue by gender
* Revenue by age group
* Top purchased products
* Subscription-based customer behavior
* Discount impact
* Shipping type comparison
* Category-wise product performance

## Key Business Questions Answered

This project focuses on answering practical retail analytics questions:

1. Which customer groups generate the most revenue?
2. Do subscribed customers spend more than non-subscribed customers?
3. Which products receive the highest review ratings?
4. Which products are most frequently purchased within each category?
5. How do discounts affect customer purchase behavior?
6. Which age groups contribute the most revenue?
7. Are repeat buyers more likely to subscribe?
8. How does shipping type relate to purchase amount?

## Project Files

```text
Retail-Customer-Insights-Analytics/
│
├── analytics_code.ipynb
├── customer_insights.sql
├── retail_customer_insights_analytics.csv
├── retail_customer_insights_analytics.pbix
└── README.md
```

## Skills Demonstrated

* Data importing and inspection using Python
* Data cleaning and missing value handling
* Column standardization for database compatibility
* Feature engineering for customer segmentation
* Loading data into PostgreSQL
* Writing SQL queries for business insights
* Creating Power BI visuals and dashboards
* Translating raw data into recruiter-friendly business insights

## How to Run This Project

1. Clone the repository.

```bash
git clone https://github.com/your-username/retail-customer-insights-analytics.git
```

2. Open the Jupyter Notebook.

```bash
jupyter notebook analytics_code.ipynb
```

3. Install the required Python libraries.

```bash
pip install pandas sqlalchemy psycopg2-binary
```

4. Update the PostgreSQL connection details in the notebook.

```python
username = "your_username"
password = "your_password"
host = "localhost"
port = "5432"
database = "customer_behaviour"
```

5. Run the notebook to clean the data and load it into PostgreSQL.

6. Run the SQL queries from `customer_insights.sql`.

7. Open the `.pbix` file in Power BI Desktop to view the dashboard.

## Conclusion

This project shows an end-to-end data analytics workflow from raw retail customer data to business-ready insights. It demonstrates practical skills in Python, SQL, PostgreSQL, and Power BI, making it suitable for data analyst, business intelligence, and entry-level analytics roles.
