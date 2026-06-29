# Olist E-Commerce Analysis (Brazil)

## Overview
End-to-end analysis of 99,441 Brazilian e-commerce orders across 8 related 
tables from Olist, using Python and SQL to identify what drives revenue, 
customer satisfaction, and growth.

## Business Questions
1. Which product categories generate the most revenue?
2. Which states have the most customers?
3. Does delivery time affect customer review scores?
4. What payment methods do customers prefer?
5. How have monthly orders trended over time?

## Key Findings
- **Health & beauty** leads revenue at R$1.26M, driven by high order volume
- **Watches & gifts** generates R$1.2M with the highest average price (R$201)
- **São Paulo** accounts for 40% of all customers — 3x more than second place Rio
- **Delivery time directly impacts satisfaction** — orders over 3 weeks average 3.01 stars vs 4.41 for under 1 week
- **Credit card** is the dominant payment method by a significant margin
- **Orders grew consistently** throughout 2017-2018 showing strong platform growth

## Tools Used
- Python (pandas, matplotlib)
- SQL (SQLite) — including multi-table JOINs
- Jupyter Notebook

## Dataset
- Source: [Olist Brazilian E-Commerce Dataset — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- 8 related tables, 99,441 orders, 32,951 products across 71 categories

## Charts
![Revenue by Category](visuals/revenue_by_category.png)
![Customers by State](visuals/customers_by_state.png)
![Delivery vs Reviews](visuals/delivery_vs_reviews.png)
![Payment Methods](visuals/payment_methods.png)
![Monthly Trends](visuals/monthly_trends.png)