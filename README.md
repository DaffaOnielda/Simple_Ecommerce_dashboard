# E-Commerce Customer Value & Logistics Performance Dashboard

## Project Overview
This project transforms raw e-commerce transactional data into an interactive Power BI dashboard. The primary objective is to bridge the gap between technical data manipulation and actionable business strategy by uncovering insights related to logistics efficiency, customer segmentation, and churn risk.

**<img width="757" height="424" alt="image" src="https://github.com/user-attachments/assets/de2ede74-b58d-40d3-a6f6-f797258cd732" />

## Business Problems Solved
Instead of just displaying standard aggregate sales, this dashboard answers critical operational and marketing questions:
1. **Logistics Reality Check:** Are VIP customers actually receiving the expedited shipping they pay for?
2. **Revenue Concentration:** How reliant is the business on top-tier "King" or "Loyal" customers?
3. **Retention Strategy:** Which high-value customers are at risk of churning and need immediate targeted marketing?

## Technical Skills & Tools Used
* **Tool:** Power BI Desktop
* **Data Wrangling:** Power Query (M Code) for datetime manipulations.
* **Data Modeling:** Star schema concepts and relationship building.
* **DAX (Data Analysis Expressions):** * Calculated Columns and Measures
  * Logical grouping (`SWITCH`)
  * Advanced variable declarations (`VAR`, `RETURN`)
  * Table manipulations (`ADDCOLUMNS`, `UNION`, `TOPN`)
* **Data Visualization:** Custom JSON theming, Scatter Plots, Heatmap Matrices, and Stacked Bar Charts.

## Key Features & Insights
* **Logistics Efficiency Heatmap:** A matrix visualization tracking the average delivery days across different customer tiers and shipping modes.
* **Dynamic Customer Segmentation:** Customers are automatically tiered into `King`, `Loyal`, and `Occasional` based on their total historical spend using DAX logic.
* **Churn Risk Assessment:** A custom logic engine calculates the days since a customer's last purchase against the dataset's maximum date, flagging them as `Active`, `Risky`, or `Churned`.
* **Outlier Detection:** A scatter plot maps Average Order Value against Total Sales to instantly spot high-frequency, high-spending outliers.

## Repository Contents
* The fully interactive Power BI file.
* A compiled script of all the custom DAX formulas, variables, and calculated tables used in this project.
* A static snapshot of the final visualization.
