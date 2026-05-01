# 💳 Credit Card Approval Analysis


## 📌 Project Overview

This project focuses on building a **credit card approval decision system** using customer data.
A rule-based scoring model is developed to classify whether a customer should be **Approved or Rejected**, and the results are visualized using an interactive Power BI dashboard.


## 🎯 Objective

* Identify eligible customers for credit card approval
* Minimize financial risk by avoiding incorrect approvals
* Analyze model performance using key evaluation metrics


## 🛠 Tools & Technologies

* **Python** (Pandas, NumPy,Matpoltlib)
* **Power BI**
* **Jupyter Notebook**


## ⚙️ Approach

### 🔹 Data Processing

* Cleaned and prepared dataset
* Handled missing values and inconsistencies

### 🔹 Model Development

* Created a **rule-based scoring system (`final_score`)**
* Defined approval logic:

  * Score ≥ 4 → Approved
  * Score < 4 → Rejected

### 🔹 Prediction

* Generated `predicted_approval` column
* Compared predictions with actual values

## 📊 Model Performance

* **Accuracy:** 71%
* **Precision:** 44%
* **Recall:** 71%
* **F1 Score:** 55%


## 🔍 Key Insights

* The model achieves **moderate accuracy (71%)**, indicating reasonable overall performance.
* **Recall is high (71%)**, meaning most eligible customers are correctly identified.
* **Precision is low (44%)**, indicating a high number of **false approvals (risky customers)**.
* A large number of **false positives** suggests increased financial risk.

👉 **Business Impact:**
Improving precision is critical to reduce the risk of approving ineligible customers.

## 📊 Dashboard Features

* Customer overview (Total, Approved, Rejected)
* Approval distribution analysis
* Model performance metrics
* Confusion matrix (Actual vs Predicted)
* Error analysis (FP, FN, TP, TN)
* Interactive filters for deeper insights



## 🚀 Future Improvements

* Improve precision by refining scoring rules
* Apply machine learning models (Logistic Regression, Decision Trees)
* Implement **credit limit prediction**
* Perform advanced feature engineering


## 📌 Conclusion

This project demonstrates how data analysis and simple modeling techniques can be used to support **business decision-making in credit approval systems**.
The dashboard provides clear insights into model performance and highlights areas for improvement.


## 📫 Connect with Me

 LinkedIn: linkedin.com/in/jahnavi-k-796050258 


