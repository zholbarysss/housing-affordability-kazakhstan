# Housing Affordability in Kazakhstan (2011–2025)

## Project Overview

This project investigates housing affordability in Kazakhstan
from 2011 to 2025 by analyzing housing prices, regional salaries,
and inflation.

The main objective is to determine whether housing has become
more affordable over time and identify differences between cities.

Course: CSS 330 — Data Wrangling and Visualization

## Research Questions

- How have housing prices changed between 2011 and 2025?
- Have salaries increased faster than housing prices?
- How does inflation affect purchasing power?
- Which cities have the highest and lowest housing affordability?
- How does affordability differ between new and resale housing?
- How might housing affordability change by 2030?

## Target Audience

- Potential homebuyers
- Economic researchers
- Government policymakers
- Real estate analysts

## Data Sources

The project combines three datasets:

- Housing prices by city, year, and housing type
- Average monthly salaries by region and year
- Annual inflation rates in Kazakhstan

The final dataset contains 508 records covering 20 cities
between 2011 and 2025.

Original source URLs and licenses: to be documented.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Tableau Public
- GitHub

## Data Cleaning and Preprocessing

The following operations were performed:

- Cleaning raw Excel and CSV datasets
- Handling missing values
- Checking duplicate records
- Standardizing column names
- Converting data types
- Mapping cities to corresponding regions
- Merging datasets
- Creating calculated variables
- Adjusting salaries and housing prices for inflation
- Exporting the final dataset

## Methodology

Housing affordability was calculated using a standard
60-square-meter apartment.

Annual Salary = Monthly Salary × 12

Apartment Price = Price per Square Meter × 60

Years to Buy = Apartment Price / Annual Salary

A lower Years to Buy value indicates higher housing affordability.

The indicator assumes that a person saves 100% of their
gross annual salary.

## Statistical Analysis

The project includes:

- Descriptive statistics
- Correlation analysis
- Group-by analysis
- Pivot table analysis
- Historical trend analysis
- Regional comparison
- Inflation-adjusted analysis

## Key Findings

| Indicator | Result |
|---|---:|
| Total records | 508 |
| Cities analyzed | 20 |
| Analysis period | 2011–2025 |
| Nominal salary growth | 374.41% |
| Nominal housing price growth | 249.52% |
| Real salary growth | 47.89% |
| Real housing price growth | 8.96% |
| Housing price and salary correlation | 0.84 |
| Salary and Years to Buy correlation | -0.57 |

Based on historical averages, Zhezkazgan had the highest
housing affordability, while Shymkent had the lowest
among the analyzed cities.

## Advanced Analysis and Forecasting

Three forecasting models were developed and evaluated:

- Baseline Model
- Linear Regression
- Polynomial Regression

Training period: 2011–2022

Testing period: 2023–2025

### Model Comparison

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Baseline | 1.000 | 1.019 | -25.347 |
| Linear Regression | 0.465 | 0.485 | -4.960 |
| Polynomial Regression | 0.462 | 0.482 | -4.899 |

Polynomial Regression achieved the lowest MAE and RMSE
among the evaluated models.

### Forecast Results

| Year | Predicted Years to Buy |
|---|---:|
| 2026 | 5.04 |
| 2027 | 4.82 |
| 2028 | 4.60 |
| 2029 | 4.38 |
| 2030 | 4.16 |

The forecast suggests a potential improvement in housing
affordability if historical trends continue.

However, negative R² values indicate limited predictive
performance. These forecasts should be interpreted with caution.

## Interactive Tableau Dashboard

The dashboard presents:

- Housing Price Trend
- Monthly Salary Trend
- Housing Affordability Trend
- Housing Affordability by City
- Inflation Trend
- Nominal vs Real Salary
- Nominal vs Real Housing Price

[Open Interactive Tableau Dashboard](https://public.tableau.com/app/profile/yerali.aitkazy/viz/HousingAffordabilityinKazakhstan20112025/HousingAffordabilityDashboard)

## Project Structure

| File | Description |
|---|---|
| analysis.ipynb | Complete Python analysis |
| housing_prices.xlsx | Raw housing price data |
| salaries.xlsx | Raw salary data |
| inflation.csv | Inflation data |
| housing_affordability.csv | Processed dataset |
| housing_affordability_final.csv | Final dataset |
| housing_affordability_forecast.csv | Forecast results |
| model_comparison.csv | Model evaluation results |
| README.md | Project documentation |

## Installation and Usage

1. Clone or download this repository.
2. Install the required Python libraries:

    pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter

3. Open analysis.ipynb in Jupyter Notebook or VS Code.
4. Run all cells from top to bottom.
5. Explore the results and interactive Tableau dashboard.

## Limitations

- The forecasting dataset contains only 15 annual observations.
- The testing dataset contains only three observations.
- Regional average salaries may not represent individual incomes.
- Historical data coverage differs between cities.
- Housing affordability assumes that 100% of gross salary is saved.
- Living expenses, taxes, and mortgage interest are not included.
- Future economic crises and government policies are not modeled.
- All forecasting models produced negative R² values.

## Recommendations

- Monitor salary growth and housing prices together.
- Consider inflation when evaluating purchasing power.
- Identify regions with low housing affordability.
- Include mortgage rates and household expenses in future studies.
- Collect more historical data to improve forecasting reliability.

## Conclusion

The analysis suggests that housing affordability generally
improved among the analyzed cities between 2011 and 2025.

Salaries increased faster than housing prices, even after
adjusting for inflation. However, significant differences
remain between cities and housing types.

This project demonstrates how data wrangling, statistical
analysis, visualization, and machine learning can be combined
to investigate a real-world economic problem.



## Interactive Tableau Dashboard

[View the Interactive Dashboard](https://public.tableau.com/app/profile/yerali.aitkazy/viz/HousingAffordabilityinKazakhstan20112025_/HousingAffordabilityDashboard)
