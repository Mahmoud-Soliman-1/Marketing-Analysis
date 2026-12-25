# Marketing Analysis

A SQL and Power BI project that tracks campaign conversion, channel engagement, and customer feedback.

## Question
How did conversion and channel engagement change from 2023 to 2025, and did customer ratings fall with them?

## Data
The included Power BI file contains an embedded data model for the dashboard. Separate source-table files and row counts are not included; the T-SQL scripts refer to customer journey, customer review, customer, geography, engagement, and product tables. The upstream data source is not documented.

## Method
The SQL scripts deduplicate customer journeys, standardize stage names and dates, fill missing journey durations with a date-level average, and prepare engagement and product fields. The Power BI report compares conversion by year and month, channel views/clicks/likes, and customer ratings.

## Findings
The included presentation reports an overall conversion rate of 9.6%, with the yearly rate moving from 11.6% in 2023 to 8.5% in 2024 and 8.6% in 2025. The dashboard reports an average customer rating of 3.69, with ratings staying stable across the period.

## Tools
T-SQL, SQL Server, Power BI Desktop.

## Open the project
- [Power BI report](<marketing analysis.pbix>)
- [Results presentation](<Presentation Insights and Recommendation.m4v>)
- [SQL scripts](SQL-files/)

Open the report in Power BI Desktop. Refreshing the SQL work requires the original source tables, which are not included here.
