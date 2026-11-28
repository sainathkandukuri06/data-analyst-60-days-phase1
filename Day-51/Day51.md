# Day 51 - Data Cleaning: Data Validation & Data Quality Checks

Data Validation is the process of checking whether data follows predefined rules and conditions. Data Quality Checks help ensure that datasets are accurate, complete, consistent, valid, and reliable.

Before performing data analysis, a Data Analyst must verify that the dataset contains correct and meaningful information.

## 1. What is Data Validation?

Data Validation is the process of checking whether data meets specific rules, conditions, and requirements.

It helps prevent incorrect, incomplete, and invalid information from affecting analysis.

**Example:**

Consider an employee dataset:

| Employee | Age | Salary |
|---|---:|---:|
| Ravi | 25 | 25000 |
| Suresh | 30 | 35000 |
| Priya | -5 | 30000 |
| Kumar | 150 | 40000 |

Problems:
- Priya's age is invalid.
- Kumar's age is outside the expected range.

A Data Analyst must identify these records and investigate them.

## 2. Types of Data Validation

### A. Range Validation

Range Validation checks whether numerical values fall within an acceptable range.

**Examples:**
- Age must be between 18 and 60.
- Marks must be between 0 and 100.
- Salary must be greater than zero.

**Purpose:** Prevents values outside the allowed range.

### B. Data Type Validation

Data Type Validation checks whether each column contains the correct type of information.

| Column | Expected Data Type |
|---|---|
| Employee ID | Whole Number |
| Employee Name | Text |
| Salary | Decimal Number |
| Joining Date | Date |

**Purpose:** Prevents errors during calculations and analysis.

### C. Uniqueness Validation

Uniqueness Validation checks whether values that must be unique contain unwanted duplicates.

**Example:**

| Employee ID | Name |
|---|---|
| 101 | Ravi |
| 102 | Suresh |
| 101 | Kumar |

Employee ID 101 appears twice.

If Employee ID is intended to be unique, this is a data-quality problem that needs investigation.

**Purpose:** Prevents duplicate records from affecting analysis.

### D. Format Validation

Format Validation checks whether information follows the required format.

**Examples:**
- Email: name@example.com
- Phone Number: 10 digits for the applicable Indian phone-number format.
- Date: YYYY-MM-DD

**Purpose:** Maintains consistent data formats.

### E. Completeness Validation

Completeness Validation checks whether all required fields contain information.

**Example:**

| Employee | Email | Salary |
|---|---|---:|
| Ravi | ravi@gmail.com | 25000 |
| Suresh | | 30000 |

Suresh's email is missing.

**Purpose:** Identifies missing information in important columns.

## 3. What is Data Quality?

Data Quality refers to how accurate, complete, consistent, valid, and reliable a dataset is.

### Six Important Dimensions of Data Quality

| Dimension | Description |
|---|---|
| Accuracy | Data represents correct information. |
| Completeness | Required information is available. |
| Consistency | Data follows the same standards. |
| Validity | Data follows predefined rules. |
| Uniqueness | Unwanted duplicate records are avoided. |
| Timeliness | Data is updated and available when needed. |

These dimensions help Data Analysts evaluate whether a dataset is suitable for analysis.

## 4. Data Validation in Excel

Microsoft Excel provides a Data Validation feature to restrict the type of information entered into cells.

### Steps:

1. Select the required cells.
2. Open the Data tab.
3. Click Data Validation.
4. Select the validation criteria.
5. Set the required conditions.
6. Click OK.

**Example:**

To allow only ages between 18 and 60:

- Allow: Whole Number
- Data: Between
- Minimum: 18
- Maximum: 60

Excel will restrict values outside the selected range.

### Common Excel Data Validation Options

| Option | Purpose |
|---|---|
| Whole Number | Allows integer values. |
| Decimal | Allows decimal values. |
| List | Creates a dropdown list. |
| Date | Restricts date entries. |
| Time | Restricts time entries. |
| Text Length | Restricts the number of characters. |
| Custom | Allows formula-based validation. |

## 5. Data Validation Using SQL

SQL can identify invalid records using conditions and aggregate functions.

