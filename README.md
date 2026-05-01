# 💳 Credit Card Approval Analysis

## 📌 Project Overview
This project focuses on building a **credit card approval decision system** using customer data.  
A rule-based scoring model is used to classify customers as **Approved** or **Rejected**, and the results are visualized using an interactive **Power BI dashboard**.

---

## 🎯 Objective
- Identify eligible customers for credit card approval  
- Minimize financial risk by reducing incorrect approvals  
- Analyze model performance using evaluation metrics  

---

## 🛠️ Tools & Technologies
- Python (Pandas, NumPy, Matplotlib)
- Power BI
- Excel / CSV Dataset

---

## 📊 Project Workflow
1. Data Collection (Raw Dataset)
2. Data Cleaning & Preprocessing
3. Feature Engineering (Net Capital, Risk, Score)
4. Rule-Based Model Creation
5. Model Evaluation (Accuracy, Precision, Recall, F1 Score)
6. Dashboard Creation in Power BI

---

## 📈 Dashboard Highlights
- Total Customers, Approved & Rejected Customers
- Approval vs Rejection Rate
- Approval Rate by Age Group & Education Level
- Credit Risk Category Analysis
- Confusion Matrix (Actual vs Predicted)
- Performance Metrics:
  - Accuracy: **71%**
  - Precision: **44%**
  - Recall: **71%**
  - F1 Score: **55%**

---

## 🔍 Key Insights
- The model achieves **71% accuracy**, indicating moderate performance  
- **High recall (71%)** → most eligible customers are correctly identified  
- **Low precision (44%)** → some incorrect approvals (risk factor)  
- Higher **false positives**, which may increase financial risk  
- Certain age groups and education levels show higher approval rates  

---

## 📁 Project Structure

credit-card-approval-analysis/
│
├── notebook/
│ └── credit_card_analysis.ipynb
│
├── dashboard/
│ └── credit_card_dashboard.pbix
│
├── data/
│ ├── raw_data.csv
│ └── cleaned_data.xls
│
├── images/
│ └── dashboard.png
│
└── README.md


---

## 🖼️ Dashboard Preview
![Dashboard](images/Dashboard.png)

## 🚀 How to Use

1. Open the notebook:
   `notebook/credit_card_analysis.ipynb`  
   Run all cells to reproduce the analysis and model.

2. Open the dashboard:
   `dashboard/credit_card_dashboard.pbix`  
   Explore the interactive Power BI dashboard.

3. Use filters (Age, Education, Credit Risk, Net Capital) to analyze approval patterns.

## 📌 Conclusion
This project demonstrates how data analysis and simple modeling can be used to support **credit approval decisions** while highlighting the trade-off between **risk and accuracy**.

---

## 🙋‍♀️ Author
**Jahnavi**  
Aspiring Data Analyst  


