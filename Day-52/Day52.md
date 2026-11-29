# Day 52 - Outlier Detection and Handling in Data Cleaning

An outlier is a data value that is significantly different from other observations in a dataset.

Outlier detection helps Data Analysts identify unusual values, investigate possible errors, and improve data quality before performing analysis.

## 1. What is an Outlier?

An outlier is an unusually high or low value compared to the general pattern of a dataset.

**Example:**

Employee Salaries:

| Employee | Salary |
|---|---:|
| Rahul | 25000 |
| Priya | 28000 |
| Arjun | 30000 |
| Sneha | 32000 |
| Kiran | 35000 |
| Ravi | 500000 |

Here, ₹500000 is significantly higher than the other salaries and may be an outlier.

**Important:** An outlier is not always an error. It may represent a genuine observation.

## 2. Types of Outliers

### A. Global Outlier
A value that is significantly different from most observations in the entire dataset.

Example: Product prices are normally between ₹500 and ₹2000, but one product costs ₹100000.

### B. Contextual Outlier
A value that is unusual in a particular context.

Example: A temperature of 35°C may be normal in summer but unusual in winter.

### C. Collective Outlier
A group of values that becomes unusual when analyzed together.

Example: A customer usually makes one transaction per day but suddenly makes 100 transactions within five minutes.

## 3. Methods to Detect Outliers

### A. Interquartile Range (IQR)

IQR is a statistical method used to identify potential outliers.

**Formula:**

IQR = Q3 - Q1

Where:
- Q1 = First Quartile (25%)
- Q3 = Third Quartile (75%)

Lower Boundary:

Lower = Q1 - (1.5 × IQR)

Upper Boundary:

Upper = Q3 + (1.5 × IQR)

Values outside these boundaries are considered potential outliers.

### B. Z-Score Method

Z-score measures how far a value is from the mean in terms of standard deviations.

**Formula:**

Z = (X - Mean) / Standard Deviation

A common rule is that values with an absolute Z-score greater than 3 may be potential outliers.

### C. Box Plot Method

A box plot is a graphical method used to understand data distribution and identify potential outliers.

It displays:
- Minimum value
- First Quartile (Q1)
- Median
- Third Quartile (Q3)
- Maximum value
- Potential outliers

## 4. Techniques to Handle Outliers

| Technique | Description |
|---|---|
| Removal | Remove values confirmed to be incorrect, when justified |
| Replacement | Correct values using verified information |
| Capping | Limit extreme values to selected boundaries |
| Transformation | Apply mathematical transformations to reduce skewness |
| Retention | Keep genuine unusual observations |

**Note:** Always investigate an outlier before removing or modifying it.

## 5. Tools Used for Outlier Detection

| Tool | Usage |
|---|---|
| Microsoft Excel | Sorting, filtering, conditional formatting, and box plots |
| Power Query | Identifying and filtering unusual values |
| Python (Pandas) | Statistical calculations and outlier detection |
| SQL | Finding unusual values using aggregate functions and conditions |

## 6. Practical Python Example

```python
import pandas as pd

data = {
    "Salary": [25000, 28000, 30000, 32000, 35000, 500000]
}

df = pd.DataFrame(data)

Q1 = df["Salary"].quantile(0.25)
Q3 = df["Salary"].quantile(0.75)

IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

outliers = df[
    (df["Salary"] < lower) |
    (df["Salary"] > upper)
]

print("Potential Outliers:")
print(outliers)
```

**Explanation:**
- Import the Pandas library.
- Create a salary dataset.
- Calculate Q1 and Q3.
- Calculate the IQR.
- Find the lower and upper boundaries.
- Identify values outside the boundaries.

## 7. Practical Exercise

Consider the following sales dataset:

| Order ID | Sales |
|---|---:|
| 101 | 500 |
| 102 | 600 |
| 103 | 700 |
| 104 | 800 |
| 105 | 900 |
| 106 | 50000 |

Tasks:
1. Identify potential outliers.
2. Calculate Q1 and Q3.
3. Calculate the IQR.
4. Calculate lower and upper boundaries.
5. Investigate unusual values.
6. Decide whether to retain, correct, or remove outliers.

## 8. Key Learnings

Today, I learned:

- Introduction to Outlier Detection.
- Meaning and importance of outliers.
- Types of outliers.
- Interquartile Range (IQR).
- Z-Score Method.
- Box Plot Method.
- Techniques for handling outliers.
- Using Python Pandas for outlier detection.
- Importance of investigating unusual values before modifying data.

## 9. Interview Questions

1. What is an outlier?
2. What are the different types of outliers?
3. What is IQR?
4. How do you calculate IQR?
5. What is the Z-score method?
6. What is a box plot?
7. How can you handle outliers?
8. Should all outliers be removed from a dataset?

