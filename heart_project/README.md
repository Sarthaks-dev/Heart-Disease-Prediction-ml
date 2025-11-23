# Heart Disease Prediction (Machine Learning)

An end-to-end Machine Learning project that predicts the likelihood of heart disease using clinical health parameters.  
This project implements a complete ML workflow — preprocessing, class balancing, model comparison, hyperparameter tuning, evaluation, and model saving.

---

## 📌 Project Overview

The objective of this project is to build a predictive model that can classify whether a patient has heart disease based on medical attributes such as chest pain type, cholesterol levels, maximum heart rate, exercise-induced angina, etc.

This model can assist in early diagnosis and help healthcare professionals make data-driven decisions.

---

## 📂 Dataset

This project uses the **Heart Disease dataset**.

**Source:**  
UCI Machine Learning Repository  
🔗 https://archive.ics.uci.edu/dataset/45/heart+disease

After downloading, rename the file as:

heart.csv

Place it inside the project root or the path expected in the notebook.

> ⚠️ **Note:** The dataset is NOT included in this repository due to licensing and size considerations.

---

## 🧠 Machine Learning Pipeline

The project includes:

### ✔ Data Preprocessing
- Handling missing values  
- Scaling numeric features using **StandardScaler**  
- ColumnTransformer-based preprocessing pipeline  
- Stratified train-test split  

### ✔ Handling Imbalanced Data
- Used **SMOTE** (Synthetic Minority Oversampling Technique) to balance classes inside the pipeline (prevents data leakage)

### ✔ Models Trained
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Random Forest  
- Gradient Boosting  
- XGBoost  

### ✔ Hyperparameter Tuning
- `GridSearchCV` for Random Forest  
- `RandomizedSearchCV` for XGBoost  
- 5-fold **Stratified Cross-Validation**  

### ✔ Evaluation Metrics
- Accuracy  
- F1-score  
- ROC-AUC  
- Confusion Matrix  
- Classification Report  

---

## 🏆 Best Model Performance

**Best Model:** Tuned Random Forest  
From the evaluation:

- **Accuracy:** ~0.803  
- **ROC-AUC:** ~0.898  
- **F1-score:** ~0.837  

(Values taken from notebook output.)

---

## 📁 Project Structure

heart-disease-prediction/
│
├── heart_disease_project.ipynb # Main notebook (analysis + training)
├── best_model.joblib # Saved trained model (optional)
├── README.md # Project documentation


---

## 🚀 How to Run

### 1️⃣ Install dependencies
pip install -r requirements.txt


### 2️⃣ Download dataset  
Place `heart.csv` in the project root.

### 3️⃣ Open notebook
jupyter notebook heart_disease_project.ipynb


---

## 🛠 Tech Stack

- Python  
- scikit-learn  
- XGBoost  
- imbalanced-learn (SMOTE)  
- pandas  
- matplotlib / seaborn  
- joblib  

---

## 📧 Contact

**Sarthak Suman Mishra**  
Feel free to reach out for collaboration or discussion!

---

## ⭐ If you found this project helpful  
Consider giving the repository a **star** on GitHub!

