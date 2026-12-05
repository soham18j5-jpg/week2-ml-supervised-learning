# Week 2 – Supervised Learning (Regression & Classification)

Solutions for **Week 2 Assignments (1–2)** and **Mini Project 2: House Price Prediction Model**.

## Topics Covered

- **Regression**: Linear Regression, Decision Tree Regressor, Random Forest Regressor
- **Classification**: Logistic Regression, Decision Tree Classifier, Random Forest Classifier
- **Evaluation Metrics**: MSE, RMSE, MAE, $R^2$ Score, Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrix

## Project Files

- `week2_supervised_learning.ipynb` — Complete notebook covering:
  - **Part A (Assignment 1 & Mini Project 2)**: Housing dataset EDA, leakage-safe preprocessing pipeline, Linear Regression (+ Tree/Random Forest comparison), $R^2$ & MSE evaluation, Predicted vs. Actual plot, and Residual diagnostics.
  - **Part B (Assignment 2)**: Titanic survival classification using Logistic Regression (+ Decision Tree & Random Forest comparison), Accuracy/F1/ROC-AUC metrics, and Confusion Matrix visualizations.
- `requirements.txt` — Python dependencies.
- `data/` — Optional folder for Kaggle CSVs:
  - Housing: `data/house_prices.csv` (or `data/train.csv` containing `SalePrice` from [Kaggle House Prices](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data)). If omitted, automatically falls back to `sklearn.datasets.fetch_california_housing`.
  - Titanic: `data/titanic_train.csv` (or `data/train.csv` containing `Survived` from [Kaggle Titanic](https://www.kaggle.com/c/titanic/data)). If omitted, automatically falls back to `seaborn.load_dataset("titanic")`.

## How to Run Locally

1. Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
3. Open and run `week2_supervised_learning.ipynb` in Jupyter, VS Code, or Google Colab.
