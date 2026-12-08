# Customer Shopping Behavior Analysis

## Project Overview

This project analyzes a retail customer shopping behavior dataset containing **3,900 records and 18 original columns**. It examines customer demographics, product preferences, purchase amounts, discounts, shipping choices, review ratings, purchase history, and subscription status.

The purpose is to turn the available customer data into useful business insights that can support decisions about customer engagement, product positioning, discount policies, loyalty, and marketing strategy.

The project follows an end-to-end analytics workflow using **Python, SQL, and Power BI**, supported by a written report and presentation.

## Business Problem

A retail company wants to better understand its customers' shopping behavior to improve sales, customer satisfaction, and long-term loyalty. Management is interested in patterns across customer demographics, product categories, discounts, reviews, seasons, payment preferences, and repeat purchasing.

**Main business question:**

> How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?

## Project Objectives

- Prepare and explore the customer shopping dataset using Python.
- Handle missing review-rating values and standardize the dataset's column names.
- Create additional analytical features, including age groups and purchase-frequency days.
- Load the prepared data into a relational database for SQL analysis.
- Answer business questions about revenue, discounts, product ratings, shipping, subscriptions, and customer segments.
- Present key measures and comparisons in a Power BI dashboard.
- Summarize the analysis and business recommendations in a report and presentation.

## Project Workflow

The workflow below shows the main stages followed in this project.

![Customer Shopping Behavior Analysis Workflow](Assets/customer-shopping-behavior-workflow.png)

1. **Business problem statement** — define the retail business question and analysis deliverables.
2. **Data modelling and EDA in Python** — import, inspect, clean, and prepare the customer dataset.
3. **Data analysis in SQL** — load the prepared data into a database and answer business questions.
4. **Interactive dashboard in Power BI** — connect the data and present customer and sales measures visually.
5. **Project report** — document the approach, analysis, findings, and recommendations.
6. **Presentation** — communicate the project and its findings to stakeholders.
7. **GitHub repository** — organize and maintain the project files in one repository.

## Repository Structure

The repository is organized into the following folders:

```text
Customer-Shopping-Behavior-Analysis/
│
├── Analysis/
│   ├── Customer_Shopping_Behavior_Analysis.ipynb
│   └── customer_behavior_sql_queries.sql
│
├── Assets/
│   └── customer-shopping-behavior-workflow.png
│
├── Dataset/
│   └── customer_shopping_behavior.csv
│
├── Report/
│   ├── Business Problem Document.pdf
│   ├── Customer Shopping Behavior Analysis.pdf
│   └── Customer-Shopping-Behavior-Analysis.pptx
│
├── Result/
│   └── customer_behavior_dashboard.pbix
│
├── LICENSE
└── README.md
```

## Dataset Description

**Source file:** `Dataset/customer_shopping_behavior.csv`

| Dataset detail | Value |
|---|---:|
| Records | 3,900 |
| Original columns | 18 |
| Missing values | 37, all in `Review Rating` |
| Duplicate rows | 0 |
| Product categories | 4 |
| Distinct purchased items | 25 |
| Customer locations | 50 |

### Main columns

| Area | Fields |
|---|---|
| Customer details | `Customer ID`, `Age`, `Gender`, `Location` |
| Product details | `Item Purchased`, `Category`, `Size`, `Color`, `Season` |
| Purchase details | `Purchase Amount (USD)`, `Frequency of Purchases`, `Previous Purchases` |
| Customer experience | `Review Rating`, `Shipping Type` |
| Promotions and loyalty | `Subscription Status`, `Discount Applied`, `Promo Code Used` |
| Payment | `Payment Method` |

The original dataset contains customer and purchase attributes. It does not contain a transaction date or an explicit online/offline sales-channel field.

## Tools and Technologies

- **Python:** data loading, exploration, cleaning, feature engineering, and database loading.
- **Pandas:** tabular data manipulation and analysis.
- **Jupyter Notebook:** execution and documentation of the Python workflow.
- **SQL / PostgreSQL:** structured querying and business analysis.
- **SQLAlchemy:** database connection and DataFrame loading.
- **Power BI:** interactive data visualization and dashboard reporting.
- **PowerPoint:** project presentation.

The notebook also contains example connection sections for MySQL and Microsoft SQL Server. The supplied SQL query file uses PostgreSQL syntax, so its queries may need syntax changes before being run in another database system.

## Python: Data Preparation and Exploratory Analysis

The notebook is located at `Analysis/Customer_Shopping_Behavior_Analysis.ipynb`.

The documented preparation process includes:

