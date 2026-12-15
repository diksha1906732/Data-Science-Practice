# Employee Salary Analysis using Pandas

## Project Overview
This project focuses on analyzing employee data using Python and Pandas. It explores employee salaries, department-wise statistics, experience, performance ratings, and other employee-related information.

The goal is to practice data analysis techniques and extract meaningful insights from employee data.

## Dataset Information

**File:** `employee_data.csv`

The dataset contains the following columns:

| Column | Description |
|---|---|
| Employee_ID | Unique employee ID |
| Name | Employee name |
| Age | Employee age |
| Gender | Employee gender |
| Department | Employee department |
| Experience | Years of work experience |
| Salary | Employee salary |
| Performance_Rating | Employee performance rating |
| Joining_Year | Year of joining |

## Technologies Used
- Python
- Pandas
- Jupyter Notebook

## Project Tasks

### Part A: Data Exploration
- Displayed first and last records.
- Checked dataset shape and column names.
- Examined data types.
- Generated statistical summaries.
- Counted employees department-wise.

### Part B: Data Cleaning
- Checked missing values.
- Identified duplicate records.
- Removed duplicate records.
- Verified data types.

### Part C: Basic Salary Analysis
- Calculated average salary.
- Found maximum and minimum salaries.
- Calculated median salary.
- Calculated total salary expenditure.
- Identified highest- and lowest-paid employees.

### Part D: Conditional Analysis
- Filtered employees by department.
- Identified employees based on salary.
- Filtered employees by age and experience.
- Sorted employees by salary.
- Identified top 3 highest-paid employees.
- Filtered employees by performance rating.

### Part E: Advanced Pandas
- Department-wise employee count.
- Department-wise average salary.
- Maximum and minimum salary by department.
- Total salary expenditure by department.
- Gender-wise average salary.
- Aggregation using `agg()`.
- Department-wise pivot tables.
- Correlation between experience and salary.

### Part F: Final Business Report
Prepared a summary report covering employee statistics, salary distribution, department-wise analysis, and experience-salary relationships.

## Key Pandas Functions Used

- `read_csv()`
- `head()` and `tail()`
- `info()` and `describe()`
- `isnull()` and `duplicated()`
- `drop_duplicates()`
- `groupby()`
- `mean()`, `max()`, `min()`, `sum()`
- `sort_values()`
- `between()`
- `agg()`
- `pivot_table()`
- `corr()`

## Project Structure

```text
Project 3/
│
├── Employee_Salary_Analysis.ipynb
├── employee_data.csv
└── README.md
```

## Learning Outcomes

- Understanding employee datasets.
- Performing data cleaning and preprocessing.
- Applying filtering and sorting techniques.
- Performing group-wise analysis.
- Using aggregation and pivot tables.
- Understanding correlation between numerical variables.
- Generating business insights using Pandas.

## Conclusion

This project provided practical experience in using Pandas for data exploration, cleaning, and analysis. It helped develop a better understanding of how structured employee data can be analyzed to identify salary patterns and department-wise insights.
