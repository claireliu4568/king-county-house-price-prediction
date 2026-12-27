# king-county-house-price-prediction
Predicting King County house prices with regularized regression and random forests; RMSE reduced 21%.
# King County House Price Prediction

## Overview

This project uses supervised machine learning techniques to predict residential house prices in King County, Washington. The goal is to build regression models that estimate home prices based on property characteristics and identify which features have the greatest influence on housing prices.

The project explores data preprocessing, feature engineering, model training, and evaluation to understand how different machine learning approaches perform on real estate data.

## Dataset

The dataset contains housing information from King County, Washington, including property characteristics such as:

- **Bedrooms and bathrooms:** Number of bedrooms and bathrooms.
- **Living area:** Interior living space measured in square feet.
- **Lot size:** Total property lot area.
- **Floors:** Number of floors in the house.
- **Waterfront:** Whether the property has a waterfront view.
- **Condition and grade:** Property condition and construction quality.
- **Location:** Geographic coordinates and ZIP code information.
- **Year built:** Original construction year.

The target variable is the house sale price.

## Methodology


Key improvements:
- **Reduced RMSE by approximately 21%**, lowering the average prediction error from $271,721 to $213,741.
- **Improved test R² from 0.51 to 0.70**, indicating that the model explained a greater proportion of variation in house prices.
- Reduced overfitting through regularization, resulting in better generalization to unseen housing data.

These results demonstrate how regularization can improve regression model performance by balancing model complexity and predictive accuracy.

The project followed several steps to develop and evaluate house price prediction models:

1. **Data preprocessing:** Inspected the dataset, handled relevant data types, and prepared features for modeling.
2. **Exploratory data analysis:** Examined relationships between housing characteristics and sale prices.
3. **Feature engineering:** Selected and transformed relevant features to improve predictive performance.
4. **Model development:** Trained regression models to estimate house prices.
5. **Regularization:** Applied regularization techniques to reduce overfitting and improve model generalization.
6. **Model evaluation:** Compared model performance using appropriate regression evaluation metrics.

## Results and Analysis

Regularization significantly improved the model's ability to predict house prices on unseen data.

| Evaluation Metric | Before Regularization | After Regularization |
|---|---:|---:|
| Test RMSE | $271,721 | $213,741 |
| Test R² | 0.51 | 0.70 |
Model performance was evaluated by comparing predicted house prices with actual sale prices.

Regularization was particularly important in this project because it helped control model complexity and reduce overfitting. By penalizing overly large model coefficients, regularization helped the model generalize better to unseen housing data rather than relying too heavily on patterns in the training dataset.

The project demonstrated the importance of feature selection, model complexity, and regularization when building reliable regression models.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Exploratory Data Analysis
- Linear Regression
- Regularization
- Supervised Machine Learning

## Key Takeaways

This project strengthened my understanding of supervised learning, regression modeling, feature engineering, and model evaluation. It also provided practical experience using regularization to reduce overfitting and improve the generalization of machine learning models on real-world housing data.
