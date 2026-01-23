Customer Sales Analysis & Loyalty Insights (Excel)
Project Overview

This project analyzes customer sales data for a UK-based retail company to understand customer distribution, repeat purchasing behavior, and regional performance using Microsoft Excel.

The goal was to move beyond basic sales reporting and identify loyal customers and high-performing regions to support data-driven business decisions.

Business Objectives

Analyze customer purchasing behavior

Identify regions with the highest repeat customers

Understand regional customer distribution

Support decision-making for marketing and retention strategies

Tools Used

Microsoft Excel

Pivot Tables

Value Filters

Data Cleaning Techniques

Basic Business Analytics

Dataset Description

The dataset contains simulated retail transaction data with the following fields:

Order_ID

Customer_ID

Order_Date (dd/mm/yyyy)

Product_Category

Product_Name

Quantity

Unit_Price

Revenue (calculated)

Region

Key Steps Performed
1. Data Cleaning

Checked for duplicate records

Standardized date format (dd/mm/yyyy)

Created calculated fields such as Revenue

Ensured data consistency across columns

2. KPI Calculations

Total Orders

Total Revenue

Average Order Value

Orders per Customer

Regional Order Distribution

3. Customer Distribution by Region

To accurately count unique customers per region, a helper column (Customer_Region_Key) was created to avoid duplicate customer counts caused by multiple orders.

Pivot Table setup:

Rows → Region

Values → Customer_Region_Key (Count)

4. Repeat Customer (Loyalty) Analysis

Repeat customers were identified by counting the number of orders per customer and applying a Value Filter:

Pivot Table:

Rows → Customer_ID, Region

Values → Order_ID (Count)

Filter applied:

Order Count > 1

This allowed identification of customers who placed multiple orders.

 Key Insights

Manchester has the highest number of repeat customers, indicating strong customer loyalty in this region.

Other regions showed lower repeat purchasing behavior, suggesting opportunities for improved retention strategies.

Manchester can be used as a benchmark region for loyalty and customer engagement initiatives.

 Business Recommendations

Introduce loyalty programs or exclusive offers in Manchester to maximize customer lifetime value.

Analyze marketing and customer experience strategies used in Manchester and replicate them in other regions.

Focus retention campaigns on regions with lower repeat order rates.

 Skills Demonstrated

Excel Pivot Tables & Value Filters

Data Cleaning & Preparation

Customer Loyalty Analysis

Business Insight Generation

Analytical Thinking