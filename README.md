# Food & Beverage Sales Analysis Dashboard

## Project Overview

This project focuses on analyzing food and beverage sales data using Microsoft Excel.

The objective was to explore sales performance across different cities, product categories, customer types, age groups, and payment methods.

I used Excel PivotTables, PivotCharts, and interactive slicers to summarize the data, identify patterns, and build an interactive dashboard that presents business information in an easy-to-understand format.

The project demonstrates how Excel can be used to transform raw sales records into meaningful business insights.


![alt text](<project picture.png>)

---

## Business Problem

A food and beverage business wants to better understand its sales performance and customer purchasing behavior.

Management needs answers to questions such as:

- Which cities generate the highest sales?
- Which product categories perform best?
- Which customer type contributes the most orders?
- Which payment method is used most frequently?
- Which age group makes the most purchases?
- Which days of the week generate the highest sales?
- At what time of day does the business receive the most sales?

The purpose of this project is to answer these questions through data analysis and an interactive Excel dashboard.

---

## Dataset Overview

The project uses a food and beverage sales dataset containing 5,000 transaction records.

### Dataset Information

| Metric | Value |
|---|---:|
| Total Orders | 5,000 |
| Total Quantity Sold | 12,645 |
| Total Sales Revenue | 88,187.81 |
| Average Order Value | 17.64 |
| Number of Cities | 10 |
| Product Categories | 5 |
| Payment Methods | 3 |
| Customer Types | 3 |
| Age Groups | 5 |

**Date Range:** January 2023 – October 2025

*Note: The dataset does not specify a currency.*

### Main Dataset Columns

| Column | Description |
|---|---|
| OrderID | Unique order identifier |
| Date | Transaction date |
| StoreLocation | City where the sale occurred |
| ProductCategory | Category of the product |
| ProductName | Name of the product |
| Size | Product size |
| Quantity | Number of units purchased |
| UnitPrice | Price per unit |
| TotalAmount | Total transaction amount |
| PaymentMethod | Payment method used |
| CustomerType | New, Returning, or Member |
| Gender | Customer gender |
| AgeGroup | Customer age category |
| DayOfWeek | Day of the transaction |
| TimeOfDay | Morning, Afternoon, or Evening |

---

## Tools and Technologies

- **Microsoft Excel:** Data exploration, analysis, and dashboard development.
- **PivotTables:** Summarizing and analyzing sales data.
- **PivotCharts:** Visualizing sales performance and customer purchasing patterns.
- **Slicers:** Interactive filtering by product category.
- **Excel Dashboard:** Presenting the analysis in a single interactive report.

---

## Project Workflow

### 1. Data Exploration

I explored the food and beverage sales dataset to understand its structure and identify the available business information.

The dataset included transaction details, product information, store locations, customer types, payment methods, and purchasing behavior.

### 2. Data Analysis Using PivotTables

I created multiple PivotTables to summarize the sales data and answer important business questions.

The analysis covered:

**Sales Performance by City**
- Compared total sales across different cities.
- Identified high-performing and low-performing locations.

**Customer Type Analysis**
- Compared New, Returning, and Member customers.
- Examined the distribution of orders across customer types.

**Payment Method Analysis**
- Compared Cash, Card, and Mobile Pay.
- Identified the most frequently used payment method.

**Age Group Analysis**
- Analyzed the number of orders across different age groups.
- Identified which age groups contributed the most transactions.

**Product Category Analysis**
- Compared Coffee, Juice, Pastry, Sandwich, and Tea.
- Explored monthly sales performance across product categories.

**Day of Week Analysis**
- Examined sales performance across all seven days.
- Identified differences in purchasing activity throughout the week.

**Time of Day Analysis**
- Compared Morning, Afternoon, and Evening sales activity.

### 3. Dashboard Development

After creating the PivotTables, I developed an interactive Excel dashboard using PivotCharts and a slicer.

The dashboard includes:

- Sales performance across cities.
- Customer type purchasing distribution.
- Payment method usage.
- Purchasing activity by age group.
- Product category filtering through an interactive slicer.

The dashboard brings different areas of the analysis together in one place, allowing users to explore the sales data more easily.

---

## Key Findings

The following findings were calculated from the full dataset.

### 1. Overall Sales Performance

- Total orders: 5,000.
- Total quantity sold: 12,645 units.
- Total sales revenue: 88,187.81.
- Average order value: 17.64.

### 2. Sales Performance by City

| City | Total Revenue |
|---|---:|
| Miami | 9,321.92 |
| New York | 9,169.90 |
| Atlanta | 9,041.06 |
| Seattle | 8,966.39 |
| Boston | 8,879.79 |
| San Francisco | 8,767.90 |
| Chicago | 8,719.84 |
| Los Angeles | 8,514.32 |
| Denver | 8,508.03 |
| Houston | 8,298.66 |

