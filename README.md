# Credit Card Fraud Detection

## 📌 Problem

Credit card fraud detection using a highly imbalanced dataset  
(~0.17% fraud rate).

In imbalanced classification problems, traditional accuracy and ROC-AUC
can be misleading. This project focuses on **Precision-Recall (PR-AUC)** 
as the primary evaluation metric.

---

## 🎯 Objective

Compare:

- Logistic Regression (baseline)
- Logistic Regression with class balancing
- XGBoost (with scale_pos_weight and early stopping)

Evaluate models using:

- PR-AUC (primary metric)
- ROC-AUC
- Precision, Recall and F1 (fraud class)
- Threshold optimization (not default 0.5)

---

## 🧠 Methodology

- Stratified Train / Validation / Test split
- Class imbalance handling:
  - `class_weight="balanced"` (Logistic Regression)
  - `scale_pos_weight` (XGBoost)
- Precision-Recall curve analysis
- Threshold selection based on validation performance
- Confusion matrix evaluation on test set

---

## 📊 Key Insights

- PR-AUC is more informative than ROC-AUC in extreme imbalance scenarios.
- Class balancing significantly improves recall for fraud detection.
- Threshold optimization is critical — default 0.5 is rarely optimal.
- XGBoost shows superior ranking quality compared to linear baseline.

---
## 📊 Dataset

This project uses the publicly available dataset:

**Credit Card Fraud Detection**  
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

- Transactions made by European cardholders (September 2013)
- 284,807 transactions
- 492 fraud cases (~0.172%)
- Features are anonymized using PCA transformation
- Highly imbalanced dataset

Due to confidentiality, original feature names are not available.

---
## 🛠️ Tech Stack

- Python
- Scikit-learn
- XGBoost
- NumPy / Pandas
- Matplotlib

---

## 🚀 Future Improvements

- Hyperparameter tuning (Optuna / GridSearch)
- Probability calibration (Platt / Isotonic)
- Cost-sensitive threshold optimization
- API deployment (FastAPI)

---

## 📎 Article

A detailed explanation of this project is available on Medium:
https://medium.com/@alexkpinto/12334c1e5896 
