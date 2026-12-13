# Video Game Sales Analysis

## Project Overview

This project analyzes video game sales data to investigate factors that influence global sales performance. The analysis focuses on the relationship between professional critic evaluations and global video game sales using statistical methods and data visualizations.

## Research Question

Is there a relationship between professional critic evaluations (Critic Score) and global video game sales?

## Dataset

Video Game Sales Dataset (as of December 22, 2016)

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook
- GitHub

## Methods

- Data Cleaning
- Missing Value Analysis
- Exploratory Data Analysis (EDA)
- Correlation Analysis
- ANOVA
- Linear Regression
- Data Visualization

## Key Findings

### Critic Score and Global Sales

- Correlation coefficient (r) = 0.245
- R² = 0.0603
- Positive relationship between Critic Score and Global Sales
- Statistically significant relationship (p < 0.05)
- Critic Score explains approximately 6.03% of the variation in Global Sales

Although the relationship is weak, it remains important from a business perspective because even small improvements in sales can translate into millions of dollars in additional revenue, influencing profitability and future investment decisions.

### Genre and Global Sales

- ANOVA F-statistic = 18.75
- p-value = 6.77 × 10⁻³⁸

The results indicate a statistically significant relationship between video game genre and global sales.

## Visualizations

- Correlation Heatmap
- Genre Sales Bar Chart
- Genre Sales Boxplot
- Critic Score vs Global Sales Regression Plot

## Project Structure
The p-value obtained from the regression analysis was less than 0.05. Therefore, the null hypothesis is rejected, and it can be concluded that there is a statistically significant relationship between Critic Score and Global Sales.
## Analyse with "Log Global Sales"
However, the correlation coefficient (r = 0.394) is less than 0.50, indicating that the relationship is weak. While higher critic scores tend to be associated with higher global sales, the strength of the relationship is relatively low.

Furthermore, the R-squared value of 0.1558 indicates that only 15,58% of the variation in Log Global Sales is explained by Critic Score. This suggests that other factors, such as genre, platform, publisher, marketing, and franchise popularity, play a much larger role in determining video game log sales.
CONCLUSION:The regression analysis revealed a statistically significant positive relationship between Critic Score and Log Global Sales. Although the relationship is weak (r = 0.394) and Critic Score explains only 15.58% of the variation in log sales, the effect remains economically meaningful(For example, for a game generating $50 million in log sales, 15% corresponds to $7.5 million, making the effect economically important despite the weak R² value.). In the video game industry, even small percentage increases in log sales can correspond to millions of dollars in additional revenue. Consequently, positive critic evaluations may contribute to higher profitability and influence future business and investment decisions for game publishers and developers.
Eta- Squares()=[SumSquare_betweengroup/SUMSquare_Total]:How much of the variation in video game Log sales is associated with differences between genres?"
If Eta-Squares = 0.0329, Genre explains approximately 3.29%% of the variation in Log Global Sales.

A one-way ANOVA test was conducted to examine whether average log global sales differ across video game genres.
The test produced:
- F-statistic(The F-statistic=[Mean_Square_between_group/Mean_Square_within_group]measures how large the differences between group means are relative to the variation within the groups.) = 51.73
- P-value = 5.65e-113
Since the p-value is less than 0.05, the null hypothesis is rejected. This indicates that there is a statistically significant relationship between genre and log global sales.e observed variation in log-transformed global sales.Although this represents a relatively small effect size, the association may still have economic relevance in a market characterized by substantial sales volumes.Nevertheless, Eta-squared cannot be directly translated into a percentage of revenue or a specific monetary impact. Further analysis is required to quantify the financial differences associated with individual genres.
A one-way ANOVA revealed statistically significant differences in mean log-transformed global sales across video game genres (F = 51.73, p < 0.001).The Eta-squared value of 0.0329 indicates that video game genre accounts for approximately 3.29% of the observed variation in log-transformed global sales.Although this represents a relatively small effect size, differences between genres may still have economic relevance. Further analysis is required to quantify their financial implications.
