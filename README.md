# week-2-AI-Enginnering# PLP AI Week 2 – Sales Data Analysis

## Project Overview
This project analyses one week of sales data from Mama Wanjiku's small duka.

The objective is to clean messy sales data, analyse business performance and create visualisations using Python.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning
- Removed extra spaces and standardised product names.
- Dropped rows with missing product names.
- Converted prices from KES strings to integers.
- Filled missing quantities using the median.
- Removed duplicate records.
- Converted dates into datetime format.
- Created total revenue and day columns.

## Analysis
The analysis covered:
- Total weekly revenue.
- Revenue by product.
- Units sold by product.
- Revenue by payment method.
- Daily revenue trends.

## Key Findings
1. Total weekly revenue was KES 5,705.
2. Unga generated the highest revenue at KES 1,890.
3. M-Pesa generated KES 3,635 compared to KES 2,070 from Cash.
4. Milk sold the highest number of units (28).

## Files
- `week2_sales.ipynb`: Data cleaning, analysis and visualisations.
- `clean_sales.csv`: Cleaned sales dataset.

## Conclusion
This project demonstrates how Python can help small businesses understand their sales, monitor products and make better business decisions.
