Fraud Detection using XGBoost
📌 Project Overview

This project focuses on building a fraud detection system using XGBoost classifiers.
The dataset (Fraud.csv) contains transaction records, and the objective is to predict whether a transaction is fraudulent or legitimate.

⚙️ Workflow

Data Cleaning

Checked and handled missing values, duplicates, and outliers.

Reduced multicollinearity using correlation analysis & VIF.

Feature Engineering

Created new variables such as sender/receiver balance changes.

Added binary indicators for zero balances.

Data Preprocessing

Scaled features using RobustScaler (handles outliers effectively).

Modeling

Trained two XGBoost classifiers with different hyperparameters.

Performed hyperparameter tuning for improved performance.

Evaluation Metrics

Accuracy, Precision, Recall, F1-score

ROC-AUC Curve

Confusion Matrix

📊 Results

XGBoost achieved strong classification performance compared to baseline models.

The tuned model improved recall for fraud detection, which is critical for minimizing false negatives.

Final results and visualizations are included in the notebook.
