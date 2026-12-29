# synent-task5-salesanalysis-snehaR
Sales data analysis of the Superstore dataset: monthly revenue trends, top-selling products and profit analysis with business insights. Synent Data Science Internship, Task 5.

# Superstore Sales Analysis

Synent Technologies Data Science Internship - Task 5

## Problem Statement
Analyse the performance of a retail business by studying monthly revenue
trends, top-selling products and profit drivers, and turn the findings
into business insights and recommendations.

## Dataset
Superstore Sales dataset (9,994 order lines, 21 columns, orders from 2014 to 2017),
from Kaggle.

- Kaggle: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
- File used: `Sample - Superstore.csv`
- Cleaned file: `superstore_cleaned.csv` (included in this repo)

## Approach
1. Loaded the data and checked shape, missing values (none) and duplicates (none).
2. Converted `Order Date` to a date type and created `Year`, `Month` and
   `Profit Margin %` columns.
3. **Monthly revenue trends:** plotted sales by month, by year and by
   calendar month to find seasonality.
4. **Top-selling products:** ranked products by sales and sub-categories
   by units sold.
5. **Profit analysis:** compared sales and profit by category, sub-category,
   region and customer segment, and studied how discounts affect profit.

## Overall Performance
| Metric | Value |
|---|---|
| Total sales | 2,297,201 |
| Total profit | 286,397 |
| Profit margin | 12.5% |
| Number of orders | 5,009 |

## Business Insights Report

### 1. Revenue trends
- 2017 was the best year by sales, and November 2017 was the strongest
  single month (118,448 in sales).
- November was also the strongest calendar month overall, which points to a
  year-end peak in demand.

### 2. Top-selling products
- The top product by sales was the Canon imageCLASS 2200 Advanced Copier.

### 3. Profit analysis
- Technology was the most profitable category, and Copiers the most
  profitable sub-category.
- The West region earned the most profit, and the Central region the least.
- The Consumer segment produced the most profit.
- 18.7% of order lines lost money.
- Three sub-categories lost money overall: Tables, Bookcases and Supplies.

### 4. Effect of discounts
Average profit per order line falls as discounts rise:

| Discount band | Order lines | Average profit | Total profit |
|---|---|---|---|
| No discount | 4,798 | 66.90 | 320,988 |
| Up to 20% | 3,803 | 26.50 | 100,785 |
| 20-40% | 460 | -77.86 | -35,817 |
| Over 40% | 933 | -106.71 | -99,559 |

Discounts above 20% turn average profit negative. The 1,393 order lines in
those two bands lost about 135,000 in total.

## Recommendations
1. **Limit discounts above 20%.** Those bands lose money on average, while
   discounts up to 20% still make a profit.
2. **Review pricing and costs for Tables, Bookcases and Supplies,** the three
   sub-categories that lose money.
3. **Prepare stock and promotions for the November peak,** and look at what
   drives weaker performance in the Central region.

## Files
- `task5_superstore_sales_analysis.ipynb` - notebook with explanations
- `superstore_cleaned.csv` - cleaned dataset
- `images/` - saved charts

## Tech Stack
Python, pandas, Matplotlib, Seaborn, Google Colab

## Author
[Sneha R] - [www.linkedin.com/in/sneha-achar25]
https://lnkd.in/p/gHjRCAee