**Finding:** Miami generated the highest revenue, while Houston generated the lowest revenue among the ten locations.

### 3. Product Category Performance

| Product Category | Total Revenue |
|---|---:|
| Juice | 18,091.83 |
| Coffee | 17,885.35 |
| Pastry | 17,592.24 |
| Sandwich | 17,357.51 |
| Tea | 17,260.88 |

**Finding:** Juice generated the highest revenue, followed closely by Coffee. The revenue distribution across the five categories was relatively balanced.

### 4. Payment Method Analysis

| Payment Method | Orders | Percentage of Orders |
|---|---:|---:|
| Mobile Pay | 1,689 | 33.78% |
| Card | 1,660 | 33.20% |
| Cash | 1,651 | 33.02% |

**Finding:** Mobile Pay was the most frequently used payment method, although the three payment methods had very similar usage levels.

### 5. Customer Type Analysis

| Customer Type | Orders | Percentage |
|---|---:|---:|
| New | 1,668 | 33.36% |
| Returning | 1,670 | 33.40% |
| Member | 1,662 | 33.24% |

**Finding:** The three customer types contributed almost equally to the total number of orders.

### 6. Age Group Analysis

| Age Group | Orders |
|---|---:|
| 55+ | 1,029 |
| 18–24 | 1,019 |
| 45–54 | 1,019 |
| 25–34 | 1,002 |
| 35–44 | 931 |

**Finding:** Customers aged 55 and above recorded the highest number of orders, while the 35–44 age group recorded the lowest.

### 7. Day of Week Analysis

| Day | Orders | Revenue |
|---|---:|---:|
| Sunday | 757 | 12,908.33 |
| Thursday | 721 | 13,000.11 |
| Monday | 715 | 12,328.54 |
| Wednesday | 708 | 12,803.10 |
| Friday | 704 | 12,602.25 |
| Saturday | 700 | 12,549.22 |
| Tuesday | 695 | 11,996.26 |

**Finding:** Sunday had the highest number of orders, while Thursday generated the highest revenue.

### 8. Time of Day Analysis

| Time of Day | Orders | Revenue |
|---|---:|---:|
| Morning | 1,676 | 30,133.16 |
| Afternoon | 1,692 | 29,641.10 |
| Evening | 1,632 | 28,413.55 |

**Finding:** Afternoon recorded the highest number of orders, but Morning generated the highest revenue.

---

## Business Recommendations

Based on the findings, the following recommendations could help management improve business performance:

1. **Improve location performance:** Investigate the factors behind Miami's stronger sales performance and identify opportunities to improve sales in Houston.

2. **Focus on popular categories:** Continue monitoring Juice and Coffee sales while exploring ways to increase demand for other product categories.

3. **Maintain payment flexibility:** Continue supporting Mobile Pay, Card, and Cash because customers use all three payment methods at similar rates.

4. **Understand customer behavior:** Develop strategies to attract new customers while maintaining relationships with returning and member customers.

5. **Improve marketing decisions:** Use age-group purchasing patterns to understand customer demand and plan more relevant promotions.

6. **Plan around purchasing activity:** Consider the differences between order volume and revenue when planning staffing, promotions, and daily operations.

These recommendations identify opportunities for further investigation rather than proving the causes of the sales patterns.

---

## Skills Demonstrated

Through this project, I practiced and demonstrated:

- Microsoft Excel
- Data exploration
- PivotTables
- PivotCharts
- Interactive slicers
- Sales performance analysis
- Customer behavior analysis
- Product category analysis
- Location-based sales comparison
- Data visualization
- Business insights and recommendations
- Dashboard development

---

## Project Files

The repository contains the following project materials:

| File | Description |
|---|---|
| `sampleFoodBeverageData.xlsx` | Excel workbook containing the dataset, analysis sheets, PivotTables, PivotCharts, and dashboard |
| `README.md` | Project documentation |
| `screenshots/` | Dashboard screenshots for portfolio presentation |

---

## Conclusion

This project allowed me to apply Microsoft Excel to a practical business analysis scenario.

By exploring 5,000 food and beverage transactions, creating PivotTables and PivotCharts, and developing an interactive dashboard, I identified patterns in sales performance, customer purchasing behavior, product categories, locations, and payment methods.

The project strengthened my practical Excel and data analysis skills and demonstrated how business data can be transformed into useful insights to support decision-making.

**Project Status:** Completed

**Created by:** Data Analytics Portfolio Project