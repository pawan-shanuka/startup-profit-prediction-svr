# Startup Profit Prediction using Support Vector Regression (SVR)

## Project Overview

This project uses Support Vector Regression (SVR) to predict startup profits based on business expenditure and location using the 50 Startups dataset.

## Dataset

The dataset contains 50 startups with the following features:

| Feature | Description |
|---|---|
| R&D Spend | Research and development expenditure |
| Administration | Administrative expenditure |
| Marketing Spend | Marketing expenditure |
| State | Location of the startup |
| Profit | Target variable |

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Machine Learning Workflow

1. Importing the dataset
2. Identifying independent and dependent variables
3. Encoding categorical data using One-Hot Encoding
4. Applying feature scaling using StandardScaler
5. Training the Support Vector Regression model
6. Predicting startup profits
7. Applying inverse transformation to predicted values
8. Visualizing actual and predicted profits

## Machine Learning Algorithm

Support Vector Regression (SVR) is used to model the relationship between startup expenditure, location, and profit.

SVR supports different kernel functions, including:

- Linear
- Polynomial
- Radial Basis Function (RBF)
- Sigmoid

## Sample Input

| Feature | Value |
|---|---|
| R&D Spend | 150,000 |
| Administration | 130,000 |
| Marketing Spend | 300,000 |
| State | California |

The trained model predicts the estimated profit based on these input values.

## Installation

Clone the repository:

```bash
git clone https://github.com/pawan-shanuka/startup-profit-prediction-svr.git
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

Open the Jupyter Notebook:

```bash
jupyter notebook
```

## Project Objectives

- Understand Support Vector Regression.
- Apply data preprocessing techniques.
- Handle categorical and numerical features.
- Predict business profits using machine learning.
- Visualize actual and predicted values.

## Future Improvements

- Compare different SVR kernels.
- Perform hyperparameter tuning.
- Evaluate model performance using R², MAE, and RMSE.
- Compare SVR with other regression algorithms.
- Develop an interactive profit prediction application.

## Author

**Pawan Shanuka**

GitHub: [pawan-shanuka](https://github.com/pawan-shanuka)
