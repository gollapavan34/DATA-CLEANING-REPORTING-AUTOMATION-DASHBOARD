# Data Cleaning & Reporting Automation Dashboard

## Project Overview

This project focuses on automating data cleaning and reporting processes using Power BI and Power Query. The objective is to improve data quality, automate repetitive preprocessing tasks, and create interactive reports for business analysis.

## Objectives

* Clean and preprocess employee data
* Handle inconsistent text values and formatting issues
* Automate data transformation using Power Query
* Generate interactive reports and dashboards
* Analyze employee demographics, salary, experience, and work locations

## Tools & Technologies

* Power BI
* Power Query
* DAX
* Microsoft Excel
* GitHub

## Dataset

The dataset contains employee information including:

* Employee ID
* First Name
* Last Name
* Gender
* Department
* Employee Type
* Work Location
* Salary
* Start Date
* Years of Working
* FTE (Full-Time Equivalent)

## Data Cleaning & Automation

The following automated transformations were performed using Power Query:

* Renamed columns
* Reordered columns
* Changed data types
* Removed unnecessary columns
* Added calculated Age column
* Added Total Years of Working column
* Created conditional columns
* Standardized text values using Text.Trim()
* Automated data transformation workflow

### Sample Power Query Automation Code

```powerquery
Table.TransformColumns(
    #"Added Custom",
    {
        {"Work location", Text.Trim, type text},
        {"Employee type.1", Text.Trim, type text},
        {"Employee type", Text.Trim, type text}
    }
)
```

This automation ensures that leading and trailing spaces are removed from text fields whenever the dataset is refreshed.

## Dashboard Features

### KPI Cards

* Total Employees
* Average Working Experience
* Average Employee Salary

### Visualizations

* Employees by Gender
* Employees by Department
* Employees by Work Location
* Employees by Employment Type

### Interactive Filters

* Department
* Gender
* Employee Type

## Key Insights

* The organization contains 229 employee records.
* Average employee experience is approximately 6.57 years.
* Average employee salary is 73.86K.
* Remote work is the most common work location.
* Full-time employees significantly outnumber part-time employees.
* Employee distribution varies across departments and locations.

## Repository Structure

```text
Data-Cleaning-Reporting-Automation/
│
├── data/
│   └── Staff.xlsx
│
├── dashboard/
│   └── Data_Cleaning_Reporting_Automation.pbix
│
├── images/
│   ├── dashboard_screenshot.png
│   └── power_query_steps.png
│
└── README.md
```



## Conclusion

This project demonstrates how Power Query can be used to automate data cleaning and preprocessing tasks while Power BI provides interactive reporting and business insights. The solution improves reporting efficiency, data quality, and decision-making through automation and visualization.
