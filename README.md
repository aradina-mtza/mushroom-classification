# Mushroom Classification
Classification of edible and poisonous mushrooms using Random Forest and XGBoost.

## Background
Mushroom poisoning is a serious health risk that can occur when poisonous mushrooms
are misidentified as edible. Accurate classification based on mushroom characteristics
is essential to prevent such risks. This project applies machine learning classification
methods to distinguish between edible and poisonous mushrooms using structured data.

## Objective
- To classify mushrooms as edible or poisonous based on their physical characteristics
- To apply and compare Random Forest and XGBoost classification models
- To evaluate model performance using appropriate metrics

## Dataset
- Source: Kaggle (UCI Machine Learning Repository – Mushroom Classification Dataset)
- Link: https://www.kaggle.com/datasets/uciml/mushroom-classification
- Observations: 8,124
- Variables: 22 categorical features
- Target variable: Class (edible / poisonous)

The dataset contains categorical attributes describing mushroom properties such as
cap shape, color, odor, gill size, and habitat.

## Methods
- Data loading and inspection
- Encoding categorical variables
- Exploratory Data Analysis (EDA)
- Model training using:
  - Random Forest Classifier
  - XGBoost Classifier
- Model evaluation and comparison

## Results
- Both Random Forest and XGBoost models achieved high classification performance
- The models were able to accurately distinguish edible and poisonous mushrooms
- Feature importance analysis highlighted key attributes influencing classification

## Conclusion
This project demonstrates the application of machine learning classification techniques
to a real-world dataset. The results show that ensemble-based models such as Random Forest
and XGBoost are highly effective for categorical classification problems. This project
was conducted as part of an undergraduate statistics learning process.

## Tools
- Python
- Pandas & NumPy
- Scikit-learn
- XGBoost
- Matplotlib / Seaborn

## Project Information
- Project Type: Academic Project
- Level: Undergraduate (Statistics)