1. **Load the CSV:** read the dataset into a Pandas DataFrame.
2. **Explore the data:** inspect sample rows, column data types, non-null counts, and descriptive statistics using `head()`, `info()`, and `describe()`.
3. **Check missing values:** identify null values in each column. The source data has 37 missing values in `Review Rating`.
4. **Impute review ratings:** fill missing review ratings using the median rating within the corresponding product category.
5. **Standardize column names:** convert column names to lowercase snake_case and rename the purchase amount field to `purchase_amount`.
6. **Create age groups:** use `pd.qcut()` to divide customer ages into four groups: `Young Adult`, `Adult`, `Middle-aged`, and `Senior`.
7. **Create purchase-frequency days:** map the frequency labels to day values. Examples include Weekly = 7, Fortnightly = 14, Monthly = 30, Quarterly = 90, and Annually = 365.
8. **Check redundant fields:** compare `discount_applied` and `promo_code_used`. The notebook checks whether the two columns match and drops `promo_code_used` when they are identical.
9. **Load prepared data to a database:** use SQLAlchemy to write the prepared DataFrame to a table named `customer`.

### Engineered fields

| Field | Purpose |
|---|---|
| `age_group` | Groups customer ages into four quantile-based categories. |
| `purchase_frequency_days` | Represents the purchase-frequency category as an approximate number of days. |

The frequency mapping is a numeric representation of the provided frequency labels; it is not a calculated transaction interval from dated purchase history.

## SQL: Business Questions

The SQL file is located at `Analysis/customer_behavior_sql_queries.sql`. It contains queries for the following ten questions:

| No. | Business question | SQL concepts used |
|---:|---|---|
| 1 | What is the total revenue generated by male vs. female customers? | `SUM()`, `GROUP BY` |
| 2 | Which customers used a discount but still spent at least the average purchase amount? | Subquery, `AVG()`, `WHERE` |
| 3 | Which five products have the highest average review rating? | `AVG()`, `ROUND()`, `ORDER BY`, `LIMIT` |
| 4 | How do average purchase amounts compare between Standard and Express shipping? | `AVG()`, `WHERE`, `GROUP BY` |
| 5 | Do subscribers spend more? Compare customer count, average spend, and total revenue. | `COUNT()`, `AVG()`, `SUM()` |
| 6 | Which five products have the highest percentage of purchases with discounts applied? | `CASE`, conditional aggregation |
| 7 | How many customers fall into New, Returning, and Loyal segments based on previous purchases? | CTE, `CASE`, `GROUP BY` |
| 8 | What are the three most purchased products within each category? | CTE, `ROW_NUMBER()`, window functions |
| 9 | Are repeat buyers with more than five previous purchases also likely to subscribe? | Filtering, `GROUP BY`, `COUNT()` |
| 10 | What is the revenue contribution of each age group? | `SUM()`, `GROUP BY`, `ORDER BY` |

### Customer segmentation used in the SQL query

The segmentation logic in the supplied SQL file is:

- **New:** exactly 1 previous purchase.
- **Returning:** between 2 and 10 previous purchases, inclusive.
- **Loyal:** more than 10 previous purchases.

This is the project's query-defined classification and should be interpreted according to that rule.

## Power BI Dashboard

The Power BI report file is located at `Result/customer_behavior_dashboard.pbix`.

The dashboard is designed to provide a visual overview of customer shopping behavior. The report includes KPI-style summary cards and comparisons involving customer subscription status, product category, age group, revenue, and sales-related measures. It also provides report filters for exploring customer and purchase groups.

To inspect or interact with the dashboard, open the `.pbix` file in Power BI Desktop. The data model and visuals can be reviewed or refreshed there, subject to the local data-source configuration.

## Key Findings from the Dataset

The following figures are calculated from the supplied CSV using the original purchase amount field. They describe this dataset and should not be treated as forecasts or proof of causation.

### Overall dataset measures

| Measure | Result |
|---|---:|
| Total purchase amount | $233,081 |
| Average purchase amount | $59.76 |
| Number of records | 3,900 |
| Missing review ratings before cleaning | 37 |

### Revenue by gender

| Gender | Total purchase amount | Average purchase amount | Records |
|---|---:|---:|---:|
| Male | $157,890 | $59.54 | 2,652 |
| Female | $75,191 | $60.25 | 1,248 |

Male customers account for the larger total purchase amount because there are more male records in the dataset. Female customers have a slightly higher average purchase amount.

### Subscription comparison

| Subscription status | Records | Average purchase amount | Total purchase amount |
|---|---:|---:|---:|
| Yes | 1,053 | $59.49 | $62,645 |
| No | 2,847 | $59.87 | $170,436 |

In this dataset, subscribers do not have a higher average purchase amount than non-subscribers. Non-subscribers contribute more total purchase amount and represent a larger share of the records.

### Shipping comparison

| Shipping type | Average purchase amount |
|---|---:|
| Express | $60.48 |
| Standard | $58.46 |

