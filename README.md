<h1 align="center">🛍️ Customer Shopping Behavior Analysis</h1>

<p align="center">
  <strong>An end-to-end retail customer analytics project using Python, SQL, and Power BI.</strong>
</p>

<p align="center">
  <strong>3,900 Records</strong> &nbsp;•&nbsp;
  <strong>18 Original Columns</strong> &nbsp;•&nbsp;
  <strong>10 SQL Business Questions</strong>
</p>

<p align="center">
  🐍 Python &nbsp; | &nbsp; 🐼 Pandas &nbsp; | &nbsp; 🧮 SQL / PostgreSQL &nbsp; | &nbsp; 📊 Power BI &nbsp; | &nbsp; 📓 Jupyter Notebook
</p>

---

## 📌 Project Overview

Customer Shopping Behavior Analysis is a retail data analytics project that studies customer demographics, shopping preferences, purchase amounts, product ratings, discounts, shipping choices, previous purchases, and subscription status.

The project follows an end-to-end analytics workflow: preparing the dataset with Python, answering business questions with SQL, and presenting key measures through a Power BI dashboard. The work is documented in a project report and presentation.

The purpose is to understand patterns in the available customer data and identify areas where the business can investigate customer engagement, product positioning, discount policies, and customer loyalty.

## 🎯 Business Problem

A retail business wants to understand how customers shop and which factors are associated with their purchasing behaviour. The business needs information about customer groups, product categories, discounts, shipping preferences, reviews, and subscriptions to support better decisions.

**Main business question:**

> How can the company use customer shopping data to identify purchasing patterns, improve customer engagement, and make better product and marketing decisions?

## ✅ Project Objectives

- Explore and prepare the customer shopping dataset using Python.
- Identify and handle missing review-rating values.
- Standardize column names and create additional analytical fields.
- Load the prepared data into a relational database.
- Use SQL to answer 10 business questions.
- Compare customer groups, product preferences, discounts, shipping types, and subscription status.
- Present key measures and patterns through a Power BI dashboard.
- Summarize findings and business recommendations in a report and presentation.

## 🧭 Project Workflow

The workflow image below is stored in the repository's `Assets/` folder. The image path matches the file name in the repository.

<p align="center">
  <img src="./Assets/Data%20Analytics%20Project%20Workflow.png" alt="Customer Shopping Behavior Analysis project workflow" width="95%">
</p>

| Stage | Tool | Work completed |
|---|---|---|
| 1. Business problem | Project planning | Defined the business question and analysis objectives |
| 2. Data preparation and EDA | Python, Pandas | Loaded, explored, cleaned, and transformed the dataset |
| 3. Business analysis | SQL / PostgreSQL | Queried the prepared data to answer 10 business questions |
| 4. Dashboard | Power BI | Presented customer, product, purchase, and subscription measures |
| 5. Documentation | Project report | Recorded the methodology, findings, and recommendations |
| 6. Presentation | PowerPoint | Prepared a presentation of the project and its results |
| 7. Project organization | GitHub | Organized the dataset, analysis files, reports, results, and workflow image |

## 🗂️ Repository Structure

The folder and file names below reflect the current repository structure.

```text
Customer-Shopping-Behavior-Analysis/
│
├── Assets/
│   └── Data Analytics Project Workflow.png
│
├── Dataset/
│   └── customer_shopping_behavior.csv
│
├── Report/
│   ├── Business Problem  Document.pdf
│   ├── Customer Shopping Behavior Analysis.pdf
│   ├── Customer_Shopping_Behavior_Analysis.ipynb
│   ├── customer_behavior_dashboard.pbix
│   └── customer_behavior_sql_queries.sql
│
├── Result/
│   └── Customer-Shopping-Behavior-Analysis.pptx
│
└── README.md
```

### 📁 Folder guide

