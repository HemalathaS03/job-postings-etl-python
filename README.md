# Job Postings ETL (Python + pandas)

A small ETL project. It reads LinkedIn job postings, cleans the data-related roles, and saves a checked clean file.

## What this project does
- Extract: reads 123,849 LinkedIn job postings (31 columns)
- Transform: keeps data analyst, business analyst, data scientist and data engineer roles (1,607 postings), keeps the 12 columns needed, checks for duplicates and empty descriptions, cleans text, converts dates, adds a salary flag and a simple role group
- Load: saves `data_roles_clean.csv` and reads it back to check that rows and types match
- Also loaded into a SQLite table (data_roles) and queried with SQL.

## Data source
LinkedIn Job Postings (2023-2024) by Arsh Koneru on Kaggle:
https://www.kaggle.com/datasets/arshkon/linkedin-job-postings

The raw file is not included here because it is very large. To run the notebook, download `postings.csv` from Kaggle and put it next to the notebook. Please check the dataset's license on the Kaggle page.

## Steps and results
- Raw rows: 123,849
- After role filter: 1,607
- Duplicates found (by job_id): 0
- Empty descriptions: 0
- Postings with a salary: 491 (about 31%). Empty salaries are kept empty, not filled with 0.
- Roles: Business Analyst 555, Data Analyst 408, Data Engineer 398, Data Scientist 246
- Final file: 1,607 rows x 15 columns (12 kept columns + has_salary, listed_date, role_category)
- Top locations (excluding the general label 'United States'): New York, NY 55; Chicago, IL 34; Atlanta, GA 34; Boston, MA 30. Ranks 9 and 10 are tied with other locations at 22.


## Files
- `Job-postings-etl.ipynb`: the notebook
- `data_roles_clean.csv`: the clean output

## Limits
- Most postings in this dataset are from the United States, so results are not about Germany.
- Only about 31% of the filtered postings show a salary, so any salary result applies only to postings that show one.
- Location text is messy (state written as full name or code, metro areas listed separately), so location counts are rough.

## What I learned
- Check both rows and columns after saving. My row count was correct, but the column count showed a step had not worked.
- Deciding which rows are needed and which rows aren't depends on the questions we try to bring answers.
- Column names must match exactly (one wrong letter or capital letter causes an error or a silent new column).
- Do not fill empty salaries with 0. It would make medians and averages wrong.




## Next steps
- Clean the location text (split city and state, standardise state names), then rerun the top-10 query. 
- Extract skills from the job descriptions
- Wrap the steps in functions (extract, transform, load)

This is a practice project, not a production pipeline.
