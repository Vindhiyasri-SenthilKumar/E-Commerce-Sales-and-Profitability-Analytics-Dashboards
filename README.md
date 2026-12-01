# E-Commerce Sales & Profitability Analytics Dashboard

A two-page interactive Power BI dashboard that analyses e-commerce orders, customers and products, comparing **sales performance** with **profitability**.

**Tools:** Microsoft Excel, Power BI (Power Query, DAX)

## Screenshots

### Sales Performance
![Sales page](screenshots/sales-page.png)

### Profitability
![Profit page](screenshots/profit-page.png)

## Business Problem

Revenue alone can mislead. A product that sells the most is not always the one that earns the most. This dashboard puts sales and profit side by side so a manager can see which categories, regions, channels and products drive profit, and filter by country, category, city and gender.

## What I Built

**Page 1: Sales Performance**
- KPI cards: Total Sales, Total Orders, Total Customers, Average Order Value, Total Products, Average Age
- Sales trend, order status distribution, sales by gender and category
- Customers by country map and a top-products table

**Page 2: Profitability**
- KPI cards: Total Sales, Total Profit, Profit Margin %, Average Profit Margin
- Sales vs Profit trend by quarter
- Profit by region, sales channel, category and country
- Top products by profit with margin

Slicers for Country, Category, City and Gender filter both pages.

## Key Numbers

| Metric | Value |
|---|---|
| Total Sales | 25.62M |
| Total Profit | 10.63M |
| Profit Margin | 41.49% |
| Orders | ~1K |
| Products | 911 |

## Approach

1. **Data cleaning (Excel, Power Query):** removed duplicates, standardised text, handled missing values and corrected data types across the order, customer and product tables.
2. **Data model (Power BI):** three related tables, linked on `Customer_ID` and `Product_Name`.
3. **DAX measures:** Total Sales, Total Profit, Profit Margin %, Average Order Value.
4. **Dashboard design:** two pages with a consistent theme, interactive slicers and KPI cards.

## Key Insight

Sales rank and profit rank are not the same. For example, **Speak Basic** is the second-highest-selling product but earns a margin of about 44%, while **Crime Max** sells less but earns about 59%. A sales-only view would miss this, and high-sales, lower-margin products are candidates for a pricing or cost review.

## Data Notes and Limitations

- The dataset has **no profit column**. Profit is calculated as `Total_Sales x Profit_Margin_Pct / 100`, using the margin from the products table.
- Most order rows **did not match a product** in the products table on `Product_Name`. For those rows, the **average product margin (about 41.6%)** is used. As a result, profit differences between categories, regions and channels are smaller than they would be with complete product data.
- The dataset does **not specify a currency**, so values are shown as plain numbers.
- The first and last quarters in the data are partial periods, so they are excluded from the Sales vs Profit trend chart.

## What I Would Improve

- Fix the product mapping at the source so every order has its own margin
- Add year-over-year growth and sales or profit targets
- Add drill-through pages for product-level analysis

## Repository Structure

```
ecommerce-sales-profitability-dashboard/
|-- dashboard/        Power BI file (.pbix)
|-- data/             Cleaned source data
|-- screenshots/      Dashboard screenshots
|-- README.md
```
