# OIBSIP Internship Projects :

Four data analytics projects in Python, covering data cleaning, exploratory data analysis, customer segmentation and sentiment classification.
 
## Projects
 
| # | Project | Domain | Key techniques |
|---|---|---|---|
| 1 | [Customer Segmentation](Customer_Segmentation_RFM_analysis.ipynb) | E-commerce | RFM analysis, k-Means |
| 2 | [Titanic Data Cleaning](Titanic_Data_Cleaning.ipynb) | Disaster survival | Missing values, outliers, data types |
| 3 | [Superstore Sales Analysis](Superstore_Sales.ipynb) | Retail | EDA, time series, visualisation |
| 4 | [Twitter Sentiment Analysis](Twitter_Sentiment_Analysis.ipynb) | NLP | TF-IDF, Naive Bayes, Logistic Regression |
 
---
 
## 1. Customer Segmentation (RFM Analysis)
 
**Goal:** Group customers by buying behaviour and recommend a marketing action for each group.
 
**Approach:** Built Recency, Frequency and Monetary features from 250,000 transactions, standardised them with `StandardScaler`, and applied k-Means (K = 3) after reviewing the elbow and silhouette plots.
 
| Segment | Customers | Share | Recommended action |
|---|---|---|---|
| Casual Recent Buyers | 24,504 | 49.3% | Bundles, cross-selling, points programme |
| Loyal Champions | 16,423 | 33.1% | Loyalty rewards, early access, referrals |
| At-Risk / Lost | 8,746 | 17.6% | Low-cost win-back email with a limited-time offer |
 
## 2. Titanic Data Cleaning
 
**Goal:** Turn a raw dataset (891 rows, 12 columns) into an analysis-ready one.
 
- Filled missing `Age` (177) with the median, `Embarked` (2) with the mode, and `Cabin` (687) with "Unknown".
- Checked for duplicate rows and IDs; none were found.
- Standardised text formatting and added readable port names.
- Detected outliers with the IQR method. `Age`, `SibSp` and `Parch` were retained, and a capped copy of `Fare` was added (maximum 512.33 → 65.63).
- Corrected data types and exported `Titanic_Cleaned.csv`.
 
## 3. Superstore Sales Analysis
 
**Goal:** Find sales patterns and actionable business insights in 9,994 retail records.
 
- Sales grew overall and peak in Q4 every year; Q1 is the weakest quarter.
- The Consumer segment brings in about 51% of sales.
- West and East are the leading regions; South has the lowest sales.
- The top 25% of customers generate about 55% of sales.
- Discounts above 20% lead to a loss on average.
 
**Recommendations:** Prepare stock and campaigns for the holiday season, limit heavy discounting, reward top customers and grow the South and Central regions.
 
## 4. Twitter Sentiment Analysis
 
**Goal:** Classify tweets as Positive, Negative, Neutral or Irrelevant.
 
**Approach:** Cleaned 73,996 tweets (lowercasing, noise removal, tokenisation, stopword removal, stemming), created 5,000 TF-IDF features and used a stratified 80/20 train/test split.
 
| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| **Logistic Regression** | **69.4%** | **69.4%** | **69.4%** | **69.0%** |
| Naive Bayes | 64.8% | 66.4% | 64.8% | 63.6% |
 
*Precision, recall and F1-score are weighted averages.*
 
**Use cases:** Brand monitoring, spotting complaints and tracking campaign response.
 
---
 
## Tech Stack
 
Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, NLTK, WordCloud, Jupyter Notebook
 
## How to Run
 
1. Clone this repository.
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn nltk wordcloud notebook
   ```
3. Place these datasets in the same folder as the notebooks:
   - `ecommerce_customer_data_custom_ratios.csv`
   - `Titanic-Dataset.csv`
   - `Sample - Superstore.csv`
   - `twitter_training.csv`
4. Run `jupyter notebook` and open any project.