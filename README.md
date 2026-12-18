# Customer Shopping Trends — Data Analysis & ML Project

University project covering **Data Preprocessing, EDA & Visualization, Feature Engineering, Linear Regression, and a Simple Neural Network** on the Customer Shopping Trends practice dataset (synthetic dataset: 500 rows, 16 columns).
## Key Insights
- Customers aged 25–40 drive the highest spending.

## Project Structure

```
customer-shopping-project/
├── customer_shopping_analysis.py   # End-to-end pipeline (Sections 1–5)
├── customer_shopping_trends.csv    # Clean synthetic practice dataset
├── requirements.txt                # Python dependencies
├── .gitignore                      # Excludes cache, venv, and secrets
└── README.md                       # Project documentation
```

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
python customer_shopping_analysis.py
```

## What the Script Covers

1. **Section 1 — Data Inspection & Cleaning:** Shape, data types, missing values, duplicates, and string normalization check.
2. **Section 2 — EDA Summary & Correlation:** Category orders, seasonal revenue, and correlation matrix (`Age`, `Purchase Amount (USD)`, `Review Rating`).
3. **Section 3 — Feature Engineering & Encoding:** `Age_Group` binning (`Young`, `Adult`, `Middle_Aged`, `Older`) and One-Hot Encoding with `pd.get_dummies`.
4. **Section 4 — Machine Learning (Regression):** 80/20 split predicting `Purchase Amount (USD)` from `Age` with `LinearRegression` (evaluated with MAE).
5. **Section 5 — Simple Neural Network (Classification):** `MLPClassifier` predicting High (`>= $60`) vs. Low (`< $60`) spending (evaluated with Accuracy and Confusion Matrix).
