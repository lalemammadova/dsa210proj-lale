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

## Next Steps

- Analyze conversation categories.
- Summarize the findings and limitations.
- Review and finalize the project.
