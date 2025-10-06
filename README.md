# 🏠 Airbnb Price Prediction and Insights

## 📘 Overview
This project predicts the price of Airbnb listings based on property features, amenities, and host characteristics. It provides actionable insights into factors that influence pricing, helping hosts and analysts understand market dynamics.

## 📊 Dataset
The dataset includes features such as:
- **Property type**, **room type**, and **location**
- **Amenities** (Wi-Fi, kitchen, parking, etc.)
- **Host characteristics** (response rate, number of listings)
- **Reviews and availability**

## ⚙️ Approach
1. **Data Preprocessing:** Handled missing values, encoded categorical variables, and normalized numerical features.  
2. **Feature Selection:** Identified top influential features affecting price.  
3. **Model Building:** Implemented regression models to predict listing prices.  
4. **Model Evaluation:** Compared model performance using RMSE, MAE, and R² metrics.

## 🤖 Models Used
- Linear Regression  
- Random Forest Regressor  
- XGBoost Regressor  

## 📈 Evaluation Metrics
| Model | RMSE | MAE | R² |
|--------|------|-----|----|
| Linear Regression | 0.48 | 0.36 | 0.55 |
| Random Forest | — | — | — |
| XGBoost | — | — | — |

*(Values are sample results; update with your notebook outputs)*

## 💡 Key Insights
- Room type and location have the strongest correlation with pricing.  
- Amenities such as Wi-Fi, air conditioning, and kitchen access significantly increase price.  
- Host response rate and reviews also influence guest willingness to pay.

## 🧠 Tech Stack
- Python  
- Pandas, NumPy, Scikit-learn  
- Matplotlib, Seaborn  
- XGBoost  

git clone <repo-url>
cd airbnb-price-prediction
jupyter notebook "Airbnb Price Prediction and Insights.ipynb"
