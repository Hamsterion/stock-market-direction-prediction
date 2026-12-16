# stock-market-direction-prediction

A machine learning project focused on predicting daily stock market direction (Up or Down) using historical market indicators.

## Project Overview

The objective is to compare three classification algorithms and evaluate their ability to predict stock market movements.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology

1. Data inspection and cleaning
2. Exploratory Data Analysis (EDA)
3. Feature selection
4. Model development:
   - Linear Discriminant Analysis (LDA)
   - Logistic Regression
   - K-Nearest Neighbors (KNN)
5. Time-series cross-validation
6. Confusion matrix analysis
7. Final predictions and model comparison

## Results

The models were evaluated using five-fold time-series cross-validation.

| Model | Mean CV Accuracy |
|---|---:|
| LDA | 57.11% |
| Logistic Regression | 57.11% |
| KNN (K=9) | 58.93% |

KNN achieved the highest mean cross-validation accuracy among the three models.

## Key Takeaways

This project demonstrates a basic machine learning workflow, from data preparation and exploratory analysis to model comparison and prediction.

The results also highlight the difficulty of predicting financial market movements, where even modest predictive performance requires careful evaluation.

## Disclaimer

This is an educational project and does not constitute financial advice or an investment strategy.
