# Orion Data Systems: Global Workforce & Compensation Analysis
![Header Image](Header.png)

 ## Executive Summary
 ​This project involved a comprehensive analysis of the workforce at Orion Data Systems, a multinational consulting firm. By querying the company's HR database, I extracted key insights regarding employee distribution, salary structures, and regional operational footprints. The analysis identifies high-performing departments, salary disparities, and potential "workforce gaps" where certain job roles remain unfilled, providing a data-driven foundation for HR strategic planning.
 
 ## Business Context
Orion Data Systems, headquartered in San Francisco, operates across Europe, Asia, and the Americas. As the company scales, the HR & Strategy team requires a clear understanding of their human capital. This project serves to transform raw database records into actionable insights to help leadership optimize hiring, manage payroll costs, and ensure equitable compensation across different job functions and countries.

## OBJECTIVES
​The primary goals of this analysis were to:
- Determine employee headcount and distribution across departments.
- Analyze salary benchmarks to identify high and low-paying departments.
- Categorize the workforce into salary bands (Low, Medium, High) for budget forecasting.
- Map the organizational footprint by counting departments per country.
- Identify "Workforce Gaps"—job titles currently registered in the system with no active employees

## Data Overview
​The analysis was performed on the capstone schema using four primary tables:
- employees: Contains granular data including IDs, names, salaries, and department/country links.
- departments: Lists organizational units and their locations.
- jobs: Defines professional roles and their associated salary ranges.
- countries: Maps regional data and operational locations

## KEY Findings
Departmental Dominance: Identified the specific departments carrying the highest headcount, which are critical for resource allocation.
​Salary Stratification: The majority of the workforce falls into the "Medium" salary band ($5,000 – $10,000), while specific niche roles significantly exceed the company-wide average.
​Operational Density: Analysis revealed which countries host the most departments, highlighting Orion's primary regional hubs.
​Hiring Opportunities: Several job titles listed in the jobs table have zero employees, indicating either new roles yet to be filled or legacy titles that may need retirement.

## MAPS AND VISUALS
![Treemap image](Treemap.png)

![headcount image](headcount.png)

## Detailed Findings & Analysis
- I. Workforce Distribution
​Using COUNT and GROUP BY operations, I identified the headcount per department. This allows leadership to see which sectors of the business are the most labor-intensive.
- II. Salary Benchmarking
​By calculating the Average Salary per Department, I identified the highest and lowest paying sectors. Furthermore, I utilized Common Table Expressions (CTEs) and HAVING clauses to isolate job titles where the average salary exceeds $12,000, pinpointing the firm's most expensive talent assets.
- III. Compensation Segmentation
​I applied CASE logic to classify employees into three distinct bands:
​Low: Below $5,000
​Medium: $5,000 - $10,000
​High: Above $10,000
This segmentation is vital for understanding the firm's middle-management density versus entry-level roles.
- IV. Regional Footprint
​Through LEFT JOIN operations between countries and departments, the report highlights the geographical distribution of Orion’s infrastructure.
- V. Workforce Gap Analysis
​By performing a LEFT JOIN between the jobs and employees tables and filtering for NULL employee IDs, I identified roles that are currently vacant. This is a primary indicator for the recruitment team to initiate hiring or for HR to audit the job registry.

## Tools Used
​Database Management System: MySQL
​Interface: MySQL Workbench, Microsft Excel
​SQL Techniques:
​Data Aggregation: SUM, COUNT, AVG
​Relational Joins: INNER JOIN, LEFT JOIN
​Advanced Filtering: WHERE, HAVING, IS NULL
​Logic & Transformation: CASE statements, CTEs (Common Table Expressions)
​Data Organization: GROUP BY, ORDER BY, LIMIT

## Conclusion
​The Orion Data Systems Workforce Analytics project successfully translated complex relational data into a clear organizational roadmap. The findings suggest that while the company has a strong global presence, there are significant opportunities to streamline the "Workforce Gaps" identified. By aligning salary bands with departmental headcounts, Orion is now better positioned to manage its global payroll and plan for future expansions effectively.









