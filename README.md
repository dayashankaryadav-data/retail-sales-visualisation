# Retail Sales Visualisation 2025

A Python notebook that looks at one year of retail sales (384 orders) and turns it into five charts and two business recommendations. I did this for the Business Analytics and Intelligence module of my MSc at ATU Galway.

![Monthly revenue](monthly_revenue.png)

## What I found

- Total revenue was about €492.6k. December was the best month and January the lowest.
- Electronics brought in about 35% of revenue, but sold the fewest units.
- The North region was the lowest in every product category, about 15% behind West overall.
- Orders with a 15% discount sold about the same number of units as orders with no discount, so revenue per order was lower.

![Revenue by region and category](region_category_heatmap.png)

## Recommendations

1. Test smaller discounts for a short period and compare units sold.
2. Focus on Electronics in the North region, where the gap is biggest.

## Tools

Python, pandas, matplotlib and seaborn, in Google Colab.

## Limits

The data is simulated and was supplied for teaching, so the CSV file is not included here. The charts and results are saved in the notebook. I did not run statistical tests, so the discount result is a pattern and not proof of cause.
