# Twitter Sentiment Analysis

*OBISIP Data Analytics Project*

A machine learning project that classifies tweets as **Positive**, **Negative**, **Neutral** or **Irrelevant**, to understand public opinion and customer feedback.

## Dataset

`twitter_training.csv`

- 74,682 rows and 4 columns: `Paragraph`, `Company`, `Sentiment`, `Tweet`
- 686 rows with a missing tweet were removed, leaving 73,996

## Workflow

1. Loaded the data and inspected the class distribution.
2. Preprocessed the text:
   - Converted to lowercase
   - Removed URLs, mentions, punctuation and numbers
   - Tokenised and removed stopwords, keeping "not", "no" and "nor"
   - Applied Porter stemming
3. Extracted 5,000 TF-IDF features.
4. Split the data 80/20 with stratification (59,196 training and 14,800 test tweets).
5. Trained Multinomial Naive Bayes and Logistic Regression.
6. Evaluated both models with classification reports and confusion matrices.
7. Visualised the sentiment distribution and word clouds, and reviewed misclassified tweets.

## Results

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| **Logistic Regression** | **69.4%** | **69.4%** | **69.4%** | **69.0%** |
| Naive Bayes | 64.8% | 66.4% | 64.8% | 63.6% |

*Precision, recall and F1-score are weighted averages.*

**Logistic Regression performed best.** Negative was its strongest class (F1 0.74) and Irrelevant its weakest (F1 0.60).

## Limitations

- Sarcasm, slang, spelling mistakes and missing context can cause misclassification.
- TF-IDF with single words does not capture word order.
- The TF-IDF vectoriser was fitted on the full dataset before the split, so test scores may be optimistic.

## Future Improvements

- Fit TF-IDF on the training data only.
- Check for near-duplicate tweets across the training and test sets.
- Try n-grams, SVM or deep learning models.

## Use Cases

Brand monitoring, identifying customer complaints and tracking responses to marketing campaigns.

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, NLTK, scikit-learn, WordCloud, Jupyter Notebook

## How to Run

1. Clone this repository.
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn nltk scikit-learn wordcloud notebook
   ```
3. Place `twitter_training.csv` in the same folder as the notebook.
4. Run `jupyter notebook`, open the `.ipynb` file and run all cells.