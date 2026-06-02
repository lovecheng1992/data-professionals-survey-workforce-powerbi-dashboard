# Data Professional Survey Analysis: Power BI Workforce Dashboard

## Executive Summary

This project uses Power BI to analyze survey data from data professionals. The goal is to understand salary patterns, job roles, programming language preferences, work-life balance, salary satisfaction, and the difficulty of entering the data field.

The raw survey data contained messy text responses, inconsistent “Other” answers, and salary ranges stored as text. I used Power Query to clean the data, transform salary ranges into numeric average salary values, and prepare the dataset for dashboard reporting.

The final dashboard shows that Data Scientists had the highest average salary among surveyed job titles, Python was the most popular programming language, and respondents were generally more satisfied with work-life balance than salary.

This project demonstrates a full Power BI workflow from data cleaning and transformation to interactive dashboard design and business-focused insight generation.

## Business Problem

Survey data can provide useful career and workforce insights, but raw survey responses are often difficult to analyze directly. Messy text fields, salary ranges, and inconsistent answer formats make it hard to identify clear patterns.

For students, career changers, recruiters, and business stakeholders, understanding data professional trends can provide useful insight into salary expectations, popular technical skills, job roles, and career-entry challenges.

This project focuses on answering the following business questions:

- Which data job titles have the highest average salary?
- Which programming languages are most popular among data professionals?
- Which countries are most represented in the survey?
- How satisfied are data professionals with salary and work-life balance?
- How difficult do respondents feel it is to enter the data field?

## Tools Used

- Power BI
- Power Query
- DAX

## Dataset

This project uses a publicly available survey dataset about data professionals. The dataset includes responses on job title, salary range, favorite programming language, country, work-life balance, salary satisfaction, and difficulty entering the data field.

The raw dataset is not included in this repository. This project focuses on the Power BI workflow, including data cleaning, transformation, dashboard design, and insight generation.

## Project Files

| File | Description |
|---|---|
| `data_professional_survey_dashboard.pbix` | Power BI dashboard file |
| `README.md` | Project overview, methodology, insights, and recommendations |
| `screenshots/` | Dashboard screenshot |

## Methodology

### 1. Data Import

The raw survey dataset was imported into Power BI. Instead of loading the data directly, I selected **Transform Data** to open Power Query Editor and clean the dataset before building the dashboard.

### 2. Data Cleaning and Transformation

The raw data was cleaned and prepared in Power Query before dashboard development. The cleaning process included:

- Removed unnecessary columns that were not needed for the final dashboard.
- Cleaned messy job title values caused by “Other” responses.
- Cleaned favorite programming language responses by removing extra custom text.
- Split columns by delimiter to keep the main answer and remove unnecessary details.
- Cleaned country and industry fields to reduce inconsistent text values.
- Duplicated the salary column for transformation.
- Split salary ranges into separate numeric values.
- Removed text characters such as `k`, `-`, and `+` from salary values.
- Replaced open-ended salary values with a numeric estimate.
- Converted salary fields from text into whole numbers.
- Created a custom column to calculate average salary from salary ranges.
- Changed data types to support proper analysis and visualization.

### 3. Dashboard Development

After cleaning the data, I built an interactive Power BI dashboard to summarize the survey results. The dashboard includes:

- KPI cards showing total survey takers and average respondent age.
- A bar chart showing average salary by job title.
- A column chart showing favorite programming languages.
- A treemap showing countries of survey takers.
- Gauge charts showing happiness with work-life balance and salary.
- A donut chart showing perceived difficulty of breaking into the data field.

### 4. Dashboard Design

The dashboard was formatted to improve readability and user experience. The design process included:

- Renamed chart titles and axis labels to make them clearer.
- Adjusted colors to make categories easier to understand.
- Applied a consistent visual theme instead of using the default Power BI layout.
- Resized and organized visuals to create a clean dashboard structure.
- Used the country treemap as an interactive filter so users can explore results by location.

## Power BI Skills Demonstrated

This project demonstrates the following Power BI and data analytics skills:

- Data cleaning with Power Query
- Removing unnecessary columns
- Splitting columns by delimiter
- Replacing values
- Data type conversion
- Custom column creation
- Transforming text salary ranges into numeric values
- KPI dashboard design
- Bar chart, column chart, treemap, gauge chart, and donut chart creation
- Interactive visual filtering
- Dashboard formatting and layout design
- Business-focused data storytelling

## Dashboard Screenshot

### Data Professional Survey Breakdown

![Data Professional Survey Dashboard](screenshots/data_professional_survey_dashboard.png)

## Key Findings

- The survey included 630 respondents, with an average age of 29.87.
- Data Scientists had the highest average salary among the surveyed job titles.
- Data Engineers and Data Architects also showed relatively high average salary levels.
- Python was the most popular programming language among respondents.
- The United States and India were major country groups represented in the survey.
- Respondents reported an average work-life balance happiness score of 5.74 out of 10.
- Respondents reported a lower average salary happiness score of 4.27 out of 10.
- The results suggest that respondents were generally more satisfied with work-life balance than salary.
- Many respondents felt that breaking into the data field was challenging.

## Business Recommendations

Based on the dashboard, students, career changers, and business stakeholders could use this analysis to:

- Focus on Python as an important programming language for data-related roles.
- Compare salary expectations across different data job titles.
- Understand that technical skills alone may not fully explain career satisfaction.
- Pay attention to salary satisfaction, as it appears lower than work-life balance satisfaction.
- Support new data professionals with clearer learning paths, mentoring, and entry-level opportunities.
- Use country-level filtering to compare survey trends across different regions.

## Limitations

This project is based only on the available survey dataset, so the results may not represent the full global data professional population.

Some survey responses contained messy or customized text, especially in “Other” answer options. Although the data was cleaned in Power Query, some categories may still be broad or simplified.

The salary values were originally provided as ranges, so the average salary field was created using estimated midpoint values. Therefore, the salary analysis should be interpreted as an approximate comparison rather than exact salary reporting.

## Next Steps

If I had more time, I would improve this project by:

- Adding more detailed country-level analysis.
- Creating separate dashboard pages for salary, skills, and career satisfaction.
- Adding slicers for job title, country, industry, and experience level.
- Comparing salary satisfaction with actual salary levels.
- Analyzing whether programming language preference differs by job title.
- Adding more advanced DAX measures for deeper analysis.

## What I Learned

Through this project, I practiced the full Power BI workflow from raw survey data to an interactive dashboard. I learned how to clean messy survey responses, transform salary ranges into usable numeric values, and design visuals that communicate data professional trends clearly.

This project also helped me practice turning technical dashboard work into business-focused insights, which is important for data analyst roles.