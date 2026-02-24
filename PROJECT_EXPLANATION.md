# Used Car Price Prediction – Project Explanation

This document explains each step of the notebook to help team members understand the workflow and reasoning behind the model development.

---
# About the Project

This project focuses on predicting the selling price of used cars using machine learning techniques.

In the real-world used car market, prices vary depending on multiple factors such as engine power, mileage, fuel type, transmission type, number of previous owners, and the age of the vehicle. Instead of manually estimating prices, we use data-driven models to learn patterns from historical car listings.

The goal of this project is to build and compare multiple regression models to determine which algorithm predicts car prices most accurately.

We implemented three machine learning models:

- Linear Regression (baseline model)
- Decision Tree Regressor
- Random Forest Regressor (ensemble model)

After evaluation using R² score, MAE, RMSE, cross-validation, and hyperparameter tuning, Random Forest was found to provide the best performance and most stable results.

This project demonstrates a complete machine learning workflow, including:

- Data cleaning and preprocessing
- Feature engineering
- Exploratory data analysis
- Model training and comparison
- Overfitting analysis
- Cross-validation
- Hyperparameter tuning
- Feature importance interpretation

Overall, this project shows how machine learning can support data-driven pricing decisions in the used car market.


## 1. Importing Libraries

We import essential Python libraries:

- pandas → Data manipulation
- numpy → Numerical operations
- matplotlib & seaborn → Visualization
- sklearn → Machine learning models and evaluation tools

Scikit-learn modules used:
- train_test_split → Split dataset
- cross_val_score → Cross-validation
- GridSearchCV → Hyperparameter tuning
- LinearRegression → Baseline model
- DecisionTreeRegressor → Non-linear model
- RandomForestRegressor → Ensemble model
- r2_score, MAE, RMSE → Model evaluation metrics

---

## 2. Loading Dataset

The dataset `Cars.csv` is loaded using pandas.

This dataset contains used car listings with features such as:
- year
- selling_price
- km_driven
- fuel type
- engine
- max_power
- transmission
- owner type
- seats

---

## 3. Data Inspection

We use:

- df.info() → To check data types and missing values
- df.isnull().sum() → To identify missing data

This helps us understand which columns require cleaning.

---

## 4. Data Cleaning

We remove:
- 'name' column → Not useful for numeric modeling
- 'torque' column → Complex string format and redundant with power

We also drop missing rows to ensure model stability.

---

## 5. Converting String Numeric Columns

Some columns like:
- mileage
- engine
- max_power

contain numbers mixed with text (e.g., "20 kmpl").

We extract only numeric values using regex and convert them to float.

This step ensures all model inputs are numeric.

---

## 6. Exploratory Data Analysis (EDA)

We performed:

### Selling Price Distribution
To observe how car prices are distributed.

### Year vs Price Scatter Plot
To see how newer cars affect price.

### Correlation Heatmap
To understand relationships between numeric variables.

Key observations:
- max_power strongly correlates with selling_price.
- engine size also positively affects price.
- km_driven negatively impacts price.

---

## 7. Feature Engineering

We created:

car_age = 2024 - year

Instead of using raw year, car age is more meaningful for price prediction.

Then we removed the original year column.

---

## 8. Encoding Categorical Variables

Columns encoded using one-hot encoding:

- fuel
- seller_type
- transmission
- owner

We use drop_first=True to avoid multicollinearity in regression.

---

## 9. Defining Features and Target

X → All input features  
y → selling_price (target variable)

---

## 10. Train-Test Split

We split the dataset:

- 80% training data
- 20% testing data

This allows evaluation on unseen data.

---

## 11. Model Training

We trained three models:

### 1. Linear Regression
Baseline linear model.

### 2. Decision Tree Regressor
Captures non-linear relationships.

### 3. Random Forest Regressor
Ensemble of decision trees to reduce overfitting.

---

## 12. Model Evaluation

We evaluated using:

- R² Score → Goodness of fit
- MAE → Average prediction error
- RMSE → Penalizes larger errors

Results showed Random Forest performed best.

---

## 13. Overfitting Analysis

We compared:

- Training R²
- Testing R²

Decision Tree showed overfitting.
Random Forest showed slight overfitting but strong generalization.

---

## 14. Cross-Validation

We used 5-fold cross-validation to ensure stability.

Random Forest had:
- Highest average R²
- Lowest standard deviation

This confirms model robustness.

---

## 15. Hyperparameter Tuning

We used GridSearchCV to optimize:

- n_estimators
- max_depth
- min_samples_split

This improves model performance systematically.

---

## 16. Feature Importance

Random Forest feature importance shows:

max_power is the most influential factor,
followed by engine size and car_age.

This aligns with real-world car pricing behavior.

---

## 17. Actual vs Predicted Plot

We plotted predicted prices vs actual prices.

Points closely aligned to diagonal line indicate high accuracy.

---

# Final Conclusion

Random Forest achieved the best predictive performance.
The project demonstrates a complete machine learning workflow including:
- Data preprocessing
- Feature engineering
- Model comparison
- Overfitting analysis
- Cross-validation
- Hyperparameter tuning

This pipeline reflects a professional-level applied data mining project.