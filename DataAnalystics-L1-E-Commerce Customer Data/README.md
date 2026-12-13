# Customer Segmentation Using RFM Analysis
 
*OBISIP Data Analytics Project*
 
Grouping e-commerce customers by buying behaviour with k-Means clustering, and recommending a marketing action for each group.
 
## Dataset
 
`ecommerce_customer_data_custom_ratios.csv`
 
- 250,000 transactions and 13 columns
- 49,673 unique customers
- Period: January 2020 to September 2023
 
**Data quality notes**
 
- No duplicate rows were found.
- `Returns` had 47,596 missing values, filled with the mode.
- `Total Purchase Amount` differs from `Product Price × Quantity` in 249,952 rows. The analysis uses `Total Purchase Amount` as recorded, so monetary results should be read with caution.
 
## Workflow
 
1. Loaded and inspected the data.
2. Calculated descriptive statistics.
3. Built RFM features for each customer:
   - **Recency:** days since the last purchase
   - **Frequency:** number of purchases
   - **Monetary:** total amount spent
4. Standardised the features with `StandardScaler`.
5. Reviewed the elbow and silhouette plots, and chose K = 3.
6. Applied k-Means, visualised the clusters and profiled each one.
 
## Key Statistics
 
| Metric | Value |
|---|---|
| Average purchases per customer | 5.03 |
| Average historical customer value | 13,716.56 |
 
## Customer Segments
 
| Segment | Customers | Share | Avg. recency (days) | Avg. frequency | Avg. monetary |
|---|---|---|---|---|---|
| Casual Recent Buyers | 24,504 | 49.3% | 181 | 4.16 | 10,795 |
| Loyal Champions | 16,423 | 33.1% | 156 | 7.45 | 21,247 |
| At-Risk / Lost | 8,746 | 17.6% | 684 | 2.93 | 7,760 |
 
## Recommendations
 
| Segment | Action |
|---|---|
| Casual Recent Buyers | Offer bundles, cross-selling and a points programme to increase purchase frequency. |
| Loyal Champions | Retain them with loyalty rewards, early access and referral offers. |
| At-Risk / Lost | Send a low-cost win-back email with a limited-time offer. |
 
## Tech Stack
 
Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook
 
## How to Run
 
1. Clone this repository.
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn notebook
   ```
3. Place the dataset in the same folder as the notebook.
4. Run `jupyter notebook`, open the `.ipynb` file and run all cells.