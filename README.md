# Customer Purchase Intelligence & Revenue Analytics

An end-to-end data analytics project exploring retail customer shopping behavior using **Python, PostgreSQL, and Power BI**. The project follows a practical analytics workflow: data inspection and cleaning, feature engineering, SQL-based business analysis, and interactive dashboard reporting.

## Project Overview

The objective is to turn raw customer transaction records into useful insights about purchasing patterns, product performance, customer segments, discounts, subscriptions, and revenue.

The analysis uses a retail shopping dataset containing **3,900 customer records and 18 original columns**. It includes customer demographics, products and categories, purchase amounts, locations, seasons, review ratings, subscription status, shipping methods, discounts, payment methods, and purchase frequency.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data preparation, cleaning, and feature engineering |
| Pandas | Data manipulation and analysis |
| Jupyter Notebook | Interactive analysis workflow |
| PostgreSQL | Relational data storage and SQL analysis |
| SQLAlchemy | Database connection and data loading |
| psycopg2 | PostgreSQL database driver |
| Power BI | Interactive dashboard and data visualization |

## Project Workflow

### 1. Data Loading & Exploration — Python

- Imported the CSV dataset into a Pandas DataFrame.
- Inspected the dataset structure, data types, and summary statistics.
- Reviewed missing values and explored the available customer and purchase attributes.

### 2. Data Cleaning & Preparation — Python

- Identified **37 missing values** in the `Review Rating` column.
- Imputed missing review ratings using the median rating within each product category.
- Standardized column names to lowercase snake_case.
- Renamed `purchase_amount_(usd)` to `purchase_amount`.
- Checked the relationship between `discount_applied` and `promo_code_used`; as the two fields contained equivalent information in this dataset, `promo_code_used` was removed.

### 3. Feature Engineering — Python

Created additional fields to support more useful analysis:

- **`age_group`** — grouped customers into Young Adult, Adult, Middle-aged, and Senior segments using age quartiles.
- **`purchase_frequency_days`** — converted purchase-frequency categories into an approximate number of days (for example, Weekly = 7, Fortnightly = 14, Monthly = 30, and Annually = 365).

### 4. Database Integration — PostgreSQL

- Connected Python to PostgreSQL using SQLAlchemy and psycopg2.
- Loaded the prepared DataFrame into a PostgreSQL table named `customer`.
- Used the SQL script to answer business questions with aggregation, filtering, subqueries, conditional logic, common table expressions (CTEs), and window functions.

### 5. Business Analysis — SQL

The SQL analysis addresses questions such as:

1. How does total revenue compare across male and female customers?
2. Which customers used a discount but spent at least the average purchase amount?
3. Which five products have the highest average review ratings?
4. How do average purchase amounts compare between Standard and Express shipping?
5. How do subscribers and non-subscribers compare in customer count, average spend, and total revenue?
6. Which five products have the highest percentage of discounted purchases?
7. How many customers fall into New, Returning, and Loyal segments based on previous purchases?
8. What are the three most purchased products within each category?
9. How many repeat buyers (more than five previous purchases) are subscribers versus non-subscribers?
10. How much revenue does each age group contribute?

### 6. Dashboard & Reporting — Power BI

The prepared data and analytical outputs are used in a Power BI dashboard to support visual exploration of customer behavior and business performance.

The repository also includes a project report and presentation summarizing the analysis.

## Repository Structure

```text
.
├── Business Problem Document.pdf
├── Customer Shopping Behavior Analysis.pdf
├── Customer-Shopping-Behavior-Analysis.pptx
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_behavior_dashboard.pbix
├── customer_behavior_sql_queries.sql
├── customer_shopping_behavior.csv
├── LICENSE
└── README.md
```

## Key Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Missing-value treatment
- Feature engineering
- Python and Pandas
- PostgreSQL and relational database integration
- SQL aggregations, subqueries, CTEs, and window functions
- Business KPI analysis
- Power BI dashboarding and data visualization
- Communicating findings through reports and presentations

## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

*This repository is intended as a practical portfolio project demonstrating an end-to-end retail customer behavior analytics workflow.*
