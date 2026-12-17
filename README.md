# AI/ML Task 2: Model Comparison and Optimization

## Project Overview

This project was completed as part of my Artificial Intelligence and Machine Learning internship at Maincrafts Technology. The main objective was to build and compare regression models using the California Housing dataset and identify the model that gives the best prediction performance.

I worked with three regression algorithms and optimized the Decision Tree model by testing different maximum depth values.

## Objectives

- Load and explore the California Housing dataset.
- Prepare the data for machine learning.
- Apply feature scaling using StandardScaler.
- Train and compare multiple regression models.
- Evaluate model performance using RMSE and R² score.
- Optimize the Decision Tree model by tuning its maximum depth.
- Save the best-performing model using Joblib.

## Dataset

**Dataset:** California Housing Dataset  
**Source:** Scikit-learn

The dataset contains 20,640 records and 8 input features related to housing and geographical information in California. The target variable represents the median house value.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Machine Learning Models

The following models were trained and evaluated:

1. Linear Regression
2. Ridge Regression
3. Decision Tree Regressor
4. Optimized Decision Tree Regressor

The dataset was divided into 80% training data and 20% testing data. StandardScaler was applied to the training features and then used to transform the testing features for the linear models.

## Model Performance Comparison

| Model | RMSE | R² Score |
|---|---:|---:|
| Linear Regression | 0.7456 | 0.5758 |
| Ridge Regression | 0.7456 | 0.5758 |
| Decision Tree Regressor | 0.7030 | 0.6228 |
| Optimized Decision Tree (Max Depth = 10) | 0.6454 | 0.6822 |

**Evaluation metrics:**
- **RMSE:** A lower value indicates smaller prediction errors.
- **R² Score:** A higher value indicates that the model explains more variation in the target variable.

## Hyperparameter Optimization

To improve the Decision Tree model, I tested the following maximum depth values:

`3, 5, 7, 10, 15, 20`

Among the tested configurations, a maximum depth of 10 produced the best results, with an RMSE of 0.6454 and an R² score of 0.6822.

## Results and Conclusion

The optimized Decision Tree Regressor performed better than the other tested models on the test dataset. It achieved the lowest RMSE and the highest R² score among the evaluated configurations.

Through this project, I gained practical experience in data preprocessing, feature scaling, regression modelling, hyperparameter tuning, performance evaluation, and saving trained machine learning models.

## Project Files

- `AI_ML_Task2_Model_Comparison.ipynb` — Notebook containing the implementation and model comparison.
- `AI_ML_Task2_Report.pdf` — Project report describing the methodology and results.
- `best_house_price_model.pkl` — Saved optimized Decision Tree model.

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib scikit-learn joblib jupyter
   ```

3. Open the notebook:

   ```bash
   jupyter notebook AI_ML_Task2_Model_Comparison.ipynb
   ```

4. Run the notebook cells in order to reproduce the experiment.

## Internship

**Organization:** Maincrafts Technology  
**Domain:** Artificial Intelligence and Machine Learning  
**Task:** Task 2 — Feature Engineering, Model Optimization and Performance Comparison

---
