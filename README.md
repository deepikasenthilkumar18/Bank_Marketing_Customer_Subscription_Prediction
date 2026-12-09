# Bank_Marketing_Customer_Subscription_Prediction
My first Machine Learning project using Python and Google Colab.

# Bank Marketing – Customer Subscription Prediction

## Project Overview
This project uses Machine Learning classification algorithms to predict whether a customer will subscribe to a term deposit based on bank marketing campaign data.

The project explores different feature selection techniques and compares the performance of multiple classification algorithms using cross-validation.

## Dataset
- **Source:** [UCI Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- **Task:** Binary Classification
- **Target Variable:** `y` (Yes/No)
- **Dataset Size:** 41,176 records after duplicate removal.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Data Preprocessing
- Duplicate removal
- Categorical feature encoding using OneHotEncoder
- Numerical feature scaling using StandardScaler

## Feature Selection Methods
Five approaches were evaluated:
1. All Features
2. Correlation-Based Feature Selection
3. Filter Method (SelectKBest)
4. Wrapper Method (RFE)
5. Embedded Method (SelectFromModel)

## Classification Algorithms
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)

## Model Evaluation
Models were evaluated using:
- 5-Fold Stratified Cross-Validation
- 10-Fold Stratified Cross-Validation

Performance metrics:
- Accuracy
- Precision
- Recall
- F1 Score

A total of 40 experimental combinations were evaluated.

## Best Result
The highest F1 score obtained in the experiments was **0.573624**, using:
- Feature Selection: Wrapper (RFE)
- Classifier: Random Forest
- Cross-Validation: 5-Fold

## Conclusion
This project compares different feature selection techniques and classification algorithms for predicting customer term deposit subscriptions. The results demonstrate that model performance can vary depending on the feature selection method and classifier used.

## Project Files
- `Bank_Marketing_Customer_Subscription_Prediction.ipynb` – Complete implementation.
- `bank_mlproject_result.csv` – Experimental results.
  
