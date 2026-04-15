# Breast Cancer Classification using Machine Learning

##Project Overview
This project focuses on building a breast cancer classification system using multiple machine learning algorithms. The goal is to classify tumors as Malignant (M) or Benign (B) based on diagnostic features.

The project also explores ensemble learning techniques to improve prediction performance.

---

## Dataset
- Dataset used: Breast Cancer Dataset (`breast-cancer.csv`)
- Target Variable:
  - M → Malignant (1)
  - B → Benign (0)

###  Preprocessing Steps
- Dropped unnecessary columns (`id`)
- Converted categorical labels to numeric values
- Feature scaling using StandardScaler
- Train-test split (80% training, 20% testing)

---

##  Technologies & Libraries
- Python 
- NumPy
- Pandas
- Matplotlib & Seaborn
- Scikit-learn

---

##  Machine Learning Models Used

###  Individual Models
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- AdaBoost

###  Ensemble Model
- Voting Classifier

---

##  Model Evaluation Metrics
- Accuracy Score
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix

---

##  Workflow
1. Load Dataset  
2. Data Cleaning & Preprocessing  
3. Feature Scaling  
4. Train-Test Split  
5. Train Multiple Models  
6. Evaluate Each Model  
7. Apply Ensemble Learning  
8. Compare Performance  

---

##  Results
- Multiple models were trained and evaluated.
- Ensemble methods like Voting Classifier improved overall prediction stability.
- Performance comparison helps identify the best model.

---

##  Key Features
- End-to-end ML pipeline
- Multiple classification algorithms
- Ensemble learning implementation
- Performance comparison
- Visualization using confusion matrix

---

##  How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook Breast_cancer_classification.ipynb
