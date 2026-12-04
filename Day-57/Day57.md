# Day 57 – Advanced Data Visualization and Data Storytelling

Advanced Data Visualization helps Data Analysts understand complex datasets using different charts and visualization techniques.

Data Storytelling is the process of converting raw data and visual insights into meaningful explanations that help businesses make better decisions.

#  Learning Objectives

- Understand advanced data visualization techniques.
- Learn Heatmaps, Pair Plots, and Count Plots.
- Create multiple charts using Subplots.
- Understand Data Storytelling.
- Learn dashboard design principles.
- Understand Key Performance Indicators (KPIs).
- Communicate business insights using data.

## 1. Advanced Data Visualization

Advanced Data Visualization means representing data using different charts and techniques to identify patterns, trends, distributions, and relationships.

### A. Heatmap

A Heatmap represents numerical values using different colors.

**Purpose:**
- Identify relationships between numerical variables.
- Understand correlation between columns.
- Find patterns in large datasets.

**Python Example:**

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.heatmap(
    df.corr(numeric_only=True),
    annot=True,
    cmap="coolwarm"
)

plt.title("Correlation Heatmap")
plt.show()
```

**Business Example:** Analyzing the relationship between sales, profit, discount, and quantity.

### B. Pair Plot

A Pair Plot displays relationships between multiple numerical variables using scatter plots and distributions.

**Purpose:**
- Compare multiple numerical variables.
- Identify possible relationships.
- Understand data distributions.

**Python Example:**

```python
sns.pairplot(df)
plt.show()
```

**Business Example:** Understanding relationships between product sales, profit, quantity, and discount.

### C. Count Plot

A Count Plot displays the number of observations in each category.

**Purpose:**
- Count categorical values.
- Compare category frequencies.
- Understand category distribution.

**Python Example:**

```python
sns.countplot(data=df, x="Category")

plt.title("Product Category Count")
plt.xlabel("Category")
plt.ylabel("Count")
plt.show()
```

**Business Example:** Finding how many orders belong to each product category.

### D. Subplots

Subplots allow us to display multiple charts in a single figure.

**Purpose:**
- Compare multiple visualizations.
- Save dashboard space.
- Understand different metrics together.

**Python Example:**

```python
fig, axes = plt.subplots(1, 2, figsize=(12, 4))

axes[0].plot(df["Month"], df["Sales"])
axes[0].set_title("Monthly Sales")

axes[1].bar(df["Month"], df["Profit"])
axes[1].set_title("Monthly Profit")

