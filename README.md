# Assignment-1: Comprehensive Study of Linear Regression Models

## Project Title
House Price Prediction using Linear Regression Models

## Objective
The objective of this project is to implement, analyze, and compare various
Linear Regression models to predict house prices based on multiple features.
The study includes Simple Linear Regression, Multiple Linear Regression,
Polynomial Regression, and Regularization techniques such as Ridge and Lasso.

## Dataset Description
The project uses a real-world housing dataset containing multiple input features
such as median income, house age, population, and number of rooms.
The target variable is the median house price, which is a continuous value.

Dataset Source:
- California Housing Dataset (Scikit-learn)

## Tools & Technologies Used
- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

##  Methodology
The project follows an end-to-end machine learning workflow:

1. Exploratory Data Analysis (EDA)
   - Dataset loading and inspection
   - Summary statistics
   - Missing value analysis
   - Correlation heatmap and data visualization

2. Simple Linear Regression
   - Built a regression model using a single feature
   - Plotted regression line
   - Evaluated using MSE and R² score

3. Multiple Linear Regression
   - Used multiple input features
   - Evaluated model performance using MSE, RMSE, and R² score

4. Polynomial Regression
   - Applied polynomial features to capture non-linear relationships
   - Compared performance with linear regression

5. Regularization Techniques
   - Ridge Regression to reduce overfitting
   - Lasso Regression for feature selection
   - Compared model coefficients

6. Model Diagnostics
   - Residual vs predicted value plot
   - Validation of regression assumptions

## Evaluation Metrics
The models were evaluated using the following metrics:
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Results & Observations
- Polynomial Regression captured non-linear patterns better than simple linear regression.
- Ridge Regression helped reduce overfitting by shrinking coefficients.
- Lasso Regression performed feature selection by forcing some coefficients to zero.
- Residual plots indicated an acceptable model fit.

## Conclusion
This project provided a comprehensive understanding of linear regression models,
their evaluation, and diagnostics. Regularization techniques improved model
generalization, making them suitable for real-world prediction tasks.

## Repository Structure
- `Linear_Regression_Assignment.ipynb` – Complete notebook
- `dataset.csv` – Dataset used for training and testing
- `README.md` – Project documentation

## Author
Name: <PAWAN KUMAR PATEL>  
Course: B.Tech (CSE-AI) 
University: CSJMU, Kanpur
