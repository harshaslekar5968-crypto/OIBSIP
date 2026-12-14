# OIBSIP Data Analytics Internship Projects

A portfolio of six Python data-analytics and machine-learning projects completed for the Oasis Infobyte internship. The work moves from cleaning and exploratory analysis to segmentation, regression, and classification.

```mermaid
flowchart LR
    A[Raw datasets] --> B[Clean & prepare]
    B --> C[Explore & visualise]
    C --> D[Model & evaluate]
    D --> E[Business insights]

    B --- B1[Titanic cleaning]
    C --- C1[Retail sales analysis]
    D --- D1[House prices • Wine quality • Sentiment]
    E --- E1[Customer segmentation]
```

## Project summary

| Project | Focus | Highlights |
| --- | --- | --- |
| [Customer Segmentation (RFM)](DataAnalystics-L1-Customer%20Segmentation%20Analysis/Customer_Segmentation_RFM_analysis.ipynb) | E-commerce | Builds Recency, Frequency, and Monetary features and uses k-means to identify customer groups for targeted campaigns. |
| [Titanic Data Cleaning](Data-Analytics-L1-Cleaning%20Data/Titanic_Data_Cleaning.ipynb) | Data preparation | Handles missing values, standardises fields, checks duplicates and outliers, and exports an analysis-ready dataset. |
| [Superstore Sales Analysis](Data-Analytics-L1-EDA-Retail-Sales/Superstore_Sales.ipynb) | Retail EDA | Examines sales trends, customer segments, regions, products, and the relationship between discounts and profit. |
| [Twitter Sentiment Analysis](Data-Analytics-L1-Sentiment-Analysis/Twitter_Sentiment_Analysis.ipynb) | NLP classification | Cleans tweets, creates TF-IDF features, and compares Naive Bayes with Logistic Regression for sentiment prediction. |
| [House Price Prediction](Data-Analytics-L2-TASK%201%20%C2%B7%20Predicting%20House%20Prices%20with%20Linear%20Regression/house_price_prediction_model.ipynb) | Regression | Prepares property data and compares Linear Regression, Ridge, and Lasso using RMSE and R². |
| [Wine Quality Prediction](Data-Analytics-L2-TASK%202%20%C2%B7%20Wine%20Quality%20Prediction/wine_quality_prediction_model.ipynb) | Classification | Uses chemical properties to predict wine-quality groups and compares Random Forest, SGD, and SVC models. |

## Key results

- Customer segmentation produced three actionable groups: Casual Recent Buyers, Loyal Champions, and At-Risk/Lost customers.
- Retail analysis found Q4 as the strongest seasonal period and indicated that discounts above 20% tend to reduce average profit.
- Logistic Regression was the strongest sentiment model, with 69.4% accuracy and a 69.0% weighted F1-score.
- For wine quality, Random Forest was the best evaluated model, with 70.3% accuracy and a 0.694 macro F1-score.
- House-price models achieved similar results; the low R² (~0.055) suggests that stronger features or advanced models are needed.

## Repository structure

```text
OIBSIP/
├── DataAnalystics-L1-Customer Segmentation Analysis/
├── Data-Analytics-L1-Cleaning Data/
├── Data-Analytics-L1-EDA-Retail-Sales/
├── Data-Analytics-L1-Sentiment-Analysis/
├── Data-Analytics-L2-TASK 1 · Predicting House Prices with Linear Regression/
└── Data-Analytics-L2-TASK 2 · Wine Quality Prediction/
```

Each project directory contains its notebook, input data, and—where available—project-specific documentation or generated visuals.

## Tech stack

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · scikit-learn · NLTK · WordCloud

## Run locally

```bash
git clone https://github.com/harshaslekar5968-crypto/OIBSIP.git
cd OIBSIP
pip install pandas numpy matplotlib seaborn scikit-learn nltk wordcloud notebook
jupyter notebook
```

Open a notebook in its project folder and run its cells from top to bottom. Keep the accompanying dataset in the same folder as its notebook.
