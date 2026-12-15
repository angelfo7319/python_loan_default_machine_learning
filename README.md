
# Loan Default Prediction Using Machine Learning

## Overview

This project uses machine learning to predict loan default risk based on financial information and borrower characteristics.

The goal is to determine whether a borrower is likely to default on a loan by analyzing factors such as loan amount, interest rate, property value, income, credit score, loan type, and creditworthiness.

Two machine learning classification algorithms, Logistic Regression and Random Forest, are implemented and compared to determine which model performs better at predicting loan default outcomes.

## Dataset

- **Dataset:** [Loan Default Dataset](https://www.kaggle.com/datasets/yasserh/loan-default-dataset)
- **Source:** Kaggle
- **Target Variable:** Status (Loan Default Status)

The dataset contains financial and borrower information used to train and evaluate the machine learning models.

### Features Used

- Loan Amount
- Interest Rate
- Property Value
- Income
- Credit Score
- Loan-to-Value Ratio (LTV)
- Loan Type
- Loan Purpose
- Loan Term
- Security Type
- Age
- Credit Worthiness

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- KaggleHub

## Project Workflow

### 1. Data Collection & Exploration

- Downloaded the Loan Default dataset using KaggleHub.
- Loaded the dataset into a Pandas DataFrame.
- Examined data types and available features.
- Identified missing values and duplicate records.

### 2. Data Preprocessing

- Removed irrelevant columns.
- Handled missing numerical values using median imputation.
- Removed duplicate records.
- Converted age ranges into numerical values using their midpoints.
- Converted monthly income into yearly income.
- Encoded categorical variables using Label Encoding.
- Standardized numerical features using StandardScaler.

### 3. Exploratory Data Analysis

Used data visualization to better understand the dataset and identify relationships between financial attributes.

Visualizations included:
- Categorical feature distribution charts.
- Histograms of numerical attributes.
- Correlation heatmaps.
- Loan default distribution analysis.

### 4. Logistic Regression Model

Implemented a Logistic Regression classifier to predict loan default status.

Model configuration:
- Maximum iterations: 2,000
- Class weighting: Balanced
- Training/Test Split: 80/20
- Random State: 42
- Stratified sampling

The model was evaluated using accuracy, confusion matrices, and classification reports.

### 5. Random Forest Model

Implemented a Random Forest Classifier to compare its performance against Logistic Regression.

Model configuration:
- Number of estimators: 200
- Random State: 42
- Training/Test Split: 80/20
- Stratified sampling

The model was evaluated using accuracy, confusion matrices, and classification reports.

### 6. Model Comparison & Feature Importance

Compared both models to determine which performed better on the loan default dataset.

Also examined feature importance to identify which financial attributes contributed most to the Random Forest model's predictions.

## Results

The recorded notebook results showed the following:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 57% |
| Random Forest | 92% |

The Random Forest model significantly outperformed Logistic Regression on this dataset.

This suggests that Random Forest was better able to identify complex relationships between the numerical and categorical features in the dataset.

## Conclusion

This project demonstrates how machine learning can be applied to financial data to identify potential loan default risks.

By implementing and comparing Logistic Regression and Random Forest, the project highlights the differences between two classification approaches.

Random Forest achieved the higher reported accuracy of 92%, making it the stronger-performing model in this experiment.

## How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook using Google Colab or Jupyter Notebook.
3. Install the required dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kagglehub
```

4. Run the notebook cells in order.
5. Allow KaggleHub to download the dataset.

## Author

**Angel Flores**

Machine Learning - Loan Default Prediction Project
