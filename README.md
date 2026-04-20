# TTMachine-Learning9
# 🌳 Deforestation Analysis Using SVM

## 📌 Project Overview

This project analyzes deforestation trends using a machine learning model (Support Vector Machine - SVM). It aims to identify key factors contributing to forest loss and provide insights for reducing deforestation.

---

## 📂 Dataset

* File: `deforestation_dataset.csv`
* Contains data on:

  * Forest loss area
  * CO2 emissions
  * Population
  * GDP
  * Rainfall
  * Policy strictness
  * Corruption index

---

## ⚙️ Technologies Used

* Python
* Jupyter Notebook
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

---

## 🚀 Workflow

### 1. Data Preprocessing

* Handled missing values (mean & mode)
* Encoded categorical variables
* Scaled features using StandardScaler

### 2. Model Building

* Used Support Vector Regression (SVR)
* Initial model with linear kernel

### 3. Model Evaluation

* Metrics used:

  * MAE
  * MSE
  * RMSE
  * R² Score

### 4. Hyperparameter Tuning

* Applied GridSearchCV
* Tuned kernel, C, and gamma

### 5. Visualization

* Correlation heatmap
* Actual vs predicted plot
* Data distribution plots

---

## 📊 Key Findings

* Population and GDP strongly influence deforestation
* High CO2 emissions are linked to forest loss
* Strong policies reduce deforestation
* Corruption increases illegal logging

---

## 🌱 Recommendations

* Strengthen environmental policies
* Promote sustainable development
* Improve governance and reduce corruption
* Increase reforestation efforts

---

## ▶️ How to Run

1. Install required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
2. Open Jupyter Notebook
3. Run all cells step by step

---

## 📌 Conclusion

The SVM model effectively predicts deforestation and helps identify key influencing factors. This project provides useful insights for environmental policy and sustainability.

---

## 🔮 Future Improvements

* Use Deep Learning models
* Add real-time data analysis
* Build a dashboard for visualization
