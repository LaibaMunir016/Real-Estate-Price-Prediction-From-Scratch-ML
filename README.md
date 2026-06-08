# Real Estate Price Prediction — Simple Linear Regression From Scratch

## Overview
This project implements Simple Linear Regression from scratch using NumPy 
on a Real Estate dataset to predict house prices based on property size.
Built as part of a Machine Learning assignment where no sklearn model 
classes were allowed.

## Dataset
The dataset `real_estate_price_size.csv` contains two columns:
- `size` — property area (independent variable)
- `price` — sale price (target variable)

Missing values are handled using median imputation before training.

## What This Project Does
- Loads and preprocesses the dataset with missing value handling,
  Z-score standardization on size, and 80/20 train/test split
- Implements hypothesis function: y = mx + c
- Implements MSE cost function to measure prediction error
- Optimizes parameters using Gradient Descent (alpha=0.01, 2000 iterations)
- Reports final learned parameters (slope and intercept) and minimized cost
- Visualizes regression line, actual vs predicted prices, and residual plot

## How to Run
1. Open the `.ipynb` file in Google Colab or Jupyter Notebook
2. Upload `real_estate_price_size.csv` when prompted
3. Run all cells in order

## Requirements
Python 3, NumPy, Pandas, Matplotlib

## Author
Laiba Munir — BSEF23M020
