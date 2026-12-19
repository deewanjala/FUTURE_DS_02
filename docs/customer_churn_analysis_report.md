# Customer Churn Analysis and Predictive Modelling

**Project:** Future Interns – Data Science & Analytics Internship, Task 2  
**Dataset:** IBM Telco Customer Churn  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  
**Project Type:** Exploratory Data Analysis and Predictive Modelling


## 1. Executive Summary

Customer churn is an important business challenge in the telecommunications industry because losing existing customers can affect revenue, customer relationships and long-term business performance.

This project analyses the IBM Telco Customer Churn dataset to identify customer characteristics associated with churn and develop machine learning models that can help identify customers at risk of leaving.

The dataset contains **7,043 customer records**, of which **1,869 customers (26.54%) churned**, while **5,174 customers (73.46%) remained with the company**.

Exploratory analysis identified several customer segments with comparatively high churn rates. These included customers on month-to-month contracts, customers using fiber optic internet, and customers paying through electronic checks.

Two classification models were developed and evaluated: Logistic Regression and Random Forest. Logistic Regression achieved a recall of **78.34%**, an F1-score of **61.36%**, and a ROC-AUC of **84.16%**. It was selected as the preferred model because its higher recall makes it more suitable for identifying customers who may be at risk of leaving.

The findings provide a basis for targeted customer retention strategies and demonstrate how data analytics and predictive modelling can support business decision-making.

## 2. Project Objectives

The main objectives were to:

1. Examine customer demographics, account information and subscribed services.
2. Measure the overall customer churn rate.
3. Identify customer segments associated with higher churn.
4. Explore relationships between customer tenure, contract type, payment method, service subscriptions and churn.
5. Develop Logistic Regression and Random Forest classification models.
6. Compare model performance using appropriate classification metrics.
7. Identify important predictive features and translate the findings into actionable business recommendations.

## 3. Project Scope

The analysis covers data preparation, exploratory data analysis, predictive modelling and interpretation of results.

The project uses historical customer records from the IBM Telco Customer Churn dataset. The analysis focuses on identifying patterns and characteristics associated with customer churn and evaluating the ability of machine learning models to classify customers according to churn status.

The project does not establish the actual reasons individual customers left the company. Instead, it examines observable customer characteristics and service patterns that are statistically associated with churn.

## 4. Dataset Description

The project uses the IBM Telco Customer Churn dataset, a publicly available telecommunications customer dataset.

The original dataset contains:

- **7,043 customer records**
- **21 columns**
- **19 predictor variables**
- **1 customer identifier:** `customerID`
- **1 target variable:** `Churn`

The variables cover several categories:

| Category | Examples |
|---|---|
| Demographics | Gender, Senior Citizen, Partner, Dependents |
| Account information | Tenure, Contract, Paperless Billing, Payment Method |
| Charges | Monthly Charges, Total Charges |
| Telephone services | Phone Service, Multiple Lines |
| Internet services | Internet Service, Online Security, Online Backup, Device Protection, Tech Support, Streaming TV, Streaming Movies |
| Target | Churn |

The target variable indicates whether a customer left the company:

- `Yes` – Customer churned.
- `No` – Customer remained with the company.

The `customerID` column was excluded from predictive modelling because it is an identifier rather than a meaningful customer characteristic.

## 5. Data Preparation and Cleaning

Data preparation was conducted before exploratory analysis and model development.

The following procedures were performed:

1. Loaded the original CSV dataset into Python using Pandas.
2. Examined the dataset dimensions, column names, data types and missing values.
3. Checked for duplicate records and duplicate customer identifiers.
4. Investigated missing values in the `TotalCharges` column.
5. Converted `TotalCharges` into a numeric variable.
6. Addressed the 11 blank `TotalCharges` values. These records belonged to customers with zero tenure, so the missing values were replaced with zero.
7. Verified that the cleaned dataset contained no duplicate records or duplicate customer identifiers.
8. Saved the cleaned dataset as `telco_customer_churn_cleaned.csv` in the processed data directory.

All **7,043 customer records** were retained after cleaning.

## 6. Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand the distribution of customer churn and examine how churn rates varied across customer characteristics.

### 6.1 Overall Customer Churn

The dataset contained 7,043 customers.

| Customer Status | Number of Customers | Percentage |
|---|---:|---:|
| Retained | 5,174 | 73.46% |
| Churned | 1,869 | 26.54% |
| **Total** | **7,043** | **100.00%** |

