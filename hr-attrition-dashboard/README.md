# HR Attrition Dashboard

A two-page Power BI dashboard that looks at who works at the company and who leaves, using the IBM HR Analytics Employee Attrition sample dataset.

## Employees Overview
![Employees Overview](employees-overview.png)

## Attrition Employees
![Attrition Employees](attrition-employees.png)

## Questions
- How many employees left, and what is the attrition rate?
- Which job roles and tenure groups lose the most people?
- How do income, job satisfaction, overtime and business travel look for those who left?

## Key results
| Metric | Value |
|---|---|
| Total employees | 1,470 |
| Left | 237 |
| Active | 1,233 |
| Attrition rate | 16.12% |

- **Sales Representative** has the highest attrition rate (about 40%, 33 of 83), while **Laboratory Technician** has the most leavers (62).
- Employees in their first year are a clear risk: 59 of the 171 with one year at the company left (about 35%).
- Those who left had a lower average monthly income ($4.8K vs $6.8K).
- Average job satisfaction was lower among leavers (2.47 vs 2.78).
- More than half of leavers (53.6%) worked overtime.

## What the dashboard shows
- Employees by job role, department, gender, marital status, age and years at company
- Attrition by job role, years at company, business travel and overtime
- Average monthly income and job satisfaction, active vs left
- Page navigation buttons

## Tools
Power BI Desktop, DAX

## File
[HR_Attrition_Dashboard.pbix](HR_Attrition_Dashboard.pbix)
