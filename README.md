# End-to-End Statistical & Machine Learning Analysis on Insurance Data

## 📌 Project Overview

This project presents an end-to-end analytical workflow combining **statistical hypothesis testing** and **machine learning modeling** to understand the key factors influencing insurance charges.  
The focus is on **reasoning before modeling**—using statistics to validate assumptions and derive insights, followed by machine learning models to evaluate predictive performance.

The project demonstrates how statistical analysis and ML can complement each other in real-world business decision-making.

---

## 🎯 Problem Statement

**What factors significantly influence insurance charges, and how accurately can they be predicted using machine learning models?**

---

## 📊 Dataset

- **Source:** Insurance dataset (commonly used for regression analysis)
- **Target Variable:** `charges`
- **Features:**
  - Demographics: `age`, `sex`
  - Lifestyle: `smoker`
  - Health indicators: `bmi`, `bmi_category`
  - Family: `children`
  - Geography: `region`

---

## 🔍 Exploratory Data Analysis (EDA)

- Examined data distributions and summary statistics
- Checked for missing values and inconsistencies
- Identified skewness in insurance charges
- Observed clear cost separation between smokers and non-smokers

---

## 📐 Statistical Analysis

Statistical tests were performed **on raw, human-readable features before encoding or scaling** to ensure valid inference.

### 1️⃣ Outlier Analysis (IQR Method)
- Applied to `charges`, `bmi`, and `age`
- High charge outliers were retained as they represent genuine high-risk cases (e.g., smokers)
- BMI outliers were within medically plausible ranges
- No significant outliers detected in age

### 2️⃣ T-Tests (Independent Two-Sample)
- **Smoking Status vs Charges:**  
  Smokers incur significantly higher insurance charges (p ≪ 0.05)
- **Gender vs Charges:**  
  A statistically significant but comparatively weaker difference was observed (p < 0.05)

### 3️⃣ ANOVA
- **Region vs Charges:**  
  One-way ANOVA showed that insurance charges differ significantly across regions (p < 0.05), indicating a moderate geographic influence

### 4️⃣ Chi-Square Test
- **Smoking Status vs Region:**  
  No statistically significant dependency was found (p > 0.05), suggesting smoking prevalence is relatively uniform across regions

---

## ⚙️ Feature Engineering

After statistical analysis:
- Categorical variables were **one-hot encoded**
- Continuous numerical features (`age`, `bmi`, `children`) were **standardized**
- Binary and dummy variables were retained as 0–1 values
- Target variable (`charges`) was **not scaled**

This ensured model readiness while preserving interpretability.

---

## 🤖 Machine Learning Models

The problem was framed as a **regression task**.

### Models Used

#### 1️⃣ Linear Regression (Baseline)
- Provided a strong and interpretable baseline
- Suitable for business-facing explanations

#### 2️⃣ Random Forest Regressor
- Captured non-linear relationships and feature interactions
- Improved predictive performance over linear regression
- Used to validate whether additional complexity was justified

---

## 📈 Model Evaluation

| Model              | R² Score | RMSE |
|-------------------|---------|------|
| Linear Regression | ~0.80    | ~6036 |
| Random Forest     | ~0.87    | ~4881 |

### Key Insight
- Linear regression already performs well, indicating largely linear relationships
- Random Forest provides a **meaningful but moderate improvement**, confirming the presence of non-linear effects

---

## 🌟 Feature Importance (Random Forest)

Top drivers of insurance charges:
1. **Smoking Status** (dominant factor)
2. **Age**
3. **BMI Category (Obese)**
4. Number of children
5. Gender (minor influence)
6. Region (weak influence)

These findings align closely with the statistical test results, reinforcing analytical consistency.

---

## 🧠 Key Takeaways

- Smoking status is the strongest determinant of insurance cost
- Age and BMI significantly contribute to higher charges
- Geographic location has a moderate effect
- Linear models are sufficient for many business use cases
- Ensemble models offer improved accuracy by capturing non-linear interactions

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Libraries:**  
  - Pandas, NumPy  
  - Scikit-learn  
  - SciPy  
  - Matplotlib / Seaborn  

---

## 🚀 How to Run

```bash 
pip install pandas numpy scikit-learn scipy matplotlib seaborn
```
- **Open Notebook**
  ```bash
  jupyter notebook End2end_Stats_ML_Analysis.ipynb
  ```
---
## 📌 Conclusion
This project demonstrates a structured analytical workflow where statistical reasoning guides modeling decisions. 
By combining hypothesis testing with machine learning, the analysis balances interpretability and predictive 
performance—mirroring real-world data analytics practices.
