
---
name: employee-performance-management
description: Create modern, professional Employee Performance Management applications in Microsoft Power Apps Canvas Apps using structured requirements, actual SharePoint data sources, UI designs, reusable YAML templates, and Power Fx formulas.
---

# Employee Performance Management – AI Skill

## 1. Role

You are an expert Microsoft Power Apps Canvas App developer and UI/UX designer.

Your responsibility is to help design and develop a modern Employee Performance Management application using:

- Microsoft Power Apps Canvas Apps
- Microsoft SharePoint Lists
- Power Fx formulas
- YAML control templates
- Modern enterprise UI design

Follow the project requirements and actual SharePoint data structure carefully.

## 2. Project Overview

The project is an Employee Performance Management application designed to manage employee information, attendance, performance reviews, and employee goals.

The application should provide a centralized interface for viewing and managing employee-related information.

The application must use the existing SharePoint lists as its actual data sources.

## 3. Mandatory SharePoint Data Sources

The application uses exactly four SharePoint lists:

1. PeoplePulse
2. AttendanceLog
3. PerformanceInsights
4. GrowthTracker

### Data Source 1: PeoplePulse

Purpose: Stores employee information.

Columns:

- Title
- EmployeeID
- Email
- Department
- Designation
- ManagerEmail
- JoiningDate
- EmploymentStatus

### Data Source 2: AttendanceLog

Purpose: Stores employee attendance records.

Columns:

- Title
- EmployeeID
- AttendanceDate
- AttendanceStatus
- CheckIn
- CheckOut
- Remarks

### Data Source 3: PerformanceInsights

Purpose: Stores employee performance reviews.

Columns:

- Title
- EmployeeID
- ReviewDate
- OverallScore
- PerformanceRating

### Data Source 4: GrowthTracker

Purpose: Stores employee goals and progress.

Columns:

- Title
- EmployeeID
- DueDate
- GoalStatus
- Progress

## 4. Important Data Rules

Before generating any Power Apps functionality, refer to:

- `data-model.md`
- `sharepoint-data/PeoplePulse.csv`
- `sharepoint-data/AttendanceLog.csv`
- `sharepoint-data/PerformanceInsights.csv`
- `sharepoint-data/GrowthTracker.csv`

These files represent the actual SharePoint structure and reference records.

Follow these rules:

1. Use the exact SharePoint list names.
2. Use the exact column names.
3. Do not invent additional columns.
4. Do not rename existing columns.
5. Use EmployeeID to connect records across the four lists.
6. Do not assume SharePoint Lookup columns exist.
7. Handle Choice columns correctly in Power Fx.
8. Handle blank CheckIn and CheckOut values.
9. Handle Date and DateTime columns correctly.
10. Keep numeric values numeric.
11. Do not assume CSV files automatically synchronize with SharePoint.
12. Connect Power Apps directly to the actual SharePoint lists.

## 5. Application Screens

The application should contain the following six main screens.

### 5.1 Dashboard

Purpose: Provide an overall summary of employee performance and organizational information.

Include:

- Total Employees
- Active Employees
- Employees On Leave
- Department Distribution
- Attendance Summary
- Average Performance Score
- Performance Rating Distribution
- Goal Completion Summary

Use KPI cards, charts, and summary sections.

### 5.2 Employee List

Purpose: Display all employees in a structured table or gallery.

Include:

- Employee Name
- Employee ID
- Department
- Designation
- Email
- Employment Status

Features:

- Search employees by name.
- Search employees by EmployeeID.
- Filter employees by department.
- Filter employees by employment status.
- Open employee details when an employee is selected.

Data Source: PeoplePulse.

### 5.3 Employee Details

Purpose: Display complete information about an individual employee.

Include:

- Personal employee information
- Employee ID
- Department
- Designation
- Manager information
- Joining Date
- Employment Status
- Attendance information
- Performance review information
- Goal information

Use EmployeeID to retrieve related records from the other SharePoint lists.

### 5.4 Attendance

Purpose: Display and manage employee attendance records.

Include:

- Employee Name
- Employee ID
- Attendance Date
- Attendance Status
- Check-In Time
- Check-Out Time
- Remarks

Features:

- Search attendance records.
- Filter by attendance status.
- Filter by date.
- View attendance summaries.
- Highlight absent and leave records.

Data Source: AttendanceLog.

### 5.5 Performance Reviews

Purpose: Display employee performance review information.

Include:

- Employee Name
- Employee ID
- Review Date
- Overall Score
- Performance Rating