The overall churn rate was **26.54%**, meaning approximately one in four customers in the dataset had left the company.

### 6.2 Contract Type

Contract type showed a substantial association with customer churn.

| Contract Type | Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| Month-to-month | 3,875 | 1,655 | 42.71% |
| One year | 1,473 | 166 | 11.27% |
| Two year | 1,695 | 48 | 2.83% |

Customers on month-to-month contracts had a considerably higher churn rate than customers on longer-term contracts.

### 6.3 Customer Tenure

Churn rates were examined across four tenure groups.

| Tenure Group | Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| 0–12 months | 2,186 | 1,037 | 47.44% |
| 13–24 months | 1,024 | 294 | 28.71% |
| 25–48 months | 1,594 | 325 | 20.39% |
| 49–72 months | 2,239 | 213 | 9.51% |

The results show that customers with shorter tenure had higher observed churn rates. The first-year customer group recorded the highest rate.

### 6.4 Monthly Charges

Average monthly charges differed between retained and churned customers.

| Customer Status | Average Monthly Charges |
|---|---:|
| Retained | 61.27 |
| Churned | 74.44 |

Customers who churned had higher average monthly charges than retained customers. This is an observed association and does not establish that higher charges caused customers to leave.

### 6.5 Internet Service

| Internet Service | Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| Fiber optic | 3,096 | 1,297 | 41.89% |
| DSL | 2,421 | 459 | 18.96% |
| No internet service | 1,526 | 113 | 7.40% |

Fiber optic customers had a higher observed churn rate than customers using DSL or customers without internet service.

### 6.6 Payment Method

| Payment Method | Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| Electronic check | 2,365 | 1,071 | 45.29% |
| Mailed check | 1,612 | 308 | 19.11% |
| Bank transfer (automatic) | 1,544 | 258 | 16.71% |
| Credit card (automatic) | 1,522 | 232 | 15.24% |

Electronic check users had the highest churn rate among the payment groups examined.

### 6.7 Additional Service Characteristics

Customers without certain support and security services also showed higher observed churn rates.

| Service Characteristic | Churn Rate |
|---|---:|
| No online security | 41.77% |
| No tech support | 41.64% |
| No online backup | 39.93% |
| No device protection | 39.13% |

These results suggest that service subscriptions and customer support arrangements may be useful indicators when examining churn patterns.

### 6.8 Summary of Exploratory Findings

The highest churn rates were observed among:

- Electronic check users: **45.29%**
- Customers on month-to-month contracts: **42.71%**
- Fiber optic internet customers: **41.89%**
- Customers without online security: **41.77%**
- Customers without tech support: **41.64%**

These categories overlap and should not be added together. The findings describe associations in the dataset rather than independent causal effects.


## 7. Predictive Modelling Methodology

Two supervised machine learning classification algorithms were developed to predict customer churn:

1. Logistic Regression
2. Random Forest Classifier

The target variable was encoded as a binary variable:

- `0` – Customer retained.
- `1` – Customer churned.

The `customerID` and `Churn` columns were excluded from the predictor dataset. This left 19 predictor variables.

### 7.1 Training and Testing Data

The cleaned dataset was divided into training and testing subsets using a stratified train-test split.

| Dataset | Records | Percentage |
|---|---:|---:|
| Training | 5,634 | 80% |
| Testing | 1,409 | 20% |
| **Total** | **7,043** | **100%** |

Stratification was used to preserve the original distribution of the churn target variable across both subsets.

The random state was set to `42` to ensure reproducibility.

### 7.2 Data Preprocessing

A preprocessing pipeline was developed using Scikit-learn's `ColumnTransformer` and `Pipeline`.

**Numerical variables**

The numerical variables were:

- SeniorCitizen
- Tenure
- MonthlyCharges
- TotalCharges

Missing numerical values were handled using median imputation, followed by standard scaling.

**Categorical variables**

Categorical variables were handled using:

- Most-frequent-value imputation.
- One-hot encoding.
- `handle_unknown="ignore"` to accommodate previously unseen categories during prediction.

The preprocessing steps were integrated into each model pipeline to ensure that transformations were learned from the training data.

### 7.3 Logistic Regression

Logistic Regression was trained as the first classification model.

The model used:

- Maximum iterations: 2,000
- Class weighting: Balanced
- Random state: 42

Balanced class weighting was applied to account for the unequal distribution of retained and churned customers.

### 7.4 Random Forest

A Random Forest Classifier was developed as the second model.

The model used:

