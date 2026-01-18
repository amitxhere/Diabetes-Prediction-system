# Diabetes Prediction using SVM

## 📋 Overview
A machine learning model to predict diabetes using **Support Vector Machine (SVM)** with a linear kernel. It uses medical features like glucose, blood pressure, BMI, age, and more to classify individuals as diabetic or non-diabetic.

---

## 📊 Dataset
- **Samples:** 768  
- **Features:** 8 (Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age)  
- **Target:** Outcome (`0` = Non-diabetic, `1` = Diabetic)  
- **Distribution:** 500 non-diabetic, 268 diabetic  

---

## 🔧 Technologies
- Python  
- NumPy, Pandas  
- Scikit-learn  

---

## 📈 Results
- **Training Accuracy:** 78.66%  
- **Testing Accuracy:** 77.27%  
- The model shows good generalization with minimal overfitting.

---

## 🚀 Usage
```bash
pip install numpy pandas scikit-learn
python diabetes_prediction.py
