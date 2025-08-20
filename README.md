# Predicting Cold Drink Sales with Linear Regression

## 📌 Project Overview
This project analyzes supermarket sales data to **predict cold drink sales based on temperature (°C)** using a **Linear Regression model**.  
The dataset contains information such as temperature, sales, weekends, holidays, advertisement spend, discounts, and store location.

## 📂 Dataset
The dataset used: **`Cold_Drink_Sales.csv`** (200 rows × 10 columns)

| Column | Description |
|--------|-------------|
| Day | Day number |
| Temperature_C | Daily temperature in °C |
| Sales | Number of cold drinks sold |
| Weekend | Whether the day was a weekend (1 = Yes, 0 = No) |
| Holiday | Whether the day was a holiday (1 = Yes, 0 = No) |
| Advertisement_Spend | Money spent on advertisements |
| Discount | Discount offered (%) |
| Store_Location | Rural / Urban |
| Competitor_Ads | Number of competitor ads |
| Customer_Footfall | Number of customers visiting |

## ⚙️ Steps in Code
1. **Load dataset** using Pandas  
2. **Select features** → `Temperature_C` (X) and `Sales` (y)  
3. **Split data** into training (80%) and testing (20%)  
4. **Train a Linear Regression model** on training data  
5. **Predict sales at 40°C**  
6. **Evaluate model** with R² and MSE  
7. **Visualize** results with:
   - Scatter plot & regression line
   - Residual plot (errors)

## 📊 Results from Code
- **Predicted Sales at 40°C:** **576.88**  
- **Train R²:** 0.0006  
- **Test R²:** 0.0009  
- **Test MSE:** 56,012.44  

> The plots and metrics show that temperature alone is not strongly related to sales.

## 📈 Visualizations
### Cold Drink Sales vs Temperature
<img width="736" height="572" alt="image" src="https://github.com/user-attachments/assets/4a69dcbd-676f-4a70-af93-338a9d878792" />


### Residual Plot
<img width="727" height="568" alt="image" src="https://github.com/user-attachments/assets/b3746623-aff8-4e16-9cf5-48214085fc97" />


### Conclusion

The code successfully demonstrates how to:

Load and preprocess sales data,

Train a Linear Regression model,

Make predictions (e.g., ~576 sales at 40°C), and

Evaluate performance with R² and residual plots.

However, the results show that the model has almost no predictive power when using only temperature (R² ≈ 0).
This means the code works correctly, but the dataset requires more features for meaningful predictions.
The project highlights the importance of experimenting with better models and more variables in real-world machine learning tasks.

# Run the script
python cold_drink_sales.py
