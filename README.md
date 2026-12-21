## Fraud-Detection-Model
This Project is a *Credit Card Fraud Detection Model* trained on real and highly imbalanced data. It compares Logistic Regression, Random Forest and XGBoost by recall, precision and F1, with threshold tuning and SHAP explainability

### 1- About the problem
This Project trains a model to detect frauds in real credit cards transactions. The dataset has 284,807 transiction, but only 0,17% of then are fraud.

This imbalance changes how the model must be evaluated. A model that answares "not fraud" for every transiction has a 99,83% of accurate, but it never finds the fraud. This is why the accuracy is misleading here.

Instead, we will evaluate the model by the others metrics:
-*Recall:* of all frauds, how many the model found;
-*Precision:* of all transictions flagged as frauds, how many were really frauds;
-*F1:* the balance between the recall and the Precision;

### 2- Data 

O que você fez na preparação dos dados;
A comparação entre os modelos, com recall, precisão e F1 da classe de fraude;
O limiar de decisão escolhido e o que o SHAP mostrou;
O que você mudou em relação ao que a Expert fez.
