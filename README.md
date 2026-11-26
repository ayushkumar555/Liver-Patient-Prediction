
# Liver Patient Prediction

## Project Overview

This project aims to predict whether a person is likely to have liver disease using patient health-related attributes and machine learning algorithms.

The project uses the Indian Liver Patient Dataset (ILPD) to perform data analysis, preprocessing, feature engineering, model training, evaluation, and model comparison.

The goal is to explore patient data and develop machine learning models that can help identify patterns associated with liver disease.

## Business Problem

Liver diseases can affect individuals due to various factors, including lifestyle, metabolic conditions, and other health-related factors.

Early identification of potential liver disease can help support timely medical evaluation. This project uses machine learning techniques to analyze patient data and predict liver disease status.

This model is intended for educational and analytical purposes and is not a substitute for professional medical diagnosis.

## Dataset Information

- Dataset Name: Indian Liver Patient Dataset (ILPD)
- Total Rows: 583
- Total Columns: 11
- Target Variable: liver_patient

### Features

| Feature | Description |
|---|---|
| Age of the patient | Age of the patient in years |
| Gender of the patient | Gender of the patient |
| Total Bilirubin | Total bilirubin level |
| Direct Bilirubin | Direct bilirubin level |
| Alkaline Phosphotase | Alkaline phosphatase level |
| Alamine Aminotransferase | ALT level |
| Aspartate Aminotransferase | AST level |
| Total Proteins | Total protein level |
| Albumin | Albumin level |
| Albumin and Globulin Ratio | Albumin-to-globulin ratio |
| liver_patient | Target variable indicating liver disease status |

### Target Variable

The target variable was converted into binary format:

- 1 = Liver Patient
- 0 = Non-Liver Patient

## Project Workflow

### 1. Data Loading and Basic Inspection

- Imported the dataset.
- Checked dataset dimensions.
- Examined data types.
- Checked missing values.
- Performed basic statistical analysis.

### 2. Exploratory Data Analysis (EDA)

Performed univariate, bivariate, and multivariate analysis to understand:

- Feature distributions.
- Target variable distribution.
- Gender distribution.
- Relationships between liver-related biomarkers.
- Correlations between features.
- Outliers and data patterns.

### 3. Feature Engineering

Performed feature engineering to improve the quality of input features.

- Created the `Globulin` feature using Total Proteins and Albumin.
- Created the `AST_ALT_Ratio` feature using AST and ALT.
- Removed redundant features to reduce multicollinearity.

### 4. Data Preprocessing

- Split the dataset into input features and target variable.
- Performed train-test splitting.
- Handled outliers using the IQR-based clipping method.
- Encoded categorical features.
- Applied power transformation to selected skewed features.
- Applied StandardScaler for feature scaling.
- Handled class imbalance using SMOTE.

### 5. Model Building

The following machine learning algorithms were evaluated:

- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

### 6. Model Evaluation

Models were evaluated using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

Cross-validation and hyperparameter tuning were also performed to evaluate and improve model performance.

## Model Performance

Logistic Regression achieved the following test results in the project:

| Metric | Score |
|---|---:|
| Test Accuracy | 70.09% |
| Test Precision | 84.21% |
| Test Recall | 74.00% |
| Test F1-Score | 78.53% |
| Train Accuracy | 70.97% |

XGBoost achieved the highest mean cross-validation score among the evaluated models:

- Mean CV Score: 81.00%
- Standard Deviation: 0.0456

Multiple machine learning models were compared to understand their performance and generalization ability.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Imbalanced-learn
- Jupyter Notebook

## Repository Structure

```text
Liver-Patient-Prediction/
│
├── Indian Liver Patient Dataset (ILPD).csv
├── Liver Patients Prediction.ipynb
└── README.md
```

## Conclusion

This project demonstrates an end-to-end machine learning workflow for liver disease prediction, including data exploration, preprocessing, feature engineering, handling class imbalance, model training, cross-validation, hyperparameter tuning, and performance evaluation.

The analysis highlights the importance of selecting appropriate machine learning techniques and evaluation metrics when working with medical datasets.

## Author

Ayush Kumar
