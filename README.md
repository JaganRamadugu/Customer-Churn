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
<img width="508" height="456" alt="image-4" src="https://github.com/user-attachments/assets/849a436a-93b8-41bc-ade9-544ff876984e" />

- ROC Curve
<img width="540" height="548" alt="image-3" src="https://github.com/user-attachments/assets/1537ba08-034b-46f1-a48f-c8eb0972a908" />

- Feature Importance
<img width="460" height="532" alt="image-2" src="https://github.com/user-attachments/assets/944a4e69-b18d-40d7-8881-0a2ac8dda9c1" />

- Model Comparison Table
<img width="675" height="207" alt="image-1" src="https://github.com/user-attachments/assets/3275b6a4-2f8d-4c6f-a73f-424e5d4cc68e" />

- Threshold Tuning
<img width="616" height="469" alt="image" src="https://github.com/user-attachments/assets/0fa7f3f1-ee15-4bdc-95d7-33f96cd82c44" />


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
