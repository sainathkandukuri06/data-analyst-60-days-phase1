# Day 54 - Introduction to Exploratory Data Analysis (EDA)

Exploratory Data Analysis is the process of examining, analyzing, and visualizing datasets to understand their structure, patterns, trends, relationships, and unusual values.

The main objective of EDA is to understand the data and discover useful insights before performing advanced analysis or creating dashboards.

## 1. What is Exploratory Data Analysis?

EDA is the process of exploring a dataset using statistical methods and visualizations to understand its characteristics.

### Example

An e-commerce company provides a sales dataset.

A Data Analyst uses EDA to answer:

- Which product generates the highest revenue?
- Which city has the highest sales?
- Which month has the most orders?
- What is the average order value?
- Are sales increasing or decreasing?

## 2. Importance of EDA

EDA is important because:

1. **Understand Data:** Helps understand rows, columns, and data types.
2. **Find Patterns:** Identifies repeated patterns in datasets.
3. **Discover Trends:** Helps understand changes over time.
4. **Identify Outliers:** Detects unusual values.
5. **Find Relationships:** Understands connections between variables.
6. **Business Decisions:** Helps generate meaningful business insights.

## 3. Types of Exploratory Data Analysis

### A. Univariate Analysis

Univariate Analysis examines one variable at a time.

Example: Analyzing employee salaries.

| Employee | Salary |
|---|---:|
| Rahul | 25000 |
| Priya | 30000 |
| Arjun | 35000 |
| Sneha | 40000 |

Questions:
- What is the average salary?
- What is the maximum salary?
- What is the minimum salary?

Common techniques:
- Mean
- Median
- Mode
- Frequency Distribution
- Histogram

### B. Bivariate Analysis

Bivariate Analysis examines the relationship between two variables.

Example: Advertising Expenses and Sales.

| Advertising | Sales |
|---:|---:|
| 1000 | 5000 |
| 2000 | 8000 |
| 3000 | 12000 |
| 4000 | 16000 |

Questions:
- Does advertising spending relate to sales?
- Do sales increase when advertising expenses increase?

Common techniques:
- Scatter Plot
- Correlation
- Cross-tabulation

### C. Multivariate Analysis

Multivariate Analysis examines three or more variables together.

Example:

Studying the relationship between:
- Advertising Expenses
- Product Price
- Discount
- Sales Revenue

It helps understand how multiple factors relate to business performance.

### D. Time Series Analysis

Time Series Analysis examines data collected over time.

Example: Monthly Sales.

| Month | Sales |
|---|---:|
| January | 10000 |
| February | 12000 |
| March | 15000 |
| April | 18000 |

Questions:
- Are sales increasing?
- Which month has the highest sales?
- Is there a seasonal pattern?

Common techniques:
- Line Charts
- Trend Analysis
- Moving Averages

## 4. Descriptive Statistics in EDA

Descriptive Statistics help summarize and understand numerical data.

| Concept | Meaning |
|---|---|
| Mean | Average value |
| Median | Middle value |
| Mode | Most frequently occurring value |
| Minimum | Smallest value |
| Maximum | Largest value |
| Range | Maximum minus Minimum |
| Standard Deviation | Measures data spread |
| Variance | Measures squared deviations from the mean |

### Example

Sales Values: 100, 200, 300, 400, 500.

Mean:

Mean = (100 + 200 + 300 + 400 + 500) / 5

Mean = 300

The average sales value is 300.

## 5. Data Visualization Techniques in EDA

Data Visualization helps represent information graphically and makes patterns easier to understand.

| Visualization | Purpose |
|---|---|
| Histogram | Shows frequency distribution |
| Box Plot | Shows data spread and potential outliers |
| Scatter Plot | Shows relationships between two numerical variables |
| Line Chart | Shows trends over time |
| Bar Chart | Compares different categories |

## 6. Performing EDA Using Python (Pandas)

Python Pandas is widely used for Exploratory Data Analysis.

### Python Example

```python
import pandas as pd

# Load dataset
df = pd.read_csv("sales.csv")

# Display first five rows
print(df.head())

# Display last five rows
print(df.tail())

# Dataset structure
print(df.info())

# Statistical summary
print(df.describe())

# Number of rows and columns
print(df.shape)

# Check missing values
print(df.isnull().sum())

# Check duplicate records
print(df.duplicated().sum())

# Calculate average sales
print(df["Sales"].mean())

# Calculate total sales
print(df["Sales"].sum())
```

### Explanation

- `head()` displays the first five records.
- `tail()` displays the last five records.
- `info()` displays dataset structure and data types.
- `describe()` provides statistical information.
- `shape` returns the number of rows and columns.
- `isnull().sum()` identifies missing values.
- `duplicated().sum()` counts duplicate records.
- `mean()` calculates the average.
- `sum()` calculates the total.

## 7. Practical Business Example

Consider an e-commerce sales dataset.

| Order ID | Product | City | Sales |
|---|---|---|---:|
| 101 | Laptop | Hyderabad | 50000 |
| 102 | Mobile | Chennai | 20000 |
| 103 | Laptop | Mumbai | 45000 |
| 104 | Tablet | Hyderabad | 15000 |
| 105 | Mobile | Chennai | 25000 |

### EDA Tasks

1. Calculate total sales.
2. Find the highest-selling product.
3. Identify the city with the highest revenue.
4. Calculate average sales.
5. Compare product sales.
6. Analyze sales patterns using charts.

**Business Objective:** Help management understand sales performance and make better business decisions.

## 8. Key Learnings

Today, I learned:

- Introduction to Exploratory Data Analysis.
- Importance of EDA in Data Analytics.
- Univariate Analysis.
- Bivariate Analysis.
- Multivariate Analysis.
- Time Series Analysis.
- Descriptive Statistics.
- Data Visualization Techniques.
- Introduction to Python Pandas for EDA.
- Understanding business questions through data exploration.

## 9. Interview Questions

1. What is Exploratory Data Analysis?
2. Why is EDA important in Data Analytics?
3. What is the difference between Univariate and Bivariate Analysis?
4. What is Multivariate Analysis?
5. What is Time Series Analysis?
6. What is Descriptive Statistics?
7. What is the purpose of a Histogram?
8. What is the difference between a Bar Chart and a Histogram?
9. Which Python library is commonly used for EDA?
10. What is the difference between Data Cleaning and EDA?

