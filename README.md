# Olist E-commerce Sales Dashboard (Power BI)

A two page Power BI dashboard about online orders from Olist, a Brazilian e-commerce company.

## Page 1: Sales Overview
![Sales Overview](Sales_overview.png)

## Page 2: Customer Insights
![Customer Insights](Customer_insights.png)

## Questions and answers

| Question | Answer |
|---|---|
| Which month had the highest revenue? | November 2017 (about R$ 1.0 million) |
| Which product category sells the most items? | Bed, bath and table |
| Which state has the highest sales? | São Paulo (about R$ 5.2 million) |
| Which payment method is most popular? | Credit card (75.2%) |
| How many orders were delivered late? | 6,535 |
| Which category has a low rating? | Office furniture (3.62 from 1,268 reviews) |
| How many customers ordered more than once? | 2,997 |

## What I did
- Cleaned the data in Power Query
- Connected the tables with relationships
- Wrote DAX measures for revenue, late orders, repeat customers and ratings
- Built charts, tables and number cards

## Notes
- Revenue is the product price. It does not include delivery charges or canceled orders.
- Money is in Brazilian reais (R$).
- An order paid with two methods is counted under both.
- Ratings are given for an order, not for a single product.
- The monthly chart shows January 2017 to August 2018.

## Data
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle.

## Tools
Power BI Desktop, Power Query, DAX
