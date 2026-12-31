# ✈️ Flight Price Prediction Using Machine Learning

## Project Overview

Flight ticket prices are dynamic and can change depending on several factors, such as airline, source, destination, journey date, duration, and number of stops.

The objective of this project is to develop a Machine Learning model that predicts flight ticket prices based on different flight-related features.

## Problem Statement

To build a Machine Learning model that accurately predicts flight ticket prices using historical flight data and identifies the factors that influence ticket prices.

## Objectives

- Perform Exploratory Data Analysis (EDA).
- Understand the relationship between flight features and ticket prices.
- Handle missing values and preprocess categorical and numerical features.
- Build and compare multiple Machine Learning models.
- Optimize model performance using hyperparameter tuning.
- Evaluate the final model using appropriate regression metrics.
- Identify important features influencing flight prices.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## Project Workflow

1. Data Collection
2. Data Loading and Understanding
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis
5. Feature Engineering
6. Train-Test Split
7. Feature Transformation
8. Model Building
9. Model Comparison
10. Hyperparameter Tuning
11. Model Evaluation
12. Feature Importance Analysis

## Machine Learning Algorithms

The following regression algorithms were explored:

- Linear Regression
- Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor
- Extra Trees Regressor
- Gradient Boosting Regressor

RandomizedSearchCV was used for hyperparameter tuning.

## Model Evaluation Metrics

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

## Project Structure

```text
Flight-Price-Prediction/
│
├── data/
│   └── Flight_Fare.xlsx
│
├── models/
│   └── flight_price_prediction_model.pkl
│
├── Flight Price Prediction.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/soumyasp16/Flight-Price-Prediction
```

### 2. Navigate to the project folder

```bash
cd Flight-Price-Prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Flight Price Prediction.ipynb` and execute the cells.

## Model Saving

The best-performing model is saved using Joblib:

```python
joblib.dump(
    best_model,
    'flight_price_prediction_model.pkl'
)
```

## Conclusion

This project demonstrates how Machine Learning can be applied to flight ticket price prediction. Through data analysis, preprocessing, model comparison, and hyperparameter tuning, the project aims to develop a model capable of estimating flight prices based on relevant features.

## Author

Soumya sundar Parida

GitHub: https://github.com/soumyasp16
