# Day 55 - EDA Using Descriptive Statistics and Data Analysis

Descriptive Statistics is the process of summarizing and understanding the main characteristics of a dataset using numerical calculations.

It helps Data Analysts understand data distribution, central values, variations, and overall patterns.

## 1. What is Descriptive Statistics?

Descriptive Statistics helps summarize a dataset using statistical measures.

### Example

Daily Sales:

10000, 15000, 20000, 25000, 30000

Using descriptive statistics, we can calculate:

- Average Sales
- Median Sales
- Mode
- Minimum Sales
- Maximum Sales
- Standard Deviation
- Variance

## 2. Measures of Central Tendency

Measures of Central Tendency identify the center or typical value of a dataset.

### A. Mean (Average)

Mean is the sum of all values divided by the total number of observations.

**Formula:**

Mean = Sum of all values / Number of values

Example:

100, 200, 300, 400, 500

Mean = (100 + 200 + 300 + 400 + 500) / 5

Mean = 300

### B. Median

Median is the middle value when data is arranged in ascending or descending order.

Example:

10, 20, 30, 40, 50

Median = 30

For an even number of observations:

10, 20, 30, 40

Median = (20 + 30) / 2 = 25

### C. Mode

Mode is the value that occurs most frequently in a dataset.

Example:

10, 20, 20, 30, 40

Mode = 20

## 3. Measures of Dispersion

Measures of Dispersion explain how spread out the data values are.

### A. Range

Range is the difference between the maximum and minimum values.

**Formula:**

Range = Maximum - Minimum

Example:

10, 20, 30, 40, 50

Range = 50 - 10 = 40

### B. Variance

Variance measures how far data values are spread around the mean using squared differences.

**Population Variance Formula:**

Variance = Sum of (X - Mean)² / N

A higher variance indicates greater data spread.

### C. Standard Deviation

Standard Deviation measures the typical spread of values around the mean.

**Formula:**

Standard Deviation = Square Root of Variance

- Low Standard Deviation: Values are closer to the mean.
- High Standard Deviation: Values are more spread out.

### D. Interquartile Range (IQR)

IQR measures the spread of the middle 50% of the dataset.

**Formula:**

IQR = Q3 - Q1

IQR is also useful for identifying potential outliers.

## 4. Measures of Position

Measures of Position help identify where a particular value stands within a dataset.

### A. Quartiles

Quartiles divide sorted data into four parts.

- Q1: First Quartile (25%)
- Q2: Second Quartile (50%)
- Q3: Third Quartile (75%)

### B. Percentiles

Percentiles divide sorted data into 100 parts.

Example:

A student scoring at the 90th percentile performs at or above approximately 90% of the comparison group.

## 5. Descriptive Statistics Using Python (Pandas)

Python Pandas provides built-in functions to calculate descriptive statistics.

### Python Example

```python
import pandas as pd

data = {
    "Sales": [100, 200, 300, 400, 500]
}

df = pd.DataFrame(data)

# Mean
print("Mean:", df["Sales"].mean())

# Median
print("Median:", df["Sales"].median())

# Mode
print("Mode:", df["Sales"].mode())

# Minimum
print("Minimum:", df["Sales"].min())

# Maximum
print("Maximum:", df["Sales"].max())

# Range
print("Range:", df["Sales"].max() - df["Sales"].min())

# Variance
print("Variance:", df["Sales"].var())

# Standard Deviation
print("Standard Deviation:", df["Sales"].std())

# Statistical Summary
print(df.describe())
```

### Important Pandas Functions

| Function | Purpose |
|---|---|
| mean() | Calculates average |
| median() | Calculates middle value |
| mode() | Finds most frequent value |
| min() | Finds minimum value |
| max() | Finds maximum value |
| var() | Calculates sample variance |
| std() | Calculates sample standard deviation |
| describe() | Provides statistical summary |
| quantile() | Calculates specified quantiles |

**Note:** Pandas `var()` and `std()` calculate sample variance and sample standard deviation by default.

## 6. Business Example - Sales Performance Analysis

Consider an e-commerce company's monthly sales dataset.

| Month | Sales |
|---|---:|
| January | 10000 |
| February | 15000 |
| March | 12000 |
| April | 20000 |
| May | 25000 |
| June | 30000 |

### Analysis Tasks

1. Calculate average monthly sales.
2. Find the highest sales value.
3. Find the lowest sales value.
4. Calculate median sales.
5. Calculate the sales range.
6. Understand sales variation.
7. Explain business performance using statistical results.

**Business Objective:** Help management understand sales performance, average revenue, and variations in monthly sales.

## 7. Key Learnings

Today, I learned:

- Introduction to Descriptive Statistics.
- Measures of Central Tendency.
- Mean, Median, and Mode.
- Measures of Dispersion.
- Range, Variance, and Standard Deviation.
- Interquartile Range (IQR).
- Quartiles and Percentiles.
- Descriptive Statistics using Python Pandas.
- Applying statistics to business sales analysis.

## 8. Interview Questions

1. What is Descriptive Statistics?
2. What is the difference between Mean, Median, and Mode?
3. What is Range?
4. What is Variance?
5. What is Standard Deviation?
6. What is IQR?
7. What are Quartiles?
8. What are Percentiles?
9. Which Python functions are used for descriptive statistics?
10. What is the difference between Population and Sample Variance?