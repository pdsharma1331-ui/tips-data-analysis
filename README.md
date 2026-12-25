# Restaurant Tips Analysis
Exploratory data analysis of a restaurant tips dataset using pandas and seaborn.
## Dataset
244 bills with 7 columns (total bill, tip, sex of bill payer, smoker, day, time, party size). There were no missing values.
## Questions
1. Do male or female bill payers tip more?
2. On which day are tips highest?
3. Who pays more bills, males or females?
## Method
Tip %= tip/ total bill*100, so that big and small bills can be compared fairly.
## Findings
-Bills paid by males: 157, by females: 87
-Average tip %: female 3.09, male 2.83
-Busiest day: Saturday(87 bills).
Quietest day: Friday (19 bills)
-Highest average tip %: 16.99 on Friday, but only few bills, so it is not reliable.

## Tools
Python, pandas, seaborn, matplotlib, Google Colab

## Notebook
See 'tips_analysis.ipynb'
