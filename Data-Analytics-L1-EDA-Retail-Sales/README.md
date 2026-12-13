# Superstore Sales Analysis

*OBISIP Data Analytics Project*

Exploratory data analysis of retail sales data to uncover sales patterns, customer behaviour and actionable business insights.

## Dataset

`Sample - Superstore.csv`: 9,994 records and 21 columns, covering orders from 2014 to 2017.

The dataset has no age or gender columns, so customers were grouped by spending level instead.

## Analysis

- Data inspection and descriptive statistics
- Monthly and quarterly sales trends
- Customer spending tiers
- Top products and revenue by category, region and segment
- Correlation heatmap
- Profit by discount level

## Sales Trends

![Monthly sales trend with 3-month moving average](monthly_sales_trend.png)

![Quarterly sales trend](quarterly_sales_trend.png)

| Year | Total sales |
|---|---|
| 2014 | $484,248 |
| 2015 | $470,533 |
| 2016 | $609,205 |
| 2017 | $733,215 |

- Sales grew about 51% from 2014 to 2017, after a slight dip in 2015.
- Q4 was the strongest quarter and Q1 the weakest in every year.

## Top 10 Products

![Top 10 products by revenue](top10_products.png)

The Canon imageCLASS 2200 Advanced Copier leads with about $61.6K, more than double the second-ranked product.

## Key Insights

| Area | Finding |
|---|---|
| Category | Technology 36.4%, Furniture 32.3%, Office Supplies 31.3% |
| Segment | Consumer contributes about 51% of sales |
| Region | West and East lead; South is lowest at about 17% |
| Customers | The top 25% generate about 55% of sales |
| Discounts | Discounts above 20% lead to a loss on average |

## Recommendations

1. Prepare stock and marketing for September to December, and run promotions in Q1.
2. Limit discounts above 20%.
3. Reward top customers with loyalty programmes and early access offers.
4. Grow the South and Central regions with local campaigns.
5. Expand Corporate and Home Office sales with bulk-order deals.

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## How to Run

1. Clone this repository.
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn notebook
   ```
3. Place the dataset in the same folder as the notebook.
4. Run `jupyter notebook`, open the `.ipynb` file and run all cells.