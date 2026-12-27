# Retail Sales Performance Dashboard

An interactive sales dashboard that tracks revenue, profit, and discount impact across UAE regions, product categories, and customer segments.

Live Dashboard: https://oviya2303.github.io/Retail-Sales-Performance-Dashboard/

---

## Business Questions

- How are sales and profit trending year over year?
- Which regions, categories, and products drive revenue and profit?
- Which products lose money, and why?
- How do discounts affect profit margin?

## Dataset

- **Type:** Simulated retail transactions created for portfolio practice (not real company data)
- **Size:** 6,000 orders, 16 columns
- **Period:** Jan 2022 to Dec 2024
- **Coverage:** 7 UAE cities across 6 emirates, 4 categories, 16 sub-categories, 3 customer segments
- **Key fields:** Order Date, Region, City, Category, Sub-Category, Segment, Unit Price, Quantity, Discount, Sales, Profit

## Tools Used

| Purpose | Tool |
|---|---|
| Data preparation | [SQL / Power Query] |
| Data model and measures | [Power BI (DAX)] |
| Visualization | [Power BI] |
| Version control | Git, GitHub |

## KPIs

| KPI | Definition |
|---|---|
| Total Sales | Sum of Sales |
| Total Profit | Sum of Profit |
| Profit Margin % | Total Profit / Total Sales |
| Total Orders | Count of orders |
| Average Order Value | Total Sales / Total Orders |
| YoY Growth % | (Sales this year / Sales last year) - 1 |

## Key Findings

**Overall:** 4.07M in sales, 270K in profit, 6.6% margin across 6,000 orders.

1. **Growth is slowing.** Sales grew 19.8% in 2023 but 11.2% in 2024. Margin moved from 6.0% (2022) to 7.0% (2023) and 6.8% (2024).
2. **Discounts destroy profit.** Orders with no discount earn a 14.0% margin. At 20% discount the margin is -4.1%, and at 40% it falls to -22.8%. Orders with 20%+ discounts lose 10.2% on average, while lower-discount orders earn 10.3%.
3. **Furniture sells a lot but earns little.** It is 33.2% of sales but has only a 2.1% margin. Technology brings in 55.8% of sales at a 7.5% margin.
4. **Tables are loss-making.** Tables generate 310.7K in sales but lose 8.5K overall (-2.7% margin).
5. **Small categories are the most profitable.** Office Supplies (18.2%) and Home Decor (14.9%) have the highest margins but only 10.9% of sales combined.
6. **Dubai leads.** Dubai contributes 39.9% of sales with the best regional margin (7.2%), followed by Abu Dhabi (28.1%) and Sharjah (15.3%).
7. **Seasonality.** November and December together make up about 24% of annual sales.

## Recommendations

- Cap discounts at 15% for Furniture, especially Tables, or review Table pricing and costs.
- Push higher-margin categories (Home Decor, Office Supplies) through bundles and cross-selling.
- Run planned promotions for Nov-Dec to capture the seasonal peak without deep discounts.
- Investigate why Ras Al Khaimah has the lowest regional margin (5.4%).

## Dashboard Features

- 6 KPI cards that update with filters
- Monthly trend with year-over-year comparison
- Sales by emirate and by category (click a category to filter)
- Profit by sub-category, with loss-makers highlighted
- Profit margin by discount level
- Filters for year, emirate, category, and segment

## Repository Structure

```
├── data/            # retail_sales_sample.csv
├── dashboard/       # .pbix or .twbx file
├── images/          # dashboard screenshots
└── README.md
```

## Author

Oviya T

Data Analyst

linkedin.com/in/oviya-t | oviyat001@gmail.com
