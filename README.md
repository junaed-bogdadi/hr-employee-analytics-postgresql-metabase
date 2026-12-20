# HR Employee & Sales Performance Analytics

![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Metabase](https://img.shields.io/badge/Visualization-Metabase-509EE3?logo=metabase&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-HR%20%26%20Sales%20Analytics-purple)

## Project Overview

This project focuses on employee sales performance and business performance analytics using PostgreSQL and Metabase.

The analysis evaluates individual salesperson performance, team productivity, regional sales distribution, product performance, and sales transactions.

The objective is to demonstrate how employee and transactional sales data can be transformed into actionable insights that support workforce performance monitoring and business decision-making.

---

## Business Objectives

- Evaluate individual employee sales performance.
- Identify top-performing salespeople.
- Compare sales performance across teams.
- Analyze regional and geographical sales distribution.
- Identify employees without recorded sales transactions.
- Evaluate product-level sales performance.
- Identify above-average sales transactions.
- Develop business intelligence dashboards for performance monitoring.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| PostgreSQL | Relational Database Management |
| SQL | Data Extraction and Performance Analysis |
| Metabase | Business Intelligence and Visualization |
| GitHub | Project Documentation and Version Control |

---

## Dataset Overview

The project uses a relational sales database containing employee, product, geographical, and transaction-level information.

| Metric | Value |
|---|---:|
| Total Sales Transaction Records | 7,617 |
| Total Salespeople | 33 |
| Salespeople with Recorded Sales | 25 |
| Salespeople without Recorded Sales | 8 |
| Total Products | 22 |
| Total Countries | 6 |
| Total Regions | 3 |
| Named Sales Teams | 3 |

**Analysis Period:** January 1, 2021 – March 31, 2022

---

## Database Structure

The database consists of four interconnected tables.

| Table | Records | Description |
|---|---:|---|
| people | 33 | Salesperson details, team and location |
| geo | 6 | Countries and geographical regions |
| products | 22 | Product names, categories, sizes and costs |
| sales | 7,617 | Transaction-level sales information |

### Database Relationships

```text
                 people
                   |
                   | SPID
                   |
geo --- GeoID --- sales --- PID --- products
```

The sales table is connected to the employee, geographical and product tables through relational keys.

---

## SQL Concepts & Techniques Applied

- Common Table Expressions (CTEs)
- INNER JOIN
- LEFT JOIN
- GROUP BY
- ORDER BY
- Aggregate Functions
- CASE WHEN
- Subqueries
- DENSE_RANK()
- Data Filtering
- NULL Handling
- DISTINCT
- Primary and Foreign Keys

---

## Business Questions Solved

| No. | Business Question | Analytical Area |
|---:|---|---|
| 01 | Which geographical region generated the highest sales? | Regional Sales Analysis |
| 02 | Who are the top three salespeople by total sales? | Employee Performance |
| 03 | How do sales, customers and boxes vary across geographical locations? | Geographic Analysis |
| 04 | Which transactions exceeded the average sales amount? | Transaction Analysis |
| 05 | How do products perform based on average sales and boxes sold? | Product Performance |
| 06 | Which sales team generated the highest total sales? | Team Performance |
| 07 | Which salespeople have no recorded sales transactions? | Workforce Monitoring |
| 08 | What was the highest single sales transaction? | Sales Performance |
| 09 | Which team generated the highest average sales per transaction? | Team Productivity |
| 10 | How does the recorded Customers field vary by salesperson? | Customer Activity |

---

## Key Performance Indicators (KPIs)

The following results were calculated from the underlying SQL dataset.

| KPI | Result |
|---|---:|
| Total Sales Amount | 43,561,546 |
| Total Sales Transactions | 7,617 |
| Average Sales per Transaction | 5,718.99 |
| Highest Single Sales Transaction | 27,146 |
| Total Boxes Sold | 2,901,311 |
| Salespeople with Recorded Sales | 25 |
| Salespeople without Recorded Sales | 8 |
| Above-Average Sales Transactions | 3,236 |

Sales amounts are presented in the original dataset's monetary units.

---

## Regional Sales Performance

| Region | Total Sales | Sales Contribution |
|---|---:|---:|
| APAC | 22,009,323 | 50.53% |
| Americas | 14,362,614 | 32.97% |
| Europe | 7,189,609 | 16.50% |
| **Total** | **43,561,546** | **100%** |

APAC generated the largest share of recorded sales, contributing approximately half of the total sales amount.

---

## Team-Wise Sales Performance

| Sales Team | Total Sales | Average Sales per Transaction |
|---|---:|---:|
| Delish | 13,853,154 | 5,722.08 |
| Yummies | 12,530,371 | 5,811.86 |
| Jucies | 10,270,393 | 5,590.85 |
| Unassigned Team | 6,907,628 | 5,742.00 |

### Key Observations

- Delish generated the highest total sales.
- Yummies achieved the highest average sales per transaction.
- Employees without assigned team information generated a considerable amount of recorded sales.
- Total sales and average transaction value provide different perspectives on team performance.

---

## Top 3 Salespeople by Total Sales

The following ranking was recalculated from the SQL dataset using total sales in descending order.

| Rank | Salesperson | Total Sales |
|---:|---|---:|
| 1 | Wilone O'Kielt | 1,914,157 |
| 2 | Gunar Cockshoot | 1,899,436 |
| 3 | Roddy Speechley | 1,892,163 |

### Corrected SQL Query

```sql
SELECT
    p."Salesperson",
    SUM(s."Amount") AS total_sales
FROM people AS p
INNER JOIN sales AS s
    ON p."SPID" = s."SPID"
GROUP BY
    p."SPID",
    p."Salesperson"
ORDER BY
    total_sales DESC
LIMIT 3;
```

This query ensures that employees are ranked by their actual total sales rather than by salesperson name.

---

## Analysis Methodology

### Step 1 — Data Preparation

Create and populate the employee, geography, product and sales tables in PostgreSQL.

### Step 2 — Data Integration

Use relational joins to connect individual sales transactions with employee information, geographical regions and product attributes.

### Step 3 — Employee Performance Analysis

Aggregate sales transactions by salesperson to evaluate individual sales contribution and identify employees without recorded sales activity.

### Step 4 — Team Performance Analysis

Calculate total and average sales for each sales team.

### Step 5 — Regional Performance Analysis

Group sales transactions by country and region to identify major geographical contributors.

### Step 6 — Product Performance Analysis

Calculate average sales amount and average boxes sold for each product.

### Step 7 — Dashboard Development

Present key findings through Metabase dashboards using KPI cards, bar charts, donut charts and analytical tables.

---

## Metabase Dashboards

### Dashboard 01 — Regional & Product Performance

The first dashboard provides an overview of regional sales, individual salesperson performance, product performance and transaction-level analysis.

#### Dashboard Components

- Region-Wise Total Sales
- Salesperson Sales Comparison
- Geographic Summary
- Product Performance Summary
- Above-Average Sales Transactions

[View Regional and Product Performance Dashboard](./1.Metabase%20-%20employee_analysis.pdf)

---

### Dashboard 02 — Employee & Team Performance

The second dashboard focuses on individual employee activity and team-level sales performance.

#### Dashboard Components

- Highest Single Sales Transaction
- Team-Wise Total Sales
- Salespeople without Recorded Sales
- Team-Wise Average Sales
- Customer Activity by Salesperson

[View Employee and Team Performance Dashboard](./2.Metabase%20-%20employee_analysis.pdf)

---

## Key Business Insights

### 1. Regional Sales Concentration

APAC contributes approximately 50.53% of total recorded sales, making it the largest geographical sales contributor.

### 2. Team Performance

Delish leads in total sales, while Yummies achieves the highest average sales per transaction.

This demonstrates the importance of evaluating both sales volume and average transaction value.

### 3. Employee Sales Activity

Out of 33 listed salespeople, 25 have recorded sales transactions and 8 have no matching sales records within the available reporting period.

Further investigation is required to understand whether the absence of sales records relates to role allocation, employment dates, data coverage or other factors.

### 4. Sales Transaction Performance

A total of 3,236 transactions exceeded the overall average sales amount of 5,718.99.

The highest individual sales transaction was 27,146.

### 5. Team Data Quality

A significant amount of sales is associated with employees whose team information is missing.

Improving team assignments would support more accurate workforce reporting.

---

## Business Recommendations

- Monitor employee sales performance regularly.
- Recognize consistently high-performing salespeople.
- Compare team performance using multiple KPIs.
- Investigate employees without recorded sales before making performance judgments.
- Strengthen sales strategies in underperforming regions.
- Improve missing employee team information.
- Develop periodic employee performance dashboards.
- Incorporate sales targets, working hours and employment duration for more meaningful productivity comparisons.

---

## Project Limitations

- The analysis focuses on employees' sales activities rather than comprehensive HR analytics.
- Employee attendance, salary, tenure, working hours, performance targets and attrition information are not available.
- Employees without recorded sales should not automatically be classified as poor performers.
- The original Top 3 Salesperson query sorts by salesperson name instead of total sales. The dashboard ranking should be refreshed using the corrected query.
- COUNT(DISTINCT Customers) counts distinct numerical customer-count values, not unique customer identities.
- The dataset does not provide individual customer IDs for calculating unique customers served.
- Boxes sold represent product volume rather than the number of orders.
- Some employee records contain missing team assignments.
- The Metabase dashboards are provided as static PDF exports.

---

## Repository Contents

| File | Description |
|---|---|
| [PostgreSQL Analysis Script](./employee%20analysis.sql) | Database creation, data insertion, SQL practice and analytical queries |
| [Dashboard 01](./1.Metabase%20-%20employee_analysis.pdf) | Regional and Product Performance |
| [Dashboard 02](./2.Metabase%20-%20employee_analysis.pdf) | Employee and Team Performance |

---

## How to Run This Project

1. Create a fresh PostgreSQL database.
2. Download the SQL script from this repository.
3. Execute the table creation and data insertion sections.
4. Run the analytical queries individually.
5. Use the corrected SQL query for salesperson ranking.
6. Connect PostgreSQL to Metabase.
7. Recreate the KPI cards, charts and analytical tables.

Note: The SQL script contains DROP TABLE statements and exploratory queries. Use a separate project database and execute the required sections individually.

---

## Future Improvements

- Employee Performance Scorecards
- Sales Target vs Actual Analysis
- Monthly Employee Productivity Trends
- Employee Incentive Analysis
- Team Performance Benchmarking
- Employee Attendance and Sales Correlation
- Workforce Attrition Analysis
- Automated HR and Sales Reporting
- Role-Based Performance Dashboards

---

## Skills Demonstrated

- HR and Workforce Analytics
- Sales Performance Analysis
- Relational Database Management
- Analytical SQL
- Employee Performance Reporting
- KPI Development
- Business Intelligence
- Metabase Dashboard Development
- Data Visualization
- Business Data Storytelling

---

## Conclusion

This project demonstrates the practical application of PostgreSQL and Metabase in employee sales performance analysis.

By evaluating individual salespeople, teams, geographical regions and product performance, the project provides a foundation for data-driven workforce performance monitoring and business intelligence.

The analysis also highlights the importance of accurate KPI definitions, data quality and appropriate business context when evaluating employee performance.

---

## Author

**Junaed Bogdadi**

Data Analytics | PostgreSQL | Business Intelligence

[GitHub Profile](https://github.com/junaed-bogdadi)
