# Day 56 – Data Visualization and EDA Using Python

Data visualization is the process of representing data through charts and graphs. It helps Data Analysts understand large datasets, identify patterns, compare values, and communicate insights effectively.

# Learning Objectives

- Understand the meaning and importance of data visualization.
- Learn Python visualization libraries.
- Understand different types of charts.
- Create charts using Matplotlib and Seaborn.
- Perform visual Exploratory Data Analysis (EDA).
- Identify trends, patterns, distributions, and potential outliers.

## 1. What is Data Visualization?

Data Visualization is the graphical representation of information using charts, graphs, and plots.

**Example:**

A company wants to understand its monthly sales performance. Instead of examining a large table, a Data Analyst can create a line chart to identify whether sales are increasing or decreasing.

### Importance of Data Visualization

1. Makes complex data easier to understand.
2. Identifies trends and patterns.
3. Helps compare different categories.
4. Highlights unusual values and potential outliers.
5. Supports data-driven business decisions.
6. Communicates insights effectively.

## 2. Python Libraries for Data Visualization

| Library | Purpose |
|---|---|
| Matplotlib | Creates basic charts and graphs. |
| Seaborn | Creates statistical and attractive visualizations. |
| Pandas | Provides simple plotting directly from DataFrames. |

### Installing Libraries

```bash
pip install pandas matplotlib seaborn
```

### Importing Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

## 3. Types of Data Visualization

### A. Line Chart

A line chart displays changes and trends over time.

**Example:** Monthly sales performance.

```python
plt.plot(
    df["Month"],
    df["Sales"],
    marker="o"
)

plt.title("Monthly Sales Trend")
plt.xlabel("Month")
plt.ylabel("Sales")
plt.show()
```

**Business use:** Understanding monthly revenue growth or decline.

### B. Bar Chart

A bar chart compares values across different categories.

**Example:** Sales by product.

```python
sns.barplot(
    data=df,
    x="Month",
    y="Sales"
)

plt.title("Monthly Sales Comparison")
plt.show()
```

**Business use:** Comparing product sales, department performance, or regional revenue.

### C. Histogram

A histogram displays the frequency distribution of numerical data.

```python
plt.hist(df["Sales"], bins=5)

plt.title("Sales Distribution")
plt.xlabel("Sales")
plt.ylabel("Frequency")
plt.show()
```

**Business use:** Understanding customer age, salary, or sales distributions.

### D. Box Plot

A box plot displays the median, quartiles, spread, and potential outliers.

```python
sns.boxplot(x=df["Sales"])

plt.title("Sales Distribution Using Box Plot")
plt.show()
```

**Business use:** Identifying unusual salary values or unusually high and low sales.

### E. Scatter Plot

A scatter plot shows the relationship between two numerical variables.

```python
sns.scatterplot(
    data=df,
    x="Advertising",
    y="Sales"
)

plt.title("Advertising vs Sales")
plt.show()
```

**Business use:** Exploring whether increased advertising expenditure is associated with increased sales.

### F. Pie Chart

A pie chart displays how categories contribute to a whole.

```python
plt.pie(
    [40, 30, 20, 10],
    labels=["Product A", "Product B", "Product C", "Product D"],
    autopct="%1.1f%%"
)

plt.title("Product Sales Distribution")
plt.show()
```

**Business use:** Showing the percentage contribution of different product categories.

## 4. Complete Python Example

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Create sample dataset
data = {
    "Month": ["Jan", "Feb", "Mar", "Apr", "May"],
    "Sales": [10000, 15000, 12000, 18000, 22000],
    "Advertising": [1000, 1500, 1200, 2000, 2500]
}

df = pd.DataFrame(data)

# Display dataset
print(df)

# Descriptive statistics
print(df.describe())

# Line chart
plt.plot(df["Month"], df["Sales"], marker="o")
plt.title("Monthly Sales Trend")
plt.xlabel("Month")
plt.ylabel("Sales")
plt.show()

# Bar chart
sns.barplot(data=df, x="Month", y="Sales")
plt.title("Monthly Sales Comparison")
plt.show()

# Histogram
plt.hist(df["Sales"], bins=5)
plt.title("Sales Distribution")
plt.show()

# Box plot
sns.boxplot(x=df["Sales"])
plt.title("Sales Box Plot")
plt.show()

# Scatter plot
sns.scatterplot(data=df, x="Advertising", y="Sales")
plt.title("Advertising vs Sales")
plt.show()
```

## 5. What is Exploratory Data Analysis (EDA)?

Exploratory Data Analysis is the process of examining and understanding a dataset before building reports, models, or making business decisions.

EDA helps answer questions such as:

- What is happening in the dataset?
- Which category performs best?
- Are there missing or unusual values?
- Are there relationships between variables?
- What trends can we identify?

### EDA Using Visualization

| Analysis | Visualization | Purpose |
|---|---|---|
| Trend Analysis | Line Chart | Identify changes over time |
| Category Comparison | Bar Chart | Compare category values |
| Distribution Analysis | Histogram | Understand numerical distribution |
| Outlier Detection | Box Plot | Identify potential outliers |
| Relationship Analysis | Scatter Plot | Explore relationships |
| Composition Analysis | Pie Chart | Understand category proportions |

## 6. Important Points to Remember

- Select a chart based on the question you want to answer.
- Always provide a meaningful chart title.
- Label the X-axis and Y-axis.
- Avoid unnecessary colors and decorations.
- Do not use a pie chart for too many categories.
- Remember that correlation does not necessarily mean causation.
- Check the data before interpreting a chart.
- A chart should communicate an insight, not just display numbers.

## 7. Business Scenario

**Scenario: Monthly Sales Analysis**

A retail company wants to understand its sales performance.

A Data Analyst can:

1. Use a line chart to identify sales trends.
2. Use a bar chart to compare monthly sales.
3. Use a histogram to understand sales distribution.
4. Use a box plot to identify potential unusual sales values.
5. Use a scatter plot to explore the relationship between advertising expenditure and sales.

**Business Insight:** Visualizations help management understand performance and identify areas that may need improvement.

## 8. Key Learnings

- Learned the fundamentals of data visualization.
- Understood Matplotlib, Seaborn, and Pandas plotting.
- Practiced six common visualization types.
- Learned how to perform visual EDA.
- Understood how charts support business decisions.

## 9. Interview Questions

1. What is Data Visualization?
2. Why is Data Visualization important for Data Analysts?
3. What is the difference between Matplotlib and Seaborn?
4. When should we use a line chart?
5. What is the difference between a bar chart and a histogram?
6. What is a box plot used for?
7. What is a scatter plot?
8. What is Exploratory Data Analysis?
9. How can visualization help identify outliers?
10. Why should we choose the correct chart for a dataset?
