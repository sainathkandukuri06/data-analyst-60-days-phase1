# Day 53 - Data Cleaning: Final Practical Workflow and Data Quality Improvement

Data Cleaning is an important stage in Data Analytics because raw datasets may contain missing values, duplicate records, inconsistent formats, incorrect data types, and unusual values.

The main objective is to transform raw data into clean, accurate, consistent, and reliable data for further analysis.

## 1. What is a Data Cleaning Workflow?

A Data Cleaning Workflow is a systematic process used to identify, correct, validate, and prepare raw data for analysis.

### Steps in Data Cleaning

1. Collect Raw Data.
2. Inspect the Dataset.
3. Handle Missing Values.
4. Remove Duplicate Records.
5. Standardize Data.
6. Detect and Handle Outliers.
7. Validate Data.
8. Export Clean Data.

## 2. Data Quality Dimensions

Data Quality describes how accurate, complete, consistent, and reliable a dataset is.

| Dimension | Meaning | Example |
|---|---|---|
| Accuracy | Data should be correct | Correct customer age |
| Completeness | Required values should be available | No missing customer ID |
| Consistency | Data should follow common standards | Same date format |
| Validity | Data should follow predefined rules | Age should not be negative |
| Uniqueness | No unwanted duplicate records | Unique Order ID |
| Timeliness | Data should be up to date | Latest sales information |

## 3. Data Profiling

Data Profiling is the process of examining a dataset to understand its structure, quality, and characteristics before cleaning.

It helps identify:

- Total number of rows and columns.
- Missing values.
- Duplicate records.
- Incorrect data types.
- Minimum and maximum values.
- Unusual data patterns.

### Python Example

```python
import pandas as pd

df = pd.read_csv("sales.csv")

# Display first five rows
print(df.head())

# Dataset information
print(df.info())

# Statistical summary
print(df.describe())

# Check missing values
print(df.isnull().sum())

# Check duplicate records
print(df.duplicated().sum())
```

## 4. Data Validation

Data Validation is the process of checking whether data follows predefined rules and requirements.

### Examples

- Age must be greater than zero.
- Salary should not be negative.
- Email should follow a valid format.
- Order ID should be unique.
- Order date should be valid.

### Python Example

```python
# Check invalid ages
invalid_age = df[df["Age"] <= 0]

# Check missing names
missing_names = df[df["Name"].isnull()]

# Check duplicate records
duplicates = df[df.duplicated()]

print(invalid_age)
print(missing_names)
print(duplicates)
```

## 5. Complete Data Cleaning Example

Consider an e-commerce sales dataset.

| Order ID | Customer | City | Sales |
|---|---|---|---:|
| 101 | Rahul | Hyderabad | 5000 |
| 102 | Priya | hyderabad | 7000 |
| 101 | Rahul | Hyderabad | 5000 |
| 103 | Arjun | Chennai | Blank |
| 104 | Sneha | Mumbai | 50000 |

### Problems Identified

1. Duplicate order ID 101.
2. Inconsistent city capitalization.
3. Missing sales value.
4. Potentially unusual sales value of 50000.

### Cleaning Activities

- Identify and remove unwanted duplicate records.
- Standardize city names.
- Investigate missing sales values.
- Investigate unusual sales values.
- Validate the final dataset.

## 6. Tools Used for Data Cleaning

| Tool | Purpose |
|---|---|
| Microsoft Excel | Sorting, filtering, duplicate removal, and data validation |
| Power Query | Data transformation and repeatable cleaning |
| Python (Pandas) | Automated data cleaning and data manipulation |
| SQL | Identifying missing values, duplicates, and invalid records |

## 7. Key Learnings

Today, I learned:

- Complete Data Cleaning Workflow.
- Importance of Data Quality.
- Six Dimensions of Data Quality.
- Introduction to Data Profiling.
- Data Validation techniques.
- Identifying missing values.
- Detecting duplicate records.
- Standardizing inconsistent data.
- Identifying potential outliers.
- Preparing clean datasets for analysis.

## 8. Practical Exercises

1. Create a sample sales dataset with 15 records.
2. Identify missing values.
3. Find duplicate records.
4. Standardize inconsistent text values.
5. Identify incorrect data types.
6. Detect potential outliers.
7. Validate the cleaned dataset.
8. Export the final dataset as a CSV file.

## 9. Interview Questions

1. What is a Data Cleaning Workflow?
2. What is Data Quality?
3. Explain the six dimensions of Data Quality.
4. What is Data Profiling?
5. What is Data Validation?
6. Why is Data Cleaning important?
7. Which tools are used for Data Cleaning?
8. What are the major steps involved in cleaning a dataset?
