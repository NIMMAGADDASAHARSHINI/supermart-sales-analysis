# Supermart Grocery Sales Dashboard

A one-page Power BI dashboard showing sales, profit, products, discounts and locations for a grocery supermart (Sapphire IQ student project).

## Data

- **File:** Supermart Grocery Sales - Retail Analytics Dataset (CSV)
- **Size:** 9,994 orders, 11 columns, 2015–2018, Tamil Nadu
- **Preparation:** `Order Date` converted to a date using the English (United States) locale

## Measures

```dax
Total Sales = SUM(Sales_Data[Sales])
Total Profit = SUM(Sales_Data[Profit])
Profit Margin = DIVIDE([Total Profit], [Total Sales])
```

## Dashboard contents

| Visual | What it shows |
| --- | --- |
| Slicers | Filter by year, region and category |
| Cards | Total sales, total profit, profit margin |
| Sales Share by Category | Each category's share of sales |
| Monthly Sales Trend | Sales over time |
| Sales and Profit by Region | Regional comparison |
| Product Performance | Sales, profit and margin by sub-category |
| Discount vs Profit | Whether discount relates to profit |
| Location Performance | Sales, profit and margin by city |

## How to use

1. Open the `.pbix` file in Power BI Desktop.
2. Tick a year, region or category to filter the page.
3. Clear the ticks to see overall results.

## Headline results

Sales are ₹1.50 crore and profit is ₹37.47 lakh, a 25.05% margin. West is the top region.
