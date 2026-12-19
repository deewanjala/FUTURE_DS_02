# Customer Churn Analysis and Predictive Modelling

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange)
![Project](https://img.shields.io/badge/Project-Future%20Interns-142C32)

## Project Overview

This project analyses customer churn in the telecommunications industry using the IBM Telco Customer Churn dataset.

The objective is to identify customer characteristics associated with churn, explore patterns in customer behaviour and develop machine learning models that can help predict customers who may be at risk of leaving.

The project was completed as part of the **Future Interns Data Science & Analytics Internship – Task 2**.

## Business Problem

Customer churn can affect revenue, customer relationships and long-term business performance.

Understanding which customer segments have higher churn rates can help businesses prioritise customer engagement and develop more informed retention strategies.

This project uses exploratory data analysis and predictive modelling to investigate customer churn patterns and evaluate the performance of two classification algorithms.

## Project Objectives

- Clean and prepare the customer dataset.
- Perform exploratory data analysis.
- Identify customer segments associated with higher churn.
- Examine relationships between tenure, contracts, services, charges and churn.
- Develop Logistic Regression and Random Forest models.
- Evaluate and compare model performance.
- Identify important predictive features.
- Provide actionable business recommendations.

## Dataset

**Source:** IBM Telco Customer Churn public dataset.

**Original dataset size:** 7,043 rows × 21 columns.

The dataset contains customer demographic information, account details, subscribed services, billing information and churn status.

The original CSV is not included in this repository. Refer to the dataset source below to obtain it.

[IBM Telco Customer Churn Dataset](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Programming and analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Interactive analysis |

## Repository Structure

```text
FUTURE_DS_02/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── notebooks/
│   ├── 01_customer_churn_data_cleaning.ipynb
│   └── 02_customer_churn_predictive_modeling.ipynb
│
├── outputs/
│   ├── figures/
│   │   ├── logistic_regression_coefficients.png
│   │   ├── random_forest_feature_importance.png
│   │   └── model_roc_curve.png
│   │
│   └── reports/
│       ├── model_performance_comparison.csv
│       ├── logistic_regression_classification_report.csv
│       ├── logistic_regression_confusion_matrix.csv
│       ├── random_forest_classification_report.csv
│       └── random_forest_confusion_matrix.csv
│
├── dashboards/
│
├── docs/
│   └── customer_churn_analysis_report.md
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Key Findings

The analysis covered 7,043 customer records.

| Finding | Result |
|---|---:|
| Overall churn rate | 26.54% |
| Customer retention rate | 73.46% |
| Month-to-month contract churn | 42.71% |
| Fiber optic customer churn | 41.89% |
| Electronic check user churn | 45.29% |
| First-year customer churn | 47.44% |

The findings indicate that churn was more prevalent among customers with shorter tenure, month-to-month contracts and certain service and payment characteristics.

These are observed associations and should not be interpreted as proof of causation.

## Predictive Modelling

Two classification algorithms were developed and evaluated.

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 73.81% | 76.01% |
| Precision | 50.43% | 53.66% |
| Recall | **78.34%** | 70.59% |
| F1-score | **61.36%** | 60.97% |
| ROC-AUC | **84.16%** | 83.43% |

### Selected Model: Logistic Regression

Logistic Regression was selected because it achieved higher recall, F1-score and ROC-AUC.

It identified 293 of the 374 actual churned customers in the test dataset, compared with 264 identified by Random Forest.

This makes it a useful candidate for retention prioritisation where identifying potential churners is an important objective.

## Visualisations

### Logistic Regression Coefficients

![Logistic Regression Coefficients](outputs/figures/logistic_regression_coefficients.png)

### Random Forest Feature Importance

![Random Forest Feature Importance](outputs/figures/random_forest_feature_importance.png)

### Model ROC Curve Comparison

![ROC Curve Comparison](outputs/figures/model_roc_curve.png)

## Business Recommendations

1. Prioritise retention engagement for month-to-month contract customers.
2. Strengthen onboarding and early engagement for new customers.
3. Investigate service quality and customer experience among fiber optic users.
4. Review the electronic check payment experience.
5. Evaluate customer awareness and satisfaction with online security and technical support services.
6. Use validated churn predictions to prioritise retention outreach.

## Project Report

The detailed analytical report is available at:

`docs/customer_churn_analysis_report.md`

It documents the dataset, cleaning procedures, exploratory findings, modelling methodology, evaluation results, feature interpretation, recommendations and limitations.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/deewanjala/FUTURE_DS_02.git
cd FUTURE_DS_02
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Obtain the dataset

Download the IBM Telco Customer Churn CSV from the dataset source and place it in:

```text
data/raw/Telco-Customer-Churn.csv
```

Run the notebooks in numerical order, beginning with the data cleaning notebook.

## Limitations

- The dataset is a snapshot rather than a monthly customer history.
- Explicit customer churn reasons are not provided.
- Observed associations do not establish causal relationships.
- Model evaluation used a single stratified train-test split.
- The default classification threshold was used; further threshold optimisation may improve business suitability.

## Author

**Diana Wanjala**  
Statistics and Data Analytics  
Kenya

GitHub: [@deewanjala](https://github.com/deewanjala)



*Developed as part of the Future Interns Data Science & Analytics Internship – Task 2.*