### A. Find Invalid Ages

```sql
SELECT *
FROM Employees
WHERE Age < 18 OR Age > 60;
```

This query identifies employees whose ages fall outside the specified range.

### B. Find Duplicate Employee IDs

```sql
SELECT EmployeeID, COUNT(*)
FROM Employees
GROUP BY EmployeeID
HAVING COUNT(*) > 1;
```

This query identifies employee IDs appearing more than once.

### C. Find Missing Salaries

```sql
SELECT *
FROM Employees
WHERE Salary IS NULL;
```

This query identifies records with missing salary values.

### D. Find Invalid Salaries

```sql
SELECT *
FROM Employees
WHERE Salary <= 0;
```

This query identifies zero or negative salaries that may violate business rules.

## 6. Data Validation Using Python Pandas

Python Pandas provides useful functions for identifying data-quality problems.

### A. Check Missing Values

```python
df.isnull().sum()
```

Displays the number of missing values in each column.

### B. Check Duplicate Records

```python
df.duplicated().sum()
```

Returns the number of duplicate rows.

### C. Check Data Types

```python
df.dtypes
```

Displays the data type of each column.

### D. Find Invalid Ages

```python
df[(df["Age"] < 18) | (df["Age"] > 60)]
```

Identifies records with ages outside the specified range.

### E. Check Unique Employee IDs

```python
df["EmployeeID"].is_unique
```

Returns True if all employee IDs are unique, otherwise False.

### F. Display Dataset Information

```python
df.info()
```

Displays column names, non-null counts, and data types.

## 7. What is a Data Quality Check?

A Data Quality Check is a systematic process of verifying whether a dataset meets the required quality standards.

**Example:**

Before creating an employee dashboard, a Data Analyst should check:

1. Are employee IDs unique?
2. Are required employee details available?
3. Are employee ages valid?
4. Are salary values correct?
5. Are dates formatted properly?
6. Are department names consistent?
7. Is the dataset updated?

These checks help prevent incorrect information from entering reports and dashboards.

## 8. Difference Between Data Cleaning and Data Validation

| Data Cleaning | Data Validation |
|---|---|
| Identifies and fixes data problems. | Checks whether data follows predefined rules. |
| Removes unwanted duplicates. | Checks for unwanted duplicates. |
| Handles missing values. | Checks for missing required values. |
| Corrects inconsistent formats. | Verifies format consistency. |
| Improves data quality. | Evaluates data quality. |

Both processes are important for preparing reliable datasets.

## 9. Practical Business Example

Imagine working as a Data Analyst in an HR department.

Your manager provides 5,000 employee records.

Your responsibilities:

1. Verify employee IDs.
2. Check missing employee details.
3. Validate age and salary ranges.
4. Check email formats.
5. Identify duplicate records.
6. Verify joining dates.
7. Prepare a data-quality report.

**Expected Result:**

A validated employee dataset containing accurate, complete, consistent, and reliable information that can be used for further analysis.

# 10. Practical Tasks

To improve my practical knowledge, I will perform the following tasks:

- Create an employee dataset with at least 20 records.
- Apply Age validation between 18 and 60 in Excel.
- Create dropdown lists for department names.
- Identify duplicate employee IDs.
- Find missing values in important columns.
- Check incorrect email and date formats.
- Write SQL queries to identify invalid records.
- Use Python Pandas to check data quality.
- Prepare a simple data-quality report.

# 11. Key Learnings

Today, I learned:

- What Data Validation is and why it is important.
- How to perform range validation.
- How to check data types and formats.
- How to identify duplicate records.
- How to check missing information.
- What Data Quality means.
- Six important dimensions of Data Quality.
- How to use Excel Data Validation.
- How to validate data using SQL.
- How to perform Data Quality Checks using Python Pandas.
- How to prepare a data-quality report.

Data Validation and Data Quality Checks are important responsibilities of a Data Analyst.

Data Cleaning helps fix problems in raw datasets, while Data Validation checks whether the data follows the required rules and standards.

By applying these techniques, Data Analysts can improve data reliability, reduce errors, and prepare accurate datasets for business analysis and reporting.
