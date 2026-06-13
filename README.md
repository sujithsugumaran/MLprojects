# KNN Regression with Feature Normalization

## Overview

This project implements a K-Nearest Neighbors (KNN) Regression model to predict continuous values using normalized features. The project demonstrates the importance of feature scaling and evaluates the model's performance using standard regression metrics.

## Objective

* Build a KNN Regression model for prediction tasks.
* Apply feature normalization using StandardScaler.
* Compare model performance before and after normalization.
* Evaluate the model using regression metrics.

## Technologies & Tools

* Python
* Scikit-learn (KNeighborsRegressor, StandardScaler)
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Machine Learning
* Data Preprocessing
* Feature Scaling
* Regression Analysis

## Dataset

The project uses a sales dataset containing numerical features and a target variable for regression analysis. Data preprocessing includes cleaning, feature selection, train-test splitting, and normalization.

## Methodology

1. Load and explore the dataset.
2. Perform data preprocessing and feature selection.
3. Apply feature scaling using StandardScaler.
4. Split the dataset into training and testing sets.
5. Train the KNN Regression model.
6. Tune model parameters for better performance.
7. Evaluate the model using regression metrics.

## Evaluation Metrics

* R² Score: 57.85%
* Adjusted R² Score: 57.71%
* Mean Absolute Error (MAE): 1867.36
* Root Mean Squared Error (RMSE): 2366.57

## Results

The KNN Regression model with feature normalization achieved improved predictive performance by ensuring all features contributed equally to distance calculations. Feature scaling helped the model generate more reliable predictions and reduced the impact of varying feature ranges.

## Project Structure

```text
├── KNN__REGRESSION_WITH_NORMALIZATION.ipynb
├── sales.csv
└── README.md
```

## How to Run

### Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name
```

### Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Run the Notebook

```bash
jupyter notebook
```

Open `KNN__REGRESSION_WITH_NORMALIZATION.ipynb` and run all cells.

## Key Learnings

* Understanding K-Nearest Neighbors Regression.
* Importance of feature scaling in distance-based algorithms.
* Using StandardScaler for normalization.
* Model evaluation using R², MAE, and RMSE.
* Building end-to-end machine learning workflows with Scikit-learn.

## Future Improvements

* Experiment with different distance metrics.
* Perform advanced hyperparameter tuning.
* Compare KNN Regression with other regression algorithms.
* Deploy the model as a web application.

## Author

**Sujith**

Machine Learning Enthusiast | Python Developer | Data Science Learner
