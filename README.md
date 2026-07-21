# 📉 Customer Churn Prediction using Machine Learning

Predicting customer churn is one of the most valuable business applications of Machine Learning. In this project, I built an end-to-end ML pipeline that predicts whether a telecom customer is likely to churn, enabling businesses to take proactive retention actions.

---

## 🚀 Project Overview

Customer acquisition is expensive, making customer retention a key business objective.

This project analyzes customer demographics, account details, and subscribed services to predict customer churn using multiple Machine Learning algorithms. The final model was optimized for **high recall**, ensuring that most potential churners are identified.

---

## 📂 Dataset

- **Dataset:** Telco Customer Churn
- **Rows:** 7,043
- **Features:** 21
- **Target Variable:** `Churn`

Features include:

- Customer demographics
- Account information
- Contract type
- Internet services
- Payment methods
- Monthly & Total charges
- Additional telecom services

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- CatBoost
- Joblib

---

## 📊 Exploratory Data Analysis

Performed extensive EDA including:

- Missing value analysis
- Class imbalance analysis
- Numerical feature distributions
- Categorical feature analysis
- Correlation analysis
- Customer behavior visualization

---

## 🧹 Data Preprocessing

- Removed unnecessary columns
- Missing value handling
- Label Encoding
- One-Hot Encoding
- Feature Scaling
- Train-Test Split

---

## ⚡ Feature Engineering

Created new business-driven features such as:

- Total Services Used
- Average Monthly Spend
- Electronic Payment Indicator
- Month-to-Month Contract Flag
- Fiber Internet Indicator

These engineered features improved model performance.

---

## 🤖 Models Trained

The following models were trained and compared:

- Logistic Regression
- Logistic Regression (Balanced)
- Random Forest
- XGBoost
- CatBoost ✅

---

## 📈 Model Performance

### Best Model: CatBoost

| Metric | Score |
|---------|--------|
| Accuracy | **73.99%** |
| Precision | **50.35%** |
| Recall | **81.02%** |
| F1 Score | **62.44%** |
| ROC-AUC | **84.23%** |

The project prioritizes **high recall**, ensuring that customers likely to churn are identified before they leave.

---

## 📊 Model Evaluation

Evaluation includes:

- Confusion Matrix
![alt text](image-4.png)
- ROC Curve
![alt text](image-3.png)
- Feature Importance
![alt text](image-2.png)
- Model Comparison Table
![alt text](image-1.png)
- Threshold Tuning
![alt text](image.png)

---

## 💾 Model Deployment Ready

The project saves:

- Trained CatBoost Model (`churn_model_catboost.pkl`)
- Scaler (`scaler.pkl`)

using Joblib for future inference or deployment.

---

## 📁 Project Structure

```
Customer-Churn/
│
├── Customer-Churn.csv
├── churn_prediction_fixed.ipynb
├── churn_model_catboost.pkl
├── scaler.pkl
├── catboost_info/
└── README.md
```

---

## 🎯 Business Impact

This model helps telecom companies:

- Identify customers likely to leave
- Reduce customer attrition
- Improve customer retention strategies
- Increase customer lifetime value
- Support data-driven marketing campaigns

---

## 🔮 Future Improvements

- Deploy using Flask/FastAPI
- Build a Streamlit Web App
- Hyperparameter optimization using Optuna
- SHAP Explainability
- Docker deployment
- CI/CD Pipeline

---

## 👨‍💻 Author

**Jagan R**

AI & Machine Learning | Data Science | Machine Learning | Python

If you found this project useful, consider ⭐ starring the repository.