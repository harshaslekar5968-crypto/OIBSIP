# Titanic Data Cleaning

*OBISIP Data Analytics Project*

Turning the raw Titanic passenger dataset into a clean, analysis-ready dataset.

## Dataset

`Titanic-Dataset.csv`: 891 rows and 12 columns.

## Data Quality Report

| Check | Result |
|---|---|
| Missing `Cabin` | 687 (77.1%) |
| Missing `Age` | 177 (19.9%) |
| Missing `Embarked` | 2 (0.2%) |
| Duplicate rows and passenger IDs | None |
| Value range anomalies | None found by the checks applied |

## Cleaning Steps

### Missing values

| Column | Method | Reason |
|---|---|---|
| `Age` | Median | Less affected by extreme values than the mean |
| `Cabin` | "Unknown" (later uppercased) | Keeps the records and marks the gap clearly |
| `Embarked` | Mode | Suitable for a categorical column |

### Standardisation

- Removed extra spaces from text columns.
- Made letter casing consistent.
- Added an `Embarked_Port` column with full port names.

### Outliers (IQR method)

| Column | Outliers | Decision |
|---|---|---|
| `Age` | 66 | Retained as valid ages |
| `SibSp` | 46 | Retained as large families are genuine |
| `Parch` | 213 | Retained; the IQR is zero, so any non-zero value is flagged |
| `Fare` | 116 | Capped at 65.63 in a new `Fare_Capped` column |

### Data types

`Pclass` was converted to an ordered category and text columns to strings. Numeric columns were given integer or float types.

## Result

The cleaned data has **891 rows, 14 columns and no missing values**. It is saved as `Titanic_Cleaned.csv`.

## Tech Stack

Python, Pandas, NumPy, scikit-learn, Jupyter Notebook

## How to Run

1. Clone this repository.
2. Install the dependencies:
   ```bash
   pip install pandas numpy scikit-learn notebook
   ```
3. Place `Titanic-Dataset.csv` in the same folder as the notebook.
4. Run `jupyter notebook`, open the `.ipynb` file and run all cells.