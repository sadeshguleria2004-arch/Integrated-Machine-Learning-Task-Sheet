# 🧠 Integrated Machine Learning Task – Breast Cancer Dataset

## 📌 Objective
The goal of this project is to apply, compare, and analyze multiple machine learning algorithms on the Breast Cancer dataset from `sklearn`. The project focuses on preprocessing, model training, evaluation, clustering, and scenario-based decision making.

---

## 📊 Dataset
- **Dataset:** Breast Cancer Wisconsin Dataset  
- **Source:** `sklearn.datasets`
- **Type:** Supervised Classification (for models) + Unsupervised Learning (for clustering)

---

## ⚙️ Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  

---

## 🔎 Part 1 — Data Understanding & Preprocessing

### Steps Performed:
- Loaded dataset using sklearn
- Converted it into a Pandas DataFrame
- Checked dataset shape and previewed first five rows
- Split data into **80% training** and **20% testing**
- Applied **Standard Scaling** for distance-based algorithms

### ✅ Key Concepts

**Why is scaling required for KNN but not Decision Trees?**  
KNN relies on distance calculations, so features with larger magnitudes can dominate results. Decision Trees split based on thresholds, making scaling less important.

**Algorithms sensitive to feature scaling:**
- KNN  
- Logistic Regression  
- K-Means  
- SVM  

---

## 🤖 Part 2 — Classification Models

### Models Implemented:
- Logistic Regression  
- K-Nearest Neighbors (K=3, K=7)  
- Decision Tree  
- Bagging Classifier (Decision Tree base estimator)  
- Random Forest  
- Gaussian Naive Bayes  

### 📈 Evaluation Metrics:
- Accuracy  
- Precision  
- Recall  
- F1 Score  
- Confusion Matrix  

### 🏆 Observation:
Ensemble methods like **Random Forest** generally produced the best performance due to reduced overfitting and better generalization.

---

## 📊 Part 3 — Model Comparison & Reasoning

**Why does Random Forest outperform Decision Trees?**  
Random Forest combines multiple trees and averages predictions, reducing variance and overfitting.

**Why might Naive Bayes perform worse despite being fast?**  
It assumes feature independence, which is rarely true in real-world medical datasets.

**Why is Recall important in medical datasets?**  
High recall minimizes false negatives, ensuring that disease cases are not missed.

**Why is KNN slower during prediction?**  
Because it stores the entire dataset and calculates distances for every prediction.

---

## 🔵 Part 4 — K-Means Clustering

### Steps:
- Scaled the dataset  
- Used the **Elbow Method** to determine optimal K  
- Trained K-Means with the optimal number of clusters  
- Printed cluster labels and centers  

### Key Answers:

**Is K-Means supervised or unsupervised? Why?**  
Unsupervised — it does not use labeled data and groups points based on similarity.

**Why might clusters not match actual labels?**  
K-Means groups data mathematically, not based on medical diagnoses.

---

## 🧩 Part 5 — Scenario-Based Decisions

### ✅ Scenario 1: Highly Imbalanced Medical Dataset

**Preferred Model:** Random Forest or Logistic Regression with class weights  
**Trusted Metric:** Recall  

**Why is accuracy misleading?**  
A model can predict the majority class and still achieve high accuracy while failing to detect actual disease cases.

---

### ✅ Scenario 2: Deployment on a Low-Memory Device

**Preferred Algorithms:**  
- Naive Bayes  
- Logistic Regression  

**Avoid:**  
- Random Forest  

**Justification:**  
Low-memory devices require lightweight models with fewer parameters. Naive Bayes and Logistic Regression are computationally efficient, whereas Random Forest stores multiple trees and consumes more memory.

---

## 🧠 Reflection

Comparing multiple machine learning models on the same dataset provided deeper insight into how algorithms behave under identical conditions. Ensemble methods like Random Forest achieved higher accuracy by reducing overfitting, while distance-based models required feature scaling. Evaluation metrics such as recall proved essential for medical datasets where missing a positive case can have serious consequences. Simpler models like Naive Bayes were faster but relied on strong assumptions that could impact accuracy. This project highlighted the importance of selecting models based on data characteristics, computational constraints, and evaluation metrics rather than popularity alone.

---

## ✅ Conclusion
This project strengthened practical understanding of:

✔ Data preprocessing  
✔ Model training  
✔ Performance evaluation  
✔ Model comparison  
✔ Clustering  
✔ Real-world deployment decisions  

It demonstrates the importance of choosing the right algorithm based on both performance and system constraints.

---

⭐ If you found this project helpful, feel free to fork or star the repository!
