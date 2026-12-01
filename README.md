# Credit Card Fraud Detection

## Overview

This project uses Machine Learning classification algorithms to detect fraudulent credit card transactions.

The goal is to classify transactions into two categories:
- Fraudulent
- Non-Fraudulent

## Dataset

- Number of records: 555,719
- Number of columns: 23
- Target variable: `is_fraud`

The dataset includes transaction information such as:
- Transaction amount
- Transaction category
- Transaction time
- Customer location
- Merchant location

## Data Preprocessing

- Corrected dataset column names
- Extracted time-based features
- Excluded personal identification information
- Split the data using stratified sampling
- Applied numerical scaling
- Encoded categorical features
- Used Scikit-learn Pipelines

## Machine Learning Models

- Logistic Regression
- Random Forest Classifier

## Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Average Precision
- Confusion Matrix

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
credit-card-fraud-detection/
│
├── README.md
└── credit-card-fraud-detection.ipynb
```

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Obtain the dataset from its original source.
4. Place `fraud.csv` in the project directory.
5. Open the notebook and run all cells.

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

## Author

**Sara Bayrami**

---

*This project is for educational purposes only.*