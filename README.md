# Credit Card Fraud Detection using Statistical Anomaly Detection

Statistical anomaly detection pipeline for identifying fraudulent financial transactions using Generalized Linear Models (GLM), diagnostic statistics, and machine learning techniques.

---

## Project Overview

Financial fraud is a highly imbalanced classification problem where fraudulent transactions represent only a tiny fraction of all transactions. This project develops an interpretable anomaly detection pipeline that combines statistical modeling with machine learning techniques to identify suspicious transactions while maintaining reproducibility and transparency.

The workflow includes data preprocessing, statistical modeling, anomaly detection, model evaluation, and visualization of performance metrics.

---

## Dataset

This project uses the **Credit Card Fraud Detection** dataset available on Kaggle.

Dataset characteristics:

- **284,807** transactions
- **492** fraudulent transactions (~0.17%)
- **30** input features
- Highly imbalanced binary classification problem

Features include:

- PCA-transformed variables (`V1`–`V28`)
- Transaction amount
- Transaction timestamp

Target variable:

- **0** – Legitimate transaction
- **1** – Fraudulent transaction

> **Note:** The dataset is not included in this repository due to Kaggle licensing restrictions.

---

## Key Features

- Statistical fraud detection using Generalized Linear Models (GLM)
- Residual and influence diagnostics for anomaly detection
- Isolation Forest for unsupervised anomaly detection
- SMOTE-based handling of class imbalance
- ROC and Precision–Recall evaluation
- Modular utility functions for reusable workflows
- Docker-based reproducible environment

---

## Technologies Used

- Python
- Statsmodels
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Docker
- Jupyter Notebook

---

## Repository Structure

```text
.
├── AnomalyDetection_utils.py
├── AnomalyDetection.API.ipynb
├── AnomalyDetection.API.md
├── AnomalyDetection.example.ipynb
├── AnomalyDetection.example.md
├── Dockerfile
├── requirements.txt
└── README.md
```

---

## Running the Project

### Clone the repository

```bash
git clone <repository-url>
cd financial-fraud-anomaly-detection
```

### Install dependencies

Using Docker:

```bash
docker build -t fraud-detection .
docker run -p 8888:8888 fraud-detection
```

or install locally

```bash
pip install -r requirements.txt
```

Download the Kaggle dataset and place `creditcard.csv` in the project directory before running the notebooks.

Run the notebooks in the following order:

1. `AnomalyDetection.API.ipynb`
2. `AnomalyDetection.example.ipynb`

---

## Results

The implemented workflow demonstrates strong performance on a highly imbalanced fraud detection dataset.

Performance highlights include:

- ROC-AUC: **0.986**
- Precision–Recall AUC: **0.777**
- Statistical diagnostics for anomaly identification
- Interpretable fraud detection using GLM residual analysis

---

## Future Improvements

- Hyperparameter optimization
- Real-time fraud scoring API
- Explainable AI (SHAP/LIME)
- Cloud deployment using AWS or Azure

---

## Project Background

This repository contains my implementation of a statistical anomaly detection pipeline developed using the Credit Card Fraud Detection dataset. The project was originally completed as part of my graduate studies in Data Science at the University of Maryland and is maintained here as part of my professional portfolio.

---

## Author

**Harshini Karella**

M.S. Data Science  
University of Maryland, College Park