# Walmart M5 Sales Forecasting
Walmart M5 sales forecasting project using machine learning and rolling validation.

## Project Overview

This project focuses on forecasting Walmart product sales using the M5 Forecasting dataset from Kaggle.

The main objective is to develop and evaluate machine learning models capable of predicting daily sales over a 28-day forecasting horizon.

## Dataset

The project uses three main datasets:

- `sales_train_evaluation.csv`: Historical daily sales.
- `calendar.csv`: Calendar information, events, and SNAP indicators.
- `sell_prices.csv`: Product prices by store and week.

## Forecasting Models

The project evaluates three forecasting approaches:

1. **MLP (Multi-Layer Perceptron):** A neural network designed to predict sales for the next 28 days.
2. **Seasonal Naive:** A baseline using sales from the corresponding days of the previous week.
3. **28-day Moving Average:** A baseline using the average sales of the previous 28 days.

## Evaluation Methodology

The models are evaluated using rolling validation with six folds.

Performance is measured using:

- Root Mean Squared Error (RMSE).
- Mean Absolute Error (MAE).

## Repository Structure

- `data/`: Dataset documentation and instructions.
- `notebooks/`: Data cleaning, model development, and evaluation notebooks.
- `src/`: Python source code.
- `results/`: Evaluation results, tables, and visualizations.
- `reports/`: Project reports and deliverables.
