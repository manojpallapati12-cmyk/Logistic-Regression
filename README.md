# Titanic Survival Prediction Using Machine Learning

## Project Overview
This project uses Machine Learning to predict whether a passenger survived the Titanic disaster based on passenger information such as age, gender, passenger class, and fare.

## Objectives
- Explore and understand the Titanic dataset.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the data.
- Build a Logistic Regression classification model.
- Evaluate model performance using different evaluation metrics.
- Deploy the model using Streamlit.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Streamlit
- Joblib

## Project Workflow

### 1. Data Exploration
- Loaded and explored the Titanic dataset.
- Analyzed data distributions and survival patterns.
- Created visualizations to understand relationships between features.

### 2. Data Preprocessing
- Handled missing values using median and mode imputation.
- Dropped unnecessary columns such as Cabin, Name, Ticket, and PassengerId.
- Applied one-hot encoding to categorical features.

### 3. Model Building
- Used Logistic Regression for binary classification.
- Trained the model using the training dataset.

### 4. Model Evaluation
Evaluated the model using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC score
- ROC Curve

### 5. Feature Interpretation
Analyzed model coefficients to understand feature importance. Sex and passenger class were influential predictors of survival.

## Deployment
The trained model was saved using Joblib and a Streamlit application was prepared for making predictions.

To run the application locally:

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Project Outcome
Developed a Logistic Regression model to predict Titanic passenger survival and prepared a Streamlit application for interactive predictions.

## Author
Manoz Pallapati

## Conclusion
This project demonstrates the end-to-end Machine Learning workflow, including data exploration, preprocessing, model training, evaluation, interpretation, and deployment preparation.
