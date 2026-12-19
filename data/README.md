# Dataset Documentation

## Dataset Name

IBM Telco Customer Churn

## Source

The dataset is publicly available from the IBM Telco Customer Churn repository:

https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv

## Dataset Description

The dataset contains telecommunications customer records covering demographics, account information, subscribed services, billing details and customer churn status.

**Original dataset dimensions:** 7,043 rows × 21 columns.

**Target variable:** `Churn`

- `Yes`: Customer churned.
- `No`: Customer remained with the company.

## Data Preparation

The original dataset was examined and cleaned using Python and Pandas.

Key preparation steps included:

- Checking for missing values.
- Checking for duplicate records and customer identifiers.
- Converting `TotalCharges` to a numeric variable.
- Replacing 11 blank `TotalCharges` values with zero because those customers had zero tenure.
- Saving the cleaned dataset for exploratory analysis and predictive modelling.

All 7,043 customer records were retained.

## Local File Locations

After downloading the original dataset, place it at:

`data/raw/Telco-Customer-Churn.csv`

The cleaned dataset is saved locally at:

`data/processed/telco_customer_churn_cleaned.csv`

## Repository Data Policy

The raw and processed CSV files are excluded from Git tracking through `.gitignore`.

This repository contains the analysis notebooks, visualisations, model evaluation outputs and documentation. Users should obtain the original dataset from the source link and run the notebooks to reproduce the analysis.

## Usage Note

This dataset is used for educational and analytical purposes. Consult the original source repository for applicable usage terms and attribution requirements.