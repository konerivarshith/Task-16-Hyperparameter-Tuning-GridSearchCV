# 📌 Hyperparameter Tuning using GridSearchCV

## 📖 Project Overview

This project demonstrates hyperparameter optimization of a machine learning model using GridSearchCV. The workflow includes training a default model, performing hyperparameter tuning with cross-validation, comparing performance, and selecting the best-performing model.

⸻

## 📊 Dataset

Breast Cancer Dataset from Scikit-learn
	•	Type: Binary Classification
	•	Target Variable: Malignant (0) / Benign (1)
	•	Features: 30 numerical features

⸻

## ⚙️ Technologies Used
	•	Python
	•	Pandas
	•	NumPy
	•	Scikit-learn
	•	Google Colab

⸻

## 🛠️ Workflow
	1.	Load dataset
	2.	Split into training and testing sets
	3.	Train default Random Forest model
	4.	Define hyperparameter grid
	5.	Apply GridSearchCV with 5-fold cross-validation
	6.	Extract best parameters
	7.	Compare default and tuned model performance
	8.	Save the optimized model (.pkl)

⸻

## 🔍 Hyperparameter Tuning

GridSearchCV was used to tune:
	•	n_estimators
	•	max_depth
	•	min_samples_split

Cross-validation ensures reliable performance evaluation across multiple folds.

⸻

## 📈 Evaluation Metrics

The models were evaluated using:
	•	Accuracy
	•	Precision
	•	Recall
	•	F1 Score

A comparison table was created to analyze improvement after tuning.