- Number of trees: 300
- Minimum samples per leaf: 2
- Class weighting: Balanced
- Random state: 42
- Parallel processing: Enabled

Random Forest was included to evaluate a tree-based ensemble approach and compare its predictive performance with Logistic Regression.

## 8. Model Evaluation

The models were evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Overall proportion of correct predictions |
| Precision | Proportion of predicted churners who actually churned |
| Recall | Proportion of actual churners correctly identified |
| F1-score | Harmonic mean of precision and recall |
| ROC-AUC | Ability to distinguish between retained and churned customers across classification thresholds |

Recall was particularly important because failing to identify customers who eventually churn may reduce opportunities for timely retention interventions.

### 8.1 Logistic Regression Results

The Logistic Regression model achieved the following performance:

| Metric | Score |
|---|---:|
| Accuracy | 73.81% |
| Precision | 50.43% |
| Recall | 78.34% |
| F1-score | 61.36% |
| ROC-AUC | 84.16% |

The model correctly identified 293 of the 374 churned customers in the test dataset.

Its recall of 78.34% indicates that it identified a substantial proportion of customers who actually churned.

### 8.2 Random Forest Results

The Random Forest model achieved the following performance:

| Metric | Score |
|---|---:|
| Accuracy | 76.01% |
| Precision | 53.66% |
| Recall | 70.59% |
| F1-score | 60.97% |
| ROC-AUC | 83.43% |

The model correctly identified 264 of the 374 churned customers in the test dataset.

Random Forest achieved higher accuracy and precision than Logistic Regression, but its recall, F1-score and ROC-AUC were lower.

### 8.3 Model Performance Comparison

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 73.81% | 76.01% |
| Precision | 50.43% | 53.66% |
| Recall | **78.34%** | 70.59% |
| F1-score | **61.36%** | 60.97% |
| ROC-AUC | **84.16%** | 83.43% |

Logistic Regression was selected as the preferred model because it achieved higher recall, F1-score and ROC-AUC.

Although Random Forest achieved better accuracy and precision, Logistic Regression identified 29 more actual churned customers in the test dataset.

This makes Logistic Regression a more suitable initial choice when the business objective prioritises identifying customers at risk of leaving. However, its higher number of false-positive predictions means retention teams should also consider the cost and capacity of contacting customers who may not churn.

### 8.4 Confusion Matrix Analysis

The confusion matrices provide further insight into the models' classification performance.

**Logistic Regression**

| Actual / Predicted | Retained | Churned |
|---|---:|---:|
| Actual Retained | 747 | 288 |
| Actual Churned | 81 | 293 |

**Random Forest**

| Actual / Predicted | Retained | Churned |
|---|---:|---:|
| Actual Retained | 807 | 228 |
| Actual Churned | 110 | 264 |

Logistic Regression identified more actual churners but also classified more retained customers as potential churners.

Random Forest produced fewer false positives but missed more actual churners.

The choice between the models therefore depends on the business cost of missed churners compared with unnecessary retention outreach.

## 9. Feature Importance and Model Interpretation

Feature analysis was performed to understand which customer characteristics contributed most to model predictions.

### 9.1 Logistic Regression Coefficients

The Logistic Regression coefficients were examined to identify features associated with higher or lower predicted churn.

Among the positive coefficients, notable features included:

- Fiber optic internet service.
- Month-to-month contracts.
- Electronic check payment.
- Absence of online security.
- Absence of tech support.

Notable negative coefficients included:

- Customer tenure.
- Two-year contracts.
- DSL internet service.

The coefficients describe adjusted associations within the fitted model. Numerical variables were standardised, so their odds ratios correspond to a one-standard-deviation increase. One-hot encoded variables also require careful interpretation because categories are represented by multiple indicators.

### 9.2 Random Forest Feature Importance

The leading features by Random Forest importance were:

| Feature | Importance |
|---|---:|
| Tenure | 0.1303 |
| TotalCharges | 0.1229 |
| MonthlyCharges | 0.0981 |
| Month-to-month contract | 0.0962 |
| Two-year contract | 0.0473 |
| No online security | 0.0468 |
| No tech support | 0.0377 |
| Fiber optic internet | 0.0366 |
| Electronic check payment | 0.0326 |

Tenure, TotalCharges and MonthlyCharges were among the most influential predictive features.

Feature importance indicates how useful a variable was to the fitted model's predictions. It does not establish causation or show the direction of a relationship.

TotalCharges is also strongly related to customer tenure, which should be considered when interpreting its importance.

