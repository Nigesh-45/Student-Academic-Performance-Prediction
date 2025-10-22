Student Academic Performance Prediction
Project Overview

This project aims to predict student academic performance using demographic, social, and academic features. By analyzing relationships between variables and building a deep learning model (MLP), the system identifies key factors influencing performance and classifies students into Pass/Fail categories. The insights can help educators design interventions for at-risk students.

Dataset

Source: Kaggle – Student Academic Performance Dataset

Features: 15+ columns including gender, parental education, test preparation, study time, absences, and prior scores (G1, G2, G3).

Target Variable: G3 converted to Pass (1) / Fail (0) for classification.

Project Structure
├── data/
│   └── StudentsPerformance.csv
├── notebooks/
│   └── Student_Performance_EDA_MLP.ipynb
├── src/
│   └── model_training.py
├── README.md
└── requirements.txt

Methods

Exploratory Data Analysis (EDA)

Descriptive statistics, histograms, boxplots, pairplots, and correlation heatmaps.

Insights on feature distributions, relationships, and outliers.

Data Preprocessing

Handling missing values, outliers, and duplicates.

Encoding categorical variables using LabelEncoder/One-Hot Encoding.

Scaling numerical features using StandardScaler.

Train/Validation/Test split (70%/15%/15%).

Modeling

Multi-Layer Perceptron (MLP) with 2 hidden layers (64 and 32 neurons).

ReLU activations in hidden layers, Sigmoid activation in output layer.

Binary Crossentropy loss, Adam optimizer, Early Stopping.

Evaluation

Loss vs Epoch and Accuracy vs Epoch plots.

ROC Curve and AUC Score.

Feature importance analysis.

Key Findings

Strong positive correlation between prior grades (G1, G2) and final grade (G3).

Test preparation completion, parental education, and study time significantly influence performance.

MLP model achieves good classification performance with AUC > 0.85.

Visualization helps identify patterns and outliers for practical insights.

Challenges

Slight class imbalance (~60% Pass, 40% Fail).

Handling outliers in scores and absences.

Preventing data leakage by excluding G3 from input features.

Hyperparameter tuning for optimal MLP performance.

Practical Implementation

The trained model can predict student outcomes early, enabling targeted interventions.

Insights from feature importance and visualizations guide educators in decision-making.

Tools and Technologies

Programming Language: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, TensorFlow, Keras

Environment: Jupyter Notebook