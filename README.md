# ML-Based Retail Sales Analytics

Machine learning project for **Superstore sales prediction** using the Superstore dataset (2011–2015). The project covers exploratory data analysis, feature engineering, multiple regression models, and model comparison (including Random Forest, Gradient Boosting, LightGBM, CatBoost, and others).

---

## Project Overview

This repository contains an **Applied Machine Learning** workflow for retail analytics:

- **Goal:** Predict sales (and related metrics) for a global superstore using historical order data.
- **Data:** Superstore transactional data (orders, customers, products, regions, shipping) from 2011–2015.
- **Approach:** Data preparation → exploratory analysis → feature extraction → multiple ML models (linear, tree-based, boosting) → evaluation and comparison (R², RMSE, MAPE, MSE).

---

## Repository Structure

```
.
├── README.md                    # This file
├── requirements.txt             # Python dependencies
│
├── superstore_dataset2011-2015.csv   # Main dataset (2011–2015)
├── Sample - Superstore.csv          # Sample subset
├── Superstore.xlsx                  # Excel version of data
├── Data - Data Preparation.xlsx     # Prepared data
├── Data - Feature Extraction.xlsx   # Extracted features
├── params.csv                       # Model comparison (R2, RMSE, MAPE, etc.)
│
├── AIML PROJECT.ipynb                # Colab-style notebook (dataset download, pipeline)
├── Superstore Sales Prediction using Machine Learning.ipynb   # Main ML notebook
├── Superstore_Project_Analysis.ipynb                          # EDA + RF/Ridge/Lasso
│
├── Applied_Machine_Learning_Group9_Project_Report.pdf   # Project report
├── Model Implementation.docx
├── RF - Feature Importance.docx
│
└── Presnetaion/                  # Presentation materials
    ├── Questions.docx
    ├── Speaker Notes -aiml.docx
    └── Speaker Notes OLD -aiml.docx
```

---

## Dataset

**Primary file:** `superstore_dataset2011-2015.csv`

| Column examples | Description |
|-----------------|-------------|
| Order ID, Order Date, Ship Date | Order identifiers and timestamps |
| Customer ID, Customer Name, Segment | Customer info |
| City, State, Country, Market, Region | Geography |
| Product ID, Category, Sub-Category, Product Name | Product hierarchy |
| Sales, Quantity, Discount, Profit, Shipping Cost | Targets and features |
| Ship Mode, Order Priority | Categorical attributes |

Use `superstore_dataset2011-2015.csv` for full analysis. `Sample - Superstore.csv` is a smaller subset for quick runs.

---

## Requirements

- **Python:** 3.8 or higher (3.9+ recommended)
- **Jupyter:** For running the notebooks

### Python packages

Install dependencies with:

```bash
pip install -r requirements.txt
```

Main libraries:

- **Data & numerics:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`, `plotly`
- **ML & evaluation:** `scikit-learn`, `scipy`
- **Boosting (optional):** `lightgbm`, `catboost`
- **Utilities:** `joblib`, `openpyxl` (for Excel files)

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/nikitacbhole/ml-based-retail-sales-analytics.git
cd ml-based-retail-sales-analytics
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebooks

**Option A – Jupyter Notebook**

```bash
jupyter notebook
```

Then open:

- **`Superstore_Project_Analysis.ipynb`** – EDA and basic models (Random Forest, Ridge, Lasso)
- **`Superstore Sales Prediction using Machine Learning.ipynb`** – Full ML pipeline and model comparison

**Option B – JupyterLab**

```bash
pip install jupyterlab
jupyter lab
```

Open the same notebooks from the file browser.

**Option C – VS Code / Cursor**

Open the project folder and run the notebook cells using the built-in Jupyter support.

### 5. Data path

Notebooks expect the CSV in the same directory as the notebook or in the project root. If your notebook path differs, set the data path in the first cells, for example:

```python
import pandas as pd
df = pd.read_csv('superstore_dataset2011-2015.csv')
# or
df = pd.read_csv('../superstore_dataset2011-2015.csv')
```

---

## Notebooks Overview

| Notebook | Purpose |
|----------|---------|
| **Superstore_Project_Analysis.ipynb** | Load data, EDA, visualizations (matplotlib, seaborn, plotly), train/test split, scaling, Random Forest, Ridge, Lasso, RMSE/R² evaluation. |
| **Superstore Sales Prediction using Machine Learning.ipynb** | Full pipeline: imports, preprocessing, multiple regressors (e.g. Linear, Ridge, Lasso, RF, GradientBoosting, ExtraTrees, LightGBM, CatBoost), hyperparameter tuning (e.g. RandomizedSearchCV), metrics (RMSE, MAE, MAPE, R²), model comparison. |
| **AIML PROJECT.ipynb** | Alternative Colab-oriented flow; includes dataset download from Google Drive and end-to-end steps. |

---

## Model Comparison

`params.csv` stores results for multiple models, including:

- **Metrics:** R², RMSE, MAPE, MSE, training time  
- **Models:** ExtraTreesRegressor, LGBMRegressor, CatBoostRegressor, RandomForestRegressor (with RandomizedSearchCV), and others  

Best R² in the recorded runs is around **0.96** (ExtraTreesRegressor). Use the notebook to reproduce or extend these results.

---

## Outputs and Artifacts

- **params.csv** – Model comparison table (metrics and optional hyperparameters).
- **Data - Data Preparation.xlsx** / **Data - Feature Extraction.xlsx** – Intermediate data used in the analysis (if generated by the notebooks).
- **Report & docs** – `Applied_Machine_Learning_Group9_Project_Report.pdf`, `Model Implementation.docx`, `RF - Feature Importance.docx` describe methodology and feature importance.

---

## License

This project is for educational and portfolio use. Please do not redistribute the dataset or report without permission.

---

## Acknowledgments

- Superstore dataset (2011–2015) used for analysis and modeling.
