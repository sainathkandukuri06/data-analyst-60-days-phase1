# Day 59 – Power BI Dashboard Project: Building an Interactive Sales Dashboard

The objective of this project is to understand how Data Analysts use Power BI to import, clean, transform, analyze, and visualize business data.

I learned how to create DAX measures, build visualizations, add interactive filters, and communicate business insights through an interactive dashboard.

## Project Objectives

- Import sales data into Power BI.
- Clean and transform data using Power Query.
- Understand basic data modeling.
- Create business KPIs using DAX.
- Build interactive charts and visualizations.
- Add slicers and filters.
- Analyze sales and profit performance.
- Present meaningful business insights.

## 1. Project Scenario

Imagine that I am working as a Data Analyst for a retail company.

The company wants to understand its sales performance across different products, regions, and months.

Management needs a dashboard that answers the following questions:

1. What are the total sales?
2. What is the total profit?
3. How many orders were received?
4. Which product category generates the highest sales?
5. Which region performs best?
6. How do sales change over time?
7. Which products generate the highest profit?

**Solution:** Build an interactive Sales Dashboard using Microsoft Power BI.

## 2. Tools and Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Creating reports and dashboards |
| Power Query | Cleaning and transforming data |
| DAX | Creating calculations and measures |
| Excel / CSV | Storing sample sales data |

## 3. Dataset Structure

For this project, I use a sample retail sales dataset.

The dataset can contain the following columns:

| Column Name | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date | Date when the order was placed |
| Customer Name | Name of the customer |
| Product | Product name |
| Category | Product category |
| Region | Sales region |
| Quantity | Number of products sold |
| Sales | Revenue generated |
| Profit | Profit earned |

**Note:** Use a dataset that contains these or similar columns. The DAX formulas below assume the table is named `Sales` and the columns use the names shown above.

## 4. Step 1 – Import Data into Power BI

Open Power BI Desktop.

Follow these steps:

1. Open Power BI Desktop.
2. Select the Home tab.
3. Click Get Data.
4. Select Excel or Text/CSV.
5. Choose the sales dataset.
6. Preview the data.
7. Select Transform Data or Load.

**Purpose:** Import business data into Power BI for analysis.

## 5. Step 2 – Data Cleaning Using Power Query

Power Query is used to clean and transform raw data before loading it into the Power BI data model.

### Important Data Cleaning Operations

| Operation | Purpose |
|---|---|
| Remove Duplicates | Remove repeated records |
| Remove Empty Rows | Remove unnecessary blank rows |
| Handle Missing Values | Correct or manage missing information |
| Change Data Types | Set correct data formats |
| Rename Columns | Make column names understandable |
| Remove Columns | Remove unnecessary fields |
| Format Dates | Maintain consistent date formats |

### Example

If the Order Date column is stored as text, change its data type to Date.

If the Sales column contains text instead of numbers, correct the data type before calculating totals.

**Purpose:** Improve data quality and prepare the dataset for accurate analysis.

## 6. Step 3 – Data Modeling

Data Modeling is the process of organizing tables and establishing relationships between them.

For this beginner project, I can start with one Sales table.

In a larger project, the data model may contain:

| Table | Information |
|---|---|
| Sales | Orders, sales, profit, quantity |
| Products | Product details and categories |
| Customers | Customer information |
| Calendar | Dates, months, quarters, years |

### Example Relationship

The Product ID in the Sales table can connect to the Product ID in the Products table.

**Purpose:** Organize business data so that different tables can work together during analysis.

## 7. Step 4 – Create DAX Measures

DAX stands for **Data Analysis Expressions**.

It is a formula language used in Power BI to create calculations and business metrics.

### A. Total Sales

```dax
Total Sales =
SUM(Sales[Sales])
```

Calculates the total revenue generated.

### B. Total Profit

```dax
Total Profit =
SUM(Sales[Profit])
```

Calculates the total profit.

### C. Total Orders

```dax
Total Orders =
DISTINCTCOUNT(Sales[Order ID])
```

Calculates the number of unique orders.

### D. Total Quantity

```dax
Total Quantity =
SUM(Sales[Quantity])
```

Calculates the total quantity of products sold.

### E. Profit Margin

