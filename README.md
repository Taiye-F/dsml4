# Supermarket Sales Prediction

## Project Overview
This project aims to build a machine learning model to forecast **total sales per transaction** for a supermarket. By accurately predicting sales, this tool assists stakeholders in optimizing inventory management, staff scheduling, and overall business strategy.

The project covers the end-to-end data science lifecycle, from exploratory data analysis (EDA) to model deployment readiness.

## Dataset
The dataset used for this analysis is the **Supermarket Sales** dataset, available publicly on Kaggle.
*   **Source:** [Kaggle - Supermarket Sales Dataset](https://www.kaggle.com/datasets/faresashraf1001/supermarket-sales)
*   **Description:** Historical record of sales data in 3 different branches of a supermarket for 3 months.
*   **Key Features:** Branch, City, Customer Type, Gender, Product Line, Unit Price, Quantity, Tax 5%, Date, Time, Payment, COGS (Cost of Goods Sold), Gross Income, Rating.
*   **Target Variable:** `Total` (Transaction Value).

## Objectives
1.  **Analyze Patterns:** Identify trends and correlations within the dataset that influence sales volume.
2.  **Predict Sales:** Develop regression models to forecast the total value of a transaction based on input features.
3.  **Evaluate Performance:** Compare multiple algorithms to select the most accurate model.
4.  **Business Insights:** Provide actionable recommendations to support decision-making in inventory and staffing.

## Tools & Technologies
*   **Language:** Python
*   **Data Manipulation:** Pandas, NumPy
*   **Visualization:** Matplotlib, Seaborn
*   **Machine Learning:** Scikit-Learn (ElasticNet, Random Forest, XGBoost)
*   **Environment:** Jupyter Notebook

## Methodology

### 1. Data Cleaning & Preprocessing
*   Checked for missing values and duplicates.
*   Converted `Date` and `Time` columns to datetime objects.
*   Encoded categorical variables (Branch, City, Gender, Payment, etc.) using One-Hot Encoding/Label Encoding.

### 2. Exploratory Data Analysis (EDA)
*   Analyzed sales distribution across different branches and cities.
*   Investigated the relationship between `Product line` and `Gross income`.
*   Examined peak shopping hours to aid in staffing decisions.
*   Correlation heatmap to identify feature importance.

### 3. Model Building
I implemented and compared the following regression models:
*   **ElasticNet**
*   **Random Forest**
*   **XGBoost Regressor**
