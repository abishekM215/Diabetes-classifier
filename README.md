# Diabetes-classifier
Project Description

This repository contains a complete data science workflow focused on predicting diabetic outcomes based on clinical data. By analyzing 768 patient records, this project identifies the biological thresholds where risk significantly increases—specifically focusing on the impact of Glucose and BMI.

🔬 Methodology

Exploratory Data Analysis (EDA): I used correlation heatmaps to identify strong relationships between metrics, such as the 0.54 correlation between BMI and Skin Thickness.

Feature Engineering: I ranked features to determine that Glucose, BMI, and Age are the top three indicators of diabetes in this population.

Classification: I implemented a Random Forest Classifier to predict patient health, achieving a balance between identifying positive cases and minimizing false alarms.

📊 Results at a Glance

Top Predictor: Glucose (Correlation: 0.49).

Model Accuracy: 74%.

Key Risk Threshold: Glucose levels above 140 mg/dL.
