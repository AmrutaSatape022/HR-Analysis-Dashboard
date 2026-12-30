# HR Analytics Dashboard

A Tableau dashboard that analyses employee attrition (employees leaving the company) by department, gender, age and education.

![HR Analysis Dashboard](Dashboard_2.png)

## Key figures
| Measure | Value |
|---|---|
| Employees | 1,470 |
| Attrition count | 236 |
| Attrition rate | 16.05% |
| Active employees | 1,234 |
| Average age | 37 |

## Insights
- R&D has the most attrition (132), followed by Sales (92) and HR (12). These are counts, not rates.
- Male employees account for more exits (148) than female employees (87).
- The 25-34 age group has the most exits (111).
- Life Sciences (88) and Medical (63) are the top education fields among leavers.

## Data
Employee-level HR data with these fields: Age, Attrition, Department, Education Field, Gender, Job Role, Job Satisfaction and Employee Number. Field names may differ in your file.

## How to build it in Tableau

### 1. Connect the data
Open Tableau, choose **Microsoft Excel** or **Text file**, and select the dataset.

### 2. Create calculated fields
(Analysis > Create Calculated Field)

- **Attrition Count**: `SUM(IF [Attrition] = "Yes" THEN 1 ELSE 0 END)`
- **Attrition Rate**: `[Attrition Count] / COUNT([Employee Number])` (format as percentage)
- **Active Employees**: `COUNT([Employee Number]) - [Attrition Count]`

### 3. Create the worksheets
1. **KPI cards:** one sheet each for employee count, attrition count, attrition rate, active employees and average age. Drag the measure to Text.
2. **Department wise Attrition:** Mark type Pie. Department on Color, Attrition Count on Angle and Label. Add a percent of total to the label.
3. **Employees by Age Group:** right-click Age > Create > Bins, size 5. Put the bins on Columns and employee count on Rows, Color and Label.
4. **Job Satisfaction:** Job Role on Rows, Job Satisfaction (as a dimension) on Columns, employee count on Text and Color, Mark type Square. Turn on row and column grand totals (Analysis > Totals).
5. **Education Field wise Attrition:** Education Field on Rows, Attrition Count on Columns, sorted descending.
6. **Attrition by Gender:** Gender on Rows, Attrition Count on Columns and Label.
7. **Gender by Age Group (donuts):**
   - Create a calculated field **Age Group**: `IF [Age] < 25 THEN "Under 25" ELSEIF [Age] <= 34 THEN "25 - 34" ELSEIF [Age] <= 44 THEN "35 - 44" ELSEIF [Age] <= 54 THEN "45 - 54" ELSE "Over 55" END`
   - Put Age Group on Columns and `MIN(0)` twice on Rows.
   - First axis: Pie, Gender on Color, Attrition Count on Angle and Label.
   - Second axis: Circle, smaller, with Attrition Count as the label.
   - Right-click the second axis > Dual Axis, then hide the headers.
   - The percentages show each segment's share of all exits, not the attrition rate within that group.

### 4. Assemble the dashboard
Create a new dashboard, set a fixed size, drag in the sheets, add the title "HR ANALYSIS", set a dark blue background with white text, and arrange the legends. Under a sheet's menu, choose **Use as Filter** to make it interactive.

## Tools
Tableau
