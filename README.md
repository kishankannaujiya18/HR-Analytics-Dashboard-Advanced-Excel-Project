# HR-Analytics-Dashboard-Advanced-Excel-Project
Advanced HR Analytics Dashboard using Microsoft Excel | 100 Employee Records | Pivot Tables | VLOOKUP | XLOOKUP | Interactive Dashboard
# HR Analytics Dashboard – Advanced Excel Project

## Project Overview

The **HR Analytics Dashboard** is an advanced Microsoft Excel data analytics project designed to analyze employee information, salary distribution, departmental performance, experience levels, and promotion eligibility.

The project transforms raw employee data into meaningful business insights using advanced Excel formulas, Pivot Tables, Pivot Charts, interactive slicers, and dashboard visualizations.

The main objective is to help HR teams understand workforce distribution, salary trends, employee performance, and promotion-related information through an interactive dashboard.

---

## Project Objectives

- Analyze employee distribution across different departments.
- Calculate and evaluate average employee salaries.
- Analyze employee performance scores.
- Classify employees based on experience levels.
- Calculate salary increments, bonuses, and taxes.
- Evaluate employee promotion eligibility.
- Build an interactive HR Analytics Dashboard.
- Convert raw HR data into actionable insights.

---

##  Dataset Information

| Metric | Details |
|---|---:|
| Total Employee Records | 100 |
| Total Departments | 5 |
| Employee Data Fields | 25 |
| Total Worksheets | 11 |
| Charts in Final Dashboard | 8 |

### Departments Covered

1. Finance
2. HR
3. IT
4. Operations
5. Sales

### Important Dataset Columns

- Employee_ID
- Employee_Name
- Department
- Job_Role
- Salary
- Experience_Years
- Performance_Score
- Joining_Date
- Annual_Salary
- Salary_Bonus
- Performance_Status
- Experience_Level
- Salary_Category
- Promotion_Eligible
- Promotion_Status
- Salary_Grade

---

## Key Performance Indicators (KPIs)

The dashboard displays the following major HR metrics:

| KPI | Result |
|---|---:|
| Total Employees | 100 |
| Average Salary | $68,730 |
| Average Performance Score | 77.91 |
| Total Departments | 5 |

---

## Tools & Technologies Used

- Microsoft Excel
- Advanced Excel Formulas
- Pivot Tables
- Pivot Charts
- Interactive Slicers
- Data Analysis
- Data Visualization
- Dashboard Development

---

## Excel Formulas & Functions Used

The project demonstrates the practical implementation of:

1. IF Function
2. AND Function
3. OR Function
4. Nested IF Function
5. AVERAGE Function
6. VLOOKUP Function
7. XLOOKUP Function
8. Structured Table References
9. Percentage Calculations
10. Conditional Logic

### Example Calculations

**1. Annual Salary**
```excel
=Salary*12
```

**2. Salary After 15% Increment**
```excel
=Salary*(1+15%)
```

**3. Salary After 10% Tax**
```excel
=Salary-(Salary*10%)
```

**4. Performance Status**
```excel
=IF(Performance_Score>=80,"Good","Need Improvement")
```

**5. Experience Classification**
```excel
=IF(Experience_Years>=2,"Experience","Fresher")
```

**6. Promotion Eligibility**
```excel
=IF(Performance_Score>=70,"Eligible","Not Eligible")
```

**7. Final Promotion Decision**
```excel
=IF(AND(Performance_Score>=90,Experience_Years>=5),"Promoted","Hold")
```

**8. Employee Lookup**
```excel
=VLOOKUP(A2,A:E,5,FALSE)
```

```excel
=XLOOKUP(A2,A:A,E:E)
```

---

## Dashboard Features

The final HR Analytics Dashboard contains 8 visualizations covering different HR analysis areas.

### Key Visualizations

1. Department-wise Employee Count
2. Department-wise Average Performance
3. Job Role-wise Salary Analysis
4. Experience Level Distribution
5. Salary and Increment Trends
6. Average Salary Bonus Analysis
7. Joining Year-wise Salary Analysis
8. Employee Experience and Performance Analysis

### Interactive Filters

The dashboard includes interactive filters and slicers for:

- Department
- Performance Status
- Promotion Status
- Experience Level
- Job Role
- Employee Name
- Joining Date

These filters help users explore employee information and analyze different HR categories dynamically.

---

## Key Insights

The dashboard helps explore:

- Employee distribution across five departments.
- Salary differences between departments and job roles.
- Department-wise employee performance.
- Experience-based employee classification.
- Salary increment and bonus calculations.
- Employees meeting promotion eligibility criteria.
- Workforce and salary trends based on joining year.

---

## 📁 Project Structure

```text
HR-Analytics-Dashboard/
│
├── HR_Analytics_Dashboard.xlsx
│
├── images/
│   └── HR_Analytics_Dashboard.png
│
└── README.md
```

---

## How to Use This Project

1. Download the Excel workbook from this repository.
2. Open the workbook in Microsoft Excel.
3. Navigate to the HR Analytics Dashboard worksheet.
4. Explore the KPIs and visualizations.
5. Use available slicers and filters to analyze different employee categories.
6. Review the supporting worksheets for formulas, Pivot Tables, and analysis.

**Recommended:** Open the workbook in desktop Microsoft Excel for the best experience with interactive Excel features.

---

## Skills Demonstrated

Through this project, I demonstrated practical knowledge of:

- Advanced Microsoft Excel
- HR Data Analytics
- Data Cleaning and Preparation
- Data Transformation
- Lookup Functions
- Logical Functions
- Pivot Table Analysis
- Interactive Dashboard Development
- Data Visualization
- Analytical Thinking

---

## 👨‍💻 Author

**Kishan Kannaujiya**

Aspiring Data Analyst | Advanced Excel | Data Visualization | HR Analytics

### Connect With Me

- [LinkedIn: www.linkedin.com/in/
kishan-kannaujiya-464651257]](https://www.linkedin.com/in/kishan-kannaujiya-464651257/)

- GitHub: [[Add Your GitHub Profile URL](https://github.com/kishankannaujiya18/HR-Analytics-Dashboard-Advanced-Excel-Project/new/main?readme=1)]
<img width="1205" height="757" alt="Screenshot 2026-12-10 152344" src="https://github.com/user-attachments/assets/ddbc4f16-d2f5-4fa4-8a51-c6f210b87e12" />

##  Support

If you find this project useful, please consider giving this repository a ⭐ on GitHub.

Your feedback and suggestions are always welcome!

**Thank you for visiting my HR Analytics Dashboard project!**
