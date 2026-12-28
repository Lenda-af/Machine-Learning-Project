# Diabetes Prediction Using Machine Learning

# Project Overview
This project aims to develop a machine learning model that predicts whether an individual is likely to have diabetes based on medical attributes.

The project uses the **Pima Indians Diabetes Dataset** and applies a Logistic Regression model to classify individuals into two categories: diabetic (1) or non-diabetic (0).

# Dataset
The dataset contains medical features, including:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

# Methodology
The project follows these main steps:

1. Data exploration and preprocessing.
2. Handling missing values using mean imputation.
3. Splitting the dataset into training (80%) and testing (20%) sets.
4. Training a Logistic Regression classification model.
5. Evaluating the model using classification metrics.

# Model and Evaluation
The model was implemented using **Scikit-learn**.

The evaluation results were:

| Metric | Result |
|---|---:|
| Accuracy | 77% |
| Precision (Non-diabetic) | 0.79 |
| Precision (Diabetic) | 0.71 |
| Recall (Non-diabetic) | 0.87 |
| Recall (Diabetic) | 0.58 |
| F1-Score (Non-diabetic) | 0.83 |
| F1-Score (Diabetic) | 0.64 |

# Key Findings
- The model performed better at identifying non-diabetic individuals.
- It showed lower recall for diabetic cases.
- Class imbalance affected the model's ability to identify diabetic individuals.
- Techniques such as class weighting could help improve performance.

# Technologies Used
- Python
- Scikit-learn
- Jupyter Notebook

# Project Files
- `MLProject.ipynb` – Jupyter Notebook containing the implementation.
- `ML report.pdf` – Detailed project report.
- `ML presentation.pdf` – Project presentation.

# Author

**Lenda Alfowzan**

This project was independently developed as part of an academic project.

**Note:** This project is for educational purposes only and is not intended for medical diagnosis.
