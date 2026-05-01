# Credit Card Fraud Detection Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.11-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.4-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-3.2-green)

## Overview
A machine learning case study comparing **Random Forest** and **XGBoost** 
classifiers for detecting fraudulent credit card transactions.

## Problem Statement
Credit card fraud detection is extremely challenging because:
- Only 0.172% of transactions are fraudulent
- Standard accuracy is useless (99.8% accuracy by predicting nothing)
- We need high Recall to catch actual fraud cases

## Dataset
- **Source:** ULB Machine Learning Group via Kaggle
- **Size:** 284,807 transactions
- **Fraud cases:** 492 (0.172%)
- **Features:** 30 (V1-V28 PCA components + Time + Amount)

## Results

### Baseline Performance
| Classifier | Precision | Recall | F1 Score |
|---|---|---|---|
| Random Forest | 0.960 | 0.766 | 0.852 |
| XGBoost | 0.920 | 0.823 | 0.868 |

### After Hyperparameter Tuning
| Classifier | Precision | Recall | F1 Score |
|---|---|---|---|
| Random Forest | 0.906 | 0.793 | 0.847 |
| XGBoost | 0.882 | 0.863 | 0.872 |

## Conclusion
XGBoost outperforms Random Forest with:
- Higher Recall (0.863 vs 0.793) — catches more actual fraud
- Higher F1 Score (0.872 vs 0.847) — better overall balance

## How to Run

### 1. Clone the repository
git clone https://github.com/yourusername/credit-card-fraud-detection.git

### 2. Install dependencies
pip install -r requirements.txt

### 3. Download the dataset
Download creditcard.csv from Kaggle and place it in the project folder:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

### 4. Run the notebook
Open fraud_detection.ipynb in VS Code or Jupyter and run all cells.

## Project Structure
credit-card-fraud-detection/
├── fraud_detection.ipynb   # Main notebook
├── requirements.txt        # Python dependencies
├── README.md              # Project description
└── class_distribution.png # Generated chart

## Technologies Used
- Python 3.11
- pandas — data manipulation
- scikit-learn — machine learning pipelines
- XGBoost — gradient boosting classifier
- matplotlib — data visualization

## Author
Vedulla Tarun
IU International University of Applied Sciences