# DSA210 Project - ChatGPT Usage Analysis

## Project Aim

In this project, I aim to analyze my personal ChatGPT usage and understand my usage habits over time.

## Data

I downloaded my conversation history using ChatGPT's data export feature. The original dataset contains 771 conversations from 8 JSON files. For privacy reasons, the raw data will not be shared.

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

I created visualizations to understand my usage patterns through:

- Monthly usage
- Hourly usage
- Usage by day of the week
- Message count distribution
- Usage heatmap
- Exam and non-exam period comparison
- Usage by topic category
- Average message count by category

## Exam Period Analysis

Average daily usage increased by 59.22% during the November 2026 exam period compared to October 2026.

A one-tailed Welch's t-test resulted in a p-value of 0.0523. Although usage was higher during the exam period, the difference was not statistically significant at the 5% significance level.

## Topic Analysis

Conversations were classified into seven categories using keywords from conversation titles and user messages.

Academic was the largest identified topic category, with 248 conversations. Academic conversations also had the highest average number of user messages, at 14.15 messages per conversation.

However, 37.8% of the conversations remained in the Other category.

## Machine Learning

I built two linear regression models to predict daily message counts using 59 days of usage data.

- Model 1: Exam period and weekend indicators.
- Model 2: Exam period, weekend indicators, and previous day's message count.
- Baseline: Average message count from the training set.

The data was split chronologically into training and testing sets.

### Model Performance

| Model | MAE | RMSE | R-squared |
|---|---:|---:|---:|
| Baseline | 19.730 | 24.114 | -0.029 |
| Linear Regression 1 | 29.033 | 34.094 | -1.056 |
| Linear Regression 2 | 28.614 | 33.136 | -0.942 |

Adding the previous day's message count slightly improved the regression results. However, neither regression model performed better than the baseline.

## Key Findings

- Daily ChatGPT usage was generally higher during the exam period.
- Academic was the largest identified topic category.
- Academic conversations had the highest average number of user messages.
- The increase in usage during the exam period was not statistically significant at the 5% level.
- The available features were not sufficient for accurate daily message count predictions.

## Conclusion

This project helped me understand how my ChatGPT usage changes depending on my academic schedule and daily needs.

Although the machine learning models did not perform well, the results helped me understand the challenges and limitations of predicting personal usage patterns.

## Limitations

- The dataset represents only my personal ChatGPT usage.
- Keyword-based classification may lead to incorrect categories.
- 37.8% of conversations remained uncategorized.
- The machine learning dataset was small and had limited features.
- The test set included only exam-period days.
- Raw conversation data is not shared for privacy reasons.

## Tools and Libraries

- Python
- Pandas
- Matplotlib
- SciPy
- Scikit-learn
- Google Colab
- GitHub
