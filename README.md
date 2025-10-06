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



# 📉 Customer Churn Prediction

## 📘 Overview
This project predicts whether a customer will leave a service based on behavioral and demographic patterns. It helps businesses improve retention by identifying at-risk customers.

## 📊 Dataset
The dataset contains:
- **Customer demographics** (gender, age, tenure)
- **Service details** (internet service, contract type)
- **Billing information** (monthly charges, total charges)
- **Churn label** indicating customer retention or loss

## ⚙️ Approach
1. **Exploratory Data Analysis:** Discovered churn trends by contract type and payment method.  
2. **Feature Engineering:** Created derived features for customer engagement.  
3. **Model Development:** Trained multiple classification models for churn prediction.  
4. **Evaluation:** Compared models using accuracy, precision, recall, and F1-score.

## 🤖 Models Used
- Logistic Regression  
- Decision Tree  
- Random Forest  
- XGBoost  

## 📈 Evaluation Metrics
| Model | Accuracy | Precision | Recall | F1-Score |
|--------|-----------|------------|---------|-----------|
| Logistic Regression | — | — | — | — |
| Random Forest | — | — | — | — |
| XGBoost | — | — | — | — |

*(Update values from your notebook results)*

## 💡 Key Insights
- Customers on **month-to-month contracts** are most likely to churn.  
- **Electronic check** payments correlate with higher churn rates.  
- Long-term contracts significantly improve customer retention.

## 🧠 Tech Stack
- Python  
- Pandas, NumPy, Scikit-learn  
- Matplotlib, Seaborn  
- XGBoost  


git clone <repo-url>
cd customer-churn
jupyter notebook "Customer Churn.ipynb"
