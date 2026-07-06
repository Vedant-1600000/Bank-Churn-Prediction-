# 🏦 Bank Customer Churn Prediction

A machine learning project to predict whether a bank customer will churn (leave the bank) based on various customer attributes.

## 📊 Dataset

- **Source**: [Kaggle - Bank Customer Churn Prediction Challenge](https://www.kaggle.com/competitions/bank-customer-churn-prediction-challeng-zhenliu)
- **Training samples**: 15,000
- **Features**: 14 columns

### Features Description

| Feature | Description |
|---|---|
| `CustomerId` | Unique customer identifier |
| `Surname` | Customer's last name |
| `CreditScore` | Customer's credit score |
| `Geography` | Country (France, Germany, Spain) |
| `Gender` | Male / Female |
| `Age` | Customer's age |
| `Tenure` | Number of years with the bank |
| `Balance` | Account balance |
| `NumOfProducts` | Number of bank products used |
| `HasCrCard` | Whether customer has a credit card (1/0) |
| `IsActiveMember` | Whether customer is an active member (1/0) |
| `EstimatedSalary` | Estimated annual salary |
| `Exited` | **Target** — 1 if churned, 0 if retained |

## 🧠 Approach

- **Exploratory Data Analysis (EDA)**: Understanding distributions, correlations, and churn patterns
- **Feature Engineering**: Label encoding, scaling, and transformations
- **Modeling**: Classification models to predict customer churn
- **Evaluation**: Accuracy, AUC-ROC, and other classification metrics

## 📁 Project Structure

```
bank-churn-prediction/
│
├── bank-churn-prediction.ipynb   # Main Jupyter Notebook
├── Churn prediction .csv         # Dataset
└── README.md                     # Project documentation
```

## 🛠️ Libraries Used

- `numpy` — Numerical computations
- `pandas` — Data manipulation
- `matplotlib` — Data visualization
- `seaborn` — Statistical plots
- `scikit-learn` — Machine learning models
- `warnings` — Suppress warnings

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Vedant-1600000/Bank-Churn-Prediction-.git
   ```

2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```

3. Open the notebook:
   ```bash
   jupyter notebook bank-churn-prediction.ipynb
   ```

## 📈 Results

> Model training and evaluation results are available inside the notebook.

## 👤 Author

**Vedant** — [GitHub Profile](https://github.com/Vedant-1600000)

---
⭐ If you found this helpful, please consider giving the repo a star!
