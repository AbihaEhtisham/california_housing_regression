# California Housing Regression Project

## 📋 Overview
This project builds a regression model to predict median house prices in California using the California Housing Dataset.

## 🎯 Project Objectives
1. Build a regression model with numeric target (house prices)
2. Report at least 2 regression metrics (R², RMSE, MAE)
3. Identify and explain top 3 most important features
4. Visualize predicted vs actual values

## 📊 Dataset
- **Source:** Scikit-learn (fetch_california_housing)
- **Samples:** 20,640
- **Features:** 8 (MedInc, HouseAge, AveRooms, AveBedrms, Population, AveOccup, Latitude, Longitude)
- **Target:** Median house value ($100,000s)

## 🛠️ Tech Stack
- Python 3.8+
- pandas, numpy (Data manipulation)
- matplotlib, seaborn (Visualization)
- scikit-learn (Modeling)
- xgboost (Advanced modeling)
- shap (Model explainability)

## 🚀 How to Run
1. Clone this repository
2. Create virtual environment: `python -m venv venv`
3. Activate: `source venv/bin/activate` (or `venv\Scripts\activate` on Windows)
4. Install dependencies: `pip install -r requirements.txt`
5. Launch Jupyter: `jupyter notebook`
6. Open `notebooks/01_california_housing_regression.ipynb`

## 📊 Expected Results
- **R² Score:** 0.70 - 0.85
- **RMSE:** 0.50 - 0.75 ($100,000s)
- **Top Features:** MedInc, AveOccup, HouseAge

## 📝 License
This project is for educational purposes.

## 👤 Author
Abiha Ehtisham, Computer Scientist @ NUST