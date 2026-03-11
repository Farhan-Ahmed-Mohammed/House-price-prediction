# 🏠 Dragon Real Estate Price Predictor

## 📌 Project Overview
Dragon Real Estate Price Predictor is a Machine Learning project that predicts house prices based on various housing features. The model analyzes different attributes such as crime rate, number of rooms, tax rate, and other housing factors to estimate the median value of homes.

The project is implemented using Python and Scikit-learn and trained on the Boston Housing dataset.

---

## 📂 Dataset

Dataset used: Boston Housing Dataset

Total Records: 506

Features in the dataset:

- CRIM – Per capita crime rate by town
- ZN – Proportion of residential land zoned for large lots
- INDUS – Proportion of non-retail business acres
- CHAS – Charles River dummy variable
- NOX – Nitric oxide concentration
- RM – Average number of rooms per dwelling
- AGE – Proportion of owner-occupied units built before 1940
- DIS – Weighted distance to employment centers
- RAD – Index of accessibility to highways
- TAX – Property tax rate
- PTRATIO – Pupil-teacher ratio
- B – Proportion related to race
- LSTAT – Percentage of lower status population
- MEDV – Median value of homes (Target variable)

---

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

---

## 📊 Exploratory Data Analysis (EDA)

The dataset was analyzed using:

- Dataset information and statistics
- Histogram visualizations
- Correlation matrix
- Scatter plots
- Feature relationships

Example correlation insights:

- **RM (number of rooms)** has a strong positive correlation with house price.
- **LSTAT (lower status population)** has a strong negative correlation with house price.

---

## 🔄 Data Preprocessing

Several preprocessing steps were applied before training the model.

### Handling Missing Values
Missing values were handled using:

SimpleImputer with median strategy.

### Feature Engineering

A new feature was created:

TAXRM = TAX / RM

This represents the tax per room.

### Feature Scaling

Standardization was applied using:

StandardScaler

This ensures all features are on the same scale.

---

## 🔧 Machine Learning Pipeline

A Scikit-learn pipeline was created to automate preprocessing.

Pipeline Steps:

1. SimpleImputer – Replace missing values with median
2. StandardScaler – Feature scaling

---

## 🤖 Model Selection

Three models were considered:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

After evaluation, **Random Forest Regressor** was selected because it produced the lowest prediction error.

---

## 📈 Model Training

The model was trained using the training dataset and evaluated using cross validation.

Evaluation metric used:

RMSE (Root Mean Squared Error)

Cross-validation results:

Mean RMSE: ~3.36

Standard deviation: ~0.69

---

## 🧪 Model Evaluation

Final evaluation was performed on the test dataset.

Test RMSE:

2.93

Lower RMSE indicates better prediction accuracy.

---

## 💾 Model Saving

The trained model was saved using Joblib.

Example:

Dragon.joblib

This allows the model to be reused later without retraining.

---

## 🔮 Prediction Example

Example predicted house price:

Predicted Value: 22.337

The model takes standardized feature inputs and predicts the estimated house price.

---

## 💡 Applications

This system can be used for:

- Real estate price estimation
- Property investment analysis
- Housing market analysis
- Real estate recommendation systems

---

## 🔮 Future Improvements

Possible improvements include:

- Hyperparameter tuning
- Adding more housing features
- Using Gradient Boosting or XGBoost
- Deploying the model as a web application

---

## 👨‍💻 Author

Farhan Ahmed Mohammad  
AI / Machine Learning Enthusiast
