# Exploratory Data Analysis (EDA) Project

Statistical and visual exploration of a customer dataset to uncover patterns, trends, and key influencing factors behind purchase behavior.

## Dataset
`clv_data.csv` — customer data with age, income, gender, city, days on platform, and purchases.

## What was done
- Cleaned the data (missing values, invalid ages removed)
- Statistical summary (mean, median, std, percentiles) for all numeric columns
- Correlation analysis to find key influencing factors
- Group-wise comparison by gender and city
- Distribution plots for age, income, days on platform, and purchases

## Key Insights
- Age, income, and days on platform all show near-zero correlation with purchases — none of them meaningfully drive purchase behavior.
- Income is right-skewed: a few high-income customers pull the average above the median, so the median is a more representative "typical" value.
- Gender and city show no meaningful difference in income, purchases, or platform engagement.
- Age distribution has an artificial spike at 30 due to median imputation of missing values — a limitation to keep in mind, not a real pattern.

## Tools
Python, Pandas, Matplotlib, Seaborn
