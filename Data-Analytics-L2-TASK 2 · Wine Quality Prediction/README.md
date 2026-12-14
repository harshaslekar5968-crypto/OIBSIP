# Wine Quality Prediction

A machine-learning project that uses wine physicochemical measurements to predict a wine quality group. The notebook explores the data, trains three classifiers, and compares their performance.

## Project files

- [`wine_quality_prediction_model.ipynb`](wine_quality_prediction_model.ipynb) — data exploration, visualizations, model training, and evaluation.
- [`WineQT.csv`](WineQT.csv) — dataset used by the notebook.

## Dataset and target

The dataset contains **1,143 wines** and chemical measurements such as acidity, sugar, chlorides, density, pH, sulphates, and alcohol. The original quality scores are grouped into three classes:

| Group | Quality score | Wines |
|---|---:|---:|
| Low | 5 or below | 522 |
| Medium | 6 | 462 |
| High | 7 or above | 159 |

The `Id` column is excluded from model features because it is an identifier, not a wine measurement. The data is split into training and test sets while preserving class proportions.

## Workflow

```mermaid
flowchart LR
    A[WineQT.csv] --> B[Explore data and visualize features]
    B --> C[Group quality scores: Low, Medium, High]
    C --> D[Stratified train/test split]
    D --> E[Random Forest]
    D --> F[Scaled SGD Classifier]
    D --> G[Scaled SVC]
    E --> H[Compare metrics and confusion matrices]
    F --> H
    G --> H
    E --> I[Random Forest feature importance chart]
