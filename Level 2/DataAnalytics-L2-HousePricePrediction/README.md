# House Price Prediction

## 1. Project Overview

This project focuses on predicting house sale prices using Machine Learning techniques.

The objective is to build regression models that can estimate house prices based on different property characteristics, such as living area, overall quality, construction year, garage capacity, and neighborhood.

This project was completed as part of the **Oasis Infobyte Data Analytics Internship – Level 2**.

## 2. Dataset

The dataset used in this project is the **House Prices – Advanced Regression Techniques** dataset from Kaggle.

It contains information about residential properties in Ames, Iowa.

- Training dataset: `train.csv`
- Testing dataset: `test.csv`
- Number of observations in the training dataset: 1,460
- Initial number of columns: 81
- Target variable: `SalePrice`

The target variable represents the actual sale price of each house.

## 3. Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## 4. Project Workflow

### 4.1 Exploratory Data Analysis (EDA)

- Inspected the dataset structure and dimensions.
- Checked missing values and data types.
- Calculated descriptive statistics.
- Analyzed the distribution of house prices.
- Identified potential predictive features.

### 4.2 Feature Selection

Selected relevant features such as:

- `GrLivArea`
- `YearBuilt`
- `Neighborhood`

### 4.3 Data Preprocessing

- Handled missing values using appropriate imputation strategies.
- Replaced missing categorical values with meaningful labels where applicable.
- Applied One-Hot Encoding to categorical variables.
- Separated explanatory variables (X) from the target variable (y).

After preprocessing, the feature matrix contained 260 columns.

### 4.4 Correlation Analysis

Created a correlation heatmap to identify relationships between numerical features and house prices.

Key findings:

- `OverallQual` had the strongest positive correlation with `SalePrice` (0.79).
- `GrLivArea` showed a strong positive correlation (0.71).
- `GarageCars` and `GarageArea` were strongly correlated with each other (0.88).

### 4.5 Train/Test Split

The training dataset was divided into:

- 80% training data (1,168 observations).
- 20% testing data (292 observations).

### 4.6 Model Training

Three regression models were trained:

- Linear Regression
- Ridge Regression
- Lasso Regression

### 4.7 Model Evaluation

The models were evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Visualizations included:

- Actual vs Predicted Prices scatter plot.
- Residual Plot.
- Correlation Heatmap.

Coefficient analysis was also performed to understand the contribution of individual features to the model predictions.

## 5. Model Comparison

| Model | MSE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1,107,892,535.34 | 33,285.02 | 0.8556 |
| Ridge Regression | 931,493,600 | 30,520.38 | 0.8786 |
| Lasso Regression | 1,374,872,000 | 37,079.27 | 0.8208 |

**Best-performing model: Ridge Regression**

Ridge Regression achieved the lowest RMSE and the highest R² score among the three models tested.

It explained approximately 87.86% of the variation in house prices on the test dataset.

## 6. Key Findings

- Overall house quality is strongly associated with sale prices.
- Larger living areas tend to be associated with higher house prices.
- Some explanatory variables show strong correlations with each other.
- Ridge Regression performed better than Linear Regression and Lasso Regression with the selected parameters.

## 7. Conclusion

This project demonstrated how Machine Learning techniques can be used to predict residential property prices.

After performing exploratory data analysis, data preprocessing, feature selection, and model training, three regression algorithms were compared.

Ridge Regression achieved the best performance, with an RMSE of approximately 30,520 and an R² score of 0.8786.

Although the model produced encouraging results, prediction errors remain, particularly for some properties with unusual characteristics.

Further improvements could include hyperparameter tuning, additional feature engineering, and testing other regression algorithms.