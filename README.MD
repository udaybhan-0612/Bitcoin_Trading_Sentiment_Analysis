# Bitcoin Trading Sentiment Analysis

## Project Overview

This project analyzes the relationship between Bitcoin trader performance and market sentiment using historical trading data and Fear-Greed Index data.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

## Workflow

1. Data loading
2. Data cleaning
3. Timestamp conversion
4. Dataset merging
5. Sentiment analysis
6. Feature encoding
7. Machine Learning model training

## Model

Random Forest Regressor

Target:
Closed PnL

Features:
- Execution Price
- Size Tokens
- Size USD
- Start Position
- Market Sentiment

## Results

MAE: 65.68

R2 Score: 0.17

## Conclusion

The model identifies important trading factors affecting profitability and shows that trade size and position-related features have a stronger impact on PnL compared to sentiment alone.