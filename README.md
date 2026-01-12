# **Beta Bank Churn Prediction (Sprint 8 — Supervised Learning)**

A supervised learning project focused on predicting customer churn for **Beta Bank**. The goal is to build a classification model that achieves the **highest possible F1 score**, with a required minimum of **0.59** to pass the project. The analysis includes data preprocessing, class imbalance handling, model training, hyperparameter tuning, and evaluation using both **F1** and **AUC‑ROC**.

---

## **📂 Project Overview**
Beta Bank is experiencing customer churn, and retaining existing customers is more cost‑effective than acquiring new ones. Using historical customer data, this project builds a predictive model to identify clients at risk of leaving.

This project includes:
- Data cleaning and preprocessing  
- Exploratory analysis of class imbalance  
- Training baseline models  
- Applying multiple imbalance‑handling techniques  
- Hyperparameter tuning  
- Final model evaluation on a test set  
- Comparison of **F1** and **AUC‑ROC** metrics  

---

## **🧰 Tools & Technologies**
- **Python**  
- **pandas, NumPy**  
- **scikit‑learn**  
- **matplotlib, seaborn**  
- **SMOTE / class weights**  
- **Jupyter Notebook**

---

## **📊 Key Steps**

### **1. Data Preparation**
- Loaded the dataset from `Churn.csv`  
- Processed numerical and categorical features  
- Encoded categorical variables  
- Split data into training, validation, and test sets  
- Standardized numerical features  

### **2. Class Imbalance Investigation**
- Examined the distribution of the target variable (`Exited`)  
- Identified significant class imbalance  
- Trained baseline models **without** imbalance correction  
- Recorded poor recall and F1 performance  

### **3. Improving Model Quality**
Applied at least **two imbalance‑handling techniques**:
- **Class weights**  
- **Oversampling (e.g., SMOTE)**  

Trained and compared multiple models:
- Logistic Regression  
- Decision Tree  
- Random Forest  
- Gradient Boosting  

Performed hyperparameter tuning using GridSearchCV / RandomizedSearchCV.

### **4. Final Testing**
- Selected the best model based on validation F1 score  
- Evaluated on the test set  
- Compared **F1** and **AUC‑ROC**  
- Confirmed F1 ≥ 0.59 (required threshold)  

---

## **🔍 Insights & Findings**
- Class imbalance significantly impacted baseline model performance  
- Oversampling and class weighting improved recall and F1  
- Random Forest / Gradient Boosting typically performed best after tuning  
- AUC‑ROC provided a more stable measure of ranking quality  
- F1 score improved substantially after imbalance correction  

---

## **📈 Business Impact**
This model helps Beta Bank:
- Identify customers at high risk of churn  
- Prioritize retention campaigns  
- Reduce revenue loss  
- Improve customer satisfaction through proactive outreach  

---

## **📁 Repository Structure**
```
beta-bank-churn/
│── README.md
│── beta_bank_churn.ipynb
│── data/ (excluded or sample only)
│── images/ (optional for charts)
```

---

## **🚀 How to Run**
1. Clone the repository  
2. Install required libraries  
3. Open the Jupyter notebook  
4. Run all cells to reproduce the analysis and results  

---

## **📬 Contact**
**Email:** iking.mika@gmail.com  
**LinkedIn:** `www.linkedin.com/in/mika-willis`