Express-shipping records have a higher average purchase amount than Standard-shipping records in this dataset. This comparison alone does not establish that shipping type causes higher spending.

### Highest average product ratings

| Product | Average review rating |
|---|---:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.79 |

These averages are calculated from the available ratings in the original CSV. The Python notebook subsequently fills missing ratings using category-level medians for the prepared dataset.

### Customer segments

Applying the SQL segmentation rules to the source data gives:

| Segment | Records |
|---|---:|
| New | 83 |
| Returning | 701 |
| Loyal | 3,116 |

## Business Recommendations

Based on the analysis objectives and the patterns in the dataset, the project report identifies the following areas for business attention:

1. **Subscription engagement:** review the current subscription proposition and investigate why subscribers do not show higher average purchase amounts in this dataset.
2. **Customer loyalty:** consider suitable rewards and retention initiatives for repeat customers.
3. **Discount policy:** assess which products receive discounts most frequently and review whether promotions are aligned with business goals.
4. **Product positioning:** use product ratings and purchase frequency together when deciding which products to feature.
5. **Targeted marketing:** compare customer groups by age, gender, category, and purchase behavior before designing campaigns.

These are recommendations for further business investigation. The dataset does not include profit margins, campaign costs, or customer-level longitudinal dates, so it cannot by itself establish promotion profitability or changes in customer behavior over time.

## How to Run the Project

### 1. Set up Python

Install Python and Jupyter Notebook, then install the main libraries used by the notebook:

```bash
pip install pandas sqlalchemy psycopg2-binary jupyter
```

For the optional MySQL example, install:

```bash
pip install pymysql
```

For the optional Microsoft SQL Server example, install:

```bash
pip install pyodbc
```

The Microsoft SQL Server example also requires a compatible Microsoft ODBC Driver installed on the computer.

### 2. Run the notebook

From the repository root, start Jupyter:

```bash
jupyter notebook
```

Open `Analysis/Customer_Shopping_Behavior_Analysis.ipynb`. Ensure the CSV path in the first notebook cell points to `Dataset/customer_shopping_behavior.csv`. If running from the repository root, update the read path to:

```python
import pandas as pd

df = pd.read_csv("Dataset/customer_shopping_behavior.csv")
```

Run the notebook cells in order to inspect, prepare, and load the data.

### 3. Configure the database connection

Create a database named `customer_behavior` in PostgreSQL (or configure the optional MySQL or SQL Server example). Update the connection settings for your own local environment. Do not commit real passwords, tokens, or other credentials to the repository. Prefer environment variables or a local configuration file that is excluded from version control.

The notebook writes the prepared DataFrame to a table named `customer` using `if_exists="replace"`, which replaces an existing table of that name when the cell is run.

### 4. Run the SQL analysis

Open `Analysis/customer_behavior_sql_queries.sql` in your SQL client and execute the queries against the `customer` table. The supplied query syntax is PostgreSQL-oriented. In particular, the `::numeric` cast and `LIMIT` clause may need adjustment for other database systems.

### 5. Open the Power BI report

Open `Result/customer_behavior_dashboard.pbix` in Power BI Desktop. If the report does not connect automatically, update its data-source settings to match the database or data location configured on your computer, then refresh the report.

### 6. Review the documentation and presentation

- Read the business problem and analysis report in `Report/`.
- Open the PowerPoint presentation in `Report/` to review the project summary and findings.

## Project Limitations and Considerations

- The dataset contains 3,900 records and 18 original fields; it does not include transaction dates or an explicit online/offline channel field.
- The business problem mentions online and offline channels, but the supplied dataset does not provide a channel column for that comparison.
- The dataset has no duplicate rows according to a full-row duplicate check. The notebook does not include a separate duplicate-removal step.
- The notebook handles missing review ratings, but additional validation of outliers, category spelling, and invalid values is not documented as a separate cleaning stage.
- The age groups are created using quantile-based binning. Exact age boundaries may depend on the dataset values.
- Purchase-frequency labels are mapped to approximate day values; they are not derived from dated customer transactions.
- Purchase amount is used as a revenue-like measure in this analysis. Costs, discounts' financial impact, and profit margins are not available.
- SQL syntax is PostgreSQL-oriented, while the notebook includes connection examples for multiple database systems.
- Database connection credentials in the notebook are examples and must be replaced with secure local configuration before execution.

## Project Deliverables

| Folder | Deliverable |
|---|---|
| `Analysis/` | Python notebook and SQL business queries |
| `Assets/` | Project workflow image |
| `Dataset/` | Customer shopping behavior CSV |
| `Report/` | Business problem document, analysis report, and presentation |
| `Result/` | Power BI dashboard file |

## License

This project includes an MIT License. Refer to the `LICENSE` file in the repository for the full license text.
