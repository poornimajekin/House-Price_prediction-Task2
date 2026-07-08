# House Price Prediction

## Project Overview
This project predicts house prices using Machine Learning regression models.

## Dataset
House Price Prediction Dataset from Kaggle.

## Algorithms Used
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

## Feature Engineering
- Log transformation on price
- Label Encoding for categorical features
- Standard Scaling

## Evaluation Metrics
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)

## Results

| Model | RMSE | MAE |
|--------|------|------|
| Linear Regression | 0.2637 | 0.0655 |
| Random Forest | 0.2811 | 0.0740 |
| Gradient Boosting | 0.2900 | 0.0709 |

Linear Regression achieved the best performance.

## Files
- House_Price_Prediction.ipynb
- house_data.csv
- house_price_model.pkl
- scaler.pkl

## How to Run
1. Install Python libraries:
   pip install pandas numpy matplotlib seaborn scikit-learn joblib

2. Open the notebook.

3. Run all cells.

4. Use the saved model for prediction.

## Prediction Example

```python
sample = X.iloc[[0]].values
sample_scaled = scaler.transform(sample)
prediction = model.predict(sample_scaled)
print(prediction)
```