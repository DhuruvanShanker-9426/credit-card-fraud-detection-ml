# 💳 Credit Card Fraud Detection using Machine Learning

---

## 🧠 Problem Statement

Credit card fraud detection is a critical problem in the financial industry.
The objective of this project is to build a Machine Learning model that can accurately identify fraudulent transactions from a highly imbalanced dataset.

---

## 📊 Dataset

* Dataset: Credit Card Fraud Detection Dataset
* 🔗 Download Link: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

⚠️ Note:
Due to large file size (~150MB), the dataset is not included in this repository.
Please download it from the link above and place `creditcard.csv` in the project directory.

### 📌 Features:

* V1 to V28 → Anonymized numerical features
* `Time` → Time elapsed between transactions
* `Amount` → Transaction amount.

### 🎯 Target Variable:

* `0` → Normal transaction
* `1` → Fraudulent transaction.

---

## ⚠️ Challenge

* The dataset is **highly imbalanced**
* Fraudulent transactions are extremely rare (~0.17%)
* Standard ML models may become biased toward the majority class

---

## 🔧 Approach

1. Data Loading & Exploration
2. Exploratory Data Analysis (EDA)
3. Train-Test Split (to prevent data leakage)
4. Handling Imbalanced Data using **SMOTE**
5. Model Building using **Random Forest Classifier**
6. Pipeline Implementation (**SMOTE + Model**)
7. Cross-validation for reliable evaluation
8. Hyperparameter tuning using **RandomizedSearchCV**
9. Final Model Evaluation

---

## 🤖 Model Used

* Random Forest Classifier

---

## 📈 Evaluation Metrics

Since the dataset is imbalanced, performance is evaluated using:

* Precision
* Recall
* F1-score

👉 Focus is given to **Recall and F1-score** to ensure fraudulent transactions are correctly detected.

---

## 🚀 Results

* Successfully handled class imbalance using **SMOTE**
* Reduced bias toward majority class
* Achieved stable performance using **cross-validation**
* Improved fraud detection capability

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* scikit-learn
* imbalanced-learn (`imblearn`)

---

## 📂 Project Structure

```
ML_Random_Forest_Classifier/
│
├── random_forest_classifier.ipynb
├── README.md
```

---

## 📌 Key Learnings

* Handling imbalanced datasets using **SMOTE**
* Importance of proper **train-test split**
* Avoiding data leakage using **Pipeline**
* Using **Cross-validation** for reliable evaluation
* Hyperparameter tuning with **RandomizedSearchCV**

---

## 🔥 Future Improvements

* Try advanced models (XGBoost, LightGBM)
* Perform feature engineering
* Deploy model using Flask or Streamlit
* Add interactive dashboard (Power BI / Streamlit)

---

## 🙌 Conclusion

This project demonstrates an end-to-end Machine Learning workflow for solving a real-world imbalanced classification problem, with a focus on building reliable and production-ready models.