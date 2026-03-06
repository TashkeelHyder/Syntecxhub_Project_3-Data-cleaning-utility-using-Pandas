Cricket Test Match Data Cleaning Utility
Project Overview
This project involves a comprehensive data cleaning process for a dataset containing all-time records of Test cricket batting averages. The goal was to transform a "messy" raw dataset into a structured, analysis-ready format suitable for further exploration or dashboarding in tools like Power BI.

Data Cleaning Process
The following steps were performed using Python and the Pandas library:

Handling Missing Values: Identified and removed records with incomplete performance metrics, specifically dropping row 57 (Hon. FS Jackson) due to missing 'Balls Faced' and 'Strike Rate' data.

Duplicate Removal: Detected 4 exact duplicate rows using .duplicated() and removed them to ensure data integrity.

Renaming Columns: Standardized technical abbreviations into descriptive names for better readability:

Mat → Matches

NO → Not_Out

HS → Highest_Inn_Score

BF → Balls_Faced

SR → Batting_Strike_Rate

Feature Engineering:

Split the Span column into start_year and end_year to facilitate career length analysis.

Extracted the Country code from the Player column into a separate field.

String Sanitization: Cleaned the Country column by removing trailing parentheses and standardized the Player name field.

Tools Used
Language: Python

Library: Pandas

Environment: Jupyter Notebook

Files in this Repository
cricket_Test_match_data.ipynb: The Jupyter Notebook containing all cleaning code and logical steps.

cleaned_cricket_data.csv: The final cleaned dataset exported from the notebook.

Cleaning_Log.txt: A brief summary of the specific cleaning actions taken.