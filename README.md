# Customer Churn Prediction

A machine learning project that predicts telecom customer churn using the IBM Telco Customer Churn dataset. The notebook performs data exploration, preprocessing, feature engineering, model training, evaluation, and feature importance analysis.

## Project Overview

Customer churn prediction helps businesses identify customers who are likely to leave a service. This project compares multiple machine learning models and evaluates their ability to predict churn, enabling targeted customer retention strategies.

### Dataset
- **Source:** IBM Telco Customer Churn Dataset
- **Records:** 7,043 customers
- **Features:** Customer demographics, account information, subscribed services, billing details, and churn status
- **Target Variable:** `Churn` (Yes/No)

## Features of the Project

### Data Preprocessing
- Handles missing and inconsistent values in `TotalCharges`
- Removes non-informative identifiers
- Encodes categorical variables
- Standardizes numerical features
- Creates train/test splits using stratified sampling

### Exploratory Data Analysis (EDA)
- Churn distribution analysis
- Customer tenure analysis
- Service subscription patterns
- Billing and contract-type exploration
- Correlation analysis

### Feature Engineering
- Tenure group categorization
- Average monthly charge calculation
- Additional customer lifecycle features

### Models Trained
1. Logistic Regression
2. Random Forest Classifier
3. LightGBM Classifier

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Average Precision

### Model Interpretation
- LightGBM feature importance visualization
- Random Forest feature importance comparison

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM

## Project Structure

```text
customer_churn_prediction.ipynb   # Main notebook
README.md                         # Project documentation
```

## Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm
```

## Usage

1. Open the notebook:

```bash
jupyter notebook customer_churn_prediction.ipynb
```

2. Run all cells sequentially.
3. Review model performance metrics and feature importance plots.
4. Use the best-performing model for churn prediction and retention analysis.

## Expected Results

The project compares multiple classifiers and typically achieves strong predictive performance, with LightGBM generally providing the best balance of recall, F1 score, and ROC-AUC.

## Business Value

The model can help organizations:

- Identify high-risk customers
- Improve retention campaigns
- Reduce customer acquisition costs
- Increase customer lifetime value
- Support data-driven decision making

## Future Improvements

- Hyperparameter optimization
- Additional feature engineering
- Model explainability with SHAP
- Deployment as a web application
- Automated retraining pipeline

## License

This project is intended for educational and portfolio purposes.
