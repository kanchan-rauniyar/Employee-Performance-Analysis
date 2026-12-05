# Employee Performance & Salary Analytics

## Project Overview

Employee Performance & Salary Analytics is a Python-based data analysis project that explores employee salaries, performance, work experience, and department-wise statistics.

The project uses a synthetically generated dataset of 200 employees to identify patterns, analyze relationships, compare departments, and generate meaningful business insights.

## Dataset Description

- Total Records: 200 employees
- Total Features: 7
- Departments: IT, HR, Sales, Finance, Marketing
- Missing Values: 0
- Duplicate Records: 0

### Dataset Features

| Column | Description |
|---|---|
| Employee_ID | Unique employee identification |
| Department | Employee department |
| Age | Employee age |
| Salary | Employee salary |
| Experience | Years of work experience |
| Performance | Employee performance score |
| Joining_Date | Employee joining date |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Objectives

- Perform data quality checks.
- Analyze employee salaries and performance.
- Compare departments using statistical measures.
- Identify high-performing employees.
- Study salary and experience relationships.
- Detect salary outliers using the IQR method.
- Create meaningful data visualizations.
- Optimize DataFrame memory usage.
- Compare Python loops with Pandas vectorization.
- Generate business insights.

## Key Analysis and Findings

- Finance has the highest average salary (92,141.33).
- Finance has the highest average performance (79.76).
- A total of 46 employees have performance scores of 90 or above.
- Experience and salary have a strong positive correlation (0.978).
- No salary outliers were detected using the IQR method.
- Memory optimization reduced DataFrame memory usage by approximately 77.94%.
- Pandas vectorization was approximately 1.50 times faster than a Python loop in the performance test.

## Data Visualization

The project includes:

- Department-wise average salary and performance charts.
- High-performing employee distribution.
- Salary vs. experience scatter plot.
- Salary distribution histogram.
- Performance distribution histogram.
- Correlation heatmap.
- Department-wise salary and experience boxplots.
- Department performance ranking chart.

## Advanced Concepts

- DataFrame memory optimization using `downcast()`.
- Categorical data type conversion.
- Execution-time comparison using `timeit`.
- Pandas vectorization.
- Correlation analysis.
- IQR-based outlier detection.

## Project Structure

```text
Employee_Performance_Salary_Analytics/
│
├── employee_performance_salary_analytics.ipynb
├── README.md
└── .gitignore
```

## Conclusion

This project demonstrates how Python and its data analysis libraries can be used to explore employee data, discover patterns, compare departments, optimize performance, and generate meaningful business insights.

**Note:** This project uses a synthetically generated dataset for educational and demonstration purposes.