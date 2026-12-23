
# Smart Loan Recovery System

A data-driven loan recovery system that leverages machine learning and clustering techniques to identify high-risk borrowers, predict default probabilities, and recommend personalized recovery strategies. The project aims to minimize recovery costs and maximize repayment efficiency for financial institutions through predictive analytics and borrower segmentation.

## Project Overview

Loan defaults pose a major challenge for financial institutions, affecting profitability and cash flow. This project creates an intelligent system that:

- Identifies high-risk borrowers
- Predicts loan default probabilities
- Recommends optimal recovery strategies

The system uses borrower profiles, repayment histories, and clustering methods to segment borrowers and apply targeted recovery actions.

## Features

- **Data Analysis**: Analyze borrower profiles, loan details, and repayment behaviour.
- **Clustering**: Segment borrowers based on risk profiles using K-Means clustering.
- **Risk Prediction**: Use a Random Forest classifier to classify borrower risk segments.
- **Recovery Strategy Recommendation**: Assign recovery strategies based on borrower risk scores.

## Dataset

The dataset contains:

- Borrower demographics (age, employment type, income, dependents)
- Loan details (amount, tenure, interest rate, collateral)
- Repayment history (missed payments, days past due)
- Collection efforts and recovery status

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## Installation

1. Install the required libraries:

   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn plotly
   ```

2. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```
