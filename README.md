# 🩸 Blood Donation Prediction Project

## 📌 Overview
This project predicts whether a person will donate blood in **March 2007** based on their past donation history.  
The dataset is imbalanced, so special techniques like **SMOTE** were applied to handle class imbalance.

---

## 🎯 Objectives
1. Perform **exploratory data analysis (EDA)** on the blood donation dataset.  
2. Build **predictive models** to identify potential repeat donors.  

---

## 📂 Dataset Information
**Columns:**
- `Months since Last Donation` → Time since last donation  
- `Number of Donations` → Total donations made  
- `Total Volume Donated (c.c.)` → Total blood volume donated  
- `Months since First Donation` → Time since first donation  
- `Made Donation in March 2007` → **Target label** (1 = Donated, 0 = Not Donated)  

**Size:** 576 samples, 5 columns  
**Imbalance:** 438 non-donors, 138 donors  

---

## 🔍 Exploratory Analysis
- Most donors have fewer donations.  
- Recent donations increase the likelihood of donating again.  
- Dataset is **imbalanced** → handled using **SMOTE**.  
- Visualizations: Distribution plots, correlation heatmap, class balance before & after SMOTE.  

---

## ⚙️ Methods
1. **Preprocessing**  
   - Dropped unnecessary columns  
   - Train-test split with stratification  
   - Applied **SMOTE** to balance training data  

2. **Models Applied**  
   - Logistic Regression  
   - Decision Tree  
   - Random Forest  
   - K-Nearest Neighbors (KNN)  
   - Gradient Boosting  

3. **Evaluation Metrics**  
   - Accuracy, Precision, Recall, F1-score  
   - ROC-AUC, PR-AUC  
   - Confusion Matrix  

---

## 📊 Results
- Logistic Regression with **threshold tuning** gave best balance:  
  - **Accuracy:** ~76%  
  - **F1-score:** ~0.52 (donors)  
  - **Recall (donors):** ~54%  

- Random Forest & Gradient Boosting performed moderately well.  
- Accuracy is limited due to **class imbalance & few features**.  

---

## ✅ Conclusion
- Current best model: **Threshold-tuned Logistic Regression**.  
- Accuracy alone is not meaningful → focus on **recall/F1 for donors**.  
- Adding more features (age, health data, demographics, campaigns) can improve performance.  

---

## 🚀 Future Work
- Collect more features for better predictions.  
- Try advanced methods like **XGBoost, LightGBM, Ensemble Learning**.  
- Deploy model with **Flask/Streamlit** for donor campaign targeting.  

---

## 📦 Requirements
- Python 3.x  
- pandas, numpy  
- scikit-learn  
- imbalanced-learn  
- matplotlib, seaborn  

Install all dependencies:
```bash
pip install -r requirements.txt
