# House Price Prediction

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit--Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Charts-4C72B0?style=for-the-badge)

## Project Overview

House Price Prediction is a Data Analytics and Machine Learning project focused on predicting residential property prices using structured housing data. The project applies regression modeling, exploratory data analysis, and feature interpretation to understand which property characteristics have the strongest influence on house prices.

The goal is not only to build a predictive model, but also to translate the results into practical business insights that could support real estate pricing decisions, property valuation, and investment analysis.

## Executive Summary

This project analyzes a housing dataset containing 545 property records and 13 total columns, including the target variable. Two regression models were trained and compared: Linear Regression and Random Forest Regressor. Based on the evaluation metrics, Linear Regression performed better on the test data, achieving a higher R2 score and lower error values than Random Forest.

The analysis shows that property area is the most important driver of price, followed by bathrooms, air conditioning, parking availability, and number of stories. The price distribution is right-skewed, meaning most houses are concentrated in the lower-to-mid price range, while a smaller number of expensive properties pull the distribution upward.

## Business Problem

Accurately estimating house prices is important for buyers, sellers, real estate agents, and property investors. Pricing a property too high can reduce buyer interest, while pricing it too low can lead to lost revenue.

This project addresses the following business question:

> Can we use property characteristics to predict house prices and identify the factors that most influence pricing decisions?

By answering this question, the project helps convert raw housing data into useful pricing intelligence.

## Dataset Information

| Item | Description |
| --- | --- |
| Dataset | `Housing.csv` |
| Total Records | 545 |
| Number of Columns | 13 total columns |
| Predictor Features | 12 property-related features |
| Target Variable | House Price |
| Problem Type | Supervised Regression |

The dataset includes information such as property area, number of bedrooms, bathrooms, stories, parking availability, furnishing status, air conditioning, basement availability, and other house-related attributes.

## Project Workflow

The project followed a complete analytics and machine learning workflow:

1. Loaded and inspected the housing dataset.
2. Checked dataset shape, columns, data types, and missing values.
3. Performed exploratory data analysis to understand price patterns.
4. Encoded categorical variables for machine learning.
5. Split the data into training and testing sets.
6. Built Linear Regression and Random Forest Regressor models.
7. Evaluated both models using MAE, RMSE, and R2 score.
8. Interpreted model results and identified key price drivers.
9. Prepared charts and a summary report for communication.

## Exploratory Data Analysis

The exploratory analysis focused on understanding the distribution of house prices and the relationship between price and property features.

Key EDA observations:

- House prices show a right-skewed distribution.
- Larger properties generally have higher prices.
- Bathrooms have a strong positive relationship with price.
- Air conditioning, parking, and stories contribute positively to property value.
- Some features have a smaller effect once major drivers such as area and bathrooms are considered.

### Price Distribution

![Price Distribution](charts/price_distribution.png)

### Correlation Heatmap

![Correlation Heatmap](charts/correlation_heatmap.png)

### Actual vs Predicted Prices

![Actual vs Predicted](charts/actual_vs_predicted.png)

### Feature Importance

![Feature Importance](charts/feature_importance.png)

## Data Preprocessing

The dataset contained both numerical and categorical features. Before model training, the data was prepared using the following steps:

- Verified the dataset structure and column types.
- Checked for missing values and duplicate records.
- Converted categorical variables into numerical format using one-hot encoding.
- Separated the target variable, `price`, from the feature set.
- Split the dataset into training and testing subsets using an 80/20 split.

Train-test split details:

| Setting | Value |
| --- | --- |
| Training Data | 80% |
| Testing Data | 20% |
| Random State | 42 |

## Model Building

Two regression models were used in this project.

### Linear Regression

Linear Regression was used as the baseline model. It is easy to interpret and useful for understanding how changes in property features relate to changes in price.

### Random Forest Regressor

Random Forest Regressor was used as an ensemble model to capture more complex relationships between features and house prices. It can model non-linear patterns and interactions between variables.

## Model Evaluation

The models were evaluated using three common regression metrics:

- **MAE:** Average absolute difference between actual and predicted prices.
- **RMSE:** Penalizes larger prediction errors more heavily.
- **R2 Score:** Measures how much variation in house prices is explained by the model.

## Results at a Glance

| Model | MAE | RMSE | R2 Score |
| --- | ---: | ---: | ---: |
| Linear Regression | ₹970,043 | ₹1,324,507 | 0.6529 |
| Random Forest Regressor | ₹1,021,546 | ₹1,400,566 | 0.6119 |

Linear Regression performed better on the test set, with lower MAE and RMSE values and a higher R2 score. This suggests that the relationship between the available features and house price is captured reasonably well by a linear model for this dataset.

## Key Insights

- Property area is the strongest predictor of house price.
- Bathrooms have a significant positive impact on property value.
- Air conditioning increases the attractiveness and expected value of a property.
- Parking availability contributes positively to price.
- Houses with more stories tend to have higher prices.
- Bedroom count has a relatively smaller impact after accounting for area and bathrooms.
- The right-skewed price distribution indicates the presence of higher-priced properties that are less common but influential.

## Business Recommendations

- Real estate teams should prioritize property area when estimating base price.
- Bathrooms should be treated as a high-value feature during pricing and marketing.
- Properties with air conditioning and parking can be positioned as more attractive listings.
- For investment decisions, larger homes with strong amenity profiles may offer better pricing potential.
- Since high-end properties behave differently from the rest of the market, premium homes may benefit from separate pricing analysis or advanced modeling.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
House_Price_Prediction/
├── Housing.csv
├── analysis.ipynb
├── summary.pdf
├── README.md
├── requirements.txt
└── charts/
    ├── price_distribution.png
    ├── correlation_heatmap.png
    ├── actual_vs_predicted.png
    ├── feature_importance.png
    ├── residual_analysis.png
    └── price_vs_area_by_ac.png
```

## How to Run the Project

1. Clone or download the project folder.

```bash
git clone <repository-url>
cd House_Price_Prediction
```

2. Install the required Python libraries.

```bash
pip install -r requirements.txt
```

3. Open the notebook.

```bash
jupyter notebook analysis.ipynb
```

4. Run the notebook cells from top to bottom.

The notebook will load the dataset, perform analysis, train the models, evaluate performance, and generate the project charts.

## Future Improvements

- Test additional models such as XGBoost, Gradient Boosting, or Ridge and Lasso Regression.
- Apply feature scaling and compare its effect on linear model performance.
- Tune Random Forest hyperparameters to improve model accuracy.
- Use cross-validation for more stable performance estimates.
- Build a simple dashboard to present price trends and model predictions interactively.
- Add a prediction interface where users can enter property details and receive an estimated price.

## Conclusion

This project demonstrates a complete data analytics and machine learning workflow for house price prediction. The analysis shows that property area, bathrooms, air conditioning, parking, and stories are important pricing factors. Among the two models tested, Linear Regression delivered the stronger performance on the test data.

The project is suitable for showcasing practical skills in data cleaning, exploratory analysis, regression modeling, model evaluation, visualization, and business communication.
