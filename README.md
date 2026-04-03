# Customer Churn Prediction Using Random Forest

A random forest classifier that predicts whether a subscription service customer will churn (leave) based on their usage patterns and account behavior, achieving 98.5% accuracy.

## Why This Matters

Customer churn is one of the most expensive problems in subscription businesses. Acquiring a new customer costs 5-7x more than retaining an existing one. A model that can identify at-risk customers before they leave lets companies intervene with targeted retention strategies — saving significant revenue.

## Dataset

The [Customer Churn Dataset](https://www.kaggle.com/datasets/muhammadshahidazeem/customer-churn-dataset) from Kaggle, containing 440,000+ customer records with features including age, tenure, usage frequency, support calls, payment delay, subscription type, contract length, total spend, and last interaction.

## Approach

- **Preprocessing:** Dropped CustomerID (irrelevant identifier) and Gender (ethically inappropriate predictor that caused an 83% probability swing — a responsible model should not make retention decisions based on gender)
- **Encoding:** Converted categorical features (Subscription Type, Contract Length) to numerical values using LabelEncoder
- **Algorithm:** Random Forest Classifier with 100 trees, max depth of 10, and sqrt feature selection per split
- **Split:** 80% training, 20% test with stratified sampling

## Results

| Metric | Stayed | Churned |
|--------|--------|---------|
| Precision | 0.99 | 0.98 |
| Recall | 0.98 | 0.99 |
| F1-Score | 0.99 | 0.99 |

Overall accuracy: 98.5%

## Key Findings

Feature importance analysis revealed that **Support Calls** and **Total Spend** are the strongest predictors of churn. Customers who contact support frequently and spend less are far more likely to leave. Payment Delay and Age were also significant factors.

## Tech Stack

- Python
- scikit-learn (Random Forest)
- pandas
- NumPy
- Matplotlib

## How to Run

1. Clone this repo
2. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/muhammadshahidazeem/customer-churn-dataset)
3. Place the training CSV in the project directory
4. Install dependencies: `pip install scikit-learn pandas numpy matplotlib`
5. Open `churn_prediction.ipynb` and run all cells