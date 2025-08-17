# 🎓 Graduate Admission Prediction Using Linear Regression  

## 📌 Project Overview
Jamboree Education is a leading institution helping students secure admission into top colleges abroad.  
To further support students, Jamboree recently introduced a website feature that predicts the **probability of admission into Ivy League colleges**.  

This project builds a **linear regression model** to:  
- Understand key factors affecting graduate admissions.  
- Explore relationships between academic and non-academic variables.  
- Predict the chances of admission for prospective students.  
- Provide **business insights** for Jamboree to improve their student guidance and website features.  

---

## 📊 Key Insights
1. **CGPA** is the strongest factor influencing admissions.  
2. Higher **GRE (320+) and TOEFL (110+)** significantly increase chances.  
3. **Research experience** provides a clear edge.  
4. **Strong LORs** positively impact admission chances.  
5. SOP and University Rating add less predictive power.  

---

## 💡 Recommendations for Jamboree
- Guide students to focus on **academic excellence (CGPA)**.  
- Encourage **GRE/TOEFL score improvement**.  
- Promote **research projects/internships**.  
- Emphasize **quality LORs** over SOP fine-tuning.  

## 🗂 Dataset
The dataset consists of 500 student profiles with the following variables:

- **GRE Score**  
- **TOEFL Score**  
- **University Rating**  
- **SOP Strength**  
- **LOR Strength**  
- **CGPA**  
- **Research Experience (0/1)**  
- **Chance of Admit (0–1)**  

---

##  Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Univariate analysis: histograms, density plots, boxplots.  
- Bivariate analysis: scatter plots, regression plots, correlation heatmaps.  

### 2. Data Preprocessing
- Duplicate & missing values check.  
- Outlier detection & treatment.  
- Train-test split.  
- Feature scaling (normalization/standardization).  

### 3. Regression Modeling
- Multiple Linear Regression using **statsmodels** and **scikit-learn**.  
- Feature selection using **p-values**.  
- Interpretation of coefficients.  

### 4. Assumptions Testing
-  Multicollinearity (VIF scores)  
-  Residual mean ≈ 0  
-  Linearity check (scatter/regression plots)  
-  Homoscedasticity (Goldfeld–Quandt test)  
-  Normality of residuals (Histogram, Q-Q plot, Shapiro–Wilk test)  

### 5. Results
- **R² = 0.82** → The model explains ~82% of variance in admission chances.  
- Significant predictors: **CGPA, GRE, TOEFL, Research, LOR**.  
- Less significant: **SOP, University Rating**.  

---

## ⚙️ Tech Stack
- **Python** (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Statsmodels)  
- **Jupyter Notebook / Google Colab**  
- **GitHub** for version control  

---

## 🚀 How to Run
1. Clone the repository:  
   ```bash
   git clone https://github.com/your-username/Graduate-Admission-Prediction-Using-Linear-Regression.git