- **Assets/** – project workflow image used in this README.
- **Dataset/** – original customer shopping behavior CSV file.
- **Report/** – business problem document, analysis report, Python notebook, Power BI report, and SQL queries.
- **Result/** – final PowerPoint presentation.

## 📊 Dataset Description

**Dataset file:** `Dataset/customer_shopping_behavior.csv`

The original dataset contains **3,900 records and 18 columns**. It describes customer and purchase attributes such as age, gender, item purchased, category, purchase amount, location, review rating, subscription status, shipping type, discounts, previous purchases, payment method, and purchase frequency.

### Dataset summary

| Dataset detail | Value |
|---|---:|
| Total records | 3,900 |
| Original columns | 18 |
| Missing values | 37 |
| Column containing missing values | `Review Rating` |
| Distinct product categories | 4 |
| Distinct purchased items | 25 |
| Customer locations | 50 |

### Main dataset columns

| Category | Columns |
|---|---|
| Customer information | `Customer ID`, `Age`, `Gender`, `Location` |
| Product information | `Item Purchased`, `Category`, `Size`, `Color`, `Season` |
| Purchase information | `Purchase Amount (USD)`, `Frequency of Purchases`, `Previous Purchases` |
| Customer experience | `Review Rating`, `Shipping Type` |
| Promotions and subscriptions | `Discount Applied`, `Promo Code Used`, `Subscription Status` |
| Payment information | `Payment Method` |

**Data scope:** The supplied dataset does not contain a transaction date or an explicit online/offline sales-channel field. Therefore, this project does not calculate time-based sales trends or compare online and offline channels.

## 🐍 Python: Data Preparation and EDA

**Notebook:** `Report/Customer_Shopping_Behavior_Analysis.ipynb`

Python and Pandas are used to load, inspect, prepare, and transform the dataset before SQL analysis.

### Data preparation steps

1. **Load the dataset** – read the CSV file into a Pandas DataFrame.
2. **Explore the data** – use `head()`, `info()`, and `describe()` to inspect records, data types, missing values, and descriptive statistics.
3. **Check missing values** – identify 37 missing values in `Review Rating`.
4. **Handle missing ratings** – fill missing review ratings using the median rating within the corresponding product category.
5. **Standardize column names** – convert column names to lowercase snake_case and rename the purchase amount field to `purchase_amount`.
6. **Create age groups** – use `pd.qcut()` to group customer ages into four categories: Young Adult, Adult, Middle-aged, and Senior.
7. **Convert purchase frequency** – map frequency labels to approximate day values for analysis.
8. **Check related promotion fields** – compare `discount_applied` and `promo_code_used`; the notebook drops `promo_code_used` when the fields are identical.
9. **Load the prepared data** – use SQLAlchemy to write the prepared DataFrame to a database table named `customer`.

### Engineered fields

| Field | Description |
|---|---|
| `age_group` | Quantile-based customer age group created using `pd.qcut()`. |
| `purchase_frequency_days` | Numeric representation of the purchase-frequency label. |

Examples of the frequency mapping include Weekly = 7 days, Fortnightly = 14 days, Monthly = 30 days, Every 3 Months = 90 days, and Annually = 365 days. These are mapped values, not intervals calculated from dated transactions.

## 🧮 SQL: Business Questions

**SQL file:** `Report/customer_behavior_sql_queries.sql`

The SQL analysis contains 10 business questions. The queries use aggregations, filtering, subqueries, conditional logic, CTEs, and window functions.

| No. | Business question | Main SQL concepts |
|---:|---|---|
| 1 | What is the total revenue generated by male and female customers? | `SUM()`, `GROUP BY` |
| 2 | Which customers used a discount and still spent at least the average purchase amount? | Subquery, `AVG()`, `WHERE` |
| 3 | Which five products have the highest average review rating? | `AVG()`, `ROUND()`, `ORDER BY`, `LIMIT` |
| 4 | How do average purchase amounts compare between Standard and Express shipping? | `AVG()`, `WHERE`, `GROUP BY` |
| 5 | Do subscribers spend more? Compare customer count, average spend, and total revenue. | `COUNT()`, `AVG()`, `SUM()` |
| 6 | Which five products have the highest percentage of purchases with discounts applied? | `CASE`, conditional aggregation |
| 7 | How many customers belong to New, Returning, and Loyal segments? | CTE, `CASE`, `GROUP BY` |
| 8 | What are the three most purchased products within each category? | CTE, `ROW_NUMBER()`, window function |
| 9 | Among customers with more than five previous purchases, how many are subscribers and non-subscribers? | `WHERE`, `GROUP BY`, `COUNT()` |
| 10 | What is the revenue contribution of each age group? | `SUM()`, `GROUP BY`, `ORDER BY` |

### Customer segmentation logic

The SQL query groups customers according to `previous_purchases`:

| Segment | Rule |
|---|---|
| New | Exactly 1 previous purchase |
| Returning | Between 2 and 10 previous purchases |
| Loyal | More than 10 previous purchases |

This is the segmentation rule used in the supplied SQL file.

### SQL compatibility

The supplied SQL queries are written for PostgreSQL. For example, the product-rating query uses the PostgreSQL-style cast `review_rating::numeric`. Some syntax may need to be changed before running the queries in MySQL or SQL Server.

## 📈 Power BI Dashboard

**Dashboard file:** `Report/customer_behavior_dashboard.pbix`

The Power BI report presents an overview of customer shopping behavior through KPI-style summary cards, charts, and report filters.

The report covers visual comparisons related to:

- Customer count and average purchase amount.
- Average review rating.
- Subscription status.
- Revenue and sales measures by product category.
- Revenue and sales measures by age group.
- Customer groups and purchase characteristics through report filters.

Open the PBIX file in **Power BI Desktop** to inspect the report, interact with the visuals, and review its data model. Data-source settings may need to be configured for the local environment.

## 🔍 Key Findings

The figures below are calculated from the supplied CSV using the original purchase amount field. They describe the records in this dataset and should not be interpreted as forecasts or proof of cause and effect.

### Overall measures

| Measure | Result |
|---|---:|
| Total purchase amount | **$233,081** |
| Average purchase amount | **$59.76** |
| Number of records | **3,900** |
| Missing review ratings before preparation | **37** |

### 1. Purchase amount by gender

| Gender | Total purchase amount | Average purchase amount | Records |
|---|---:|---:|---:|
| Male | $157,890 | $59.54 | 2,652 |
| Female | $75,191 | $60.25 | 1,248 |

Male customers account for the larger total purchase amount because the dataset contains more male records. Female customers have a slightly higher average purchase amount.

### 2. Subscription comparison

| Subscription status | Records | Average purchase amount | Total purchase amount |
|---|---:|---:|---:|
| Yes | 1,053 | $59.49 | $62,645 |
| No | 2,847 | $59.87 | $170,436 |

Subscribers do not have a higher average purchase amount in this dataset. Non-subscribers account for more total purchase amount and represent a larger number of records.

### 3. Average purchase amount by shipping type

| Shipping type | Average purchase amount |
|---|---:|
| Express | $60.48 |
| Standard | $58.46 |

Express-shipping records have a higher average purchase amount than Standard-shipping records. This comparison does not establish that the shipping method causes higher spending.

### 4. Highest average product ratings

| Product | Average review rating |
|---|---:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.79 |

These averages are calculated from the available ratings in the original CSV. The Python preparation process fills missing review ratings using category-level medians.

### 5. Customer segments

Applying the segmentation rules used in the SQL analysis gives the following counts:

| Customer segment | Records |
|---|---:|
| New | 83 |
| Returning | 701 |
| Loyal | 3,116 |

## 💡 Business Recommendations

Based on the questions and patterns examined in the project, the following areas can be considered for further business analysis:

1. **Subscription engagement:** Review the subscription benefits and investigate why subscribers do not have a higher average purchase amount in this dataset.
2. **Customer loyalty:** Study repeat customers and consider suitable loyalty or retention initiatives.
3. **Discount policy:** Compare discount usage across products and investigate whether promotions support the intended business objectives.
4. **Product positioning:** Consider product ratings and purchase frequency together when selecting products for promotion.
5. **Customer-focused marketing:** Compare customer groups by age, gender, product category, and purchase behaviour before planning targeted campaigns.

These recommendations require further business validation. The dataset does not include profit margins, campaign costs, or dated customer transaction histories, so it cannot independently establish campaign profitability or changes in customer behaviour over time.

## ⚙️ How to Run the Project

### 1. Clone or download the repository

```bash
git clone https://github.com/tanishkaparihar67-art/Customer-Shopping-Behavior-Analysis.git
cd Customer-Shopping-Behavior-Analysis
```

### 2. Install Python libraries

Install Python and Jupyter Notebook, then install the libraries used in the notebook:

```bash
pip install pandas sqlalchemy psycopg2-binary jupyter
```

For the optional MySQL connection example:

```bash
pip install pymysql
```

For the optional Microsoft SQL Server connection example:

```bash
pip install pyodbc
```

A compatible Microsoft ODBC Driver is also required when using SQL Server through ODBC.

### 3. Open and run the Python notebook

The notebook is located at `Report/Customer_Shopping_Behavior_Analysis.ipynb`.

The original notebook reads `customer_shopping_behavior.csv` by filename. Update the CSV path according to the notebook kernel's working directory.

If the notebook kernel is running from the repository root, use:

```python
import pandas as pd

df = pd.read_csv("Dataset/customer_shopping_behavior.csv")
```

If the notebook kernel is running from inside the `Report/` folder, use:

```python
import pandas as pd

df = pd.read_csv("../Dataset/customer_shopping_behavior.csv")
```

Run the notebook cells in order to inspect and prepare the data.

### 4. Configure the database

Configure a local database connection using the connection example in the notebook. The notebook includes connection examples for PostgreSQL, MySQL, and Microsoft SQL Server.

Update the database name, username, password, host, and port for your own environment. Do not commit actual passwords, access tokens, or other credentials to the repository. Use environment variables or a local configuration file excluded from version control.

The notebook writes the prepared DataFrame to a table named `customer`. Its `if_exists="replace"` setting replaces an existing table with the same name when that loading cell is run.

### 5. Run the SQL queries

Open `Report/customer_behavior_sql_queries.sql` in a PostgreSQL client after the `customer` table has been created. Run the queries to reproduce the business analysis.

### 6. Open the Power BI dashboard

Open `Report/customer_behavior_dashboard.pbix` using Power BI Desktop. Configure the data source if necessary and refresh the report using your local database or data connection.

### 7. Review the report and presentation

- Business problem: `Report/Business Problem  Document.pdf`
- Analysis report: `Report/Customer Shopping Behavior Analysis.pdf`
- Presentation: `Result/Customer-Shopping-Behavior-Analysis.pptx`

## ⚠️ Project Limitations

- The dataset contains 3,900 records and 18 original columns but has no transaction date.
- There is no explicit online/offline sales-channel field, so channel-based comparisons are not available.
- The original dataset contains 37 missing values in `Review Rating`; the notebook fills them using category-level median ratings.
- A full-row duplicate check reports no duplicate records. The notebook does not contain a separate duplicate-removal stage.
- The documented cleaning process does not include a separate detailed validation of all possible outliers or invalid category values.
- Age groups are created with quantile-based binning, so the resulting age boundaries depend on the dataset.
- Purchase-frequency days are mapped from frequency labels; they are not calculated from dated transactions.
- Purchase amount is used as a revenue-like measure. Product costs, operating costs, and profit margins are not supplied.
- The SQL query file uses PostgreSQL-oriented syntax.
- The Power BI report may require local data-source configuration before it can be refreshed.
- Database credentials must be configured securely for each user's environment.

## 📦 Project Deliverables

| Deliverable | Repository path |
|---|---|
| Workflow image | `Assets/Data Analytics Project Workflow.png` |
| Original dataset | `Dataset/customer_shopping_behavior.csv` |
| Business problem document | `Report/Business Problem  Document.pdf` |
| Analysis report | `Report/Customer Shopping Behavior Analysis.pdf` |
| Python notebook | `Report/Customer_Shopping_Behavior_Analysis.ipynb` |
| SQL queries | `Report/customer_behavior_sql_queries.sql` |
| Power BI dashboard | `Report/customer_behavior_dashboard.pbix` |
| Project presentation | `Result/Customer-Shopping-Behavior-Analysis.pptx` |

---

<p align="center">
  <strong>🛍️ Customer Shopping Behavior Analysis</strong><br>
  <sub>Python · SQL · Power BI · Customer Insights</sub>
</p>
