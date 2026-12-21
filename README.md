## Fraud-Detection-Model
This Project is a *Credit Card Fraud Detection Model* trained on real and highly imbalanced data. It compares Logistic Regression, Random Forest and XGBoost by recall, precision and F1, with threshold tuning and SHAP explainability. The full analysis is in `Fraud-Detection.ipynb`.

## 1- About the problem
This Project trains a model to detect frauds in real credit cards transactions. The dataset has 284,807 transactions, but only 0.17% of them are fraud.

This imbalance changes how the model must be evaluated. A model that answers "not fraud" for every transaction is 99.83% accurate, but it never finds the fraud. This is why the accuracy is misleading here.

Instead, we will evaluate the model by the following metrics:
- *Recall:* of all frauds, how many the model found;
- *Precision:* of all transactions flagged as frauds, how many were really frauds;
- *F1:* the balance between the recall and the Precision;

## 2- Data Preparation
- Created the `Amount_log` feature to reduce the skewness of transaction amounts (many small purchases and a few very high purchases)
- Split the data into training (70%) and test(30%) sets
- Standardized the data after the train/test split, to avoid data leakage

## 3 - Model Comparison

Fraud class metrics on the test set:

| Model | Precision | Recall | F1 |
|---|---|---|---|
| Logistic Regression (baseline) | 0.86 | 0.62 | 0.72 |
| Random Forest (`class_weight='balanced'`) | 0.71 | 0.80 | 0.75 |
| XGBoost | 0.94 | 0.78 | 0.85 |

XGBoost had the best balance between the Precision and the Recall (*highest F1*).
Random Forest found slightly more frauds (*highest Recall*), but flagged more normal transactions as fraud (*lowest Precision*).


## 4 - Decision Threshold

By default, the model flags a transaction as fraud when its probability is above *0.50*. In the Pipeline with Logistic Regression, I lowered this threshold to *0.30*

| Threshold | Precision | Recall | F1 |
|---|---|---|---|
| 0.5 | 0.86 | 0.62 | 0.72 |
| 0.3 | 0.80 | 0.66 | 0.72 |

With the lower threshold, the model found more frauds (*highest Recall*), but flagged more normal transactions as fraud (*lowest Precision*). In fraud detection this trade-off is usually worth it, because missing a fraud tends to cost more than reviewing a normal transaction

## 5 -  What SHAP Showed
SHAP showed that the features with more weight in XGBoost's decisions are: **V14, V4, V12 and V10**. In frauds, V14, V12 and V10 have much lower values than in the normal transactions (V14 has mean of -6.7 in frauds, against about 0 in normal transactions), and V4 has higher values. Since the features V1 to V28 were transformed by PCA, it's impossible to know what each one means, but SHAP shows which patterns the model uses to identify a fraud

## 6 - What I Changed from the Expert's Approach
- **Avoided Data Leakage**: standardized after the train/test split, fitting the `StandardScaler` only on the train
- **Removed duplicated columns**: the model uses only the `Amount_log`, instead of `Amount`, `Amount_scaled` and `Amount_log` at the same time
- *Applied the 0.3 threshold on the Pipeline's probabilities*, that is, on the standardized model