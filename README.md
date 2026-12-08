# Instacart Market Basket Analysis — Exploratory Data Analysis

Exploring nearly 480,000 grocery orders from Instacart to understand when people shop, how often they reorder and what they buy.

## What I did
**Data cleaning (5 tables: orders, products, order_products, aisles, departments)**
- Found and handled missing values. For example, missing `days_since_prior_order` values were all first-time orders, so I left them as `NaN`. Missing `add_to_cart_order` values only appeared for items added 65th or later, so I filled them with the code `999`.
- Found and removed duplicate rows; compared product names case-insensitively
- Checked that hours (0–23) and weekdays (0–6) had valid values

**Analysis and charts**
- Shopping by hour of day and by day of week
- Time between orders
- Wednesday vs. Saturday shopping patterns
- Orders per customer and items per order
- Most popular, most reordered and "first in cart" products
- Reorder rate per product and per customer

## Key findings
- Most orders are placed between **9 AM and 5 PM**, with peaks around **10 AM and 3 PM**.
- Customers order most at the **start of the week** (days 0 and 1, likely Sunday and Monday).
- The most common gap between orders is **7 days** (weekly shopping), with smaller spikes at 14, 21 and 28 days. There's also a large spike at 30 days, which may come from monthly subscriptions.
- A typical order contains **5–6 items**; most have between 1 and 20.
- The top 20 most popular products are almost all **fresh produce** (plus milk). Produce and dairy also lead the reorder list.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```
The notebook expects the data at `/datasets/` (instacart_orders.csv, products.csv, order_products.csv, aisles.csv, departments.csv). The data belongs to TripleTen, so it isn't included here.

## Tools
Python, pandas, matplotlib, Jupyter Notebook

## Files
- `requirements.txt`: Python packages needed
- `notebook.ipynb`: the full analysis with charts

---
*Completed as part of the TripleTen bootcamp. The dataset was provided by TripleTen and is not included in this repository.*