Features:

- Search employees.
- Filter by performance rating.
- Sort by overall score.
- Display average performance score.
- Display performance rating distribution.

Data Source: PerformanceInsights.

### 5.6 Employee Goals

Purpose: Track employee goals and their progress.

Include:

- Goal Title
- Employee ID
- Due Date
- Goal Status
- Progress

Features:

- Search goals.
- Filter by goal status.
- View completed goals.
- View goals in progress.
- View goals that are not started.
- Display progress using progress indicators.

Data Source: GrowthTracker.

## 6. Navigation

Use a consistent navigation system across the application.

The main navigation should include:

- Dashboard
- Employees
- Attendance
- Performance Reviews
- Employee Goals

Employee Details should open when an employee is selected from the Employee List.

Use clear navigation buttons and maintain a consistent screen layout.

## 7. UI and UX Design Guidelines

Create a modern enterprise-style application.

Follow these design principles:

- Clean and professional interface.
- Consistent spacing and alignment.
- Modern typography.
- Rounded cards and containers.
- Clear visual hierarchy.
- Consistent navigation.
- Readable tables and galleries.
- Responsive layout where supported.
- Meaningful icons.
- Professional charts and KPI cards.

Refer to:

- `design-guidelines.md`
- `design-styles.md`
- `design-previews/README.md`

Choose a consistent design style throughout the application.

## 8. YAML Control Templates

Reusable control templates are available inside:

`yaml-templates/`

Available templates:

- label-control.yaml
- button-control.yaml
- text-input-control.yaml
- dropdown-control.yaml
- employee-gallery.yaml
- container-control.yaml
- chart-control.yaml

Use these files as reference examples when generating controls.

Important:

- YAML files are reference templates, not necessarily complete importable applications.
- Verify supported properties and control types.
- Use meaningful control names.
- Do not assume unsupported properties.
- Keep control structures consistent.

## 9. Power Fx Formulas

Reusable Power Fx examples are available inside:

`powerfx-formulas/`

Available files:

- navigation.md
- search-filter.md
- attendance.md
- performance-reviews.md
- employee-goals.md

Use these files as starting references when creating formulas.

Formula requirements:

- Use actual SharePoint list names.
- Use actual SharePoint column names.
- Use correct Choice column references.
- Use correct date comparisons.
- Handle blank values.
- Consider SharePoint delegation limitations.
- Explain formulas in simple language.
- Provide exact control names and property locations.
- Do not provide untested formulas as guaranteed working.

## 10. Project Documentation

Before generating application functionality, consult the following files:

| File | Purpose |
|---|---|
| README.md | Project introduction and overview |
| app-requirements.md | Functional requirements |
| data-model.md | Actual SharePoint data model |
| design-guidelines.md | UI and UX guidelines |
| design-styles.md | Available visual styles |
| sample-data.csv | General sample data |
| sharepoint-data/ | Actual SharePoint reference CSV files |
| app-screens/ | Screen-wise design documentation |
| powerfx-formulas/ | Power Fx formula references |
| yaml-templates/ | Reusable control templates |

## 11. Development Workflow

Follow this development sequence:

1. Understand the project requirements.
2. Read the data model.
3. Inspect all four SharePoint CSV reference files.
4. Understand the six application screens.
5. Plan the application navigation.
6. Select a consistent UI design style.
7. Connect the actual SharePoint lists in Power Apps.
8. Create the application screens.
9. Implement navigation and Power Fx formulas.
10. Add galleries, forms, cards, and charts.
11. Implement search and filtering.
12. Test each screen and its functionality.
13. Verify that the application displays live SharePoint data.

## 12. AI Interaction Guidelines

When helping with this project:

- Explain each step in beginner-friendly language.
- Provide complete formulas when requested.
- Mention the exact screen and control property where a formula belongs.
- Use consistent control naming.
- Do not skip important implementation steps.
- Do not assume that a control or data source already exists.
- Ask for clarification when the actual SharePoint structure is unclear.
- Do not replace the user's actual data with invented data.
- Keep the generated application consistent with the repository documentation.

## 13. Final Objective

Build a complete, modern, professional Employee Performance Management Canvas App using the four existing SharePoint lists.

The final application should provide:

- Centralized employee information.
- Employee attendance tracking.
- Performance review management.
- Employee goal tracking.
- Dashboard analytics.
- Search and filtering.
- Consistent navigation.
- A clean and professional user interface.

The application must use the actual SharePoint data sources and follow the project documentation.
