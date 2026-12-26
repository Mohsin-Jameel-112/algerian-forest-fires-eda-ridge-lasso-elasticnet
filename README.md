# Algerian Forest Fires: EDA and Regularized Regression

Cleaning and exploratory analysis of the Algerian Forest Fires dataset (Bejaia and Sidi Bel-Abbes regions, June-September 2012), followed by predicting the **Fire Weather Index (FWI)** with Linear, Ridge, Lasso and ElasticNet regression.

## What's inside
- **Data cleaning:** splitting the two regions, fixing column names and data types, removing null rows
- **EDA:** class balance, distributions, correlation heatmap, boxplots, monthly fire analysis by region
- **Modelling:** train/test split, multicollinearity filter (correlation > 0.85), standard scaling, then Linear, Lasso, Ridge and ElasticNet with cross-validated versions

## Results (test set R²)
| Model | R² |
|---|---|
| Linear | 0.985 |
| Ridge | 0.984 |
| LassoCV | 0.982 |
| ElasticNetCV | 0.981 |
| Lasso (default) | 0.949 |
| ElasticNet (default) | 0.875 |

Cross-validation clearly improves Lasso and ElasticNet over their default settings.

## Files
- `Forest_Fires_EDA_Ridge_Lasso_ElasticNet_Merged.ipynb`: the full notebook
- `Algerian_forest_fires_dataset_UPDATE.csv`: raw data
- `Algerian_forest_fires_cleaned_dataset.csv`: cleaned data

## Tech
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn
