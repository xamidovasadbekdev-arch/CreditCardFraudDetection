# Credit Card Fraud System

## Overview
Exploratory Data Analysis on the Titanic dataset using Python Pandas, Matplotlib, Seaborn.

## Tools Used
- Python
- Pandas
- Jupyter Notebook
- Seaborn
- Matplotlib

## Dataset
From Kaggle - Credit Card Fraud System



## Key Findings

- The dataset is highly imbalanced: only ~0.17% of transactions are fraudulent (492 out of ~283,700 after removing duplicates).
- Fraudulent transactions tend to involve smaller amounts compared to legitimate transactions, which span a much wider range.
- Fraud occurs across all hours, but is relatively more frequent during early morning/off-peak hours (0–10), while legitimate transactions peak during daytime/evening hours (10–22).
- Among the PCA-transformed features, V17, V14, V12, and V10 show the strongest negative correlation with fraud, while V11 and V4 show the strongest positive correlation — making them the most useful features for distinguishing fraud in a predictive model.