### 9.3 ROC Curve Analysis

The ROC curves were used to compare the ability of both models to distinguish between retained and churned customers across different classification thresholds.

- Logistic Regression ROC-AUC: **0.8416**
- Random Forest ROC-AUC: **0.8343**

Both models demonstrated useful discriminatory ability, with Logistic Regression achieving the higher ROC-AUC score.

## 10. Business Recommendations

Based on the exploratory analysis and predictive modelling results, the following recommendations are proposed.

### 10.1 Strengthen Retention of Month-to-Month Customers

Month-to-month customers recorded a churn rate of 42.71%.

The company should consider introducing targeted retention programmes, loyalty incentives and suitable longer-term contract options to encourage customer commitment.

### 10.2 Improve Support for New Customers

Customers with 0–12 months of tenure recorded the highest churn rate at 47.44%.

The company should strengthen customer onboarding, provide early engagement support and monitor customer satisfaction during the first year.

### 10.3 Investigate Fiber Optic Customer Experience

Fiber optic customers recorded a churn rate of 41.89%.

The company should investigate service quality, pricing, reliability and customer support experiences within this segment before introducing targeted improvements.

### 10.4 Review Electronic Check Payment Experience

Electronic check users recorded the highest payment-method churn rate at 45.29%.

The company should investigate possible payment-related friction and consider promoting convenient automatic payment options where appropriate.

### 10.5 Strengthen Customer Support and Security Services

Customers without online security and tech support recorded relatively high churn rates.

The company should evaluate customer awareness, accessibility and satisfaction with these services. Suitable service bundles and support improvements may help address customer needs.

### 10.6 Use Predictive Analytics for Retention Prioritisation

The selected Logistic Regression model can help identify customers with elevated predicted churn risk.

The company could use these predictions to prioritise retention outreach, subject to appropriate validation and operational capacity.

Predictions should support, rather than replace, customer service judgement. Retention campaigns should be monitored to assess whether interventions produce measurable improvements.

## 11. Project Limitations

Several limitations should be considered when interpreting the findings.

1. **Snapshot dataset:** The dataset provides customer records at a particular point rather than a complete monthly history. It does not support a true longitudinal churn analysis.
2. **Limited churn explanations:** The dataset does not contain explicit reasons explaining why individual customers left.
3. **Association versus causation:** Observed relationships between customer characteristics and churn do not establish causal effects.
4. **Single train-test split:** Model evaluation used one stratified 80:20 train-test split. Additional validation, such as cross-validation, could provide a more robust assessment.
5. **Classification threshold:** The default classification threshold was used. Threshold optimisation could improve alignment with specific retention campaign objectives.
6. **Model interpretability:** Feature importance and coefficients provide useful insights, but correlated predictors and encoded categories require careful interpretation.
7. **Operational evaluation:** The project does not measure the financial costs of retention campaigns or the actual impact of interventions on customer retention.

## 12. Conclusion

This project applied exploratory data analysis and supervised machine learning to examine customer churn in the IBM Telco Customer Churn dataset.

The analysis found that 26.54% of customers in the dataset had churned. Higher churn rates were observed among month-to-month contract customers, fiber optic internet users, electronic check users and customers with shorter tenure.

Two classification models were developed and evaluated. Logistic Regression achieved a recall of 78.34% and ROC-AUC of 84.16%, while Random Forest achieved an accuracy of 76.01%.

Logistic Regression was selected as the preferred model because it identified a greater proportion of actual churners and achieved slightly stronger F1-score and ROC-AUC results.

Overall, the project demonstrates how exploratory analysis and predictive modelling can help businesses understand churn patterns, identify customers who may require attention and develop more informed retention strategies.

The findings provide a foundation for further work involving model validation, threshold optimisation, customer segmentation and the evaluation of targeted retention interventions.

## 13. Project Deliverables

The project includes the following analytical outputs:

- Cleaned customer churn dataset.
- Data cleaning and exploratory analysis notebook.
- Predictive modelling notebook.
- Logistic Regression coefficients visualisation.
- Random Forest feature importance visualisation.
- ROC curve comparison.
- Model performance comparison report.
- Classification reports and confusion matrices.
- Business recommendations and analytical report.

## 14. Dataset Source

**Dataset:** IBM Telco Customer Churn

**Source:** IBM Telco Customer Churn public dataset.

**Dataset URL:**  
https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv

The dataset is used for educational and analytical purposes. Users should consult the source repository for applicable dataset terms and attribution requirements.