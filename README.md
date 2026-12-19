# Used Car Selling Price Prediction – Multiple Linear Regression

## Project Overview

This project focuses on building a Machine Learning model using **Multiple Linear Regression** to predict the selling price of a used car based on its characteristics.

The project simulates a real-world business scenario where a pre-owned car marketplace wants to estimate the selling price of used vehicles based on factors such as manufacturing year, kilometres driven, fuel type, transmission and ownership history.

## Problem Statement

Predict the selling price of a used car using its available features by developing a Multiple Linear Regression model.

**Objective:** Understand the dataset, perform data exploration and preprocessing, build a regression model, evaluate its performance and predict the selling price of a new car.

## Dataset Description

The dataset contains information about used cars, including the following attributes:

| Column | Description |
|---|---|
| `name` | Name or model of the car |
| `year` | Manufacturing year of the car |
| `selling_price` | Selling price of the car (Target Variable) |
| `km_driven` | Total kilometres driven |
| `fuel` | Fuel type (Petrol, Diesel, CNG, LPG, Electric, etc.) |
| `seller_type` | Type of seller (Individual, Dealer, Trustmark Dealer, etc.) |
| `transmission` | Transmission type (Manual or Automatic) |
| `Owner` | Ownership history (First Owner, Second Owner, etc.) |

## Machine Learning Approach

**Algorithm:** Multiple Linear Regression

Multiple Linear Regression is a supervised Machine Learning algorithm used to predict a continuous numerical value based on two or more independent variables.

In this project:

- **Input Features (X):** Car characteristics such as manufacturing year, kilometres driven, fuel type, seller type, transmission and ownership history.
- **Target Variable (y):** `selling_price`
- **Problem Type:** Supervised Learning – Regression

## Project Workflow

1. **Data Loading:** Load the used-car dataset using Pandas.
2. **Data Understanding:** Explore the dataset using `head()`, `info()`, `describe()` and other statistical methods.
3. **Data Cleaning:** Identify and handle missing values and duplicate records.
4. **Exploratory Data Analysis (EDA):** Analyse the relationships between car characteristics and selling prices using visualisations.
5. **Data Preprocessing:** Prepare the dataset and encode categorical variables into numerical values.
6. **Feature and Target Selection:** Separate independent variables (X) and dependent variable (y).
7. **Train-Test Split:** Divide the dataset into training and testing datasets.
8. **Model Building:** Train a Multiple Linear Regression model.
9. **Model Evaluation:** Evaluate the model using appropriate regression performance metrics.
10. **Prediction:** Use the trained model to predict the selling price of a new car record.

## Technologies & Libraries Used

- Python
- Jupyter Notebook / Google Colab
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualisation
- Seaborn – Statistical visualisation
- Scikit-learn – Data preprocessing, model training and evaluation

## Model Evaluation

The model's performance is evaluated using regression metrics such as:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²) Score

These metrics help assess how accurately the model predicts used-car selling prices.

## Expected Outcome

Build a Multiple Linear Regression model that learns the relationship between used-car characteristics and their selling prices, evaluates its predictive performance and estimates the selling price of a new car record.

## Project Files

- Jupyter Notebook (`.ipynb`) – Complete Python implementation, including data exploration, preprocessing, visualisations, model building, evaluation and prediction.
- Dataset (`.csv`) – Used-car dataset used for model development (if included in the repository).

## Conclusion

This project demonstrates the application of Multiple Linear Regression to a real-world price prediction problem. It provides practical experience in data exploration, preprocessing, categorical encoding, regression model development, performance evaluation and predicting continuous numerical values using Machine Learning.

---

**Project:** Used Car Price Prediction  
**Machine Learning Algorithm:** Multiple Linear Regression  
**Learning Area:** Supervised Machine Learning – Regression
