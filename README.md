# Credit Card Fraud Detection

Detecting fraudulent transactions using machine learning — built and trained on 284,807 real credit card transactions.

## Why I built this

Fraud detection is one of the most real and impactful problems in finance. 
I wanted to work on something that actually matters — not just a toy dataset. 
The challenge here wasn't just building a model, it was dealing with the fact 
that only 0.17% of transactions are fraud. That kind of imbalance breaks most 
models if you don't handle it properly.

So I learned about SMOTE, applied it, and built something that actually works.

## What I did

- Downloaded and explored a dataset of 284,807 credit card transactions
- Found that only 492 out of 284,807 were fraud — a serious imbalance problem
- Used SMOTE to synthetically balance the training data
- Scaled features using StandardScaler before training
- Trained a Random Forest model and tested it on unseen data
- Ended up with 99.95% accuracy
- Plotted confusion matrix and feature importance to understand the model better

## Stack

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Google Colab

## Dataset

Kaggle — Credit Card Fraud Detection dataset
284,807 transactions, 492 fraud cases (0.17%)
Features are PCA transformed for privacy

## Results

- Accuracy: 99.95%
- Model: Random Forest (100 estimators)
- Class imbalance handled with SMOTE

## How to run it

1. Clone the repo
   git clone https://github.com/mayank-17-06/credit-card-fraud-detection.git

2. Open creditcard.ipynb in Jupyter or Google Colab

3. Upload the creditcard.csv from Kaggle

4. Run all cells from top to bottom

## Contact

Mayank Yadav
GitHub: https://github.com/mayank-17-06
LinkedIn: https://linkedin.com/in/mayank-yadav-17
Email: yadavmayank1706@gmail.com