# House Price Prediction with Linear Regression

This project predicts house prices from property details using machine learning. It is part of the Oasis Infobyte Data Analytics internship, Level 2 — Task 1.

## Project files

| File | Purpose |
| --- | --- |
| `house_price_prediction_model.ipynb` | Jupyter Notebook containing the complete analysis and models. |
| `data.csv` | House-price dataset used by the notebook. |

## What the notebook does

1. Loads and explores the dataset.
2. Checks data types, missing values, duplicate rows, and basic statistics.
3. Visualises price patterns and feature relationships using charts and a correlation heatmap.
4. Converts categorical columns into numeric values with one-hot encoding.
5. Splits the data into 80% training data and 20% testing data.
6. Trains a Linear Regression model to predict `price`.
7. Evaluates the model with MSE, RMSE, and R² score.
8. Creates actual-vs-predicted and residual plots.
9. Analyses feature coefficients to see which features increase or decrease the predicted price.
10. Compares Linear Regression with Ridge and Lasso regularised models.

## How to run the project

1. Clone or download this repository.
2. Open a terminal in this project folder.
3. Install the required Python packages:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `house_price_prediction_model.ipynb`.
6. Run the cells from top to bottom using **Run All**. Keep `data.csv` in the same folder as the notebook.

## Dataset

The dataset contains 4,600 house records and 18 columns. Important columns include:

- `price`: target value to predict.
- `bedrooms`, `bathrooms`, `floors`: house layout details.
- `sqft_living`, `sqft_lot`, `sqft_above`, `sqft_basement`: property size details.
- `waterfront`, `view`, `condition`: property characteristics.
- `yr_built`, `yr_renovated`: age and renovation information.
- `city`, `statezip`, `street`: location information.

## Model results

The evaluated models gave very similar test-set results:

| Model | RMSE | R² Score |
| --- | ---: | ---: |
| Linear Regression | 981,849.78 | 0.05473 |
| Ridge Regression | 981,706.46 | 0.05501 |
| Lasso Regression | 981,704.93 | 0.05501 |

Lasso Regression performed slightly better because it has the lowest RMSE and the highest R² score. However, the low R² values show that these models explain only about 5% of the variation in house prices. Better feature engineering or more advanced models could improve the predictions.

## Conclusion

This project used Linear Regression to predict house prices from property features. Lasso Regression performed slightly better than the other models, but all models had low R² scores. This shows that more useful features or advanced machine-learning models may be needed for better price predictions.

## Requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
