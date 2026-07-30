# ApexBank-HR-Analysis

A full end-to-end HR data cleaning and analysis project built in Microsoft Power BI, using a fictional Nigerian bank's employee dataset of 2,080 records. This project covers everything from messy raw data to a clean, insight-driven dashboard.

This was not a straightforward analysis project. The dataset came in dirty — and I mean genuinely, seriously dirty. Employee statuses written six different ways. Departments with 36 spelling variations. Salaries that were negative. Performance ratings of 0 and 7 on a scale of 1 to 5. Before a single chart could be built, the data had to be fixed.

So that's what this project is really about: what it looks like to work with real-world messy data, clean it properly, and turn it into something that actually tells a story.

## Cleaning was done in Microsoft Excel using:

Find & Replace (with "Match entire cell" to avoid partial replacements)
IF, ABS, IFERROR, SUBSTITUTE formulas in helper columns
Manual lookup tables for department name standardization
Duplicate removal via the Data tab

## Key Findings

1. Operations is the biggest retention problem With a 19% attrition rate and the lowest average salary in the bank (₦959,840), Operations is losing staff at nearly double the rate of the IT department. The correlation between compensation and exits here is hard to ignore.

2. The HR department can't retain its own people Human Resources — the team responsible for employee well-being and engagement across the entire bank — has the third-highest attrition rate at 16.8%. That's not a coincidence, and it's not a small problem.

3. 164 employees are paid outside their approved salary band Mid-Level has the most violations (66 employees). This is both a fairness issue and a compliance risk for a regulated financial institution.

4. The performance rating system isn't working Every department scores between 2.95 and 3.06 out of 5. That level of uniformity across eight different departments and 1,764 employees doesn't reflect reality — it reflects a rating process that managers aren't taking seriously.

5. IT is quietly doing everything right Lowest attrition (11.2%), above-average tenure, solid salary — and nobody seems to be studying why. Whatever IT is doing differently, other departments should be paying attention.

## What I Learned from This Project

This project taught me that data cleaning is not a preliminary step — it is the work. Half the time I spent on this was fixing things before I could even think about analysis. And that's realistic. That's what actual data looks like when it comes from a system with no enforced standards.

A few specific things I picked up along the way:

-**UPPER()** in DAX is your best friend when your source data has inconsistent casing and you can't go back to fix it at the source
-**AVERAGEX** with **FILTER** is cleaner than AVERAGE when you need to exclude specific values (like nulls, zeros, or out-of-range entries) without creating a separate filtered table
-Power Query's Capitalize Each Word function solved my Employee_Status inconsistency problem in about ten seconds — something that would have taken a dozen Find & Replace rounds in Excel
-The Enter Data button in Power BI is underrated for building small reference tables like the data quality summary without writing any M code


## How to Use This Project
- Download the .pbix file
- Open it in Power BI Desktop (free to download from Microsoft)
- If the data connection breaks, go to Home → Transform Data → Data Source Settings and point it to the cleaned Excel file
- All visuals will refresh automatically
