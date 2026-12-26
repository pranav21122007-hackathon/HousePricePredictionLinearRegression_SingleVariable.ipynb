# House Price Prediction using Linear Regression

This repository contains a simple machine learning project that predicts land prices based on their area (in square feet) using a Simple Linear Regression model.

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Model & Mathematical Formula](#model--mathematical-formula)
- [Usage](#usage)
- [Visualizations](#visualizations)
- [Results](#results)

## Project Overview
Predicting real estate and land prices is a fundamental problem in economics and predictive modeling. This project implements a **Simple Linear Regression** model using Python's `scikit-learn` library to learn the relationship between a single independent variable (Area in SqFt) and a dependent variable (Price).

## Dataset
The dataset (`dataset.csv`) contains two primary columns:
- `area`: The size of the land in square feet.
- `price`: The price of the land in USD (or local currency).

### Data Dimensions
- **Total Records:** 1,460 rows
- **Features:** 2 columns (`area`, `price`)

## Model & Mathematical Formula
The linear relationship modeled is:

$$\text{Price} = (m \times \text{Area}) + c$$

Where:
- $m$ (Slope/Coefficient) $\approx 2.10$
- $c$ (Y-intercept) $\approx 158,836.15$

### Example Calculation
For a land area of **40,000 SqFt**:
$$\text{Price} = (2.09997195 \times 40000) + 158836.1518968766 = \$242,835.03$$

## Usage
You can execute the pipeline using the following Python snippet:

```python
import pandas as pd
from sklearn.linear_model import LinearRegression

# Load dataset
dataset = pd.read_csv('dataset.csv')

# Prepare features and target variable
X = dataset[['area']]
Y = dataset['price']

# Train model
model = LinearRegression()
model.fit(X, Y)

# Predict for a specific area
predicted_price = model.predict([[40000]])
print(f"Predicted Price: {predicted_price[0]}")
```

## Visualizations
The relationship and data distribution of the dataset can be analyzed using scatter plots:

```python
import matplotlib.pyplot as plt
plt.xlabel('Area')
plt.ylabel('Price')
plt.scatter(dataset.area, dataset.price, color='red', marker='*')
plt.show()
```
