## Online Payment Fraud Detection Project



📎 Dataset Link (CSV)

<a href="https://drive.google.com/file/d/133E0TDrfIjnhwRoGTw9OEozwBXUL38D8/view">csv</a>


# Project Overview

Fraud detection is a critical machine learning task where the goal is to identify fraudulent transactions from normal ones. This dataset contains hundreds of thousands of credit card transactions where only a small proportion are fraudulent (~0.17%), making it highly imbalanced. 


# Tools & Libraries

Python, Pandas, NumPy

Scikit-learn, XGBoost

Matplotlib, Seaborn

Imbalanced-learn (for sampling techniques)


 # Methodology

1. Data Loading & Inspection

Load creditcard.csv into a DataFrame

Check class imbalance

Inspect missing values and feature distributions



2. Preprocessing

Scale continuous features (Amount, Time)

Split data into train/test

Address class imbalance via techniques (e.g., SMOTE, undersampling)



3. Model Training

Train multiple classifiers (Logistic Regression, Random Forest, XGBoost)

Use stratified sampling to preserve class ratios



4. Evaluation

Evaluate models using:

ROC-AUC

Precision–Recall Curve

Confusion Matrix


#  Key Insights

The dataset is highly imbalanced — accuracy alone is misleading.

ROC-AUC and Precision-Recall are better evaluation metrics.

Sampling techniques (like SMOTE) help improve recall for the minority (fraud) class.





