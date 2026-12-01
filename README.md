Macroeconomic Equity Analysis

Project Overview

A Python-based equity analysis model that investigates the relationship between macroeconomic conditions and individual stock performance. The model allows users to input any stock ticker and analyse its historical performance against key US economic indicators.

Inputs & Variables

Stock Data: Five years of historical adjusted stock prices using Yahoo Finance.

GDP Growth: Measures overall economic expansion or contraction.

Inflation (CPI): Tracks annual changes in consumer prices.

Interest Rate Changes: Measures monthly movements in Federal Reserve interest rates.

Unemployment Changes: Tracks monthly movements in US unemployment.

Stock Returns: Calculates monthly percentage returns.

Methodology & Outputs

Historical stock price visualisation.

Macroeconomic indicator dashboards.

Correlation matrix to identify relationships between economic indicators and stock returns.

Multiple Linear Regression (OLS) to evaluate macroeconomic sensitivity.

80/20 training and testing split using Linear Regression.

Model evaluation through R², RMSE and Actual vs Predicted returns.

Key Objective

To understand how broader economic conditions influence individual equity performance, identify historical macroeconomic sensitivities and evaluate the explanatory and predictive capabilities of regression analysis.

Limitations

This is an exploratory analytical model, not a standalone investment decision tool. It does not incorporate company fundamentals, intrinsic valuation, industry-specific factors, market sentiment or unexpected events. Historical relationships do not guarantee future performance.


Understanding the Outputs
1. Historical Stock Price: Shows the stock's price movement over five years. Analyse long-term growth, declines and volatility to understand its historical performance.

2. GDP Growth: Measures economic expansion or contraction. Positive growth indicates economic expansion, while negative growth indicates contraction.

3. Inflation: Tracks annual changes in consumer prices. Rising inflation can increase business costs and affect consumer purchasing power.

4. Interest Rate Changes: Shows monthly movements in Federal Reserve interest rates. Increasing rates can raise borrowing costs and put pressure on equity valuations.

5. Unemployment Changes: Tracks monthly movements in unemployment. Increasing unemployment may indicate economic weakness and reduced consumer spending.

6. Macroeconomic Dashboard: Combines all four economic indicators into one visualisation, helping identify broader economic trends and changing conditions.

7. Correlation Matrix: Measures the strength and direction of relationships between macroeconomic variables and stock returns. Values range from -1 to +1. Positive values indicate positive relationships, while negative values indicate inverse relationships. Correlation does not imply causation.

8. Regression Summary: Estimates how macroeconomic variables relate to stock returns.
- Coefficients indicate the direction and magnitude of relationships.
- P-values indicate statistical significance.
- R-squared measures how much historical variation in stock returns is explained by the model.
9. Actual vs Predicted Returns: Compares actual stock returns against model predictions. Closely aligned lines indicate better predictive performance, while larger differences indicate prediction errors.

10. Testing R²: Evaluates the model's explanatory performance on unseen historical observations. Higher values indicate better performance, while negative values indicate performance worse than simply predicting the test-set average.

11. RMSE (Root Mean Squared Error): Measures the magnitude of prediction errors. Lower values indicate smaller errors, expressed in percentage points of stock returns.
Overall Interpretation
Collectively, these outputs help identify how individual stocks historically respond to macroeconomic conditions, which economic variables have stronger relationships with stock performance, and how effectively these variables explain historical returns.

Technologies: Python | Pandas | NumPy | Yahoo Finance | FRED API | Matplotlib | Seaborn | Statsmodels | Scikit-learn