plt.tight_layout()
plt.show()
```

**Business Example:** Comparing monthly sales and profit in one view.

## 2. What is Data Storytelling?

Data Storytelling is the process of communicating insights using data, visualizations, and a meaningful explanation.

It combines three important elements:

| Element | Meaning |
|---|---|
| Data | Actual numbers and information |
| Visualization | Charts and graphs representing data |
| Narrative | Explanation of what the data means |

### Example

A company generated ₹50,000 in sales during January and ₹80,000 during February.

**Data:** Sales increased from ₹50,000 to ₹80,000.

**Visualization:** A line chart shows the increasing sales trend.

**Narrative:** Sales increased by 60% in February compared with January, indicating improved sales performance.

### Why is Data Storytelling Important?

1. Makes data easier to understand.
2. Communicates insights clearly.
3. Helps management understand business performance.
4. Supports better decision-making.
5. Converts complex analysis into actionable information.

## 3. Dashboard Design Principles

A Dashboard is a visual display of important business information and performance metrics in one place.

### Important Dashboard Design Principles

| Principle | Explanation |
|---|---|
| Clarity | Make information easy to understand. |
| Consistency | Use consistent fonts, colors, and formats. |
| Simplicity | Avoid unnecessary charts and information. |
| Relevance | Display only useful business metrics. |
| Visual Hierarchy | Show the most important information first. |
| Accuracy | Ensure charts represent correct data. |

### Example of a Sales Dashboard

A sales dashboard may contain:

- Total Sales
- Total Profit
- Total Orders
- Average Order Value
- Monthly Sales Trend
- Category-wise Sales
- Region-wise Performance

## 4. What are KPIs?

KPI stands for **Key Performance Indicator**.

A KPI is a measurable value used to evaluate how effectively a business achieves its objectives.

### Common Business KPIs

| KPI | Meaning |
|---|---|
| Total Sales | Total revenue generated |
| Total Profit | Revenue remaining after costs |
| Profit Margin | Percentage of sales retained as profit |
| Order Count | Total number of orders |
| Average Order Value | Average revenue generated per order |
| Customer Retention Rate | Percentage of customers retained over a period |

### Important KPI Formulas

**1. Total Sales**

```python
total_sales = df["Sales"].sum()
```

**2. Total Profit**

```python
total_profit = df["Profit"].sum()
```

**3. Profit Margin**

\[
\text{Profit Margin} =
\frac{\text{Total Profit}}{\text{Total Sales}}\times100
\]

**4. Average Order Value**

\[
\text{AOV} =
\frac{\text{Total Revenue}}{\text{Number of Orders}}
\]

## 5. Communicating Business Insights

A Data Analyst should explain the meaning of the results instead of simply displaying charts.

Important questions to answer:

1. What happened?
2. Why might it have happened?
3. What is the business impact?
4. What action should the business consider?

### Business Scenario

A retail company observes the following situation:

- Sales increased by 20%.
- Profit decreased by 5%.
- Discounts increased significantly.

**Possible Insight:** Although sales increased, higher discounts may have reduced profit margins.

**Possible Business Recommendation:** Review discount strategies and identify products with low profit margins.

Note: This is a possible explanation, not proof of causation. Further analysis is needed.

## 6. Complete Python Example

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Sample dataset
data = {
    "Month": ["Jan", "Feb", "Mar", "Apr", "May"],
    "Sales": [50000, 60000, 55000, 75000, 80000],
    "Profit": [10000, 12000, 9000, 15000, 18000],
    "Category": ["Electronics", "Clothing", "Electronics",
                 "Furniture", "Clothing"]
}

df = pd.DataFrame(data)

# Display data
print(df)

# Calculate KPIs
total_sales = df["Sales"].sum()
total_profit = df["Profit"].sum()

profit_margin = (total_profit / total_sales) * 100

print("Total Sales:", total_sales)
print("Total Profit:", total_profit)
print("Profit Margin:", round(profit_margin, 2), "%")

# Heatmap
sns.heatmap(
    df[["Sales", "Profit"]].corr(),
    annot=True,
    cmap="coolwarm"
)
plt.title("Sales and Profit Correlation")
plt.show()

# Count Plot
sns.countplot(data=df, x="Category")
plt.title("Category Count")
plt.show()

# Subplots
fig, axes = plt.subplots(1, 2, figsize=(12, 4))

axes[0].plot(df["Month"], df["Sales"], marker="o")
axes[0].set_title("Monthly Sales")

axes[1].bar(df["Month"], df["Profit"])
axes[1].set_title("Monthly Profit")

plt.tight_layout()
plt.show()
```

## 7. Key Learnings

- Learned advanced visualization techniques.
- Practiced Heatmaps, Pair Plots, and Count Plots.
- Understood how to create multiple charts using Subplots.
- Learned the fundamentals of Data Storytelling.
- Understood dashboard design principles.
- Learned about KPIs and business performance measurement.
- Practiced communicating insights and business recommendations.

## 8. Interview Questions

1. What is Advanced Data Visualization?
2. What is a Heatmap?
3. What is a Pair Plot?
4. What is a Count Plot?
5. What are Subplots in Matplotlib?
6. What is Data Storytelling?
7. What are the three elements of Data Storytelling?
8. What is a Dashboard?
9. What are the important principles of dashboard design?
10. What is a KPI?
11. What is Profit Margin?
12. How does Data Storytelling help business decision-making?

