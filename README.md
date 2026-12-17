
California Housing Price Prediction: Regression Assignment


Project Overview

This project evaluates five supervised learning regression algorithms using the California Housing dataset from Scikit-Learn (fetch_california_housing) to predict median house values across California districts.

Key Steps Completed

1. Data Loading & Preprocessing:
	• Loaded the dataset using fetch_california_housing() and converted it into a Pandas DataFrame (20,640 rows, 9 columns).
	• Verified there are no missing values in the dataset.
	• Split the data into training (80%) and testing (20%) sets before scaling to prevent data leakage.
	• Standardized all features using StandardScaler so features with different scales (such as Population vs. AveRooms) are treated equally.
2. Regression Algorithms Implemented:
	• Linear Regression
	• Decision Tree Regressor
	• Random Forest Regressor
	• Gradient Boosting Regressor
	• Support Vector Regressor (SVR)
3. Model Evaluation & Comparison:
Evaluated all models using Mean Squared Error (MSE), Mean Absolute Error (MAE), and R-squared Score (R²):

Model	MSE	MAE	R² Score
Random Forest Regressor
	0.2554	0.3275	0.8051
Gradient Boosting Regressor
	0.2940	0.3717	0.7756
Support Vector Regressor (SVR)
	0.3570	0.3986	0.7276
Decision Tree Regressor
	0.4952	0.4547	0.6221
Linear Regression
	0.5559	0.5332	0.5758


Key Findings

• Best-Performing Model: Random Forest Regressor achieved the lowest errors (MSE = 0.2554, MAE = 0.3275) and highest accuracy (R² = 0.8051) because averaging 100 decision trees captures non-linear combinations of location and neighborhood wealth without overfitting.
• Worst-Performing Model: Linear Regression had the highest errors (MSE = 0.5559, MAE = 0.5332) and lowest accuracy (R² = 0.5758) because housing prices do not follow a simple straight-line relationship across geographic coordinates.

Technologies Used

• Python 3
• Jupyter Notebook / Google Colab
• Pandas & NumPy
• Scikit-Learn

How to Run

1. Clone this repository or download the .ipynb notebook file.
2. Ensure pandas and scikit-learn are installed:bash
pip install notebook pandas scikit-learn
Use code with caution.
3. Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab and run all cells.
