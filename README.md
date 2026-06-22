# 🎓 Student Placement Prediction

## 🔍 Overview

A machine learning project that predicts whether a student is likely to get placed based on academic and skill-related factors — built as a classification model using **Random Forest**.

---

## 🎯 Objectives

- 📊 Analyze how academic performance and skills relate to placement outcomes
- 🤖 Build a classification model to predict placement likelihood
- 📈 Evaluate model performance using standard classification metrics
- 🧠 Apply supervised learning concepts (train/test split, model evaluation) to a real-world-style dataset

---

## 🛠️ Technologies Used

### 💻 Programming Language
- Python (Jupyter Notebook)

### 🤖 Machine Learning
- scikit-learn — Random Forest Classifier
- pandas — data handling
- NumPy — numerical operations

### 📊 Visualization
- Matplotlib / Seaborn (for exploratory data analysis)

---

## 📂 Input Features

## 📂 Dataset

A dataset of **~45,000 student records**, with 14 input features used to predict placement outcome:

| Feature | Description |
|---|---|
| `Age` | Student's age |
| `Gender` | Male / Female |
| `Degree` | B.Tech, BCA, MCA, B.Sc |
| `Branch` | CSE, ECE, IT, ME, Civil |
| `CGPA` | Cumulative GPA |
| `Internships` | Number of internships completed |
| `Projects` | Number of projects completed |
| `Coding_Skills` | Coding skill rating |
| `Communication_Skills` | Communication skill rating |
| `Aptitude_Test_Score` | Aptitude test score |
| `Soft_Skills_Rating` | Soft skills rating |
| `Certifications` | Number of certifications |
| `Backlogs` | Number of academic backlogs |
| `Placement_Status` | Target — Placed / Not Placed |

---

## 🏗️ Approach

**Flow:**
Raw student data (45K records, 14 features) → Data cleaning & preprocessing → Encoding categorical features (Gender, Degree, Branch) → Train/test split → Random Forest training → Model evaluation → Placement prediction

**Detailed Steps:**
1. 📥 Load and explore ~45,000 student records across 14 features
2. 🧹 Clean and preprocess the data — encode categorical columns (`Gender`, `Degree`, `Branch`)
3. ✂️ Split data into training and test sets
4. 🌲 Train a Random Forest Classifier using all 14 features
5. 📊 Evaluate performance on the test set
6. 🎯 Use the trained model to predict placement outcomes for new students
---

## 🏗️ Approach

**Flow:**
Raw student data → Data cleaning & preprocessing → Train/test split → Random Forest training → Model evaluation → Placement prediction

**Detailed Steps:**
1. 📥 Load and explore the student dataset
2. 🧹 Clean and preprocess the data (handle missing values, encode categorical features)
3. ✂️ Split data into training and test sets
4. 🌲 Train a Random Forest Classifier on the training set
5. 📊 Evaluate performance on the test set
6. 🎯 Use the trained model to predict placement outcomes for new students

---

## ⚙️ Running This Project

### 📌 Prerequisites
- Python 3.x
- Jupyter Notebook
- pandas, NumPy, scikit-learn, matplotlib/seaborn

### 🔧 Setup
---

## 🧩 Developer Guidance & Improvements

### 🚀 Improvement Ideas
- 📊 Compare Random Forest against other algorithms (Logistic Regression, KNN, Decision Tree) — similar to the comparison approach used in [MLForge](https://github.com/Sabarixx/mlforge)
- 🎯 Add hyperparameter tuning (GridSearchCV) to improve accuracy
- 🌐 Wrap the model in a simple API/web interface for live predictions
- 📈 Add feature importance visualization to interpret what drives placement outcomes

---

## 🔮 Future Scope

- 🌐 Deploy as a web app where students can input their own details and get a prediction
- 📊 Expand to predict placement package/salary, not just yes/no outcome
- 🗄️ Train on a larger, more diverse dataset for better generalization

---

## ✅ Conclusion

This project applies core supervised machine learning concepts — data preprocessing, train/test evaluation, and classification — to a practical, relatable problem: predicting student placement outcomes using a Random Forest model.

---

## 👤 Author

**Sabarish** — B.Tech Computer Science, Sathyabama Institute of Science and Technology
🔗 [GitHub](https://github.com/sabarixx)
