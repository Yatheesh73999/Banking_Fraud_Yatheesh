# Banking Fraud Analysis

Exploratory analysis of transaction patterns associated with fraud, including data quality checks, outlier review, comparisons by transaction and device attributes, feature engineering, and visual summaries.

## Project files

- `banking-fraud-analysis.ipynb` — the end-to-end analysis notebook.
- `data/banking_fraud_data_10000.csv` — the transaction dataset used by the notebook.
- `requirements.txt` — Python packages used for analysis and visualizations.

The dataset contains 10,000 transaction records and 13 columns, including pseudonymous transaction and customer IDs and the `Is_Fraud` target.

## Run locally

From the repository root, install the dependencies and start Jupyter:

```powershell
python -m pip install -r requirements.txt
jupyter notebook
```

Open `banking-fraud-analysis.ipynb` from the Jupyter file browser and run the cells in order. The notebook reads the CSV using a path relative to the repository root.

## Technologies

Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, and Seaborn.
