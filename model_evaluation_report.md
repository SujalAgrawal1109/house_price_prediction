# Model Evaluation Report: House Price Prediction

## 1. Project Overview
The objective of this project was to develop a predictive model capable of estimating real estate prices based on various physical and geographical attributes. The dataset includes 300 property records with features such as Area, Bedrooms, Bathrooms, Age, Location, and Property Type.

## 2. Executive Summary
- **Best Model:** Random Forest Regressor
- **Target Variable:** Price
- **Key Metric (R²):** 0.9711 (The model explains ~97% of price variance)
- **Key Metric (MAE):** 1,493,949 (Average prediction error)

## 3. Data Insights & Exploratory Analysis
Before modeling, the data revealed several critical trends:
* **Size Correlation:** There is a direct linear relationship between square footage (Area) and Price.
* **Location Premium:** Properties located in the **City Center** command a significant price premium over those in **Rural** or **Suburb** areas.
* **Property Type:** Villas generally maintain higher price floors compared to Apartments in this dataset.

## 4. Model Performance
We compared a baseline Linear Regression model with an ensemble Random Forest model.

| Metric | Linear Regression | Random Forest |
| :--- | :--- | :--- |
| **MAE** | 2,188,736 | **1,493,949** |
| **R-squared** | 0.9406 | **0.9711** |

### Actual vs. Predicted Analysis
The visualization shows a tight cluster of data points along the 45-degree identity line. This indicates that the model is consistent across different price brackets, with no significant bias toward over-prediction or under-prediction.



## 5. Feature Importance
Using the Random Forest algorithm, we identified the features that most heavily influence the final price:

1. **Area (sq ft):** By far the most influential factor.
2. **Location (City Center):** The primary geographical driver.
3. **Age:** Affects depreciation and final valuation.
4. **Bathrooms/Bedrooms:** Secondary factors that refine the price.



## 6. Conclusion & Recommendations
The model is highly robust and suitable for estimating market values within the scope of the provided geography and property types. 

**Future Improvements:**
- Incorporate more features such as proximity to public transport or crime rates.
- Expand the dataset to include more diverse property records to improve generalization.
- Deploy the model as a web application for real-time price estimation.