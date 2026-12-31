# DSA210 Project - ChatGPT Usage Analysis

## Project Aim
In this project, I want to analyze my personal ChatGPT usage and understand my usage habits over time.

## Data
I downloaded my conversation history using ChatGPT's data export feature. The dataset contains 771 conversations from 8 JSON files. For privacy reasons, the raw data will not be shared.

## Research Questions
- When do I use ChatGPT the most?
- What do I mainly use ChatGPT for?
- Does my usage increase during exam periods?

## Data Preprocessing
- Loaded and combined 8 JSON files.
- Created a DataFrame with 771 rows and 18 columns.
- Checked for missing values and duplicates.
- Selected 6 relevant columns for further analysis.
## Data Cleaning and Feature Engineering

- Removed one empty conversation.
- Extracted 6,343 user messages from 770 conversations.
- Converted timestamps to Turkey time.
- Created date and time features.
- Checked missing values and message count consistency.

## Exploratory Data Analysis

- Monthly usage
- Hourly usage
- Usage by day of the week
- Message count distribution
- Usage heatmap

## Exam Period Analysis

Average daily usage increased by 59.22% during the November 2026 exam period compared to October 2026.

A one-tailed Welch's t-test resulted in a p-value of 0.0523. The difference was not statistically significant at the 5% significance level.

## Exploratory Data Analysis

- Analyzed ChatGPT usage patterns over time.
- Compared usage during exam and non-exam periods.
- Classified conversations into different topic categories using keywords.
- Compared the average number of user messages across categories.
- Created visualizations and interpreted the results.

## Machine Learning

- Built two linear regression models to predict daily message counts.
- Used exam periods, weekends, and previous day's message count as features.
- Compared both models with a baseline model using MAE, RMSE, and R-squared.

## Preliminary Findings

- Daily message counts tend to be higher during the exam period.
- Academic is the largest identified topic category.
- Academic conversations have the highest average user message count.
- Adding the previous day's message count slightly improved the regression model, but the baseline still performed better.

## Conclusion

This project helped me understand my personal ChatGPT usage habits. Academic conversations had the highest average message count, and daily usage was generally higher during exam periods.

Although the machine learning models did not perform well, the results helped me understand the limitations of predicting daily ChatGPT usage.

## Limitations

- The dataset represents only my personal usage.
- Keyword-based classification may lead to incorrect categories.
- The machine learning dataset was small and had limited features.
- Raw conversation data is not shared for privacy reasons.