```dax
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
) * 100
```

Calculates profit as a percentage of sales.

### F. Average Order Value

```dax
Average Order Value =
DIVIDE(
    [Total Sales],
    [Total Orders],
    0
)
```

Calculates average revenue per order.

## 8. Step 5 – Create Data Visualizations

Power BI provides different visualization options to represent business information.

| Visualization | Purpose |
|---|---|
| Card | Display important KPIs |
| Line Chart | Show monthly sales trends |
| Bar Chart | Compare product categories |
| Donut Chart | Show regional sales distribution |
| Table | Display detailed records |
| Slicer | Filter dashboard data |

### Recommended Dashboard Visuals

**1. Total Sales Card**

Displays the total revenue generated.

**2. Total Profit Card**

Displays the total profit earned.

**3. Total Orders Card**

Displays the total number of unique orders.

**4. Profit Margin Card**

Displays the profit percentage.

**5. Monthly Sales Line Chart**

Shows how sales change over time.

**6. Category-wise Sales Bar Chart**

Compares sales across different product categories.

**7. Region-wise Sales Donut Chart**

Shows how different regions contribute to total sales.

## 9. Step 6 – Add Interactive Slicers

A Slicer is a visual filter that allows users to interact with a Power BI report.

### Examples of Slicers

- Year
- Region
- Category
- Product

### Example

If a manager selects the South region, the connected charts and KPI values update to show the selected region's data.

**Purpose:** Help users explore specific parts of the dataset without creating separate reports.

## 10. Step 7 – Dashboard Layout

A good dashboard should be simple, clear, and easy to understand.

### Recommended Layout

| Dashboard Section | Content |
|---|---|
| Top Section | Dashboard title and slicers |
| KPI Section | Sales, Profit, Orders, Profit Margin |
| Middle Section | Monthly Sales Trend |
| Bottom Section | Category-wise and Region-wise Sales |
| Final Section | Detailed Sales Table |

### Dashboard Design Best Practices

- Use meaningful titles.
- Display important KPIs at the top.
- Maintain consistent colors and fonts.
- Avoid unnecessary visualizations.
- Use appropriate chart types.
- Keep enough spacing between visuals.
- Check the accuracy of calculations.
- Make filters easy to understand.

## 11. Step 8 – Business Analysis and Insights

After building the dashboard, analyze the results.

### Important Business Questions

1. Which region generated the highest sales?
2. Which product category performed best?
3. Which month generated the highest revenue?
4. Which products generated the highest profit?
5. Are sales increasing or decreasing?
6. Which categories have low profit margins?

### Example Business Insights

The following are illustrative insights, not actual findings from a dataset:

- The West region generated the highest sales.
- Technology products contributed the most revenue.
- Sales increased during a particular month.
- Some products generated high revenue but relatively low profit.

### Business Recommendations

- Investigate the factors behind high-performing regions.
- Focus on products with strong profit margins.
- Review discount strategies for low-profit products.
- Monitor monthly sales performance.
- Improve the performance of underperforming categories.

## 12. Dashboard Validation

Before presenting the dashboard, verify the calculations.

Important checks:

- Compare total sales with the source dataset.
- Verify the total profit calculation.
- Check the unique order count.
- Confirm date filters work correctly.
- Test every slicer.
- Ensure charts display the correct values.
- Check that relationships do not produce incorrect totals.

**Purpose:** Make sure the dashboard provides accurate and reliable information.

## 13. Final Project Outcome

After completing this project, I should be able to:

- Import business data into Power BI.
- Clean data using Power Query.
- Understand basic data modeling.
- Create DAX measures.
- Build KPI cards.
- Create charts and tables.
- Add interactive slicers.
- Analyze business performance.
- Communicate business insights.

## 14. Interview Questions

1. What is Microsoft Power BI?
2. What is Power Query?
3. What is DAX?
4. What is the difference between a calculated column and a measure?
5. What is a KPI Card?
6. What is a Slicer in Power BI?
7. What is Data Modeling?
8. What is the purpose of a Line Chart?
9. How do you calculate Profit Margin in Power BI?
10. What is the difference between a report and a dashboard?
11. Why is data validation important?
12. How do interactive dashboards help business users?
