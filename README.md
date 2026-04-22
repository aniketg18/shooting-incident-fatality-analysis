# NYC Shooting Fatality Prediction 🔍

## 📌 Project Overview
This project aims to analyze historical shooting incident data from New York City and build a machine learning model to classify incidents as **fatal or non-fatal**.

The goal is to provide **data-driven insights** that can help law enforcement agencies improve response strategies, optimize resource allocation, and enhance public safety.

---

## 🎯 Objectives
- Predict whether a shooting incident will be **fatal (True) or non-fatal (False)**
- Identify **key factors influencing fatality rates**
- Provide **actionable insights** for decision-makers

---

## 📊 Dataset
- Real-world NYC shooting incident dataset
- Features include:
  - Location (Borough, Location Type)
  - Demographics (Age, Sex, Race)
  - Time-related variables (Hour, Month, Year)
  - Geographic data (Latitude, Longitude)

---

## ⚙️ Project Workflow

### 1. Data Preprocessing
- Handled missing and inconsistent values
- Separated categorical and numerical features
- Applied:
  - One-Hot Encoding (categorical data)
  - Standard Scaling (numerical data)

---

### 2. Exploratory Data Analysis (EDA)
- Analyzed fatality rates across:
  - Borough
  - Age groups
  - Gender and race
  - Time of occurrence
- Identified key patterns influencing fatal incidents

---

### 3. Model Building
Models evaluated:
- Logistic Regression ✅ (Selected)
- Decision Tree
- Random Forest
- Gradient Boosting

---

### 4. Model Evaluation
- Metrics used:
  - Accuracy
  - Precision
  - Recall (Primary focus)
  - Confusion Matrix

- Logistic Regression Results:
  - Accuracy: ~63%
  - Recall (Fatal Cases): ~60%

---

### 5. Model Optimization
- Applied:
  - Class imbalance handling (`class_weight='balanced'`)
  - Cross-validation (5-Fold)
  - Threshold tuning

- After tuning:
  - Recall improved to ~91% 🚀
  - Significant reduction in False Negatives

---

## 📈 Key Insights
- Fatality rates increase with **age (25–64 years)**
- Certain **locations and environments** show higher fatal risk
- Demographic factors (sex, race) influence outcomes
- Combination of features drives fatality, not a single factor

---

## 🧠 Final Model Selection
Logistic Regression was chosen because:
- Best balance between **recall and accuracy**
- Effectively identifies fatal cases
- Provides **interpretable feature importance**
- Stable performance across cross-validation

---

## 💡 Business Impact
- Improves emergency response planning
- Enables data-driven resource allocation
- Supports targeted policing strategies
- Helps reduce fatal outcomes through insights

---

## ⚠️ Limitations
- Presence of missing/unknown values
- Trade-off between recall and accuracy
- Limited external factors (weather, response time, etc.)

---

## 🚀 Future Improvements
- Use advanced models (XGBoost, Deep Learning)
- Add real-time prediction system
- Integrate additional datasets for better accuracy

---

## 📂 Files in Repository
- `project.ipynb` → Full implementation
- `presentation.pptx` → Project presentation
- `README.md` → Documentation

---

## 👨‍💻 Author
Aniket Gaikwad

---

## ⭐ If you found this useful, give it a star!
